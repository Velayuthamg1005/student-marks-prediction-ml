# Student Marks Prediction System

A machine learning project that predicts student marks based on study hours.
The trained model is deployed as a REST API using Flask.

## Features
- Linear Regression model
- Flask REST API
- JSON-based input/output
- Model serialization using Joblib

## Tech Stack
- Python
- NumPy
- Pandas
- Scikit-learn
- Flask

API Usage

POST /predict

{
  "hours": 5
}


Response:

{
  "hours": 5,
  "predicted_marks": 76.5
}


