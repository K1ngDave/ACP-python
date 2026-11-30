# TP2 — Analyse en Composantes Principales (ACP)

## Présentation du projet

Ce projet porte sur l'application de l'Analyse en Composantes Principales (ACP) à deux jeux de données : un tableau de notes et une image hyperspectrale appelée **Indian Pines**.

L'objectif est de comprendre le fonctionnement de l'ACP, d'étudier sa capacité à réduire la dimension des données et d'interpréter les informations conservées par les composantes principales.

## 1. Qu'est-ce que l'ACP ?

L'Analyse en Composantes Principales (ACP), ou _Principal Component Analysis (PCA)_ en anglais, est une méthode statistique d'analyse exploratoire multivariée.

Elle permet de transformer un ensemble de variables potentiellement nombreuses et corrélées en un nouvel ensemble de variables appelées **composantes principales**.

Ces composantes :

- Sont des combinaisons linéaires des variables initiales.
- Sont orthogonales entre elles.
- Sont classées selon la quantité de variance qu'elles expliquent.

La première composante principale explique la plus grande part possible de la variance totale. La deuxième explique la plus grande part de variance restante, et ainsi de suite.

### Pourquoi utiliser l'ACP ?

L'ACP présente plusieurs intérêts :

- **Réduction dimensionnelle :** représenter des données comportant beaucoup de variables avec un nombre réduit de composantes.
- **Visualisation :** représenter des données complexes dans des espaces de deux ou trois dimensions.
- **Exploration :** identifier des structures, des regroupements et des différences entre individus.
- **Synthèse de l'information :** conserver une grande partie de la variabilité initiale avec moins de dimensions.
- **Prétraitement :** faciliter certaines analyses statistiques et certains traitements d'apprentissage automatique.

## 2. Application au jeu de données Indian Pines

La seconde partie du TP porte sur l'imagerie hyperspectrale.

Une image hyperspectrale contient plusieurs mesures spectrales pour chaque pixel. Contrairement à une image classique composée de trois canaux RGB, elle peut comporter plusieurs centaines de bandes spectrales.

Le jeu de données Indian Pines représente une scène agricole située dans l'Indiana, aux États-Unis.

Dans notre étude, les données utilisées présentent les caractéristiques suivantes :

| Caractéristique           |  Dimension |
| ------------------------- | ---------: |
| Hauteur                   | 145 pixels |
| Largeur                   | 145 pixels |
| Bandes spectrales         |        200 |
| Pixels                    |     21 025 |
| Classes de vérité terrain |         16 |

Les données spectrales ont été réduites à 200 bandes après suppression de certaines bandes affectées par l'absorption atmosphérique.

### Pourquoi appliquer une ACP à Indian Pines ?

Chaque pixel est décrit par 200 mesures spectrales. Cela représente une quantité importante d'informations.

L'ACP permet de :

- Réduire les 200 dimensions spectrales.
- Identifier les principales directions de variation de l'information.
- Construire des représentations simplifiées de l'image.
- Visualiser l'image à partir des premières composantes principales.
- Étudier les signatures spectrales associées aux axes factoriels.

## 3. Méthodologie

Le projet est réalisé en Python à l'aide des bibliothèques suivantes :

- NumPy : manipulation des tableaux numériques.
- Pandas : manipulation des données tabulaires.
- Matplotlib : visualisation graphique.
- Scikit-learn : calcul de l'ACP.
- SciPy : chargement des fichiers MATLAB `.mat`.

Les principales étapes sont :

1. Chargement et exploration des données.
2. Analyse descriptive du tableau de notes.
3. Représentation graphique des individus et variables.
4. Calcul de l'ACP.
5. Étude des valeurs propres et de l'inertie expliquée.
6. Projection des individus sur les axes factoriels.
7. Analyse des corrélations entre variables initiales et composantes principales.
8. Application de l'ACP à l'image hyperspectrale Indian Pines.
9. Visualisation des projections sur les premières composantes.
10. Étude des signatures spectrales des axes factoriels.

## 4. Résultats principaux

### Analyse du tableau de notes

L'ACP permet d'étudier les relations entre les matières et les profils des élèves à partir de leurs résultats scolaires.

Les représentations factorielles permettent notamment de visualiser les ressemblances et les différences entre individus.

### Analyse Indian Pines

L'application de l'ACP aux données Indian Pines donne les résultats suivants :

| Composante | Inertie expliquée | Inertie cumulée |
| ---------- | ----------------: | --------------: |
| PC1        |           68,49 % |         68,49 % |
| PC2        |           23,53 % |         92,02 % |
| PC3        |            1,50 % |         93,52 % |

Les deux premières composantes principales conservent environ 92,02 % de l'inertie totale.

Les trois premières en conservent environ 93,52 %.

Cela montre que les premières composantes concentrent une part importante de l'information contenue dans les 200 bandes spectrales initiales.

Les projections permettent également de construire :

- Une représentation en niveaux de gris à partir de PC1.
- Une représentation en couleur RGB à partir de PC1, PC2 et PC3.
- Des signatures spectrales associées aux premières composantes.

## 5. Technologies utilisées

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy
- Git et GitHub

## 6. Structure du projet

```text
TP2-ACP/
├── data/
│   ├── Indian_pines_corrected.mat
│   ├── Indian_pines_gt.mat
│   └── notes.csv
├── figures/
├── notebooks/
│   └── ACP.ipynb
├── Rapport/
│   └── TP-2.pdf
├── src/
│   └── affichage_acp.py
├── .gitignore
├── README.md
└── requirements.txt
```

## 7. Conclusion

Ce TP permet de mettre en pratique l'Analyse en Composantes Principales sur des données de nature différente.

L'étude du tableau de notes permet d'aborder l'interprétation des individus et des variables dans un espace factoriel.

L'application à Indian Pines montre l'intérêt de l'ACP dans le traitement des images hyperspectrales, notamment pour réduire la dimension des données tout en conservant une part importante de leur information.

L'ACP constitue ainsi un outil essentiel pour l'exploration, la synthèse et la visualisation des données multidimensionnelles.

## Auteur

Jean-David SASSO (moi même) - Étudiant à l'Université de Poitiers
