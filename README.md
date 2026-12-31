# 🌱 Data-Driven Smart Irrigation System

### Machine Learning-Based DC Water Pump Status Prediction

**Project Category:** Artificial Intelligence & Machine Learning  
**Project:** ACE – Winter Series 2026

---

## 📌 Project Overview

Agriculture requires efficient water management to improve productivity and avoid unnecessary water consumption.

This project aims to develop a **Machine Learning Classification Model** that predicts whether a DC water pump should be ON or OFF based on soil and environmental sensor readings.

By analysing soil moisture resistance, ambient temperature and atmospheric humidity, the model learns patterns associated with pump status and predicts the corresponding class.

## 🎯 Objectives

- Analyse soil and environmental sensor data.
- Understand relationships between sensor readings and pump status.
- Perform data cleaning and preprocessing.
- Develop machine learning classification models.
- Compare model performance using evaluation metrics.
- Identify influential input features.
- Demonstrate predictions using a trained model.

## 📊 Dataset Description

The project uses the dataset supplied with the selected Smart Irrigation problem statement.

**Dataset size:** 5,857 records  
**Number of columns:** 5

### Features

| Feature | Description |
|---|---|
| date | Date and time of observation |
| Soil Moisture Resistance (Ohm) | Soil sensor measurement |
| Ambient Temperature (deg. C) | Environmental temperature |
| Atmospheric Humidity (%) | Atmospheric humidity measurement |
| DC Water pump Status | Target variable |

The target variable contains two classes, encoded as 0 and 1. Their ON/OFF meanings are to be verified against the original dataset documentation.

## ⚙️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 🔬 Project Methodology

The project follows these stages:

1. **Data Understanding:** Inspecting dataset structure, features and statistical summaries.
2. **Exploratory Data Analysis (EDA):** Analysing distributions, potential outliers and relationships between variables.
3. **Data Preprocessing:** Checking missing values, duplicates and preparing the input features.
4. **Feature Engineering:** Extracting time-related information from timestamps.
5. **Data Splitting:** Dividing observations chronologically into training and testing sets.
6. **Model Development:** Training and comparing classification algorithms.
7. **Model Evaluation:** Measuring predictive performance using classification metrics.
8. **Feature Importance:** Identifying features that influence model predictions.
9. **Model Saving:** Saving the trained model for future inference.

## 🤖 Machine Learning Algorithms

The following approaches are compared:

| Algorithm | Purpose |
|---|---|
| Majority Class Baseline | Reference performance |
| Logistic Regression | Linear classification |
| Decision Tree | Rule-based classification |
| Random Forest | Ensemble classification |

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Actual evaluation results will be documented after the complete notebook execution.

## 🚀 How to Run the Project

### Option 1: Google Colab

1. Download the project notebook.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `Smart_Irrigation_ML_Project.ipynb`.
4. Run the notebook cells sequentially.
5. Upload the supplied CSV dataset when prompted.
6. Observe the analysis, model training and evaluation outputs.

### Option 2: Local Environment

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib
```

Open the notebook using Jupyter Notebook or JupyterLab and provide the dataset file when required.

## 📁 Repository Structure

```text
Smart-Irrigation-ML/
│
├── Smart_Irrigation_ML_Project.ipynb
├── README.md
├── Smart_irrigation_project_dataset.csv
│
├── results/
│   ├── eda_visualizations/
│   └── model_evaluation/
│
└── .gitignore
```

*Include the dataset only if its original distribution terms permit redistribution.*

## 🔍 Expected Outcomes

- Understanding patterns in soil and environmental sensor readings.
- Comparing different classification algorithms.
- Identifying influential features.
- Evaluating the model's ability to predict pump-status classes.
- Demonstrating the reuse of a trained classification model.

## ⚠️ Limitations

- The dataset covers a limited observation period.
- Performance on other farms, locations and seasons is not guaranteed.
- Sensor readings and target labels may contain errors.
- Model predictions require real-world validation before practical pump-control use.

## 👨‍💻 Author

**Sugabalan R**

First-Year Engineering Student  
Interested in Artificial Intelligence, Machine Learning, Computer Science and Software Development.

---

*This project was developed as part of the ACE AI & ML Winter Series 2026.*
