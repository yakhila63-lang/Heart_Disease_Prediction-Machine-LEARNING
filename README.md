# Heart Disease Prediction

## 📌 Project Overview
This project predicts the presence of heart disease in patients using medical attributes. Built as part of CodeAlpha Machine Learning Internship Task 4. The goal is to assist medical professionals in early detection using ML models.

## 📊 Dataset
- **Source**: UCI Heart Disease Cleveland Dataset
- **Samples**: 297 patient records after cleaning
- **Features**: 13 medical attributes like age, sex, cp, trestbps, chol, thalach, etc.
- **Target**: 0 = No Disease, 1 = Disease Present

## 🤖 Models Implemented
1. **Logistic Regression**: Baseline model for binary classification
2. **Random Forest Classifier**: Ensemble model for improved accuracy

## 📈 Results
| Model | Accuracy | ROC-AUC | Precision | Recall |
| --- | --- | --- | --- | --- |
| Logistic Regression | 82.0% | 0.89 | 0.83 | 0.82 |
| Random Forest | 88.3% | 0.91 | 0.88 | 0.89 |

**Best Model**: Random Forest with **88.3% Accuracy** and **0.91 ROC-AUC**

## 🔍 Key Features Affecting Prediction
1. `cp` - Chest pain type
2. `thalach` - Maximum heart rate achieved  
3. `ca` - Number of major vessels
4. `oldpeak` - ST depression induced by exercise

## 🛠️ Tech Stack
`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Seaborn` `Google Colab`

## 🚀 How to Run
1. Open `heart_disease_prediction.ipynb` in Google Colab
2. Run all cells sequentially
3. Check accuracy and visualization outputs

## 📸 Output Screenshots
- Confusion Matrix
- ROC Curve Comparison  
- Feature Importance Plot

## 🔗 CodeAlpha Task
This project is submitted for CodeAlpha Machine Learning Internship - Task 4

#CodeAlpha #MachineLearning #HeartDisease #Python #DataScience
