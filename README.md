# Installation (conda)

## Cloner le repo
git clone https://github.com/ton-compte/OPCO-ATLAS-MODULE-4-BRIEF-1.git
cd OPCO-ATLAS-MODULE-4-BRIEF-1

## Créer l'environnement conda
conda env create -f environment.yml

## Activer
conda activate fastia-boston

## Lancer Jupyter
jupyter notebook

# 🏠 Prédiction des prix de l'immobilier à Boston

Ce notebook a pour objectif de construire plusieurs modèles de régression capables de prédire la valeur médiane des logements (`MEDV`). Il inclut une analyse exploratoire, la préparation des données, la modélisation et une réflexion sur les enjeux éthiques liés au dataset.

---

## Vérification installation environnement
Vérification que l’environnement Python (conda) est correctement configuré et que les librairies nécessaires sont bien installées (versions, compatibilités).

---

## 0. Imports complets
Importation de toutes les librairies utilisées : manipulation de données, visualisation, modèles, métriques et pipelines.  
Initialisation de paramètres globaux (seed, style graphique, gestion des warnings).

---

## 1. Chargement dataset
Chargement du fichier `bostonhousing.csv` depuis ton répertoire projet.  
Affichage des premières lignes pour valider la structure du dataframe.

---

## 2. Premiers checks sur les données
Inspection initiale du dataset : dimensions, types des colonnes, statistiques descriptives et éventuelles valeurs manquantes.  
Cette étape permet de confirmer que les données sont propres et prêtes pour une analyse exploratoire.

---

## 3. Compréhension des variables et premiers enjeux éthiques
Présentation du sens de chaque variable du dataset.  
Identification des variables sensibles (`b`, `lstat`) et réflexion initiale sur les risques de biais dans un modèle prédictif basé sur des données socio-démographiques.

---

## 4. Nettoyage des données
Vérification et suppression éventuelle des doublons.  
Première détection informelle d’outliers et anomalies potentielles dans les colonnes.

---

## 5. Visualisation des outliers : boxplots
Création d’un boxplot pour chaque variable afin d’identifier visuellement la distribution, les médianes et les valeurs extrêmes.  
Cette étape permet d’évaluer si des transformations sont nécessaires (log, scaling…).

---

## 6. Transformation logarithmique de `crim` et `tax`
Application d’une transformation log pour réduire l’effet des valeurs extrêmes sur certaines variables très asymétriques.  
Comparaison avant/après via boxplots pour vérifier l'amélioration de la distribution.

---

## 7. Matrice de corrélation
Calcul et visualisation de la corrélation entre toutes les variables.  
Permet d'identifier les relations fortes avec la cible `medv` ainsi que les corrélations entre variables explicatives.

---

## 8. Analyse des relations entre chaque variable et la cible
Création de scatterplots pour visualiser la relation entre `medv` et chaque variable.  
Cette étape permet de comprendre la forme des relations (linéaire ou non), la dispersion et l’importance potentielle de chaque feature.

---

## 9. Préparation des données pour la modélisation
Séparation en `X` (features) et `y` (cible).  
Définition des transformations nécessaires via un `ColumnTransformer` (scaling notamment).

---

## 10. Construction des pipelines de modèles
Mise en place de trois pipelines complets (prétraitement + modèle) :
- Régression linéaire  
- Random Forest Regressor  
- LightGBM Regressor

Les pipelines assurent une reproductibilité totale et une application homogène des transformations.

---

## 11. Validation croisée et comparaison des modèles
Évaluation de chaque pipeline via une validation croisée (MAE, RMSE, R²).  
Construction d’un tableau comparatif permettant d’identifier le meilleur modèle selon plusieurs métriques.

---

## 12. Analyse éthique : retrait de `b` et `lstat`
Création d’un second jeu de modèles sans les variables sensibles.  
Comparaison des performances pour évaluer l’impact de ces variables sur la précision et sur le risque potentiel de biais.

---

## 13. Importance des variables
Extraction des importances des variables pour LightGBM avec et sans variables sensibles.  
Analyse visuelle via un barplot pour mieux comprendre ce que le modèle apprend et comment il pondère chaque feature.

---

## 14. Conclusion globale
Synthèse des résultats du notebook :
- qualité des données,  
- modèles les plus performants,  
- impact des variables sensibles,  
- recommandations éthiques et limités du modèle.

---


