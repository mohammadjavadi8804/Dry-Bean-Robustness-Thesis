# Dry-Bean-Robustness-Thesis
In my bachelor thesis, I investigated how missing values, changes in missingness patterns and training-label noise affect XGBoost and Logistic Regression. I used the Dry Bean dataset and worked with Python in Google Colab.

## Dataset

I used the [UCI Dry Bean dataset](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset). It contains 13,611 observations and seven bean classes. I started with 16 numerical features and removed ConvexArea and ShapeFactor3 after comparing 16 and 14 features. The final experiments used 14 features.

I kept identical feature observations in the same partition. The original split contains 8,170 training, 2,716 validation and 2,725 test observations.
