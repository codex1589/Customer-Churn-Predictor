# Customer Churn Prediction

## Overview
Customer Churn Prediction is a Machine Learning application that predicts whether a customer is likely to leave a telecom service. The project uses the Telco Customer Churn dataset and a Random Forest Classifier to make predictions. A Streamlit web application provides an easy-to-use interface for users.

## Features
- Predicts customer churn
- Interactive Streamlit web application
- Automatic preprocessing using Scikit-learn Pipeline
- Displays churn probability
- User-friendly interface

## Dataset
- Dataset: Telco Customer Churn Dataset
- Records: 7043
- Features: 19
- Target: Churn (Yes/No)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib

## Machine Learning Algorithm
Random Forest Classifier

## Project Structure

Customer-Churn-Predictor/

│── data/

│ └── WA_Fn-UseC_-Telco-Customer-Churn.csv

│── models/

│ └── customer_churn_model.pkl

│── notebook/

│ └── Customer_Churn_Prediction.ipynb

│── app.py

│── train.py

│── requirements.txt

│── README.md

## Installation

Clone the repository

```bash
git clone <repository-url>
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python -m streamlit run app.py
```

## Model Performance

Accuracy: **78.08%**

## Future Improvements

- Hyperparameter tuning
- XGBoost implementation
- Deep Learning model
- Cloud deployment

## Author

Shini S Krishnan
M.Tech Computer Science & Engineering