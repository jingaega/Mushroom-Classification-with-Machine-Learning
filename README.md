# Mushroom Classification

A scikit-learn coursework notebook comparing k-nearest neighbors, multinomial naive Bayes, and a decision tree on the [UCI Mushroom dataset](https://archive.ics.uci.edu/dataset/73/mushroom).

## Run

```sh
python -m pip install jupyter pandas scikit-learn matplotlib ucimlrepo
jupyter notebook Mushroom_Classification.ipynb
```

Run the cells in order. The notebook fetches the UCI dataset, or reads a local `mushrooms.csv` with a `class` column containing the original `e` and `p` labels.

## Evaluation

The notebook holds out a stratified test split. One-hot encoding is fitted within each training pipeline, and the number of neighbors for KNN is selected using cross-validation on the training split. The final comparison reports per-class precision, recall, and F1, plus confusion matrices. This is a coursework exercise and should never be used to decide whether a wild mushroom is safe to eat.
