# 🚗 Driver Drowsiness Detection

A deep learning-based project developed using Custom CNN and MobileNetV2 to detect driver drowsiness through eye closure and yawning analysis.

## 📌 Project Overview

This project aims to identify driver fatigue using image classification and classify predictions into three fatigue stages: Alert, Mild Fatigue and Severe Fatigue.

## 🛠️ Technologies Used

- Python
- NumPy and Pandas
- Matplotlib
- TensorFlow and Keras
- Scikit-learn
- Google Colab

## 📂 Dataset Description

The dataset contains 2,900 images across four classes:

- Open
- Closed
- Yawn
- No Yawn

The dataset was divided into 70% training, 15% validation and 15% testing.

## ⚙️ Project Workflow

- Dataset Collection and Organization
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Model Selection and Development
- Model Training and Evaluation
- Decision Fusion Logic
- Driver Fatigue Progression Curve
- Performance Analysis

## 📊 Model Performance

| Model | Test Accuracy |
|---|---:|
| Custom CNN | 71.72% |
| MobileNetV2 | 91.26% |
| Eye State Model | 99.08% |
| Mouth State Model | 85.71% |

## 📈 Model Evaluation

- Accuracy and Loss
- Confusion Matrix
- Precision, Recall and F1-Score
- Model Performance Comparison
- Robustness Testing

## 🚦 Decision Fusion Logic

| Predicted Class | Fatigue Stage |
|---|---|
| Open / No Yawn | Alert |
| Yawn | Mild Fatigue |
| Closed | Severe Fatigue |

## 📉 Driver Fatigue Progression Curve

A line chart was developed to visualize fatigue level changes during a simulated driving session using test image predictions.

## 📝 Conclusion

MobileNetV2 achieved better four-class classification performance than the Custom CNN. The project successfully classified image predictions into three fatigue stages and visualized simulated fatigue progression.

Further real-world testing is required before practical driver safety applications.
