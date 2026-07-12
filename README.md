# 🏠 Bangalore Real Estate Price Prediction

A Machine Learning web application that predicts house prices in Bangalore based on user inputs such as location, total square feet, number of bedrooms (BHK), and bathrooms.

The project demonstrates the complete machine learning workflow, from data preprocessing and model training to deploying the trained model using a Flask web application.

---

## 📌 Features

- Predicts house prices based on user inputs
- Interactive web interface
- Machine Learning model trained on Bangalore housing dataset
- Data preprocessing and feature engineering
- REST API built using Flask
- Simple and responsive frontend

---

## 🛠️ Tech Stack

### Programming Language
- Python

### Machine Learning
- Pandas
- NumPy
- Scikit-learn

### Backend
- Flask

### Frontend
- HTML
- CSS
- JavaScript

### Development Tools
- Jupyter Notebook
- VS Code

---

## 📂 Project Structure

```
client/
│── app.html
│── app.css
│── app.js

server/
│── server.py
│── util.py
│── artifacts/
│   ├── banglore_home_prices_model.pkl
│   ├── columns.json

model/
│── House_price_prediction.ipynb

├── README.md
└── requirements.txt
```

---

## ⚙️ Workflow

1. Load the Bangalore housing dataset.
2. Perform data cleaning and preprocessing.
3. Remove missing values and outliers.
4. Apply feature engineering.
5. Encode categorical features.
6. Train multiple regression models.
7. Select the best model using GridSearchCV.
8. Save the trained model.
9. Build a Flask API for prediction.
10. Connect the frontend with the backend.

---

## 📊 Machine Learning Pipeline

- Data Cleaning
- Feature Engineering
- Outlier Removal
- One-Hot Encoding
- Train-Test Split
- Model Training
- Hyperparameter Tuning
- Model Serialization
- Prediction using Flask API

---

## 🚀 How to Run the Project

### Clone the repository

```bash
git clone https://github.com/DebanjanaChatterjee/Bangalore-Real-Estate-Price-Prediction.git
```

### Navigate to the project folder

```bash
cd Bangalore-Real-Estate-Price-Prediction
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Start the Flask server

```bash
cd server
python server.py
```

### Open the frontend

Open `client/app.html` in your browser.

---

## 📈 Model Inputs

The model predicts house prices based on:

- Location
- Total Square Feet
- Number of Bedrooms (BHK)
- Number of Bathrooms

---

## 🔮 Future Improvements

- Deploy the application online
- Improve prediction accuracy using advanced models
- Add more property features
- Improve UI/UX
- Connect with a real estate database

---

## 📄 License

This project is developed for educational and learning purposes.

## 📄 License

This project is developed for educational and learning purposes.
