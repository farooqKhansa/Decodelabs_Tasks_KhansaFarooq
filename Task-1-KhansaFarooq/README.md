# Task 1 — Exploring & Visualizing the Iris Dataset

A beginner-friendly data exploration project that loads, inspects, and visualizes the classic **Iris** dataset to reveal trends, distributions, and outliers across flower-measurement features.

---

## Overview

This project demonstrates the foundational data-science workflow: load a dataset, inspect its structure, summarize it statistically, and visualize it from several angles. The Iris dataset contains **150 samples** across **3 species** (*setosa*, *versicolor*, *virginica*), each described by four numeric features — sepal length, sepal width, petal length, and petal width.

## Objectives

- Load a dataset with `pandas`.
- Inspect its shape, columns, and contents.
- Produce descriptive statistics.
- Visualize relationships, distributions, and outliers.

## Features

| Step | What it does |
|------|--------------|
| **Load** | Loads Iris via `seaborn`, with an automatic offline fallback to scikit-learn's bundled copy |
| **Inspect** | Prints `.shape`, column names, `.head()`, `.info()`, and `.describe()` |
| **Class balance** | Reports the count of each species |
| **Scatter plots** | Pairwise feature scatter (pairplot) + a focused petal-length vs petal-width plot |
| **Histograms** | Distribution of each feature, split by species |
| **Box plots** | Per-feature box plots by species to surface outliers |

## Requirements

```bash
pip install pandas seaborn matplotlib
```

> An internet connection is needed the first time `seaborn` fetches the dataset. If unavailable, the script falls back to scikit-learn automatically (`pip install scikit-learn`).

## Usage

```bash
python task1_iris_exploration.py
```

The script prints all inspection output to the console and saves the plots described below.

## Output

| File | Description |
|------|-------------|
| `iris_scatter_pairplot.png` | Pairwise scatter of all four features, colored by species |
| `iris_scatter_petals.png` | Petal length vs petal width |
| `iris_histograms.png` | Histograms (with KDE) for each feature |
| `iris_boxplots.png` | Box plots for outlier inspection |

## Key Takeaways

- **Petal** measurements separate the three species far more cleanly than sepal measurements.
- *Setosa* is linearly separable from the other two species.
- The box plots reveal only a small number of mild outliers, confirming the dataset is clean and well-behaved.

## Skills Demonstrated

- Data loading and inspection with `pandas`
- Descriptive statistics and exploratory analysis
- Visualization with `seaborn` and `matplotlib`
