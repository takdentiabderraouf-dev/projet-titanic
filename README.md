# Prédiction de survie des passagers du Titanic

Projet de machine learning (classification) : prédire si un passager
a survécu au naufrage du Titanic.

## Données
- Dataset Titanic (fourni par seaborn), 891 passagers
- Variable cible : `survived` (0 = mort, 1 = survivant)
- Valeurs manquantes : `age` (remplacé par la médiane) et `embarked`
  (remplacé par la valeur la plus fréquente)

## Méthode
1. Exploration et visualisation
2. Nettoyage et encodage des variables catégorielles (`sex`, `embarked`)
3. Séparation train / test (80 % / 20 %, stratifiée)
4. Comparaison de 3 modèles : Régression logistique, Arbre de décision,
   Random Forest
5. Évaluation : accuracy, F1, matrice de confusion, validation croisée

## Résultats
| Modèle | Accuracy | F1 |
|--------|----------|----|
| Random Forest | ~0.82 | ~0.76 |
| Logistic Regression | ~0.80 | ~0.74 |
| Decision Tree | ~0.79 | ~0.71 |

## Conclusion
Le sexe, la classe et le tarif du billet sont les variables les plus
déterminantes : les femmes et les passagers de 1re classe ont eu
beaucoup plus de chances de survivre.

## Lancer le projet
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```