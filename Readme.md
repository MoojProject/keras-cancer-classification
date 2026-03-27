# Breast Cancer Classification — Keras API

---

## Project Overview
This project builds a Deep Learning model using Keras to classify tumors as:
- Malignant (Cancerous)
- Benign (Non-cancerous)

The model is deployed using FastAPI as a REST API for real-time predictions.

---

## Objective
- Build a binary classification model  
- Apply preprocessing and feature scaling  
- Save model and preprocessing pipeline  
- Deploy model using FastAPI  
- Serve real-time predictions  

---

## 📂 Dataset
- Source: scikit-learn  
- Samples: 569  
- Features: 30 numerical features  
- Target:
  - 0 = Malignant  
  - 1 = Benign  
- Missing values: None  

---

## Features
The model uses 30 medical features including:
- Mean values (e.g., mean radius, texture)
- Error values
- Worst-case values

---

## ⚙️ Technologies Used
- Python  
- TensorFlow / Keras  
- Scikit-learn  
- Pandas  
- NumPy  
- FastAPI  
- Uvicorn  
- Joblib  

---


## Workflow

### 1. Data Preprocessing
- Load dataset  
- Train/test split  
- Feature scaling  

### 2. Model Training
- Keras Sequential model  
- Dense layers with ReLU  
- Sigmoid output for binary classification  

### 3. Model Saving
- Save model (.h5)  
- Save scaler and feature names  

### 4. Deployment
- Load model and scaler  
- Build FastAPI endpoints  
- Return predictions  

 
