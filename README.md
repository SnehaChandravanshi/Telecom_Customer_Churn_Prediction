<h1 align="center">📊 Telecom Customer Churn Prediction & Analysis</h1>

<p align="center">
  <strong>An End-to-End Data Science & Business Intelligence Project to Predict and Analyze Customer Churn.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/github/forks/usmanbvp/Telecom-Customer-Churn-Prediction?style=for-the-badge&logo=github&color=blue" alt="Forks">
  <img src="https://img.shields.io/github/stars/usmanbvp/Telecom-Customer-Churn-Prediction?style=for-the-badge&logo=github&color=gold" alt="Stars">
  <img src="https://img.shields.io/github/contributors/usmanbvp/Telecom-Customer-Churn-Prediction?style=for-the-badge&logo=github&color=green" alt="Contributors">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black" alt="Power BI">
</p>

---

## 📝 Project Overview
Customer churn is one of the most critical metrics for telecom companies. Retaining existing customers is significantly more cost-effective than acquiring new ones. 

This project delivers a **dual-value solution**:
1. **Interactive Power BI Dashboard**: Conducts a deep-dive exploratory data analysis (EDA) to uncover the key drivers of customer churn.
2. **Machine Learning Predictor**: A Flask-based web application powered by a pre-trained **Random Forest Classifier** that predicts whether a customer will churn based on their usage behavior.

---

## 📊 Business Intelligence Dashboard (Power BI)
A comprehensive multi-page Power BI report was created using the historical dataset (`churnanalysis.pbix`). Below are the key dashboards and insights derived from the visual reports.

### 1. Executive Churn Summary Dashboard
This page provides a high-level overview of customer distribution, churn rates, and state-level behaviors.

<p align="center">
  <img src="images/pbi_churn_analysis_dashboard.png" alt="Executive Churn Summary Dashboard" width="850">
</p>

#### Key Metrics & Insights:
*   **Total Customers**: 2,666
*   **Retained Customers**: 2,278 (85.45%)
*   **Churned Customers**: 388 (14.55%)
*   **Overall Churn Rate**: **14.55%**
*   **Geographic Analysis**: Churn rates vary heavily by state, with **Texas (TX)** and **New Jersey (NJ)** exhibiting the highest churn rates, both exceeding 20%.
*   **Area Code Analysis**: Customers in Area Code **415** account for **54.0%** of all churned customers, while Area Code **510** accounts for **33.6%**, and Area Code **408** accounts for **12.5%**.
*   **Customer Service Influence**: Churn rate is extremely low (~10%) for customers who make 3 or fewer customer service calls. However, it spikes drastically to **48%** at 4 calls, **60%** at 5-7 calls, and reaches **100% (absolute churn)** for 8 or 9 calls.
    > [!IMPORTANT]
    > **Strategic Threshold**: Customer service calls are the strongest predictor of churn. A proactive retention campaign should trigger automatically once a customer makes their **3rd customer service call**.

---

### 2. Feature Correlation Analysis
To build robust machine learning models, we analyzed attribute correlations to check for multicollinearity.

<p align="center">
  <img src="images/pbi_correlated_attributes.png" alt="Feature Correlation Analysis" width="850">
</p>

#### Key Insights:
*   Perfect positive linear correlations exist between **Usage Minutes** and **Usage Charges**:
    *   *Total Day Minutes* vs. *Total Day Charge*
    *   *Total Eve Minutes* vs. *Total Eve Charge*
    *   *Total Night Minutes* vs. *Total Night Charge*
    *   *Total Intl Minutes* vs. *Total Intl Charge*
*   **Data Science Action**: To prevent overfitting and address multicollinearity, the charge attributes can be dropped during feature selection, as they are redundant linear combinations of the minutes attributes.

---

### 3. Churn vs. Usage Patterns
This dashboard explores how various call metrics and usage patterns relate to customer churn.

<p align="center">
  <img src="images/pbi_churn_rate_by_usage.png" alt="Churn vs Usage Patterns" width="850">
</p>

#### Key Insights:
*   **International Calls**: Churn rate remains low for customers making 1 to 10 international calls. It rises steeply after 12 calls and reaches **100% churn** at 20 calls.
*   **Evening Calls**: Customer churn rate is stable (~15%) across most evening call volumes but spikes to **100%** for users making more than 150 evening calls.
*   **Voicemail Messages**: Customers who receive around 18-20 or 42-45 voicemail messages show minor churn rate spikes, but the total volume of churned customers is heavily concentrated near zero voicemail messages.

---

### 4. Churn by Plan & State Demographics
This page highlights the impact of subscribing to specific service plans.

<p align="center">
  <img src="images/pbi_churn_rate_by_plan_and_state.png" alt="Churn by Plan and State" width="850">
</p>

#### Key Insights:
*   **International Plan**: Customers with an active International Plan have a massive **42.2% churn rate**, compared to only **11.4%** for those without it. 
    > [!WARNING]
    > High international plan churn suggests that international pricing, network quality, or competitive offers are unsatisfying for high-value customers.
*   **Voicemail Plan**: The volume of churned customers (dark blue line) is extremely high for customers with **0 voicemail messages**, indicating that users without a voicemail plan or with low engagement are far more likely to leave the service.
*   **State-level Service Averages**: States like **Arkansas (AR)**, **Georgia (GA)**, and **Colorado (CO)** have the highest average customer service calls (~2.0 per customer), which correlates with their higher churn.

---

### 5. Churn Rate vs. Account Length (Tenure)
We analyzed whether customer tenure (Account Length) plays a role in churn.

<p align="center">
  <img src="images/pbi_churn_rate_by_account_length.png" alt="Churn vs Account Length" width="850">
</p>

#### Key Insights:
*   Churn rate is relatively uniform (averaging ~15%) across most account lengths.
*   Notable spikes of **100% churn** occur at the absolute beginning of tenure (immediate churn) and at specific long-standing tenures (around 190 and 200 months/days), indicating potential contract expiration churn.

---

## 🛠️ Tech Stack
*   **Business Intelligence / EDA**: Power BI Desktop
*   **Programming Language**: Python 3.8+
*   **Machine Learning Libraries**: Scikit-Learn, Pandas, NumPy
*   **Web Framework**: Flask (HTML/CSS Templates)
*   **Deployment**: PythonAnywhere, Heroku

---

## 🗂️ Project Structure
```directory
├── data/                         # Raw & processed datasets
├── images/                       # Project images & Power BI screenshots
│   ├── pbi_churn_analysis_dashboard.png
│   ├── pbi_correlated_attributes.png
│   ├── pbi_churn_rate_by_usage.png
│   ├── pbi_churn_rate_by_plan_and_state.png
│   ├── pbi_churn_rate_by_account_length.png
│   └── ...
├── models/                       # Trained Models, Scalers, & Encoders
│   ├── random_forest_model.pkl
│   ├── label_encoder.pkl
│   └── standard_scaler.pkl
├── notebooks/                    # Jupyter notebooks for model training
├── reports/                      # Power BI Dashboard file (.pbix)
├── static/                       # Static files (CSS, Webpage images)
├── templates/                    # HTML templates for Flask UI
├── app.py                        # Flask Web Application entry point
├── requirements.txt              # Project dependencies
└── README.md                     # Project documentation
```

---

## 🚀 How to Install and Run

### 1. Clone the Repository
```bash
git clone https://github.com/usmanbvp/Telecom-Customer-Churn-Prediction.git
cd Telecom-Customer-Churn-Prediction
```

### 2. Set Up a Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
venv\Scripts\activate      # On Windows
source venv/bin/activate    # On macOS/Linux
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Web Application
```bash
python app.py
```
Open your browser and navigate to `http://127.0.0.1:5000/`.

---

## 💻 Web App Interface & Usage

1. **Dashboard Home**: A user-friendly web page where you can input customer metrics.
2. **Predict Churn**: Submit the customer's attributes (e.g., plan details, usage minutes, customer service calls) to predict whether they will **Churn** or be **Retained**.

<div align="center">
  <img src="images/web_interface.png" alt="Web Interface Input Form" width="45%">&nbsp;&nbsp;
  <img src="images/local_machine_after_prediction.png" alt="Prediction Results" width="45%">
</div>

---

## 🌐 Deployment
This Flask application can be deployed to cloud hosting environments:
*   **PythonAnywhere**: A live demo is deployed at [churnprediction.pythonanywhere.com](https://churnprediction.pythonanywhere.com/)
*   **Heroku / Render / AWS**: Requires a `Procfile` containing `web: gunicorn app:app`.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ✉️ Feedback and Support
For questions, suggestions, or support, please open an issue in this repository or contact **usman.bvp@gmail.com**.

⭐ **If you find this project helpful, please give it a star!**
