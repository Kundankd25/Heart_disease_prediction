
# Heart Disease Prediction using Machine Learning

## Project Overview
This project uses Machine Learning to predict the likelihood of heart disease based on various health-related parameters.

The project includes data preprocessing, exploratory data analysis, model training, evaluation, and an interactive web application developed using Streamlit.

## Machine Learning Models
The following algorithms were implemented and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Decision Tree
- Support Vector Machine (SVM)

## Model Performance

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 86.41% | 88.04% |
| KNN | 85.33% | 87.08% |
| Naive Bayes | 85.33% | 86.83% |
| Decision Tree | 77.72% | 80.38% |
| SVM | 84.78% | 86.79% |

Logistic Regression achieved the best performance among the evaluated models.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## Project Structure

```text
ML_project/
├── models/
├── main.py
├── Heart.ipynb
├── Logistic_regression.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd ML_project
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run main.py
```

## Disclaimer

This project is developed for educational and machine learning demonstration purposes only. It is not intended to replace professional medical advice, diagnosis, or treatment.
