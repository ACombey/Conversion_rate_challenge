# 📈 Conversion Rate Prediction Challenge

## 🎯 Objectif du projet
L’objectif de ce projet est de **prédire la probabilité de conversion d’un utilisateur** (inscription à une newsletter) à partir de données de navigation et de profil utilisateur.  
La métrique principale d’évaluation est le **F1-score**, adaptée à un problème de **classification déséquilibrée**.

---

## 📊 Description des données
Deux fichiers sont fournis :
- `conversion_data_train.csv` : données avec la variable cible `converted`
- `conversion_data_test.csv` : données sans labels, utilisées pour la prédiction finale

### Variables principales :
- `age` : âge de l’utilisateur  
- `total_pages_visited` : nombre total de pages visitées  
- `country` : pays de l’utilisateur  
- `source` : source d’acquisition (SEO, Ads, Direct, etc.)  
- `new_user` : nouvel utilisateur ou non  
- `converted` (cible) : 1 si conversion, 0 sinon  

---

## 🔍 Analyse exploratoire (EDA)
- Identification et suppression d’outliers sur l’âge  
- Analyse du déséquilibre de classes (faible taux de conversion)  
- Visualisation des taux de conversion par âge, source, pays et profil utilisateur  
- Mise en évidence du rôle clé de `total_pages_visited`  

---

## 🛠️ Préprocessing
- Séparation Train / Test avec stratification  
- Encodage des variables catégorielles via **OneHotEncoder**  
- Standardisation des variables numériques  
- Gestion du déséquilibre avec **SMOTE**  
- Utilisation de `ColumnTransformer` et de pipelines sklearn  

---

## 🤖 Modèles entraînés
- **Régression Logistique** (baseline et optimisée)
- **Random Forest**
- **XGBoost**
- **Voting Classifier** (ensemble des meilleurs modèles)

---

## ⚙️ Optimisation des hyperparamètres
- Recherche par grille (**GridSearchCV**) avec validation croisée à 5 plis  
- Optimisation basée sur le **F1-score**  
- Ajustement des paramètres de régularisation, profondeur des arbres et solveurs  

---

## 🧪 Évaluation
Les modèles sont comparés selon :
- Précision
- Rappel
- F1-score
- Accuracy
- F1-score en validation croisée

👉 La **régression logistique optimisée** offre le meilleur compromis global,  
tandis que **XGBoost** présente un rappel plus élevé (utile dans un contexte de campagnes à faible coût).

---

## 🗳️ Modèle final
Un **Voting Classifier (soft voting)** combinant :
- Régression Logistique (pondérée)
- Random Forest
- XGBoost  

Ce modèle permet un meilleur équilibre entre précision et rappel.

---

## 📤 Prédictions finales
Le modèle final est entraîné sur **l’ensemble des données labellisées**, puis utilisé pour générer les prédictions sur `conversion_data_test.csv`.
