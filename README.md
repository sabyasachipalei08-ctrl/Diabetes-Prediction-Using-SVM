# Diabetes-Prediction-Using-SVM
Diabetes prediction using Support Vector Machine (SVM) and the PIMA Diabetes Dataset.
# Diabetes Prediction Using Support Vector Machine (SVM)

## 1. Project Overview
This project uses Machine Learning to predict diabetes outcomes using the PIMA Diabetes Dataset. A Support Vector Machine (SVM) algorithm with a linear kernel is used for classification.

## 2. Objectives
- Explore the diabetes dataset.
- Perform data preprocessing and feature scaling.
- Train an SVM classification model.
- Evaluate model performance.
- Generate sample predictions.

## 3. Dataset
- Dataset: PIMA Diabetes Dataset
- Total records: 768
- Input features: 8
- Target variable: Outcome
- Class 0: Non-diabetic
- Class 1: Diabetic

## 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 5. Methodology
1. Loaded and explored the dataset.
2. Separated input features and target variable.
3. Split data into 80% training and 20% testing sets.
4. Applied StandardScaler to the training and testing data.
5. Trained an SVM model using a linear kernel.
6. Evaluated the model using accuracy, confusion matrix and classification report.

## 6. Model Performance
- Training Accuracy: 78.66%
- Testing Accuracy: 77.27%

## 7. Key Findings
The model performed better in identifying Class 0 than Class 1. The recall for Class 1 was 0.52, showing that some positive samples were not correctly identified.

## 8. Conclusion
The project demonstrates how Support Vector Machines can be applied to a healthcare-related classification problem. Further improvements may be explored through hyperparameter tuning and testing other algorithms.

##
