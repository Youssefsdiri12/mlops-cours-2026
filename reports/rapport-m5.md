# Rapport — Lab 5 : serving avec KServe

Binôme : Youssef Sdiri · Dataset : `german-credit` · Modèle : `scoring-model` v9 (`champion`) ·
Seuil de décision servi : 0.3182

## 1. Résumé

L'InferenceService `scoring-model` (namespace `scoring`) est déployé par KServe 0.21 en mode
Knative : l'image `localhost:5001/scoring-api:2.0.0` (FastAPI + ONNX Runtime du Lab 4, modèle
v9 du registry, seuil 0.3182) est exposée derrière la passerelle Kourier
(`http://localhost:30080`, en-tête `Host: scoring-model-predictor.scoring.example.com`).
Knative Serving crée une révision à chaque changement de configuration ; l'autoscaler KPA règle
le nombre de pods sur le débit (`scaleMetric: rps`, `scaleTarget: 200`, `maxReplicas: 5`,
`minReplicas: 0` a l'etape 5 puis `1` a l'etape 7) et sait descendre jusqu'à zéro pod. À la fin
du lab, la version **2.0.0** (route `/version`, `APP_VERSION` figé au build) a été déployée en
canary 90/10 puis promue à **100 %** du trafic : le service tourne en v2.0.0.

## 2. Benchmark de latence

Sortie de `uv run python serving/locust_report.py` (requêtes POST `/predict` seulement ; Locust
lancé sur la VM, 100 / 500 / 1000 utilisateurs, 2 min / 3 min / 3 min) :

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 25754 | 219.0 | 220 | 510 | 690 | 0.00 |
| run_500 | 41230 | 231.4 | 1900 | 2500 | 2900 | 0.00 |
| run_1000 | 37278 | 208.5 | 4400 | 7300 | 11000 | 0.16 |

Point de saturation : le débit plafonne autour de **210–230 requêtes/s** dès 100 utilisateurs
(219 RPS au run 100, 231 au run 500, 208 au run 1000) alors que la latence, elle, croît avec le
nombre d'utilisateurs : P50 0,22 s → 1,9 s → 4,4 s et P99 0,69 s → 2,9 s → 11 s. Au run 1000,
61 requêtes échouent en 502 (0,16 %) ; au run 500, 2 échecs seulement (0,005 %, arrondi à
0,00 %). La loi de Little explique les chiffres : avec 1 000 utilisateurs pour ≈ 210 req/s,
chaque requête attend en moyenne 1 000 / 210 ≈ 4,8 s dans la file. Le RPS max mesuré est
**≈ 231 req/s** (run 500). Le goulot n'est ni le modèle (0,07 ms d'inférence ONNX) ni le nombre
de pods (le KPA reste à 2 pods, `maxReplicas: 5` n'est jamais atteint) : chaque pod, avec son
unique worker uvicorn, tient ≈ 110–120 req/s et la VM 4 vCPU est partagée entre Locust, le
cluster et les pods (détail dans `reports/mission-m5.md`).

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | 2 | ≈ 630 m | ≈ 15 s |
| run_500 | 2 | ≈ 575 m | ≈ 15 s |
| run_1000 | 2 | ≈ 555 m | ≈ 15 s |

Avec `scaleTarget: 200`, le KPA vise 70 % de la cible, soit 140 req/s par pod :
`ceil(210 / 140) = 2` pods. `maxReplicas: 5` n'est donc jamais atteint sur cette VM. Le CPU des
pods (≈ 0,55–0,63 cœur pour une limite d'1 CPU) montre qu'ils ne butent pas sur leur limite
CPU mais sur leur worker uvicorn unique (≈ 110–120 req/s par pod) et sur la contention de la
VM 4 vCPU qui exécute aussi Locust. Le passage de 1 à 2 pods a été échantillonné à plusieurs
reprises (helper de la mission) : KPA `DESIREDSCALE 2` en ≈ 7 s, deuxième pod `Ready` en ≈ 15 s.

Scale-to-zero (étape 5, `minReplicas: 0`) : le pod passe `Terminating` après **≈ 76–85 s** sans
trafic (fenêtre 60 s + `scale-down-delay` 30 s + délai de grâce). Démarrage à froid mesuré avec
`curl -w` : **6,38 s** pour le premier appel (planification du pod, démarrage d'uvicorn,
chargement du modèle ONNX, sondes), **0,008 s** pour le second (service chaud). C'est le prix du
scale-to-zero ; l'étape 7 repasse à `minReplicas: 1` pour garder le service chaud.

## 4. Analyse canary

- Répartition observée sur 200 requêtes `/metadata` (canary 90/10, image 2.0.0 en `LATEST`,
  image 1.0.0 en `PREV`) : **180 × 1.0.0 / 20 × 2.0.0**, soit exactement 90 % / 10 %.
- Cohérence du split : pour 200 tirages indépendants à p = 0,1, l'écart-type est
  √(200 × 0,1 × 0,9) ≈ 4,2 : observer 20 (attendu 20) est pile le centre de la distribution, le
  split est donc conforme. Les adresses dédiées confirment : `Host: latest-…` → `/version`
  renvoie 2.0.0 et `Host: prev-…` → `/metadata` renvoie `api_version` 1.0.0. Sur 10 appels à la
  route principale, 1 a été servi par la v2 et 9 par la v1 (la v1 n'a pas `/version`, normal).
- Décision : **promotion** (`canaryTrafficPercent: 100`) → `READY True`, `LATEST 100` sur la
  révision `00003` (image 2.0.0) ; la révision `00002` (1.0.0) reste disponible pour un
  rollback. Après promotion : 30/30 `/metadata` = 2.0.0 et 5/5 `/version` = 2.0.0. Justification :
  la v2 ne change que l'exposition de la version (même image de base, même modèle v9, même
  seuil 0.3182, mêmes prédictions) et le canary s'est comporté conformément sans erreur.

## 5. Points d'amélioration

- **Externaliser le générateur de charge** (Locust sur le poste Windows, hors de la VM) ou
  passer la VM à 8 vCPU : la VM 4 vCPU partage ses cœurs entre Locust, le cluster et les pods.
  Mesure qui prouverait l'effet : même `locustfile.py`, 1 000 utilisateurs, 3 min → P95 sous la
  seconde et `Failure Count` à 0 au lieu de P95 7,3 s et 61 erreurs 502.
- **Plusieurs workers uvicorn par pod** (`uvicorn --workers 2`, ou gunicorn) pour lever le
  plafond de ≈ 110–120 req/s par pod, sans multiplier les pods sur une VM contrainte. Mesure :
  RPS max par pod dans `locust_report.py` (cible ≥ 220 req/s par pod, soit ×2).
- **Fiabiliser les 502 résiduels** : ils viennent de connexions keep-alive fermées par uvicorn
  (défaut 5 s) puis réutilisées par queue-proxy (`read tcp 127.0.0.1` dans ses logs), pas d'un
  redémarrage de pod. Correctif appliqué pendant la mission : `UVICORN_TIMEOUT_KEEP_ALIVE=75`
  dans l'InferenceService → 39 145 requêtes, 0 erreur (contre 22 sur 37 186 à charge égale),
  sans ressource supplémentaire (`reports/mission-m5.md`, `serving/scoring-isvc-final.yaml`).

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Étape 8 (Triton / BentoML) **non réalisée** : l'image Triton (≈ 6 Go compressés, ≈ 15 Go
décompressés, jusqu'à 2 Go de RAM) ne rentre pas dans les 3,9 Go de disque libres de la VM à ce
stade du lab ; BentoML seul était possible mais n'a pas été fait. Le bonus batch
(`BATCH_SIZE=50`) n'a pas été lancé non plus.