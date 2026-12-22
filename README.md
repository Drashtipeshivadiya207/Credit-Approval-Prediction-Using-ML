# Credit Approval Prediction Using Machine Learning

## Project Overview
This project focuses on predicting credit approval using Machine Learning and Deep Learning techniques.

The main objective is to analyze customer information and predict whether a credit application will be approved or rejected.

The project also explores anomaly detection techniques to identify unusual patterns in customer applications.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Google Colab / Jupyter Notebook

## Dataset
**Dataset Name:** clean_dataset.csv

The dataset contains customer and credit application information.

The target variable is:
- Approved – Indicates whether a credit application is approved or rejected.

Some important features include:
- Industry
- Ethnicity
- Citizen
- PriorDefault
- YearsEmployed
- Debt

## Machine Learning and Deep Learning Models

### 1. Isolation Forest
Used for unsupervised anomaly detection to identify unusual application patterns.

### 2. Autoencoder
A Deep Learning model used to detect unusual patterns through reconstruction errors.

### 3. Random Forest Classifier
A supervised Machine Learning algorithm used to predict credit approval and identify important features.

### 4. Deep Learning Classification Network
A neural network developed using TensorFlow and Keras to predict credit approval.

## Project Workflow

1. Import the required Python libraries.
2. Load the customer dataset.
3. Explore and understand the dataset.
4. Remove records with missing target values.
5. Separate input features and target variable.
6. Convert categorical variables using One-Hot Encoding.
7. Apply Standard Scaling.
8. Split data into training and testing sets.
9. Apply Isolation Forest for anomaly detection.
10. Build and train an Autoencoder.
11. Train the Random Forest Classifier.
12. Build and train a Deep Learning classification model.
13. Evaluate models using classification reports, confusion matrices, and ROC-AUC scores.
14. Analyze important features affecting credit approval.

## Model Performance

According to the results documented in the notebook:

| Model | Reported Accuracy |
|---|---:|
| Random Forest | 90% |
| Deep Learning | 85% |

Random Forest performed better than the Deep Learning model in the reported experiment.

## Feature Importance
The Random Forest model helps identify important factors affecting credit approval.

The notebook highlights:
- PriorDefault
- YearsEmployed
- Debt

## Conclusion
This project demonstrates how Machine Learning and Deep Learning can support credit approval analysis.

Random Forest achieved the best reported accuracy of 90% and helped identify important factors influencing credit approval decisions.

These models can support financial institutions in analyzing customer applications and making data-driven decisions.

## Author
**Drashti Peshivadiya**

MBA (FinTech)
