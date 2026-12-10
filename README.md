
# Heart Disease Prediction using Machine Learning 

## Project Overview
This project focuses on predicting the likelihood of heart disease using Machine Learning classification algorithms. It analyzes various medical attributes of patients, including age, gender, cholesterol levels, resting blood pressure, maximum heart rate, chest pain type, and other clinical indicators to identify potential heart disease.

The project involves Exploratory Data Analysis (EDA), data preprocessing, feature encoding, model training, and comparative evaluation of multiple machine learning algorithms to identify the best-performing model.

## Dataset
The project uses a heart disease dataset (`heart.csv`) containing **918 patient records and 12 attributes**.

### Features
- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- Oldpeak
- ST Slope

**Target Variable:** `HeartDisease`
- 0 – No Heart Disease
- 1 – Heart Disease

## Technologies Used
- Python
- Pandas – Data manipulation
- NumPy – Numerical computations
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Machine Learning algorithms and preprocessing
- Joblib – Model serialization

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Analyzed dataset structure and statistical distributions.
- Examined feature distributions using histograms.
- Visualized relationships between medical attributes and heart disease.
- Used count plots, box plots, violin plots, and correlation heatmaps.
- Checked for missing values and duplicate records.

### 2. Data Preprocessing
- Replaced zero values in Cholesterol and RestingBP with their respective non-zero mean values.
- Applied One-Hot Encoding to categorical features using Pandas.
- Converted encoded Boolean features into integer values.
- Separated independent variables and the target variable.
- Split the dataset into training (80%) and testing (20%) sets using stratified sampling.
- Applied StandardScaler for feature normalization.

### 3. Model Development
Implemented and compared five Machine Learning classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Gaussian Naive Bayes
4. Decision Tree Classifier
5. Support Vector Machine (SVM) with RBF Kernel

### 4. Model Evaluation
Evaluated model performance using:
- Accuracy Score
- F1 Score

## Results

The following results were obtained on the test dataset:

| Algorithm | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 87.50% | 88.78% |
| KNN | **88.59%** | **89.86%** |
| Naive Bayes | 86.96% | 87.88% |
| Decision Tree | 75.54% | 77.16% |
| SVM (RBF Kernel) | 86.41% | 88.04% |

**Best Performing Model: K-Nearest Neighbors (KNN)**

KNN achieved the highest accuracy of **88.59%** and an F1 score of **89.86%** among the five evaluated algorithms.

## Model Saving
The trained KNN model and its preprocessing components were saved using Joblib for future use:

- `KNN_heart.pkl` – Trained KNN classification model.
- `scaler.pkl` – StandardScaler used for feature scaling.
- `columns.pkl` – Feature column names used during training.

## Key Learnings
- Understanding and performing Exploratory Data Analysis on medical datasets.
- Handling missing and invalid values during data preprocessing.
- Encoding categorical variables for machine learning models.
- Implementing and comparing multiple classification algorithms.
- Evaluating classification performance using accuracy and F1 score.
- Saving trained machine learning models for reuse.

## Future Scope
- Develop a user-friendly web application using Streamlit.
- Integrate real-time patient data for predictions.
- Explore ensemble learning techniques to improve predictive performance.
- Perform hyperparameter tuning for better model optimization.
- Evaluate the model using additional metrics such as precision, recall, and ROC-AUC.

## Disclaimer
This project is developed for educational purposes and demonstrates the application of machine learning in healthcare. Its predictions are not intended for medical diagnosis or clinical decision-making.

## Author
**Swaroop Totade**
