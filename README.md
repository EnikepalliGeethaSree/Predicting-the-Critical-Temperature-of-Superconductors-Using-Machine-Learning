# Predicting the Critical Temperature of Superconductors Using Machine Learning

<p align="center">
  **Machine Learning | Regression | Feature Engineering | Model Evaluation**
</p>

<p align="center">
  An end-to-end machine learning project to predict the critical temperature (Tc) of superconducting materials using their chemical and physical properties.
</p>

---

## Overview

Superconductivity is a physical phenomenon in which certain materials exhibit zero electrical resistance below a specific temperature known as the **critical temperature (Tc)**.

Predicting this temperature is important for understanding superconducting materials and exploring their potential applications.

This project develops and evaluates multiple machine learning models to predict the critical temperature of superconductors using material composition and physical-property features.

The project covers the complete machine learning workflow, from data preprocessing and exploratory data analysis to feature engineering, model optimization, ensemble learning, and model explainability.

## Project Workflow

The project follows these major stages:

1. **Data Preprocessing**
   - Handle and inspect the superconductivity dataset.
   - Remove 66 exact duplicate records.
   - Prepare the dataset for model training.

2. **Exploratory Data Analysis**
   - Analyze critical temperature distributions.
   - Examine feature correlations.
   - Generate visualizations to understand the dataset.

3. **Feature Engineering**
   - Create five additional engineered features.
   - Explore relationships between material properties and critical temperature.

4. **Feature Selection and Dimensionality Reduction**
   - Apply SelectKBest.
   - Explore Principal Component Analysis (PCA).
   - Compare different feature representations.

5. **Model Development**
   - Linear Regression.
   - Random Forest.
   - Extra Trees.
   - Gradient Boosting.
   - HistGradientBoosting.
   - K-Nearest Neighbors.
   - Neural Networks.

6. **Hyperparameter Optimization**
   - Tune Extra Trees and Gradient Boosting.
   - Use grouped cross-validation for model evaluation.

7. **Ensemble Learning**
   - Combine Extra Trees, Gradient Boosting, and KNN in a stacked ensemble.

8. **Model Explainability**
   - Permutation Feature Importance.
   - SHAP.
   - LIME.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch |
| Model Explainability | SHAP, LIME |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## Dataset

**Source:** UCI Machine Learning Repository

**Dataset:** Superconductivity Data

**Author:** Hamidieh, K. (2018)

The dataset contains superconducting material properties and corresponding critical temperature measurements.

- Original records: 21,263
- Records after duplicate removal: 21,197
- Held-out evaluation observations: 6,220
- Input properties: 81

Dataset reference:

https://doi.org/10.24432/C53P47

## Repository Structure

```text
Predicting-the-Critical-Temperature-of-
Superconductors-Using-Machine-Learning/
│
├── archive/
│   └── ML_ENDSEM_CODE_original.ipynb
│
├── results/
│   ├── cross_validation.csv
│   ├── final_models.csv
│   ├── model_comparison.csv
│   ├── split_comparison.csv
│   ├── engineered_correlation.png
│   ├── pca_variance.png
│   ├── permutation_importance.png
│   ├── predicted_vs_actual.png
│   ├── rmse_by_feature_set.png
│   ├── shap_summary.png
│   ├── tc_distribution.png
│   └── top_correlations.png
│
├── superconductivity_prediction.ipynb
├── supercondunctivity.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/EnikepalliGeethaSree/Predicting-the-Critical-Temperature-of-Superconductors-Using-Machine-Learning.git
```

### 2. Navigate to the project directory

```bash
cd Predicting-the-Critical-Temperature-of-Superconductors-Using-Machine-Learning
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

```text
superconductivity_prediction.ipynb
```

Run the notebook cells sequentially from the project directory.

**Note:** A complete execution may take approximately 30 minutes on a laptop CPU and require a few GB of available memory.

---

## Results and Model Performance

The models were evaluated on 6,220 held-out observations using three performance metrics:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

### Model Comparison

| Model | RMSE (K) | MAE (K) | R² |
|---|---:|---:|---:|
| Stacked Ensemble | **9.56** | 5.35 | **0.918** |
| Extra Trees (Tuned) | 9.59 | **5.32** | 0.917 |
| HistGradientBoosting (Tuned) | 9.84 | 5.67 | 0.913 |
| Random Forest | 9.95 | 5.62 | 0.911 |
| Enhanced Neural Network | 11.70 | 7.44 | 0.877 |
| Simple Neural Network | 14.17 | 9.58 | 0.820 |
| Linear Regression | 17.88 | 13.54 | 0.713 |

**Best overall model:** Stacked Ensemble

- RMSE: 9.56 K
- MAE: 5.35 K
- R² Score: 0.918

In 5-fold grouped cross-validation, tuned Extra Trees achieved an RMSE of 9.25 ± 0.34 K.

### Exploratory Data Analysis

**Critical Temperature Distribution**

![Critical Temperature Distribution](results/tc_distribution.png)

**Feature Correlation Analysis**

![Top Feature Correlations](results/top_correlations.png)

### Model Evaluation

**Predicted vs Actual Values**

![Predicted vs Actual](results/predicted_vs_actual.png)

**RMSE Comparison Across Feature Sets**

![RMSE by Feature Set](results/rmse_by_feature_set.png)

### Feature Analysis and Explainability

**Permutation Feature Importance**

![Permutation Feature Importance](results/permutation_importance.png)

**SHAP Summary**

![SHAP Summary](results/shap_summary.png)

Additional evaluation outputs and visualizations are available in the `results/` directory.

## Key Observations

- The Stacked Ensemble achieved the best overall held-out performance.
- Tuned Extra Trees performed competitively with the ensemble.
- Grouped data splitting helps reduce information leakage from repeated material measurements.
- SelectKBest and PCA reduced dimensionality but also reduced predictive performance.
- Thermal conductivity range, average valence per element, and atomic-radius range were among the important predictive features.

## Limitations

- Predictions for materials with critical temperatures above 77 K tend to be underestimated.
- Related compounds may still occur in both training and testing sets, limiting generalization to entirely new material families.
- The dataset primarily represents composition-based features and does not include crystal structure or pressure information.
- Feature importance indicates associations and should not be interpreted as proof of physical causation.

## Future Improvements

- Explore additional material-property features.
- Investigate more advanced ensemble learning techniques.
- Improve generalization to unseen families of superconducting materials.
- Explore deep learning architectures and further model optimization.
- Incorporate additional scientific material descriptors where suitable datasets are available.

## Authors

- Kothinti Shishira Sameera Reddy
- **Enikepalli Geetha Sree**
- Reddyvari Akhil Reddy

**Mentor:** Dr. Manju Venugopalan

Amrita School of Artificial Intelligence, Bengaluru

## GitHub Repository

Explore the complete implementation, notebook, dataset, and evaluation results:

https://github.com/EnikepalliGeethaSree/Predicting-the-Critical-Temperature-of-Superconductors-Using-Machine-Learning

---

<p align="center">
  **Exploring Machine Learning for Scientific Discovery.**
</p>
