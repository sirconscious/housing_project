# Projet ML : prix des logements en Californie

Notebook : `projet_housing.ipynb` (déjà exécuté, les résultats et graphiques sont visibles directement).
Données : `housing.csv` (copie de `../housing.csv`).

Pour le relancer : ouvrir le notebook dans Jupyter (Anaconda) depuis ce dossier, puis *Run All* (≈ 15 s).
Bibliothèques : pandas, numpy, matplotlib, seaborn, scipy, scikit-learn.

## Lien avec le cours et les TP

| Cours / TP | Contenu | Utilisé dans le projet |
|---|---|---|
| Cours 1 + TP1 (Régressions) | régression simple, multiple, polynomiale, MSE, R² | Partie A : linéaire, polynomiale (degrés 1–3), MAE, MSE, RMSE, R², R² ajusté |
| Prétraitement + TP3 | valeurs manquantes (SimpleImputer, KNNImputer, régression), outliers (Z-score, IQR, capping), MinMax / Standard / Robust scaler | section 2 + expérience « impact de la normalisation » |
| Classification + TP2 | régression logistique (binaire, multinomiale), arbre de décision, KNN, accuracy, matrice de confusion, classification_report | Partie B : 3 classes de prix (Bas / Moyen / Élevé) |

Ajouts justifiés dans le notebook : One-Hot Encoding (`pd.get_dummies`) pour `ocean_proximity`,
et les versions *régression* de l'arbre et du KNN (`DecisionTreeRegressor`, `KNeighborsRegressor`).

## Résultats (test, 20 % des données)

**Régression**

| Modèle | MAE ($) | RMSE ($) | R² | R² ajusté |
|---|---|---|---|---|
| Polynomiale degré 2 | 38 329 | 53 547 | 0.712 | 0.702 |
| KNN (K=10) | 37 323 | 53 816 | 0.710 | 0.708 |
| Arbre de décision (max_depth=10) | 38 098 | 56 327 | 0.682 | 0.681 |
| Régression linéaire | 43 835 | 59 149 | 0.649 | 0.648 |

**Classification (3 classes équilibrées)**

| Modèle | Accuracy | F1 macro |
|---|---|---|
| KNN (K=10) | 0.748 | 0.749 |
| Arbre de décision (max_depth=12) | 0.742 | 0.742 |
| Régression logistique | 0.719 | 0.718 |
