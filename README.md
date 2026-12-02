# Dry Bean Robustness Thesis

In my bachelor thesis, I investigated how missing values, missingness shift and training-label noise affect XGBoost and Logistic Regression. I used Python in Google Colab and compared the models using accuracy and macro-F1.

## Dataset

I used the Dry Bean dataset with 13,611 observations and seven classes. I removed ConvexArea and ShapeFactor3 after comparing 16 and 14 features. I kept the same training (8,170), validation (2,716) and test (2,725) partitions throughout my experiments.

## Running the notebooks
The notebooks in this repository are reproduction versions of my experimental code. I kept the original experimental results separately so that they can be compared with the results from new runs.
1. Open the notebooks in Google Colab and upload `Dry_Bean_Dataset.xlsx` and `eda_split_indices.npz` to the working directory. Install the libraries listed in `requirements.txt` if needed.
2. Run notebooks 02, 12, 13, 14, 15 and 16 in order for EDA, feature selection, tuning and validation.
3. Run notebook 17 with the fixed model settings to reproduce the final test. Type `FINAL TEST` when prompted.

Original final-test results are in `results/final_test/`. Earlier recorded tables are in `results/recorded_tables/`; not all original earlier CSV files are included. New results are saved in `reproduced_results/`.

## Dataset reference

Koklu, M. and Ozkan, I.A. (2020). Dry Bean [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C50S4B](https://doi.org/10.24432/C50S4B)
