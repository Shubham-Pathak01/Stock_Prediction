
# 🧠 Tesla Stock Price Prediction using Machine Learning

## 📌 Project Overview
This project demonstrates **Stock Price Prediction for Tesla (TSLA)** using **Machine Learning models**.  
It involves **Exploratory Data Analysis (EDA)**, **data preprocessing**, **feature scaling**, **model training**, and **visualization** of predicted vs. actual stock prices.

The goal is to analyze how machine learning algorithms—**Logistic Regression**, **Support Vector Machine (SVM)**, and **XGBoost Classifier**—can model stock trends and predict future movements based on historical Tesla stock data.

---

## 🚀 Tech Stack
- **Python 3**
- **Pandas, NumPy** → Data handling  
- **Matplotlib, Seaborn** → Data visualization  
- **Scikit-learn** → ML models and preprocessing  
- **XGBoost** → Advanced Gradient Boosting model

---

## 📂 Folder Structure
```
Stock_Recommendation/
│
├── data/
│   └── Tesla.csv                 # Dataset used for analysis
│
├── Stock_Prediction.ipynb        # Jupyter notebook (main code)
│
└── README.md                     # Project documentation
```

---

## 🔍 Steps Performed in the Project

### 1️⃣ Data Loading
```python
df = pd.read_csv('data/Tesla.csv')
```
Loaded Tesla stock price dataset and displayed its shape, info, and summary statistics.

### 2️⃣ Exploratory Data Analysis (EDA)
- Checked data distribution, missing values, and correlations  
- Visualized stock trends using line charts  
- Understood price movement patterns over time

### 3️⃣ Data Preprocessing
- Extracted input features and output labels  
- Split the dataset using `train_test_split()`  
- Scaled numerical values using `StandardScaler()` for consistent model performance

### 4️⃣ Model Training
Trained multiple models:
- **Logistic Regression** — Baseline classifier  
- **Support Vector Classifier (SVC)** — Captures non-linear relationships  
- **XGBoost Classifier** — High-performance gradient boosting

### 5️⃣ Model Evaluation
Evaluated using accuracy, confusion matrix, and classification reports.

### 6️⃣ Visualization
Compared **actual vs predicted** stock prices using Matplotlib:
```python
plt.figure(figsize=(10,6))
plt.plot(y_test.values, label='Actual')
plt.plot(xgb_pred, label='Predicted (XGBoost)')
plt.title('Actual vs Predicted Tesla Stock Prices')
plt.xlabel('Samples')
plt.ylabel('Price')
plt.legend()
plt.show()
```

---

## 📈 Results
- **XGBoost** delivered the best performance with strong predictive accuracy.  
- Visual plots clearly show close alignment between actual and predicted stock prices.

---

## 💡 Key Learnings
- Preprocessing and scaling play a vital role in model performance.  
- Ensemble methods like **XGBoost** are powerful for financial data.  
- Data visualization is crucial to communicate insights effectively.

---

## 👨‍💻 About Me
I’m **Shubham Pathak**, a **Computer Science student** with hands-on experience in **Python, Machine Learning, and Data Analytics**.  
I built this project to explore the intersection of **AI and finance**, applying ML techniques to real-world stock prediction.

---

## 📬 Contact
📧 **Email:** shubham.pathak@example.com  
💼 **LinkedIn:** [linkedin.com/in/shubhampathak](#)  
🐙 **GitHub:** [github.com/shubhampathak](#)

---

## 🎯 Recruiter Note
This project demonstrates:
- End-to-end ML workflow (EDA → Model → Evaluation → Visualization)  
- Solid Python and Data Science fundamentals  
- The ability to build and present a **production-like data project**  

If you're looking for a **motivated, technically skilled, and analytical candidate** for a data or AI-focused role —  
**I’d love to bring these skills to your team!**
