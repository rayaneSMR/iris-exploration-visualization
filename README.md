# Iris Dataset Exploration and Visualization

## Task Objective
Load, inspect, and visualize the Iris dataset to understand data structure, feature distributions, class balance, and predictive separability. The notebook also demonstrates basic model training to confirm that the dataset is highly separable.

## Dataset Used
- Iris dataset from seaborn / scikit-learn
- Contains 150 samples across 3 species: `setosa`, `versicolor`, `virginica`
- Features: `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`

## Models Applied
- Principal Component Analysis (PCA / ACP) for dimensionality reduction and visualization
- K-Nearest Neighbors
- Logistic Regression
- Decision Tree

## Key Results and Findings
- The dataset is clean and perfectly balanced with 50 samples per species
- `petal_length` and `petal_width` are the most discriminative features
- Setosa is clearly linearly separable from the other two species
- Petal features show strong correlation, especially `petal_length` vs `petal_width`
- Logistic Regression achieved the best performance in the notebook, demonstrating high accuracy on this benchmark dataset

- PCA showed that the first two components capture most of the dataset variance and separate Setosa clearly.
