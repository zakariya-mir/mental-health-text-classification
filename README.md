# mental-health-text-classification
Multiclass mental health text classification using NLP, TF-IDF and optimised machine learning models in Python.
:::writing{variant="document" id="58323"}
# Mental Health Text Classification

## Project Overview
A natural language processing and machine learning project exploring the classification of 49,612 text records into four categories: Normal, Anxiety, Depression and Suicidal.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and WordCloud
- NLTK
- Scikit-learn
- Jupyter Notebook

## Methodology
- Exploratory data analysis and data quality assessment
- Text cleaning, tokenisation and stopword removal
- Stemming and lemmatisation
- TF-IDF feature extraction
- Stratified train-test splitting
- Logistic Regression and Multinomial Naive Bayes
- Hyperparameter tuning using GridSearchCV and five-fold cross-validation
- Performance evaluation using confusion matrices, Macro F1 and ROC-AUC

## Final Model Performance

| Metric | Test result |
|---|---:|
| Accuracy | 77.31% |
| Macro F1 | 75.73% |
| ROC-AUC | 93.32% |

## Key Findings
Logistic Regression was selected as the final model. Potential label inconsistencies, class imbalance and overlapping linguistic patterns were identified as key challenges, particularly when distinguishing depression-related and suicidal text.

## Limitations
This project is intended for educational and analytical purposes, not clinical diagnosis or mental health assessment. Further validation would be necessary for real-world applications.

## Dataset
The notebook requires the original mental health text classification CSV dataset, which is not included in this repository.
:::Z
