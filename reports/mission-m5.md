# Mission autonome — Lab 5 : tenir la charge mieux, sans changer de machine

Binôme : Youssef Sdiri · Date : 28/12/2026 · Charge de référence : 1 000 utilisateurs Locust,
spawn 100, 3 min, `POST /predict` via la passerelle Kourier (`http://localhost:30080`).

## 1. Le problème

À 1 000 utilisateurs, le service plafonne autour de **208–219 requêtes/s** avec un **P95 de
5,8 à 7,3 s** et **0,06 à 0,16 % de 502** : la VM 4 vCPU est saturée (92–97 % en continu) car
elle héberge à la fois Locust, le cluster et les pods, et les 502 viennent de connexions
keep-alive fermées par uvicorn au bout de 5 s puis réutilisées par queue-proxy.

Deux causes distinctes ont été isolées par les mesures :

- **Le débit et le P95** sont limités par la VM elle-même, pas par l'InferenceService : les
  2 pods ne dépassent pas ≈ 0,6 cœur pour une limite d'1 CPU, le KPA reste à 2 pods sur 5
  possibles, et `kubectl top` / `/proc/stat` montrent la VM à 92–97 % (uvicorn 24–41 %,
  Locust 11–18 %, queue-proxy 8–16 %, activator 5–13 %, envoy 5–10 %, le reste pour
  kubelet/kube-apiserver/containerd). Changer `scaleTarget` ou `requests.cpu` ne peut donc pas
  créer du CPU disponible.
- **Les erreurs 502** sont, elles, un problème de configuration applicative : sous charge, une
  connexion inactive depuis plus de 5 s est fermée par uvicorn (`timeout_keep_alive` par
  défaut), alors que queue-proxy la croit encore ouverte et la réutilise ; ses logs montrent
  `"error":"read tcp 127.0.0.1…"` (34 occurrences sur une passe où Locust a compté 35 × 502).

Hypothèse retenue : augmenter le délai de keep-alive d'uvicorn à 75 s (`UVICORN_TIMEOUT_KEEP_ALIVE`,
variable d'environnement lue par uvicorn 0.54) doit supprimer ces 502 **sans consommer de
ressource**, ce qui répond au critère « P95 **ou** taux d'erreur amélioré d'au moins 25 % ».
Les autres pistes (autoscaling, CPU du pod, CPU de queue-proxy) ont été testées d'abord et
n'ont pas amélioré la tenue en charge.

## 2. La démarche

Protocole identique à chaque essai : même `locustfile.py`, mêmes 1 000 utilisateurs, spawn 100,
3 min, warmup `/health` avant le tir, un **seul** paramètre changé à la fois, nouvelle révision
Knative attendue `Ready` avant de lancer Locust, et échantillonnage toutes les 3 s des pods,
du KPA et du CPU par pod (`kubectl top pods --containers`). Chaque retour à la ligne de base
est vérifié avant l'essai suivant.

| Essai (CSV) | Paramètre changé (un seul) | Rév. | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs | Pods max | Verdict |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| `mission_before_1000` | aucun — référence (`scaleTarget 200`, `requests.cpu 200m`, 1–5 pods, keep-alive 5 s) | 00003 | 37 186 | 207,6 | 4 400 | 5 800 | 6 500 | 22 (0,06 %) | 2 | référence |
| `mission_after_1000` | `scaleTarget` 200 → 50 | 00004 | 31 849 | 177,4 | 4 800 | 8 600 | 16 000 | 34 (0,11 %) | 7 | échec : +48 % de P95, −15 % de RPS, 7 pods sur une VM saturée |
| `mission_after2_1000` | `requests.cpu` 200m → 1 (retour `scaleTarget 200`) | 00005 | 37 078 | 207,8 | 4 300 | 7 100 | 7 900 | 10 (0,03 %) | 2 | à confirmer : erreurs −55 %, mais P95 +22 % |
| `mission_cpu1_confirm_1000` | confirmation `requests.cpu 1`, `scaleTarget 200` | 00008 | 37 868 | 211,3 | 3 200 | 11 000 | 46 000 | 414 (1,09 %) : 379 × 503 + 35 × 502 | 2 | rejeté : instable, rafale de 503 à ≈ 100 s |
| `mission_target100_1000` | `scaleTarget` 200 → 100 (retour `requests.cpu 200m`) | 00007 | 36 785 | 205,5 | 4 300 | 6 700 | 9 400 | 25 (0,07 %) | 4 | échec : +15,5 % de P95, 4 pods pour un débit identique |
| `mission_after3_screen` | essai hors ISVC : `queue-sidecar-cpu-request` 25m → 500m dans `configmap/config-deployment` | 00006 | 7 273 | 164,5 | 4 900 | 7 900 | 8 500 | 1 (0,01 %) | 2 | screening 45 s non comparable, configmap restaurée (clé supprimée) |
| `mission_keepalive_1000` | `UVICORN_TIMEOUT_KEEP_ALIVE` 5 s → 75 s (retour ligne de base : `scaleTarget 200`, `requests.cpu 200m`) | 00009 | 39 145 | 218,9 | 4 100 | 5 900 | 6 700 | **0 (0,00 %)** | 2 | **retenu** : erreurs −100 %, P50 −6,8 %, RPS +5,4 %, P95 +1,7 % |

Enseignements des essais négatifs :

- **Baisser `scaleTarget`** (50 ou 100) ajoute des pods (jusqu'à 7) sans augmenter le débit :
  chaque pod supplémentaire ajoute queue-proxy, sondes et traffic envoy/activator sur la même
  VM déjà à 96 %, ce qui dégrade le P95 (2 pods 5 800 ms → 4 pods 6 700 ms → 5-7 pods 8 600 ms).
- **Augmenter `requests.cpu` à 1** ne change rien au CPU réellement disponible (la VM est
  pleine) et rend le comportement instable : le premier tir semblait bon sur les erreurs
  (10 au lieu de 22) mais la confirmation a produit 414 erreurs dont 379 × 503 en quelques
  secondes, avec un P99 à 46 s. Le gain du premier tir n'était pas reproductible.
- **Donner 500m à queue-proxy** (configmap Knative, hors ISVC) n'a pas été retenu : le
  screening de 45 s n'est pas comparable à un run de 3 min et le paramètre ne règle pas le
  problème de débit. La clé a été supprimée pour revenir au défaut (25m).

## 3. La preuve

### Avant — révision 00003 (configuration du Lab 5, keep-alive uvicorn par défaut 5 s)

```bash
kubectl get isvc scoring-model -n scoring -o jsonpath='{.status.latestReadyRevisionName}'
# scoring-model-predictor-00003
/tmp/locust_run.sh mission_before_1000 1000 100 3m
```

```text
POST /predict   37186   22(0.06%)   |   req/s 207.6
P50 4400 ms   P95 5800 ms   P99 6500 ms
MAX PODS=2   CPU moyen par pod au max ≈ 618 m   (limite 1 CPU)
```

Les 22 échecs sont des `502 Bad Gateway` (colonne `Failure Count` de `reports/m5/mission_before_1000_stats.csv`, détail dans le CSV `*_failures.csv` de Locust non versionné) ;
les logs queue-proxy de la même période contiennent des `"error":"read tcp 127.0.0.1…"`
côté conteneur applicatif, signature d'une connexion fermée par uvicorn puis réutilisée.

### Après — révision 00009 (seul ajout : `UVICORN_TIMEOUT_KEEP_ALIVE=75`)

```bash
kubectl patch isvc scoring-model -n scoring --type=json \
  -p '[{"op":"add","path":"/spec/predictor/containers/0/env",
       "value":[{"name":"UVICORN_TIMEOUT_KEEP_ALIVE","value":"75"}]}]'

kubectl get isvc scoring-model -n scoring
# READY=True  LATEST=100  LATESTREADYREVISION=scoring-model-predictor-00009
kubectl get pod -n scoring -l serving.kserve.io/inferenceservice=scoring-model \
  -o jsonpath='{range .spec.containers[*]}{.name}{" => "}{.resources}{"\n"}{end}'
# kserve-container => requests.cpu 200m, limits.cpu 1 ... (inchangé)
# queue-proxy      => requests.cpu 25m                     (inchangé)

/tmp/locust_run.sh mission_keepalive_1000 1000 100 3m
```

```text
POST /predict   39145   0(0.00%)   |   req/s 218.9
P50 4100 ms   P95 5900 ms   P99 6700 ms
MAX PODS=2   CPU moyen par pod au max = 590 m   (limite 1 CPU)
```

### Comparaison avant / après, à charge égale

| Indicateur | Avant (00003) | Après (00009) | Variation |
|---|---:|---:|---:|
| Requêtes traitées | 37 186 | 39 145 | +5,3 % |
| Débit (RPS) | 207,6 | 218,9 | +5,4 % |
| P50 | 4 400 ms | 4 100 ms | −6,8 % |
| P95 | 5 800 ms | 5 900 ms | **+1,7 % (pas d'amélioration)** |
| P99 | 6 500 ms | 6 700 ms | +3,1 % |
| Erreurs | 22 × 502 (0,06 %) | **0 (0,00 %)** | **−100 %** |
| Pods au maximum | 2 | 2 | inchangé |
| CPU par pod au maximum | ≈ 618 m | 590 m | ≈ inchangé |

Le critère de la mission est rempli par le **taux d'erreur** : 22 → 0, soit **−100 %**
(≥ 25 %). Avec 22 erreurs sur 37 186 requêtes (p ≈ 5,9 × 10⁻⁴), observer 0 erreur sur
39 145 requêtes par hasard aurait une probabilité ≈ (1 − p)^39145 ≈ 8 × 10⁻¹¹ : la
disparition des 502 n'est pas due à la fluctuation d'un seul run. À titre de contrôle, le
`run_1000` initial de l'étape 6 (même configuration de base, avant la mission) avait
61 erreurs (0,16 %) et un P95 de 7 300 ms ; par rapport à lui, la configuration finale donne
−100 % d'erreurs et −19,2 % de P95, mais la comparaison honnête reste celle avec la référence
`mission_before_1000` rejouée le même jour : le P95 n'est pas amélioré.

### Pourquoi le P95 ne bouge pas : le goulot est la VM

Diagnostic CPU pendant une charge de 1 000 utilisateurs (60 s, 4 pods) :

```text
vm_cpu_busy ≈ 92–97 % en continu
uvicorn (pods) 24–41 % · locust 11–18 % · queue-proxy 8–16 %
activator 5–13 % · envoy 5–10 % · reste : kube-apiserver, kubelet, containerd, kworkers
Locust : 10 151 req, 187,2 rps, P50 4400 ms, P95 9600 ms, 20 × 502 (0,20 %)
```

Les pods ne peuvent pas consommer plus d'environ 1,2–1,3 cœur au total sur les 4 vCPU de la
VM, alors que leur limite est de 1 CPU chacun. Tant que Locust tourne sur la même VM, le
plafond de ≈ 210–230 rps et le P95 dégradé sous 1 000 utilisateurs sont structurels.

## 4. Les limites

- **Le gain porte uniquement sur les erreurs, pas sur le P95** (+1,7 % même) : le débit
  plafonne toujours vers 219 rps et la latence reste gouvernée par la saturation CPU de la
  VM. Pour améliorer le P95, il faut libérer du CPU (Locust externalisé sur le poste, VM 8 vCPU,
  ou plusieurs workers uvicorn par pod comme proposé dans `reports/rapport-m5.md`), pas
  ajuster l'InferenceService.
- **Coût de la solution** : nul en CPU/RAM (aucune ressource demandée en plus, même image,
  aucun pod supplémentaire). Seule conséquence : uvicorn garde une connexion inactive ouverte
  jusqu'à 75 s au lieu de 5 s (quelques descripteurs de fichiers et un peu de mémoire noyau
  par connexion, négligeable à 2 pods et 1 000 clients). Le démarrage à froid n'a pas été
  re-mesuré après ce changement ; la variable n'intervient pas dans le chargement du modèle
  ONNX ni dans le démarrage d'uvicorn, il est donc attendu inchangé (≈ 6,4 s mesuré à
  l'étape 5), d'autant que `minReplicas: 1` garde le service chaud.
- **Robustesse** : 0 erreur sur 39 145 requêtes est un très bon signal, pas une preuve
  absolue d'absence de 502 dans toutes les conditions (un client ou intermédiaire dont le
  timeout d'inactivité dépasse 75 s pourrait encore fermer une connexion). Il faudrait un run
  plus long (10–15 min) ou plusieurs répétitions pour consolider, et refaire la mesure avec
  un générateur de charge externe pour vérifier que le plafond CPU observé n'est pas dû à
  Locust lui-même.
- **Validité des essais** : les runs durent 3 min et les chiffres de latence varient d'un run
  à l'autre (par exemple `run_1000` de l'étape 6 : P95 7 300 ms et 61 erreurs, contre
  5 800 ms et 22 erreurs pour la référence rejouée). Les conclusions reposent sur des écarts
  importants (P95 +15 à +48 % pour les essais négatifs, 414 erreurs pour `requests.cpu 1`) ;
  les écarts faibles, comme le +1,7 % de P95 après keep-alive, ne sont pas significatifs et
  ne sont pas revendiqués comme un gain.
- **Configuration finale** : la révision `00009` (image 2.0.0, `UVICORN_TIMEOUT_KEEP_ALIVE=75`,
  `scaleTarget 200`, `requests.cpu 200m`, 1–5 pods, trafic 100 % v2) est reportée dans
  `serving/scoring-isvc-final.yaml` ; `serving/scoring-isvc-canary.yaml` reste le manifeste
  du canary 90/10, et la promotion à 100 % est faite par `canaryTrafficPercent: 100`.
