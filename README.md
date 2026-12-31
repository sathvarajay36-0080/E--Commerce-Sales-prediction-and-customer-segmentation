# E-Commerce Sales Prediction and Customer Segmentation Using Machine Learning

## Overview

This project focuses on analyzing e-commerce transaction data to solve two common business problems: predicting future sales and identifying customer segments based on purchasing behavior.

For sales prediction, regression models such as Linear Regression, Random Forest, and XGBoost were implemented and compared. Customer segmentation was performed using RFM (Recency, Frequency, Monetary) analysis with the K-Means clustering algorithm.

During the project, a significant issue of data leakage was identified. After removing leakage-causing features and retraining the models, the evaluation results became more realistic and representative of real-world performance.

---

## Objectives

- Predict future sales using machine learning models.
- Segment customers based on purchasing behavior.
- Compare the performance of multiple regression algorithms.
- Detect and eliminate data leakage.
- Generate insights that can support business decision-making.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Jupyter Notebook

---

## Machine Learning Techniques

### Supervised Learning
- Linear Regression
- Random Forest
- XGBoost

### Unsupervised Learning
- K-Means Clustering
- RFM Analysis

---

## Project Structure

```
ecommerce-sales-prediction-ml/
│
├── ecommerce_sales_prediction.ipynb
├── ecommerce_sales_prediction.html
├── requirements.txt
├── README.md
│
├── dataset/
│   └── ecommerce_orders_10k_updated.csv
│
├── report/
│   └── E-Commerce_Sales_Prediction_Research_Paper.pdf
```

---

## Workflow

1. Data preprocessing
2. Exploratory data analysis
3. Feature engineering
4. Sales prediction using regression models
5. Detection and removal of data leakage
6. Model evaluation
7. Customer segmentation using RFM and K-Means
8. Result analysis

---

## Model Evaluation

The regression models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

After removing data leakage, the models achieved the following performance:

| Model | R² Score |
|--------|-----------|
| Linear Regression | 0.77 |
| XGBoost | 0.75 |
| Random Forest | 0.73 |

---

## Customer Segmentation

Customers were segmented using RFM analysis and K-Means clustering. Based on purchasing behavior, the model identified three customer groups:

- High-value customers
- Medium-value customers
- Low-value customers

These segments can support targeted marketing strategies and customer retention efforts.

---

## Key Learning

One of the most important findings during this project was identifying data leakage. Initially, the regression models produced an R² score close to 0.999 because the target variable had a direct mathematical dependency on input features. After removing those features and retraining the models, the results became more realistic and suitable for practical applications.

This project reinforced the importance of proper feature engineering, model evaluation, and understanding data quality before deploying machine learning models.

---

## Research Paper

The complete research paper describing the methodology, implementation, experiments, and results is included in the `report` directory.

---

## Future Work

Possible improvements include:

- Deploying the model as a web application
- Using larger real-world datasets
- Incorporating additional business features for forecasting
- Experimenting with deep learning models for time-series prediction

---

## Author
Sathvara Jay

Computer Science Engineering Student

Government Engineering College, Patan
