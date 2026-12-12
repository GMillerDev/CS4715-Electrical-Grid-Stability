# CS4715 - Electrical Grid Stability

This project compares logistic regression and a multi-layer perceptron (MLP) for predicting electrical grid stability.

## Reproduce the results

Open each notebook in Google Colab. In each session, upload `requirements.txt` and `data/Data_Cleaned.csv` to `/content/` using the Files sidebar. Run this in a new cell before the imports:

```python
%pip install -r /content/requirements.txt
```

1. Run all cells in [the MLP notebook](https://colab.research.google.com/github/GMillerDev/CS4715-Electrical-Grid-Stability/blob/main/src/Multi_Layer_Perceptron_.ipynb). Download `/content/mlp_predictions.csv`.
2. Open [the logistic regression notebook](https://colab.research.google.com/github/GMillerDev/CS4715-Electrical-Grid-Stability/blob/main/src/Logistic_Regression_Model.ipynb) and upload `mlp_predictions.csv` to `/content/`. If the setup cell calls `drive.mount`, replace that entire cell with `data_dir = "/content/"`. Run all cells.

Both models use seeds 42, 43, and 44. The final cell compares their unstable-class F1 scores using 5,000 paired bootstrap resamples with seed 2026.
