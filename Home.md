Welcome to the Breast-Cancer-Prediction wiki!

Problem Statement - To predict the type of Cancer (Benign or Malignant). Data - Kaggle dataset of women from Wisconsin. 
Approach -
1. Exploratory Data Analysis 
Conclusions:
* There were more observations of Benign Labels than Malignant Labels in the data.
* Most of the features are negatively skewed for the Benign Label.
* The features are positively skewed for the Malignant Label.
* The data is more spread out for malignant cancer than benign cancer.
* The curve of distribution of benign cancer is peaked while for malignant cancer, it is a bit flat. In other words, the variance is more in malignant cancer than it is in benign cancer.
* Area of the benign cancer is generally small in the breast mass. But we can not categorize a mass as "benign" just because of its small area as there is a high chance that it is malignant cancer in its initial stages. That is, breast mass with malignant cancer can sometimes have an area lying in the range of benign cancer.
2. Pre-Processing - Performed feature scaling and separated training and testing datasets.
3. Feature Selection - Performed PCA to reduce the dimensionality of the data.
4. Model Training - Applied Logistic Regression and Random Forest models on the dataset. On comparing based on Precision and F1-score metrics, Logistic regression was found to be the right model for the dataset.
5. Impact - Learned the application of visualization techniques, feature selection, logistic regression, and Random forest. Built a model which can predict the type of cancer with accuracy.