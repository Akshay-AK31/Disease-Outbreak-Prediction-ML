# Multi-Disease Prediction System Using Machine Learning

A machine learning-based web application that predicts the likelihood of three diseases — Diabetes, Heart Disease, and Parkinson's Disease — using patient input data.

The application is developed using Python and Streamlit, with trained machine learning models loaded for making predictions.

## Features

- **Diabetes Prediction:** Predicts diabetes risk based on user-provided health parameters.
- **Heart Disease Prediction:** Estimates heart disease risk using relevant patient data.
- **Parkinson's Disease Prediction:** Uses voice measurement features to estimate Parkinson's disease risk.
- **Interactive Web Interface:** User-friendly interface developed with Streamlit.
- **Model Evaluation:** Includes a separate page for evaluating trained models.
- **Model Persistence:** Loads saved models and preprocessing scalers using Joblib.

## Technologies Used

- Python
- Machine Learning
- Scikit-learn
- Pandas
- NumPy
- Streamlit
- Joblib
- Matplotlib
- Seaborn

## Project Structure

Disease-Outbreak-Prediction-ML/
│
├── app.py
├── train.py
├── evaluate.py
├── predict.py
├── preprocess.py
├── Requirements.txt
├── README.md
├── data/
├── Datasets/
├── diabetes/
├── heart/
├── Parkinsons/
├── Images/
├── Model/
└── Saved_Models/

## Installation and Setup

### 1. Clone the repository

git clone https://github.com/Akshay-AK31/Disease-Outbreak-Prediction-ML.git
cd Disease-Outbreak-Prediction-ML

### 2. Create a virtual environment

python -m venv venv

### 3. Activate the environment

**Windows:**
venv\Scripts\activate

**Linux / macOS:**
source venv/bin/activate

### 4. Install dependencies

pip install -r Requirements.txt

## Run the Application

Start the Streamlit application using:

streamlit run app.py

Open the local URL displayed in the terminal to access the application.

## Model Training and Evaluation

The project includes separate scripts for model training, preprocessing, and evaluation.

python train.py

python evaluate.py

Refer to the application and individual scripts for the supported workflows.

## Disclaimer

This project is developed for educational and academic purposes. Predictions are not a substitute for professional medical diagnosis or advice.

## Author

**Akshay Kotte**

- GitHub: https://github.com/Akshay-AK31
- LinkedIn: https://www.linkedin.com/in/kotte-akshay-9634a3256/
