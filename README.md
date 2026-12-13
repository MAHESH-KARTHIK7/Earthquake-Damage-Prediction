# Earthquake-Damage-Prediction
Machine learning project to predict earthquake-induced building damage using Python, EDA, multiclass classification and hyperparameter tuning, achieving 74.54% accuracy.
# Earthquake Damage Prediction Using Machine Learning

## Project Overview

This project aims to predict the severity of building damage caused by earthquakes using machine learning classification algorithms. The analysis considers building characteristics, construction materials, geographical location, foundation type, age and structural design.

## Problem Statement

Predict the damage grade of buildings affected by an earthquake:

- Grade 1: Low Damage
- Grade 2: Medium Damage
- Grade 3: Severe Damage

## Dataset

- Total records: 260,601
- Target variable: `damage_grade`
- Dataset files: `train_values.csv` and `train_labels.csv`
- Merging column: `building_id`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data collection and understanding
2. Data cleaning and validation
3. Exploratory data analysis
4. Feature preprocessing
5. Stratified train-test split
6. Machine learning model training
7. Model evaluation and comparison
8. Hyperparameter tuning
9. Feature importance analysis
10. Final model selection and saving

## Model Performance

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 74.54% | 69.06% |
| XGBoost | 72.07% | 65.14% |
| Decision Tree | 71.26% | 64.11% |
| Random Forest | 64.26% | 45.42% |
| Extra Trees | 64.06% | 44.23% |

## Best Model

Logistic Regression achieved the best overall performance.

- Accuracy: 74.54%
- Macro Precision: 72.29%
- Macro Recall: 66.90%
- Macro F1-score: 69.06%
- Mean Absolute Error: 0.2589

Hyperparameter tuning was performed using GridSearchCV with stratified cross-validation.

## Key Findings

- Older buildings tend to experience higher damage severity.
- Construction materials are associated with earthquake damage severity.
- Engineered reinforced concrete structures showed comparatively lower severe damage rates.
- Geographical and structural characteristics contribute to damage prediction.

## How to Run the Project

1. Download or clone this repository.
2. Obtain the required dataset files and place them in the project directory.
3. Install the required dependencies using `pip install -r requirements.txt`.
4. Open `Earthquake_Damage_Prediction.ipynb` in Jupyter Notebook.
5. Run all cells sequentially.

## Future Improvements

- Improve severe damage classification.
- Explore advanced feature engineering.
- Perform independent geographical validation.
- Incorporate additional seismic information.
- Develop a Streamlit application for interactive predictions.

## Conclusion

The project demonstrates the application of machine learning to earthquake damage prediction. The selected Logistic Regression model can serve as a preliminary decision-support tool for building vulnerability assessment and disaster preparedness, subject to further validation.
