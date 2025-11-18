# Predicting Delivery Delays  
**By: Aniket Doiphode**

This project focuses on predicting shipment delivery delays using machine learning.  
The goal is to help logistics teams identify high-risk orders early, reduce customer dissatisfaction,  
and improve operational efficiency.

---

## 📌 Business Problem
Predicting delivery delays allows the company to:

- Prioritize high-risk shipments  
- Improve customer communication  
- Reduce operational costs  
- Optimize manpower and logistics planning  

---

## 📂 Dataset Overview
Three datasets were used:

### **1. Sales Data**
Contains fields like:  
Product, Month, Supplying Plant Code, Channel, Sales Office ID, Invoice Details, Cities, Quantity, Sales Value.

### **2. IOD (Information on Delivery) Data**
- Invoice_No  
- OBD_No  
- Billing_Date  
- Billing_Amount  
- IOD_Date  
- Delivery_Days  

### **3. OBD (Outbound Delivery) Data**
- OBD_No  
- OBD_Date  
- Goods_Issue_Time  
- Pick_Time  
- Pick_Date  

---

## 🛠 Data Preprocessing & Feature Engineering
Key steps:

- Dropped irrelevant columns (Goods Issue Time, Pick Time, Pick Date).  
- Converted all date fields into proper `datetime` format.  
- Handled missing values using logical imputation rules.  
- Created new features:  
  - **Processing Time** = OBD Date − Invoice Date  
  - **Delivery Time** = IOD Date − OBD Date  
  - **Total Delivery Time** = IOD Date − Invoice Date  
- Defined the target variable:  
  - **1 = Delayed** (Delivery Days > 5)  
  - **0 = On-Time**

---

## 🔍 Exploratory Data Analysis (Key Insights)
- Most shipments are delivered within 5 days.  
- Some products show consistently higher delay rates.  
- Delay percentages vary across sales channels.  
- Processing time impacts the likelihood of delays.  
- Certain plants and sales offices show higher bottlenecks.

---

## 🤖 Model Training
Three machine learning models were trained:

- Logistic Regression  
- Random Forest  
- XGBoost  

Train-test split: **80% training, 20% testing**

---

## 📊 Model Performance

| Model                | Accuracy |
|----------------------|----------|
| Logistic Regression  | 99.46%   |
| Random Forest        | 99.65%   |
| XGBoost              | 99.64%   |

**Random Forest performed the best**, making it suitable for real-time prediction.

---

## 📈 Conclusion
- Random Forest is the best-performing model.  
- Accuracy can be improved using hyperparameter tuning.  
- Additional features like weather, transport mode, and warehouse load can increase reliability.  
- A real-time dashboard can help track and manage delivery delays.

---

## 🙌 Thank You
Feel free to explore the notebooks and datasets in this repository.  
Suggestions and contributions are welcome!

