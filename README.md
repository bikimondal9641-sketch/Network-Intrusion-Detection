
# Network Intrusion Detection System Using Machine Learning

## Project Overview
This project implements a Machine Learning-based Network Intrusion Detection System using the UNSW-NB15 dataset.

The system trains and evaluates three machine learning algorithms to classify network traffic as normal or malicious.

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Dataset
UNSW-NB15 Network Intrusion Detection Dataset.

## Project Features
- Data preprocessing
- Exploratory data analysis
- Model training
- Cross-validation
- Hyperparameter tuning
- Model performance comparison
- Network traffic prediction
- Model serialization

## How to Run
1. Open the notebook in Google Colab.
2. Upload the UNSW-NB15 training and testing datasets.
3. Install the required Python libraries.
4. Execute the notebook cells in order.
## Model Performance and Results

The three machine learning algorithms were evaluated using 5-fold stratified cross-validation.

### Cross-Validation Results

| Model | Attack F1-Score | Attack Recall | Accuracy |
|---|---:|---:|---:|
| Decision Tree | 94.94% | 94.86% | 93.11% |
| Logistic Regression | 95.21% | 95.58% | 93.45% |
| Random Forest | 96.20% | 97.68% | 94.74% |

### Best Performing Model

Random Forest achieved the best cross-validation performance among the three evaluated models.

- Attack F1-score: 96.20%
- Attack Recall: 97.68%
- Accuracy: 94.74%

### Conclusion

Based on the five-fold cross-validation results, Random Forest demonstrated the strongest overall performance for network intrusion detection among the evaluated algorithms.

## Author
Biki Mondal
