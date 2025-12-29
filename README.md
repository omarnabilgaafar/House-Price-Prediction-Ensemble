# House Prices Prediction - Advanced Regression Techniques

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)
![R2 Score](https://img.shields.io/badge/R2%20Score-0.902-green.svg)

## 📌 Project Overview
This project aims to predict residential house prices using the "Ames Housing Dataset". It demonstrates a complete machine learning workflow, from exploratory data analysis (EDA) to implementing advanced ensemble learning techniques.

## 🚀 Key Features & Implementation
The project covers all the essential steps of a professional Data Science pipeline:
* **Outlier Treatment:** Visualized and removed influential outliers (high area, low price) to ensure model stability.
* **Data Pre-processing:** Handled missing values through logical imputation (categorical & numerical).
* **Dimensionality Reduction:** Used **PCA** (Principal Component Analysis) to manage feature complexity.
* **Machine Learning Pipeline:** Built a robust `Scikit-Learn Pipeline` for scalable and clean code.
* **Hyperparameter Tuning:** Optimized models using **GridSearchCV**.
* **Ensemble Learning:** Implemented a **Voting Regressor** combining:
    * Random Forest Regressor
    * Gradient Boosting Regressor
* **Performance Comparison:** Achieved an **R2 Score of 0.902**, significantly outperforming the baseline Linear Regression model.

## 📊 Results
Our final ensemble model shows a high degree of accuracy:
| Model | R2 Score |
| :--- | :--- |
| Baseline (Linear Regression) | ~0.82 |
| **Advanced Ensemble Model** | **0.902** |

## 🛠️ Requirements
* Pandas
* Numpy
* Matplotlib / Seaborn
* Scikit-Learn

## 📁 Project Structure
* `Project_Rubric.ipynb`: Main notebook containing the code.
* `train.csv`: Training dataset.
* `Final Project.pdf`: Project requirements and rubric.