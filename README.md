# ❤️ Heart Disease Prediction App

A machine learning web app that predicts whether a person is at **High Risk** or **Low Risk** of heart disease, based on 11 clinical parameters. Built with **Streamlit** and a **K-Nearest Neighbors (KNN)** model.

## 🔍 Overview

The app takes in patient details (age, blood pressure, cholesterol, ECG results, chest pain type, etc.), preprocesses them the same way the training data was preprocessed (one-hot encoding + feature alignment + scaling), and uses a trained KNN classifier to output a prediction.

## 🧠 How it works

1. User enters 11 clinical inputs through the Streamlit UI
2. Input is converted into a one-hot encoded dataframe matching the model's training columns
3. Missing columns are filled with 0 and columns are reordered to match training data
4. Data is scaled using a saved `StandardScaler`
5. The saved `KNN` model predicts High or Low risk instantly

## 🛠️ Tech Stack

- Python
- Streamlit
- Scikit-learn (KNN, StandardScaler)
- Pandas
- Joblib

## 📁 Project Structure

```
├── app.py              # Streamlit app
├── KNN_heart.pkl        # Trained KNN model
├── scaler.pkl           # Fitted StandardScaler
├── columns.pkl          # Expected feature columns (for alignment)
├── requirements.txt     # Python dependencies
└── README.md
```

## 🚀 Run locally

```bash
git clone https://github.com/AYUSHGUPTA9506/heart-disease-prediction-app.git
cd heart-disease-prediction-app
pip install -r requirements.txt
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`.

## 🌐 Deploy for free (Streamlit Community Cloud)

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Click **New app**, select this repo and `app.py` as the main file
4. Click **Deploy**

## 📊 Input Features

| Feature | Description |
|---|---|
| Age | Patient age |
| Sex | Male / Female |
| Chest Pain Type | ATA, NAP, TA, ASY |
| Resting BP | Resting blood pressure (mm Hg) |
| Cholesterol | Serum cholesterol (mg/dL) |
| Fasting Blood Sugar | > 120 mg/dL (0/1) |
| Resting ECG | Normal, ST, LVH |
| Max Heart Rate | Maximum heart rate achieved |
| Exercise Angina | Yes / No |
| Oldpeak | ST depression induced by exercise |
| ST Slope | Up, Flat, Down |

## ⚠️ Disclaimer

This project is for educational purposes only and is **not** a substitute for professional medical advice, diagnosis, or treatment.

## 👤 Author

**Ayush Gupta**
KIIT University · CSE 2027
GitHub: [@AYUSHGUPTA9506](https://github.com/AYUSHGUPTA9506)
