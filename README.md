

# Modélisation de la fréquence des sinistres automobiles à l'aide du Deep Learning

## Présentation du projet

Ce projet porte sur la modélisation et la prédiction de la fréquence des sinistres automobiles à l'aide du Deep Learning.

L'objectif est de développer un modèle de réseau de neurones de type **Multi-Layer Perceptron (MLP)** capable d'estimer le nombre attendu de sinistres en tenant compte des caractéristiques du conducteur, du véhicule, de la zone géographique et de la durée d'exposition.

Une application interactive appelée **AutoRisk** a également été développée avec Streamlit afin de faciliter l'utilisation du modèle.

## Objectifs

- Explorer et analyser les données d'assurance automobile.
- Identifier les principales variables explicatives.
- Préparer les données pour l'entraînement du réseau de neurones.
- Construire et entraîner un modèle MLP.
- Tester différents hyperparamètres et comparer les performances.
- Évaluer le modèle final par rapport à un modèle de référence (Baseline).
- Développer une application interactive pour effectuer des prédictions.

## Données utilisées

Le jeu de données contient **678 013 observations et 12 variables**.

Les principales variables utilisées sont :

| Variable | Description |
|---|---|
| ClaimNb | Nombre de sinistres |
| Exposure | Durée d'exposition |
| DrivAge | Âge du conducteur |
| VehPower | Puissance du véhicule |
| VehAge | Âge du véhicule |
| BonusMalus | Coefficient Bonus-Malus |
| VehBrand | Marque du véhicule |
| VehGas | Type de carburant |
| Area | Zone géographique |
| Region | Région |
| Density | Densité de population |

## Méthodologie

### 1. Analyse exploratoire des données (EDA)

- Analyse descriptive des variables.
- Étude de la distribution du nombre de sinistres.
- Analyse de la fréquence annualisée selon les caractéristiques du conducteur et du véhicule.
- Analyse des variables géographiques et de la densité de population.
- Visualisations graphiques pour comprendre les données.

### 2. Prétraitement des données

- Séparation de la variable cible `ClaimNb` et des variables explicatives.
- Encodage des variables catégorielles avec `OneHotEncoder`.
- Standardisation des variables numériques avec `StandardScaler`.
- Division des données en trois ensembles :
  - Train : 64 %
  - Validation : 16 %
  - Test : 20 %

Le prétraitement est ajusté uniquement sur Train afin d'éviter les fuites d'information.

### 3. Construction du modèle MLP

Le réseau de neurones retenu utilise :

- Une couche d'entrée de 46 variables explicatives.
- Une première couche cachée de 64 neurones avec ReLU.
- Une deuxième couche cachée de 32 neurones avec ReLU.
- Une couche de sortie avec Softplus.
- L'optimiseur Adam avec un learning rate de 0.001.
- La fonction de perte Poisson.
- Early Stopping pour limiter le surapprentissage.

Le modèle estime une fréquence annuelle positive, qui est multipliée par la durée d'exposition pour obtenir le nombre attendu de sinistres.

### 4. Optimisation et évaluation

Plusieurs expériences ont été réalisées en faisant varier :

- Le learning rate.
- Le nombre de neurones dans les couches cachées.
- Le Batch Size.

Le meilleur modèle est sélectionné selon la Validation Loss, puis évalué sur l'ensemble Test.

Les performances sont comparées à celles d'un modèle de référence (Baseline) à l'aide de deux métriques :

- Mean Absolute Error (MAE).
- Poisson Deviance.

## Résultats

Le modèle retenu est le **MLP initial (64-32, Learning Rate = 0.001)**.

| Métrique | MLP | Baseline |
|---|---:|---:|
| MAE | 0.09774 | 0.09981 |
| Poisson Deviance | 0.31056 | 0.33143 |

Les deux métriques sont plus faibles pour le MLP, ce qui indique de meilleures performances que le Baseline sur l'ensemble Test.

## Application AutoRisk

Une application interactive développée avec **Streamlit** permet de saisir les caractéristiques d'un conducteur et de son véhicule, puis d'obtenir une estimation du nombre attendu de sinistres.

Les informations saisies comprennent notamment :

- L'âge du conducteur.
- Le coefficient Bonus-Malus.
- La région.
- La zone géographique.
- La marque et le carburant du véhicule.
- La puissance et l'âge du véhicule.
- La densité de population.
- La durée d'exposition.

L'application affiche le nombre attendu de sinistres et la fréquence annualisée estimée.

## Technologies utilisées

- Python
- Pandas et NumPy
- Matplotlib et Seaborn
- Scikit-learn
- TensorFlow / Keras
- Streamlit
- Joblib
- Jupyter Notebook / Google Colab

## Structure du projet

```text
modelisation-frequence-sinistres-automobile-deep-learning/
│
├── app/
│   └── Fichiers de l'application AutoRisk
│
├── deepLearning1 (1).ipynb
│
├── modele_mlp_optimise.keras
├── modele_mlp_deploy.keras
│
├── feature_names.pkl
├── scaler.pkl
│
├── requirements.txt
├── Presentation-projet-deepLearning.pptx
└── README.md
```

## Installation et exécution

### 1. Cloner le repository

```bash
git clone https://github.com/VOTRE-USERNAME/modelisation-frequence-sinistres-automobile-deep-learning.git
```

### 2. Accéder au projet

```bash
cd modelisation-frequence-sinistres-automobile-deep-learning
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Lancer l'application

Si le fichier principal de l'application est `app.py` à l'intérieur du dossier `app` :

```bash
streamlit run app/app.py
```

## Présentation du projet

Le fichier PowerPoint `Presentation-projet-deepLearning.pptx` présente le contexte, la méthodologie, les expériences réalisées, les résultats obtenus ainsi que la démonstration de l'application AutoRisk.

---

**Projet académique – Deep Learning et Assurance Automobile**
