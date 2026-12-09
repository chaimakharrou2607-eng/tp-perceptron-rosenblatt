# Implémentation du Perceptron de Rosenblatt & Limites Linéaires

Ce dépôt présente le travail pratique consacré à l'algorithme du **Perceptron de Rosenblatt**, à la vectorisation avec NumPy, à l'influence du taux d'apprentissage ($\eta$) et de l'initialisation, à la normalisation Z-score (théorème de Novikoff), à la résolution du problème **XOR** (*Feature Engineering* et *Perceptron Multicouche / MLP*) ainsi qu'à la comparaison avec `scikit-learn`.

## Contenu du dépôt
- `TP_Perceptron.ipynb` : Notebook complet contenant l'implémentation des fonctions (`predict`, `compute_errors`, `compute_metrics`, `train_perceptron`), les visualisations, les expériences et les analyses des exercices 1 à 7.

## Prérequis et exécution
- **Langage :** Python 3
- **Bibliothèques :** `numpy`, `matplotlib`, `scikit-learn`

```bash
pip install numpy matplotlib scikit-learn
jupyter notebook TP_Perceptron.ipynb
