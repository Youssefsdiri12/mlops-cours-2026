# Rapport — Lab 4 : packaging du modèle

Binôme : Youssef Sdiri · Dataset : `german-credit` · Modèle : `scoring-model` v9 (`champion`)

## 1. Comparatif des tailles

| Image | Taille (`docker images`) | Taille `.Size` (`docker image inspect`, métrique de `make check-m4`) | CVE HIGH + CRITICAL (Trivy) |
|---|---|---|---|
| `scoring-api:naive` | 2,22 Go | 600 Mo | 423 (416 HIGH, 7 CRITICAL) |
| `scoring-api:optimized` | 364 Mo | 89 Mo | 53 (53 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1,41 Go | 359 Mo | 178 (174 HIGH, 4 CRITICAL) |

> Docker 29 (image store containerd) affiche dans `docker images` la taille décompressée des
> couches ; `docker image inspect -f '{{.Size}}'` (utilisé par `check.sh`) mesure le contenu
> compressé. L'image `optimized` est celle de la mission autonome (allégée de Pandas, des
> extras d'Uvicorn, de pip et des `.pyc`) : 125 → 89 Mo (`inspect`) et 536 → 364 Mo
> (`docker images`), soit −29 % / −32 % ; détail dans `reports/mission-m4.md`.

## 2. Comparatif des latences

`reports/benchmark.md` — 1 000 appels par backend après 10 appels de chauffe, x86_64, Python 3.12.15 :

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 14,404 | 20,832 | 26,964 |
| onnx_python | 0,315 | 0,635 | 0,972 |
| onnx_batch_100 | 1,131 | 1,558 | 2,418 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : **×45,8**.

Test de charge Locust (optionnel, 100 utilisateurs, 30 s) : 9 635 requêtes `POST /predict`,
0 échec (0,00 %), ~345 req/s, P50 230 ms, P95 310 ms, P99 360 ms.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?**
  - base `python:3.12-slim` au lieu de `python:3.12` complet (pas de compilateurs ni d'outils
    Debian inutiles ; la naïve tire 423 CVE contre 53) ;
  - build **multi-stage** : seul `/deps` (installé avec `--no-cache-dir --no-compile` dans un
    stage jetable) est copié dans le stage runtime, avec uniquement `dataset.yaml`,
    `src/dataset_config.py`, `packaging/app/serve.py` et le modèle ONNX (11,1 ko) ;
  - liste blanche `packaging/Dockerfile.dockerignore` : le contexte passe de ~59 Mo copiés
    (`COPY . /app` de la naïve, qui embarque `.git`, `data/`, `reports/` et `.env`) à quelques
    centaines de ko ; aucun secret ne peut fuiter ;
  - dépendances de serving réduites à FastAPI + Pydantic + Uvicorn + ONNX Runtime + NumPy +
    PyYAML (pas de MLflow, scikit-learn, skl2onnx ni Pandas, ni extras d'Uvicorn, ni pip dans
    l'image finale), versions alignées sur `uv.lock` ;
  - utilisateur non-root `10001:10001`, HEALTHCHECK et labels MLflow qui tracent la version 9.
  - Défauts mesurés sur la naïve : `docker run --rm scoring-api:naive id` → `uid=0(root)` et
    `.env` présent dans `/app` (25 lignes, identifiants S3) — elle n'est **jamais** poussée.

- **Pourquoi ONNX est-il plus rapide que scikit-learn ?**
  Le pipeline scikit-learn paie un surcoût Python fixe par appel : validation du DataFrame,
  sélection des colonnes par nom, un appel Python par transformateur (imputation, encodage,
  standardisation, régression logistique). Le graphe ONNX est exécuté d'un bloc par le runtime
  C++ d'ONNX Runtime sur des tableaux NumPy déjà prêts, sans construction de DataFrame. Pour une
  ligne le gain P50 est d'environ ×46 (0,315 ms contre 14,4 ms) ; sur un lot de 100 lignes le
  coût par ligne tombe à ~0,011 ms, ce qui montre que le surcoût fixe d'appel domine en unitaire.

- **Que montrent les scans Trivy et ModelScan ?**
  - Trivy : `optimized` = 53 HIGH, 0 CRITICAL ; `naive` = 416 HIGH, 7 CRITICAL ; `bentoml` =
    174 HIGH, 4 CRITICAL. La base `slim` et l'absence de compilateurs/outils Debian font
    l'essentiel de l'écart ; les CVE restantes viennent surtout des paquets Debian/Python de la
    base et des wheels (ONNX Runtime, NumPy), à surveiller avec une reconstruction régulière.
  - ModelScan sur `model.onnx` : `No issues found` mais `Total skipped: 1` — ModelScan ne lit pas
    l'ONNX ; il est considéré sûr par construction (graphe protobuf déclaratif, sans code).
  - ModelScan sur `packaging/scan-demo/` : `Total Issues: 1`, `CRITICAL: 1` —
    `Use of unsafe operator 'system' from module 'posix'` dans `malicious.pkl`. `model.pkl` est
    propre : ModelScan détecte les opérateurs dangereux, pas la qualité du modèle.
  - Modèle du Registry : `mlflow artifacts download` donne `model.skops` (format MLflow 3) ;
    ModelScan l'ignore (format non pickle, 19 fichiers ignorés, erreur connue du scanner Numpy
    sur NumPy 2.5 sans conséquence) et `skops.io.get_untrusted_types` liste `['numpy.dtype']`,
    type explicitement autorisé au Lab 1 (`skops_trusted_types`).
  - BentoML : le service répond la même probabilité à ~3,6e-9 près (même pipeline scikit-learn,
    pas ONNX), mais renvoie HTTP 400 (et non 422) sur requête invalide et embarque un modèle
    pickle (`saved_model.pkl`).

## 4. Choix recommandé

**`scoring-api:optimized` (FastAPI + ONNX Runtime)** pour ce cas d'usage : c'est la plus légère
(89 Mo compressés / 364 Mo décompressés), celle qui a le moins de vulnérabilités (0 CRITICAL),
la plus rapide en unitaire (×46), avec un contrat d'API stable (`/health`, `/metadata`,
`/predict`), une validation stricte (422 détaillés), un conteneur non-root et un HEALTHCHECK.
L'image BentoML reste une alternative intéressante si l'on veut un framework de serving complet
(batching, adaptateurs) mais elle est ~4× plus lourde, avec davantage de CVE et un modèle pickle.
L'image naïve est à proscrire (root, secrets embarqués, 423 CVE).

## 5. Pistes d'amélioration

- **Alléger encore l'image de serving** : la mission autonome a déjà retiré Pandas (inutilisé
  par `serve.py`), les extras d'`uvicorn[standard]`, les `.pyc` (`--no-compile`) et `pip` de
  l'image finale (125 → 89 Mo `.Size`, 536 → 364 Mo `docker images`). Prochaine piste :
  éliminer les fichiers de test/doc des wheels et étudier un runtime ONNX plus compact ; mesure :
  taille `.Size` et `docker images`, `make check-m4` vert, prédictions identiques.
- **Réduire la surface de CVE** : reconstruire régulièrement sur la dernière `python:3.12-slim`
  et épingler l'image de base par digest ; mesurer avec `trivy image --severity HIGH,CRITICAL`
  (objectif : 0 CRITICAL et baisse du nombre de HIGH).
- **Automatiser les contrôles en CI** : lancer `verify_onnx.py`, le benchmark (seuil de
  régression sur le P50) et les scans Trivy/ModelScan à chaque PR ; preuve : un job CI qui échoue
  si le P50 ONNX dépasse un seuil ou si une CVE CRITICAL apparaît.
- **Réduire la latence de l'API sous charge** : le P95 Locust (~310 ms) vient surtout de la file
  d'attente de l'unique worker Uvicorn ; mesurer avec plusieurs workers/processus ou un serveur
  ASGI multi-processus avant/après.