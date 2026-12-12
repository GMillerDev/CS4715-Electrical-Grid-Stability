# CS4715 - Electrical Grid Stability
Final Project for CS4715 - Deep Learning

This project compares logistic regression and a multi-layer perceptron
for predicting electrical grid stability using simulated data.

## Reproduction

Both notebooks run in Google Colab. Upload `data/Data_Cleaned.csv`
to each notebook's session storage.

### Multi-Layer Perceptron

1. Open `src/Multi_Layer_Perceptron_.ipynb`.
2. Upload `Anjalrequirements.txt` and run the following in a new cell:

```python
%pip install -r /content/Anjalrequirements.txt
```

3. Run all cells and download `mlp_predictions.csv`.

### Logistic Regression and Paired Bootstrap

1. Open `src/Logistic_Regression_Model.ipynb`.
2. Upload `mlp_predictions.csv` and `requirements.txt`.
3. Run the following in a new cell:

```python
%pip install -r /content/requirements.txt
```

4. Run all cells.

Both models use seeds 42, 43, and 44. The paired bootstrap uses
seed 2026 and 5,000 resamples.
