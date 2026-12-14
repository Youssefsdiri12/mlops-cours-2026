# Mission autonome — Lab 3 : un défaut que le contrat laissait passer

**Binôme :** Youssef Sdiri · **Date :** 14/12/2026

## 1. Le problème

Le générateur du contrat (`src/validate_data.py`, `build_expectations`) borne les variables
numériques par `min_value = 0.0` dès que leur minimum observé à l'entraînement est positif.
Résultat : un fichier où **30 demandes (3 % du lot) ont un âge à 0** — un âge manquant encodé
en 0 par un export négligé — est accepté par la suite Great Expectations, alors que la plus
jeune personne du jeu d'entraînement a 19 ans et qu'aucun zéro n'a jamais été observé.

## 2. La démarche

1. J'ai relu les bornes générées dans `gx/expectations/scoring_contract.json` et comparé aux
   minima réels de `data/processed/train.csv` : toutes les variables numériques (âge, durée,
   montant, ancienneté, crédits, personnes à charge, taux d'endettement) ont un minimum
   strictement positif, mais le contrat les accepte jusqu'à 0.
2. J'ai fabriqué un fichier réaliste mais faux (`/tmp/mission_bad.csv`) en mettant `age = 0`
   sur un échantillon aléatoire de 3 % des lignes (30 lignes), puis je l'ai validé avec le
   contrat d'origine : il passe (`"success": true`, code retour 0).
3. J'ai renforcé le générateur : pour chaque variable numérique dont le minimum observé est
   strictement positif, une expectation `ExpectColumnValuesToNotBeInSet(value_set=[0],
   mostly=0.99)` est ajoutée. La valeur 0 est traitée comme une sentinelle de valeur manquante,
   sans figer de borne métier propre à un dataset.
4. J'ai régénéré la suite (`python -m src.validate_data --build-suite`) : elle passe de 67 à
   74 expectations (7 variables numériques concernées), puis j'ai rejoué les trois fichiers
   (propre, `age=0`, corrompu d'origine) et les tests du lab.
5. Piste essayée sans succès : durcir la borne inférieure à `min_value = lo` (minimum observé).
   Rejetée car elle refuserait une clientèle légèrement plus jeune que le jeu d'entraînement
   (drift naturel), alors que le contrat doit rester large sur les variations plausibles.

## 3. La preuve

**Avant le renforcement** (suite de 67 expectations) :

```text
$ python -m src.validate_data /tmp/mission_bad.csv
  "success": true,
  "n_checks": 67,
  "n_failed": 0,
Code retour : 0
```

**Après le renforcement** (suite régénérée de 74 expectations) :

```text
$ python -m src.validate_data --build-suite
Suite scoring_contract : 74 expectations -> gx/expectations/

$ python -m src.validate_data                     # données propres
  "success": true,
  "n_checks": 74,
  "n_failed": 0,
Code retour : 0

$ python -m src.validate_data /tmp/mission_bad.csv   # âge = 0 sur 3 % des lignes
  "success": false,
  "n_checks": 74,
  "n_failed": 1,
  "failed": [
    "expect_column_values_to_not_be_in_set(age) : 0 n'est jamais observé à l'entraînement (valeur manquante ?)"
  ],
Code retour : 1

$ python -m src.validate_data /tmp/dataset_corrupted.csv   # corruption d'origine
  "success": false,
  "n_failed": 3,
Code retour : 1
```

Les données propres passent toujours, les données corrompues d'origine restent refusées, et
`pytest tests/test_model_behavior.py` reste vert (8 passed) ainsi que
`python -m src.validate_model` (10 tests OK).

## 4. Les limites

- Seule la valeur exactement **0** est bloquée : un âge de 1 an, une durée de 1 mois ou un
  montant de 1 € resteraient acceptés (valeurs aberrantes non nulles).
- La tolérance `mostly=0.99` laisse passer jusqu'à **1 %** de zéros (10 lignes sur 1000).
- Les doublons de lignes, les incohérences entre colonnes (ex. durée très longue avec un
  montant minuscule) et les valeurs suspectes mais non nulles ne sont pas couverts.
- La règle est déduite des données d'entraînement : un dataset où 0 est une valeur légitime
  (ex. nombre de crédits existants = 0) ne recevrait pas cette expectation, ce qui est voulu.
- Le seuil de 3 % utilisé pour la démonstration dépasse la tolérance ; avec 0,5 % de zéros,
  le lot passerait encore (limite assumée du `mostly`).
