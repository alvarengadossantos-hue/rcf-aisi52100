# Rolling contact fatigue in AISI 52100 steel

The notebook compares SVR and random forest with the mean time to
failure calculated from the training trials for each grease grade.

## Reproduce the analysis

1. Download the notebook (.ipynb) and RCF_Trial_Data_tidy.csv.
2. Open the notebook in Google Colab and upload the CSV to the session files.
3. Select Runtime → Run all. The analysis uses a stratified 70/30
   train–test split with random_state=42.

The experimental data were published by Bhaumik et al. (2026).
https://doi.org/10.1038/s41597-026-08057-7
