# EXPERIMENT 5: Disease Classification Using Biomedical Datasets

## AIM:
To classify biomedical observations into disease classes using supervised machine learning techniques in MATLAB.

## INPUT FILE/PARAMETERS:
File name/model: biomedical_dataset.csv

Class label: Disease

## THEORY/PRINCIPLE:
Biomedical disease classification is a supervised machine learning technique used to predict disease categories based on measured biomedical features. Each row in the dataset represents an observation, while columns represent different biomedical parameters.

MATLAB functions such as `readtable`, `fitctree` and `predict` are used to load the dataset, train a decision tree classifier and predict disease classes.

Missing values are handled using median imputation, and the dataset is divided into training and testing sets. Model performance is evaluated using accuracy, precision, recall, F1-score and a confusion matrix.

## PROCESSING FLOWCHART:

<img width="882" height="197" alt="image" src="https://github.com/user-attachments/assets/5b75ac6b-5ec4-4832-91a4-c65d006250da" />

## PROCEDURE
1. Load the biomedical dataset using `readtable`.
2. Separate the disease class label from the input features.
3. Select numerical predictors for classification.
4. Handle missing values using median imputation.
5. Divide the dataset into 80% training data and 20% testing data.
6. Train a decision tree classifier using `fitctree`.
7. Predict disease classes using the trained model.
8. Calculate classification accuracy, precision, recall and F1-score.
9. Display the confusion matrix and decision tree.

## OBSERVATIONS:

1. Total Number of Samples = 300
2. Number of Numerical Predictors = 5 (Age, Glucose, Cholesterol, BMI and Blood Pressure).
3. Training Samples = 240 and Testing Samples = 60.
4. Classification Accuracy = 95.00%.
5. Confusion Matrix Observations:
   - Healthy: 20 correctly classified.
   - HighRisk: 19 correctly classified and 1 misclassified.
   - ModerateRisk: 18 correctly classified and 2 misclassified.

6. Class-wise Performance:
   - Healthy: Precision = 95.24%, Recall = 100%, F1-score = 97.56%.
   - HighRisk: Precision = 95%, Recall = 95%, F1-score = 95%.
   - ModerateRisk: Precision = 94.74%, Recall = 90%, F1-score = 92.31%.

## OUTPUT:

## FIGURE 1 - CONFUSION MATRIX

<img width="756" height="618" alt="EXP5_FIG1" src="https://github.com/user-attachments/assets/cbb80a69-8793-40e6-898f-b334e7d9b5d8" />

## FIGURE 2 - DECISION TREE CLASSIFIER

<img width="1447" height="467" alt="EXP5_FIG2" src="https://github.com/user-attachments/assets/4698ab3c-be35-4143-bf8c-1c5ae20eea55" />

## FIGURE 3 - BIOMEDICAL FEATURE DISTRIBUTIONS

<img width="692" height="518" alt="EXP5_FIG3" src="https://github.com/user-attachments/assets/ece414b0-33e3-44e7-9ee4-648da7c63f51" />

## RESULT:
The experiment was performed successfully using MATLAB. The biomedical dataset was preprocessed, and a decision tree classifier was trained to classify observations into disease categories. The model performance was evaluated using accuracy, precision, recall, F1-score and a confusion matrix.
