# Customer Spending Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting customer spending using Machine Learning regression techniques. The objective is to analyze customer data, identify spending patterns, and build predictive models that can estimate customer spending.

The project implements and compares three regression algorithms to identify the model that provides the most accurate predictions.

## 🎯 Project Objectives

- Analyze customer spending patterns.
- Perform data preprocessing and exploratory data analysis (EDA).
- Build predictive models using Machine Learning.
- Compare different regression algorithms.
- Evaluate model performance using appropriate evaluation metrics.
- Identify the best-performing model for predicting customer spending.

## 🛠️ Technologies & Tools Used

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Libraries:**
  - Pandas – Data manipulation
  - NumPy – Numerical computations
  - Matplotlib – Data visualization
  - Seaborn – Statistical visualization
  - Scikit-learn – Machine Learning and model evaluation

## 🤖 Machine Learning Algorithms

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## 📊 Model Evaluation

The models were evaluated using three performance metrics:

- **R² Score:** Measures how well the model explains variations in customer spending.
- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures prediction errors while giving greater weight to larger errors.

### Model Performance Comparison

| Model | R² Score | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.7432 | 199.21 | 302.19 |
| Decision Tree | 0.7764 | 146.39 | 281.95 |
| Random Forest | 0.8775 | 114.45 | 208.70 |

## 🏆 Project Outcome

Random Forest Regression achieved the best performance among the three models.

- R² Score: 87.75%
- MAE: 114.45
- RMSE: 208.70

The results indicate that Random Forest performed better than Linear Regression and Decision Tree Regression in predicting customer spending.

## 📈 Visualizations

The project includes visual analysis such as:

- Regression Model Comparison
- Actual vs Predicted Customer Spending
- Model Performance Comparison

These visualizations help understand prediction accuracy and compare the performance of different algorithms.

## 📂 Project Structure

```text
Customer-Spending-Prediction/
│
├── Customer_Spending_Prediction_Report.ipynb
├── Customer_Spending_Prediction_Report.html
└── README.md
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

2. Navigate to the project directory:

```bash
cd Customer-Spending-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Customer_Spending_Prediction_Report.ipynb` and run the cells sequentially.

## 💡 Business Applications

Customer spending prediction can help businesses:

- Understand customer purchasing behaviour.
- Improve customer segmentation.
- Develop targeted marketing strategies.
- Support personalized offers and promotions.
- Make better data-driven business decisions.

## 🔮 Future Scope

- Experiment with additional regression algorithms.
- Perform hyperparameter tuning to improve model accuracy.
- Use larger datasets for better generalization.
- Develop an interactive dashboard for spending predictions.
- Deploy the model through a web application.

## 👩‍💻 Author

**Vashvi Gupta**

MBA – Business Analytics

Interested in Data Analytics, Business Intelligence, and Machine Learning.

---

⭐ If you find this project useful, feel free to explore the repository!
