# Prédiction du délai de traitement des demandes administratives

Mini-projet d'intelligence artificielle (Sujet 12) — Faculté des Sciences de Tunis (FST), année universitaire 2026-2027.

**Réalisé par :** Hammami Malak

**Encadrante :** Ghrissi Imen

---

## Sommaire

1. [Objectif](#1-objectif)
2. [Partie Intelligence Artificielle (résumé)](#2-partie-intelligence-artificielle-résumé)
3. [Contenu du dépôt](#3-contenu-du-dépôt)
4. [Dataset](#4-dataset)
5. [Prétraitement des données](#5-prétraitement-des-données)
6. [Modèles et méthode d'entraînement](#6-modèles-et-méthode-dentraînement)
7. [Protocole de test et métriques d'évaluation](#7-protocole-de-test-et-métriques-dévaluation)
8. [Résultats obtenus](#8-résultats-obtenus)
9. [Bibliothèques utilisées](#9-bibliothèques-utilisées-et-justification-des-choix)
10. [Installation et lancement](#10-installation-et-lancement)
11. [Application web (Gradio)](#11-application-web-gradio)
12. [Tests de l'application](#12-tests-de-lapplication)
13. [Problèmes rencontrés](#13-problèmes-rencontrés)
14. [Limites et perspectives](#14-limites-et-perspectives)
15. [Répartition du travail](#15-répartition-du-travail)

---

## 1. Objectif

Quand on dépose une demande administrative, on ne sait pas combien de jours elle va prendre. Ce projet utilise l'IA pour **prédire le nombre de jours nécessaires au traitement d'une demande**, à partir de :

- son type (service demandé),
- sa complexité (de 1 à 5),
- son nombre de pièces justificatives.

## 2. Partie Intelligence Artificielle (résumé)

| Élément | Description |
|---|---|
| **Type de problème** | Apprentissage **supervisé**, **régression** (on prédit un nombre de jours, pas une catégorie) |
| **Modèles utilisés** | Régression linéaire et Random Forest (Random Forest Regressor), entraînés et comparés |
| **Variables d'entrée (X)** | `type` (catégorielle, 12 valeurs), `complexite` (entier de 1 à 5), `nb_pieces` (entier) |
| **Variable cible (y)** | `delai` : délai de traitement en jours |
| **Dataset** | 1000 demandes **simulées** (voir section 4) |
| **Répartition** | 80 % apprentissage (800 demandes) / 20 % test (200 demandes) |
| **Métriques** | MAE, RMSE, R², pourcentage de prédictions à ±1 jour |
| **Meilleur résultat** | MAE ≈ 1,68 jour, R² ≈ 0,979 (Random Forest et régression linéaire quasi identiques) |
| **Limite principale** | Données simulées : les résultats sont meilleurs que ce qu'on obtiendrait avec de vraies données |

## 3. Contenu du dépôt

```
├── README.md
├── requirements.txt
├── notebooks/
│   ├── projet12_hammami-malak.ipynb             # données, modèles, résultats, démonstration
│   └── projet12_hammami-malak-AppGRADIO.ipynb   # application web (Gradio)
├── data/
│   └── demandes_hammami-malak.xlsx              # 1000 demandes simulées
├── tests/
│   ├── test1_fichier_valide.xlsx
│   ├── test2_titres_accentues.xlsx
│   ├── test3_point_virgule.csv
│   ├── test4_colonne_manquante.xlsx
│   └── test5_lignes_incompletes.xlsx
└── docs/
    ├── projet12_hammami-malak.pptx              # présentation
    ├── projet12_hammami-malak.pdf
    ├── capture1_interface.png                   # capture : interface au démarrage
    ├── capture2_chargement.png                  # capture : chargement d'un fichier
    ├── capture3_resultats.png                   # capture : résultats de l'entraînement
    ├── capture4_prediction.png                  # capture : exemple de prédiction
    └── capture5_erreur.png                      # capture : gestion d'une erreur
```

## 4. Dataset

### 4.1 Source

**Je n'ai pas de vraies données** : le dataset est **simulé** (généré par programme). Il est créé par le notebook `projet12_hammami-malak.ipynb` (NumPy, graine aléatoire fixée) et enregistré dans `data/demandes_hammami-malak.xlsx`.

Principe de la simulation :

- 12 services d'une mairie sont retenus ;
- chaque service a un **délai de référence** (délai habituel) ;
- on ajoute un **petit aléa** pour que les demandes d'un même service ne durent pas toutes exactement le même temps ;
- les délais marqués « supposés » (enseigne publicitaire, autorisation d'installation, exploitation local commercial, permis de lotir, régularisation construction) sont des valeurs **choisies par moi**, car il n'existe pas de délai officiel fixe pour ces services.

### 4.2 Description des colonnes

| Colonne | Type | Signification |
|---|---|---|
| `type` | catégorielle (12 valeurs) | service demandé |
| `complexite` | entier de 1 à 5 | 1 + nombre de critères remplis parmi 4 : étude technique, visite sur place, accord d'une autre administration, examen juridique |
| `nb_pieces` | entier | nombre de pièces justificatives |
| `delai` | entier (jours) | **variable à prédire**. Un délai de 0 jour signifie que la demande est traitée le jour même |

### 4.3 Taille et répartition

| Ensemble | Taille | Part | Rôle |
|---|---|---|---|
| Total | 1000 demandes | 100 % | — |
| Apprentissage (train) | 800 demandes | 80 % | entraîner les modèles |
| Test | 200 demandes | 20 % | évaluer les modèles sur des données jamais vues |

## 5. Prétraitement des données

Étapes appliquées avant l'entraînement :

1. **Lecture du fichier** (CSV ou Excel) avec pandas / openpyxl ; le séparateur (`,` ou `;`) est détecté automatiquement.
2. **Nettoyage des titres de colonnes** : suppression des accents, des majuscules et des espaces (`Complexité` → `complexite`, `Nb pièces` → `nb_pieces`, `Délai` → `delai`).
3. **Vérification des colonnes** : si une colonne obligatoire manque, un message d'erreur est affiché (par exemple « Colonnes manquantes : delai »).
4. **Suppression des lignes incomplètes** (valeurs vides) ; leur nombre est affiché à l'utilisateur.
5. **Encodage de la variable catégorielle `type`** en variables numériques (encodage one-hot) pour que les modèles puissent l'utiliser. <!-- À VÉRIFIER : confirmer la méthode exacte d'encodage utilisée dans le notebook -->
6. **Séparation train / test** : 80 % / 20 % (`train_test_split` de scikit-learn, graine aléatoire fixée pour que les résultats soient reproductibles).

Aucune normalisation n'est nécessaire : la régression linéaire et le Random Forest fonctionnent correctement avec ces variables, et les échelles sont déjà proches (complexité de 1 à 5).

## 6. Modèles et méthode d'entraînement

### 6.1 Régression linéaire (`LinearRegression`)

Modèle de référence, simple et interprétable : il cherche une relation du type
`délai = a₀ + a₁·variable₁ + a₂·variable₂ + a₃·variable₃ + (une variable pour chacun des 12 types)`
en minimisant l'erreur quadratique sur les données d'apprentissage.

### 6.2 Random Forest (`RandomForestRegressor`)

Ensemble de nombreux arbres de décision, chacun entraîné sur un échantillon différent des données. La prédiction finale est la **moyenne** des prédictions de tous les arbres. Il capture des relations non linéaires et fournit l'**importance de chaque variable**.

Paramètres : nombre d'arbres = `n_estimators` ; graine aléatoire = `random_state`. <!-- À VÉRIFIER : indiquer les valeurs exactes utilisées dans le notebook -->

### 6.3 Pourquoi ces deux modèles ?

- Ils sont **simples à expliquer et à comparer** (un modèle linéaire contre un modèle non linéaire).
- Ils sont **rapides** et adaptés à un petit tableau de 1000 lignes.
- Un réseau de neurones serait inutilement complexe pour 3 variables d'entrée.

### 6.4 Méthode d'entraînement

1. Les deux modèles sont entraînés (`fit`) **uniquement sur les 800 demandes d'apprentissage**.
2. Ils prédisent ensuite (`predict`) le délai des **200 demandes de test**.
3. Les prédictions sont comparées aux vrais délais avec les métriques de la section 7.
4. Comme référence, une **baseline** est ajoutée : prédire pour chaque demande la **moyenne des délais de son type**. Elle permet de vérifier que les modèles apportent réellement quelque chose.

## 7. Protocole de test et métriques d'évaluation

### 7.1 Protocole de test

- **Méthode** : hold-out (un seul découpage 80 % / 20 %).
- Les 200 demandes de test **ne servent jamais à l'entraînement**.
- Les deux modèles sont évalués sur **exactement les mêmes 200 demandes** pour que la comparaison soit équitable.
- Un graphique **prédit contre réel** permet de visualiser la qualité des prédictions (plus les points sont proches de la diagonale, meilleur est le modèle).

### 7.2 Métriques

| Métrique | Définition | Interprétation |
|---|---|---|
| **MAE** (Mean Absolute Error) | moyenne des écarts absolus entre prédiction et réalité | erreur moyenne **en jours** |
| **RMSE** (Root Mean Squared Error) | racine de la moyenne des écarts au carré | comme la MAE, mais pénalise davantage les grosses erreurs |
| **R²** (coefficient de détermination) | part de la variance du délai expliquée par le modèle | 1 = parfait, 0 = pas mieux que prédire la moyenne |
| **Précision à ±1 jour** | pourcentage de prédictions à moins d'1 jour du vrai délai | mesure concrète pour l'utilisateur |

## 8. Résultats obtenus

Évaluation sur les **200 demandes de test** :

| Modèle | MAE (jours) | RMSE (jours) | R² | Prédictions à ±1 jour |
|---|---|---|---|---|
| Régression linéaire | 1,68 | 2,92 | 0,979 | 59,5 % |
| Random Forest | 1,69 | 2,92 | 0,979 | 60,0 % |
| Baseline (moyenne par type) | 1,68 | — | — | — |

**Analyse :**

- Les deux modèles se trompent d'environ **1,7 jour en moyenne** et obtiennent des résultats **presque identiques**.
- La baseline « moyenne par type de demande » donne aussi une erreur de 1,68 jour : les données simulées suivent des **règles claires, faciles à retrouver**, donc un modèle plus complexe n'apporte pas de gain.
- Dans ces données, la **complexité** est la variable la plus importante (**91 %** de l'importance dans le Random Forest) ; le **nombre de pièces n'influence pas le délai**.
- Le R² de 0,979 est très élevé **parce que les données sont simulées** : avec des données réelles, les résultats seraient moins bons.

## 9. Bibliothèques utilisées et justification des choix

| Outil | À quoi il sert | Choisi plutôt que | Pourquoi |
|---|---|---|---|
| pandas + openpyxl | lire et préparer les tableaux (CSV, Excel) | base de données SQL | un fichier CSV ou Excel suffit et l'utilisateur le connaît déjà |
| NumPy | calcul et génération aléatoire des 1000 demandes | — | outil de base du calcul en Python |
| scikit-learn | les deux modèles, le découpage train/test et les métriques | TensorFlow, PyTorch | modèles simples et rapides, adaptés à un petit tableau de 1000 lignes |
| Régression linéaire + Random Forest | prédire le délai | réseau de neurones | deux modèles faciles à expliquer et à comparer |
| Matplotlib + Seaborn | graphiques | Excel | graphiques faits directement dans le code, faciles à refaire |
| Gradio | interface web de l'application | Flask, React | interface en quelques lignes de Python, sans HTML ni JavaScript |
| Google Colab | environnement d'exécution et lien public | installation sur le PC | gratuit, rien à installer |

La liste complète des versions est dans `requirements.txt`.

## 10. Installation et lancement

### Option A — Google Colab (recommandé, rien à installer)

1. Ouvrir Google Colab, puis *Fichier > Ouvrir le notebook > GitHub* et coller l'adresse de ce dépôt.
2. Ouvrir `notebooks/projet12_hammami-malak.ipynb` et exécuter les cellules dans l'ordre (*Exécution > Tout exécuter*).
3. Pour l'application web : ouvrir `notebooks/projet12_hammami-malak-AppGRADIO.ipynb` et l'exécuter.

### Option B — Sur un ordinateur

```bash
pip install -r requirements.txt
jupyter notebook
```

Puis ouvrir les notebooks du dossier `notebooks/`.

## 11. Application web (Gradio)

1. **Charger** un fichier de demandes (CSV ou Excel) avec les colonnes `type`, `complexite`, `nb_pieces`, `delai`. Les titres accentués, les majuscules et le séparateur `;` sont acceptés. Sans fichier : le bouton « Générer un fichier exemple » en crée un.
2. **Entraîner les modèles** : l'application affiche le nombre de demandes lues, les erreurs (MAE, RMSE, R²) et le graphique prédit contre réel.
3. **Prédire** : choisir le type de demande, la complexité et le nombre de pièces, puis cliquer sur « Prédire ».

### Captures d'écran

**1. Interface au démarrage**

![Interface de l'application](docs/capture1_interface.png)

**2. Chargement d'un fichier de demandes**

![Chargement du fichier](docs/capture2_chargement.png)

**3. Résultats de l'entraînement : MAE, RMSE, R² et graphique prédit contre réel**

![Résultats et graphique](docs/capture3_resultats.png)

**4. Exemple de prédiction pour une nouvelle demande**

![Exemple de prédiction](docs/capture4_prediction.png)

**5. Gestion d'une erreur : colonne manquante**

![Message d'erreur](docs/capture5_erreur.png)

## 12. Tests de l'application

Les fichiers du dossier `tests/` servent à vérifier l'application : on les charge un par un, puis on clique sur « Entraîner les modèles ».

| Test | Fichier | Résultat attendu | Résultat observé |
|---|---|---|---|
| Fichier valide | `test1_fichier_valide.xlsx` | 1000 demandes lues, MAE 1,68 | OK |
| Titres accentués | `test2_titres_accentues.xlsx` | titres reconnus (Type, Complexité, Nb pièces, Délai), même résultat | OK |
| Séparateur `;` | `test3_point_virgule.csv` | fichier lu correctement, même résultat | OK |
| Colonne manquante | `test4_colonne_manquante.xlsx` | message : « Colonnes manquantes : delai » | OK |
| Lignes incomplètes | `test5_lignes_incompletes.xlsx` | 990 demandes lues, 10 lignes ignorées | OK |
| Aucun fichier chargé | — | message d'avertissement | OK |
| Prédire avant d'entraîner | — | message d'avertissement | OK |

## 13. Problèmes rencontrés

- **Fichiers variés** (séparateurs et accents différents) : l'application détecte le séparateur et nettoie les titres des colonnes.
- **Valeurs vides** : les lignes incomplètes sont ignorées et leur nombre est affiché.
- **Complexité** : le nombre de pièces ne suffit pas à décrire une demande ; la complexité est donc définie par 4 critères.
- **Résultats presque parfaits** (R² = 0,98) parce que les données sont simulées : avec de vraies données, ils seraient moins bons.

## 14. Limites et perspectives

### Limites

- **Données simulées** : les délais sont des valeurs de référence ou supposées, ils ne mesurent pas les retards réels. Les performances annoncées ne sont donc **pas** représentatives d'un usage réel.
- **Une seule complexité par service** dans les données simulées. Dans l'application, la complexité se règle à la main, mais une combinaison jamais vue (par exemple une copie conforme de complexité 5) donne un résultat **peu fiable** (le modèle ne l'a jamais rencontrée).
- **Seulement 3 informations** sont utilisées (type, complexité, nombre de pièces).
- **Évaluation sur un seul découpage** train/test : pas de validation croisée.
- **Peu de différence entre les modèles** : les données sont trop simples pour départager la régression linéaire et le Random Forest.

### Perspectives

- Utiliser de **vraies données** d'une administration (avec leurs retards réels).
- Ajouter d'autres variables (charge du service, période de l'année, etc.).
- Évaluer avec une **validation croisée** et tester d'autres modèles (par exemple Gradient Boosting).

## 15. Répartition du travail

Projet réalisé **individuellement** par Hammami Malak : génération des données simulées, analyse, entraînement et comparaison des modèles, développement de l'application Gradio, tests, présentation et documentation.

