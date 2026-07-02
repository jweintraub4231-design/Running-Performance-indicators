# Running-Performance-indicators
Machine Learning Sports Performance Research

Overview

This project explores whether physiological and training metrics can be used to predict middle-distance running performance using machine learning.

Using weekly training data collected from Garmin devices and personal training logs, I built predictive models in Python to investigate how variables such as mileage, workout intensity, sleep, heart rate variability (HRV), and resting heart rate relate to competitive performance.

Rather than focusing solely on prediction, the project aims to better understand which training and recovery variables appear most closely associated with racing performance.

---

## Research Question

**Can physiological recovery metrics and weekly training data predict middle-distance running performance?**

---

## Dataset

Each row represents one week of training.

### Variables

| Variable | Description |
|-----------|-------------|
| Week | Week number |
| Mileage | Total weekly running mileage |
| Workout Intensity | Subjective training intensity (1–10) |
| Sleep Score | Average Garmin sleep score |
| Heart Rate Variability (HRV) | Average weekly HRV |
| Resting Heart Rate | Average weekly resting heart rate |
| World Athletics Score | Performance metric used as the prediction target |

---

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- VS Code

---

Machine Learning Models

Current models include:

- Linear Regression

Future models planned:

- Random Forest Regression
- Gradient Boosting
- XGBoost
- Neural Networks

---

Current Results

Correlation analysis found several notable relationships.

| Variable | Correlation with Performance |
|-----------|-----------------------------|
| Resting Heart Rate | Strong Negative |
| Heart Rate Variability | Strong Positive |
| Sleep Score | Moderate Positive |
| Workout Intensity | Weak Positive |
| Mileage | Moderate Relationship |

The first Linear Regression model was trained using:

- Mileage
- Workout Intensity
- Sleep Score
- HRV
- Resting Heart Rate

Because the dataset currently contains only a limited number of observations, the model serves primarily as a proof of concept rather than a production-quality predictor.

---

Project Structure

```
Machine Learning Sports Performance Research
│
├── README.md
├── training.csv
├── run_load_csv.py
├── graphs/
├── results/
└── requirements.txt
```

---

Future Development

Future versions of this project will include:

- Larger dataset collected over multiple competitive seasons
- Automatic Garmin data import
- Interactive dashboard
- Race time prediction
- Feature importance analysis
- Cross-validation
- Model comparison
- Streamlit web application
- Public website

---

## What I Learned

This project introduced me to several core concepts in data science and machine learning, including:

- Data cleaning
- Correlation analysis
- Feature engineering
- Linear regression
- Model evaluation
- Predictive analytics
- Scientific research methodology

It also demonstrated the importance of collecting high-quality data before drawing conclusions from machine learning models.

---

Repository Status

Active Project

This repository is continuously updated as additional training data is collected and new machine learning models are developed.

---

Author

Jack Weintraub

Independent Machine Learning & Sports Analytics Project

2026
