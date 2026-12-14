# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** youssef sdiri · **Date :** 14/12/2026 · **Machine :** VM VirtualBox Ubuntu 24.04 (4 CPU, 7,8 Go de RAM) sous Windows ·
**Dataset :** german-credit

## 1. Contexte

Nous avons orchestré le même pipeline de credit scoring (dataset german-credit, 1000 demandes de crédit) avec deux outils : Kubeflow Pipelines (KFP) et Airflow. Le pipeline compte 6 étapes : ingest, validate, prepare, train, evaluate et register. Chaque étape s'exécute dans un pod du cluster kind, avec la même image Docker du projet (localhost:5001/scoring-pipeline:1.0.0). Le code de src/ est donc partagé et jamais recopié : seule la couche d'orchestration change. MLflow, qui tourne dans le cluster, enregistre les runs et le modèle dans les deux cas.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) | non mesuré | environ 7 |
| Temps jusqu'au premier run réussi (min) | non mesuré | non mesuré |
| Durée d'un run complet (min) | 6,3 | 9,4 |
| Relance avec les mêmes paramètres (min) | 3,0 (3 étapes en cache) | non testé |
| Hot-reload : modifier un step et voir le résultat (min) | non mesuré | non mesuré |
| Lignes de code propres à l'orchestrateur | 282 | 70 |
| Mémoire consommée par l'outil (Go, `docker stats`) | environ 3,3 (cluster kind entier, MLflow et S3 compris) | environ 2,1 (7 conteneurs) |

## 3. Analyse qualitative

### Developer experience

Le DAG Airflow est plus court (70 lignes contre 282) et se lit comme un script Python ordinaire. KFP demande plus de code : composants typés, compilation en YAML, puis envoi du pipeline dans l'interface. Cette chaîne est plus lourde, surtout dans notre VM, où le fichier compilé doit passer par le dossier partagé pour atteindre le navigateur Windows. En contrepartie, KFP type les entrées et sorties de chaque étape et affiche un graphe d'artefacts qui rend le lineage lisible en un clic.

### Scaling

Dans les deux cas, une étape correspond à un pod, ce qui permet de donner des ressources par étape et de paralléliser. KFP place tout dans le cluster. Airflow garde son plan de contrôle hors du cluster (conteneurs Docker Compose) et lance seulement les tâches dans Kubernetes. Sur notre VM de 8 Go, lancer les deux outils ensemble a presque saturé la mémoire (environ 645 Mo libres).

### Debugging

Chaque outil donne les logs d'une étape dans son interface (onglet Logs). La vue de graphe de KFP et la grille d'Airflow montrent rapidement l'étape en échec. Le cache de KFP a un effet visible : au second run, ingest, validate et prepare ont été servies depuis le cache, et le run est passé de 6 min 17 à 3 min 02.

## 4. Recommandation

Nous choisirions KFP pour une équipe ML centrée sur Kubernetes, qui veut du cache, des artefacts typés et un suivi des expériences. Nous choisirions Airflow si l'organisation l'utilise déjà pour ses pipelines de données, avec des planifications régulières et de nombreuses intégrations. Dans les deux cas, il faut garder le code métier dans une image versionnée, comme ici, pour pouvoir changer d'orchestrateur sans réécrire la logique.

## 5. Limites de la comparaison

Cette comparaison repose sur un seul run par outil, dans une VM de 8 Go où les deux outils ont tourné en même temps, donc les durées sont bruitées. La mémoire de KFP inclut tout le cluster kind (MLflow, S3), pas Kubeflow seul. Nous n'avons pas mesuré l'installation de KFP, le hot-reload ni le cache côté Airflow. Nous n'avons pas testé sur un vrai cluster managé, ni le KubernetesExecutor d'Airflow, et le dataset est petit (1000 lignes).
