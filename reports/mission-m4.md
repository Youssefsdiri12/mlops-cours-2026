# Mission autonome — Lab 4 : une image de serving encore plus légère

**Binôme :** Youssef Sdiri · **Date :** 27/12/2026

## 1. Le problème

L'image `scoring-api:optimized` (FastAPI + ONNX Runtime) mesure **125,26 Mo** au sens de
`docker image inspect -f '{{.Size}}'` (la métrique de `make check-m4`) et **536 Mo** dans
`docker images` (taille décompressée affichée par Docker 29 avec le store containerd).
L'objectif est de réduire cette taille d'au moins 20 % **sans changer une seule réponse** de
l'API (`/health`, `/metadata`, `/predict`), en restant non-root et avec `make check-m4` vert.

L'analyse de l'image montre que `/deps` pèse **264 Mo** (décompressés) à lui seul :

| Paquet / poste | Taille dans `/deps` | Utile à l'API ? |
|---|---:|---|
| `pandas` (+ `pytz`, `tzdata`) | ~81 Mo | **non** : `serve.py` construit ses entrées avec NumPy |
| `onnxruntime` | 67 Mo | oui (exécution du graphe) |
| `numpy` + `numpy.libs` | 70 Mo | oui (tableaux d'entrée) |
| `uvicorn[standard]` : `uvloop`, `httptools`, `watchfiles`, `websockets` | ~22 Mo | non indispensables (extras) |
| `fastapi`, `pydantic`, `pydantic_core`, `starlette`, `click`, `h11`, `anyio`, `pyyaml` | ~21 Mo | oui |
| `__pycache__` générés par `pip install` | plusieurs Mo | non |

La base `python:3.12-slim` embarque aussi `pip` (~10 Mo décompressés), inutile pour servir.

## 2. La démarche

1. **Mesurer** : `docker run --rm --entrypoint sh scoring-api:optimized -c 'du -sh /deps/*'`
   et `docker history` pour identifier les postes ci-dessus ; mesure de référence avant
   modification (`.Size` = 125 260 976 octets, `docker images` = 536 Mo).
2. **Retirer Pandas de l'image** : `serve.py` n'utilise que NumPy, mais
   `src/dataset_config.py` faisait `import pandas as pd` en tête de module — le premier essai
   de simple suppression de `pandas` de `requirements.txt` aurait donc cassé l'API
   (`ModuleNotFoundError`). Correctif : import paresseux de `pandas` uniquement dans les
   méthodes qui manipulent un DataFrame (`groups`, `sensitive_frame`, `read_xy`), et
   `import pandas as pd` sous `if TYPE_CHECKING:` pour les annotations (le fichier a
   `from __future__ import annotations`). Vérifié par
   `python -c "import sys; sys.modules['pandas']=None; from src.dataset_config import load_config; print(load_config().name)"`
   → `german-credit`, et par `pytest -q` → **17 passed**. L'entraînement et les autres labs
   gardent Pandas dans `.venv`, donc aucune régression.
3. **Remplacer `uvicorn[standard]` par `uvicorn`** dans `packaging/requirements.txt` : les
   extras (`uvloop`, `httptools`, `watchfiles`, `websockets`) ne servent pas au contrat de
   l'API et représentaient ~22 Mo décompressés.
4. **Éviter les `.pyc`** : `pip install --no-cache-dir --no-compile --target=/deps`.
5. **Supprimer `pip` de l'image finale** : dans le stage `runtime`,
   `rm -rf /usr/local/lib/python3.12/site-packages/pip* /usr/local/bin/pip*` (l'image ne
   fait que servir des requêtes, elle n'installe rien).
6. **Rebuild** : `docker build -f packaging/Dockerfile -t scoring-api:optimized --build-arg
   VERSION=1.0.0 --build-arg MODEL_VERSION=9 .`, puis tag/push
   `localhost:5001/scoring-api:1.0.0` pour que `make check-m4` teste la nouvelle image.

Pistes écartées : retirer NumPy/ONNX Runtime (indispensables au graphe), retirer PyYAML
(nécessaire à `load_config`), ou passer sur une base Alpine (les wheels `manylinux`
d'ONNX Runtime ne sont pas garanties sur musl, et le gain de la base serait marginal face
aux 119 Mo d'ONNX Runtime + NumPy).

## 3. La preuve

| Mesure | Avant | Après | Écart |
|---|---:|---:|---:|
| `docker image inspect -f '{{.Size}}' scoring-api:optimized` | 125 260 976 o (125,3 Mo) | 88 602 938 o (88,6 Mo) | **−29,3 %** |
| `docker images scoring-api:optimized --format '{{.Size}}'` | 536 Mo | 364 Mo | **−32,1 %** |
| `du -sh /deps` dans l'image | 264 Mo | 135 Mo | −48,9 % |

Prédictions identiques (sorties comparées avec `diff` avant/après sur la requête générée par
`packaging/sample_request.py` et sur un lot de 3 lignes) :

```text
health  : {"status":"ok","model_loaded":true}                               # identique
pred1   : {"model_version":"9","positive_class":"bad","threshold":0.3182,
           "predictions":[{"probability":0.5091253519058228,"prediction":1}]} # identique
pred3   : 0.5091253519058228 (1), 0.2659958302974701 (0), 0.7380586862564087 (1) # identique
metadata: identique
```

Sécurité et conformité toujours vertes :

```text
docker run --rm scoring-api:optimized id
  → uid=10001(ml) gid=10001(ml) groups=10001(ml)
docker inspect --format '{{.State.Health.Status}}' m4-new
  → healthy
requête invalide ({"instances": [{"duration": "douze"}]}) → HTTP 422
make check-m4 → Résultat : 16/16 vérifications OK (taille mesurée : 88 Mo)
trivy image --severity HIGH,CRITICAL scoring-api:optimized
  → Total: 53 (HIGH: 53, CRITICAL: 0)   # inchangé, 0 CRITICAL
ruff check / ruff format --check → OK ; pytest -q → 17 passed
```

## 4. Les limites

- **Plancher ONNX Runtime + NumPy** : ces deux paquets pèsent ~119 Mo des 135 Mo de `/deps`
  décompressés. Aller plus loin demanderait de réduire les bibliothèques elles-mêmes (build
  custom, runtime alternatif, quantification du modèle — qui ne réduit pas la taille des
  libs) et non plus le packaging.
- **Pandas reste utile hors serving** : les méthodes DataFrame de `src/dataset_config.py`
  (`read_xy`, `groups`, `sensitive_frame`) importent désormais Pandas à l'appel ; l'API ne
  les utilise pas, mais ces méthodes ne fonctionnent plus dans un environnement sans Pandas
  (le `.venv` du projet le fournit toujours).
- **Suppression de `pip`** : volontaire dans une image de production ; en contrepartie, on ne
  peut plus installer de paquet dans le conteneur (pas nécessaire ici, mais à documenter pour
  le débogage).
- **Métrique double** : `docker images` affiche la taille décompressée (536 → 364 Mo) et
  `check-m4` mesure `.Size` compressé (125 → 89 Mo) ; les deux baissent de plus de 20 %,
  mais un futur seuil doit préciser la métrique utilisée.
- **CVE** : les 53 CVE HIGH (0 CRITICAL) restent, portées par la base Debian et les wheels ;
  cette mission ne change pas leur nombre, une reconstruction régulière sur la dernière
  `python:3.12-slim` reste nécessaire.
- **Images naive et BentoML** : inchangées (hors périmètre de l'image de serving optimisée) ;
  le tag `localhost:5001/scoring-api:1.0.0` a été mis à jour avec la nouvelle image.