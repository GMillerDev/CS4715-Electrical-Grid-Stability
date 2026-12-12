# CS4715-Electrical-Grid-Stability

Final Project for CS4715 - Deep Learning
This project analyzes electrical grid stability over a simulated dataset comparing linear regression versus multi-layer perceptrons.

All code was developed in Google Colab and pushed to GitHub after completion.

## Reproduction

Both notebooks run in Google Colab. For each notebook, upload
requirements.txt and data/Data_Cleaned.csv to session storage and run:

%pip install -r /content/requirements.txt

1. Open src/Multi_Layer_Perceptron_.ipynb and run all cells.
2. Download the generated mlp_predictions.csv.
3. Open src/Logistic_Regression_Model.ipynb and upload mlp_predictions.csv.
4. Replace Cell 3 with `data_dir = "/content/"` and run all cells.

Random seeds are fixed at 42, 43, and 44. The paired bootstrap uses
seed 2026 and 5,000 resamples.
