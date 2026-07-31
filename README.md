# Student Performance Prediction using Multiple Linear Regression

## Project Overview

This project predicts a student's exam score using Multiple Linear Regression. The model is trained on student-related features such as study hours, previous exam score, class number, and course name.

## Dataset

**File:** `student_multi.csv`

### Features
- Class Number
- Study Hours
- Last Exam Score
- Course Name (Encoded)

### Target
- Exam Score

## Machine Learning Algorithm

- Multiple Linear Regression

## Libraries Used

- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Encode Categorical Features
4. Split Features and Target
5. Train-Test Split (80% Train, 20% Test)
6. Train Multiple Linear Regression Model
7. Evaluate Model Performance
8. Predict Exam Score
9. Visualize Actual vs Predicted Values

## Model Evaluation

- Metric: R² Score
- Metric: Mean Absolute Error (MAE)

## Sample Prediction

Input:
- Class Number: 2
- Study Hours: 6
- Last Exam Score: 78
- Course: History

Output:
- Predicted Exam Score: 72.35 (approximately)

## Tools

- Python
- Google Colab

## Author

M Arslan Akram
