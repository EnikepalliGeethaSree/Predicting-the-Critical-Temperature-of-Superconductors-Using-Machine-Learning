
# Predicting the Critical Temperature of Superconductors

Machine learning models that predict a superconductor's critical temperature (Tc, in kelvin) from 81 properties of its chemical composition.

## Results

Scores on 6,220 held-out rows. No test material has the same features as a training material.

| Model | RMSE (K) | MAE (K) | R² |
|---|---|---|---|
| **Stacked ensemble** (Extra Trees + gradient boosting + KNN) | **9.56** | 5.35 | **0.918** |
| Extra Trees (tuned) | 9.59 | **5.32** | 0.917 |
| HistGradientBoosting (tuned) | 9.84 | 5.67 | 0.913 |
| Random Forest (default) | 9.95 | 5.62 | 0.911 |
| Enhanced neural network | 11.70 | 7.44 | 0.877 |
| Simple neural network | 14.17 | 9.58 | 0.820 |
| Linear Regression | 17.88 | 13.54 | 0.713 |

In 5-fold grouped cross-validation, tuned Extra Trees scores an RMSE of 9.25 ± 0.34 K. The gaps between the top models are about this size, so treat them as close to tied.

![Predicted vs measured Tc](results/predicted_vs_actual.png)

### Effect of the feature set

![Test RMSE by model and feature set](results/rmse_by_feature_set.png)

- Random Forest is the best of the eight default models on every feature set.
- SelectKBest (20 features) and PCA (18 components) make the data smaller but reduce accuracy.
- The five engineered features barely change Random Forest's error (9.97 K to 9.95 K).

### What drives the predictions

![SHAP summary](results/shap_summary.png)

The range of thermal conductivity, average valence per element and range of atomic radius matter most. These are associations, not proven causes.

## Method

1. Remove 66 exact duplicate rows (21,263 to 21,197).
2. Add five engineered features, computed from the original physical values.
3. Split 70/30 **by material**. Many materials have repeat measurements, and a plain random split would put copies of 35% of the test rows in the training data.
4. Compare eight models on four feature sets. Scaling, selection and PCA are fitted on training data only.
5. Tune Extra Trees and gradient boosting with grouped cross-validation, then stack them with KNN.
6. Train two neural networks in PyTorch, using a validation set to pick the best epoch.
7. Explain the gradient boosting model with permutation importance, SHAP and LIME.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook ML_ENDSEM_CODE.ipynb
```

Run all cells from the project folder. The full run takes about 30 minutes on a laptop CPU and needs a few GB of free memory.

## Files

| Path | Contents |
|---|---|
| `ML_ENDSEM_CODE.ipynb` | Full analysis, with outputs |
| `supercondunctivity.csv` | Dataset |
| `results/` | Score tables and figures written by the notebook |
| `ML_REPORT_updated.docx`, `ML_PRESENTATION_updated.pptx` | Report and slides |
| `archive/` | First version of the notebook; its scores are superseded |

## Limitations

- Tc above 77 K is predicted about 5.7 K too low on average.
- Related compounds can still appear in both train and test, so errors on a completely new family of superconductors are likely to be larger.
- The features describe composition only, not crystal structure or pressure.

## Corrections to the first version

- Feature selection and PCA were computed but not used: all three runs trained on the same full dataset.
- The ensemble's final model was trained on the test labels.
- Engineered features were computed after scaling, which caused divisions by zero.
- SHAP explained a model trained on synthetic data, not the superconductor data.
- Errors were reported on a scaled Tc, and the neural network's MAE was listed as its MSE.

## Authors

Kothinti Shishira Sameera Reddy, Enikepalli Geetha Sree, Reddyvari Akhil Reddy. Mentor: Dr. Manju Venugopalan, Amrita School of Artificial Intelligence, Bengaluru.

## Data source

Hamidieh, K. (2018). *Superconductivty Data*. UCI Machine Learning Repository. https://doi.org/10.24432/C53P47
