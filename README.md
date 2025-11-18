Predicting Delivery Delays

By: Aniket Doiphode

This project focuses on predicting shipment delivery delays using data from sales, outbound delivery, and delivery information systems. The goal is to help logistics teams identify high-risk orders early, reduce customer dissatisfaction, and optimize operational planning.

📌 Business Problem

The company wants to reduce delivery delays by identifying orders that are likely to be late.
Predicting delays helps teams:

Prioritize high-risk shipments

Improve communication with customers

Reduce operational costs

Optimize resource allocation across plants and sales offices

📂 Dataset Overview

Three main datasets were used:

1. Sales Data

Includes:

Product

Month

Supplying Plant Code

Channel

Sales Office ID

Invoice Details

Cities

QTY, Sales Value

2. IOD (Information on Delivery) Data

Invoice No

OBD No

Billing Date

Billing Amount

IOD Date

Delivery Days

3. OBD (Outbound Delivery) Data

OBD No

OBD Date

Goods Issue Time

Pick Time

Pick Date

🛠 Data Preprocessing & Feature Engineering

Dropped irrelevant columns like Goods Issue Time, Pick Time, Pick Date.

Converted all date fields to proper datetime format.

Handled missing values:

Imputed Billing Amount using Sales Value with a scaling factor.

Used alternate dates when needed (e.g., replaced missing IOD_Date with OBD_Date).

Created new features:

Processing Time = OBD Date – Invoice Date

Delivery Time = IOD Date – OBD Date

Total Delivery Time = IOD Date – Invoice Date

Target variable:

1 = Delayed (Delivery Days > 5)

0 = On Time

🔍 Exploratory Data Analysis (Key Findings)

Most deliveries are within 5 days.

Some products show consistently higher delays.

Delay rates vary by sales channel.

Processing time and total delivery time strongly influence delays.

Certain supplying plants and sales offices have higher delay trends.

🤖 Model Training

Three models were trained and evaluated:

Logistic Regression

Random Forest

XGBoost

A standard 80/20 train-test split was used.

📊 Model Performance
Model	Accuracy
Logistic Regression	99.46%
Random Forest	99.65%
XGBoost	99.64%

Random Forest performed the best, slightly ahead of XGBoost, and is suitable for real-time prediction scenarios.

📈 Conclusion

Random Forest is the recommended model for predicting delivery delays.

Adding more features like weather, transport mode, and warehouse load could improve accuracy.

A real-time dashboard can help logistics teams monitor and manage delays more effectively.

Future work includes hyperparameter tuning and integrating additional operational data.

🙌 Thank You

Feel free to explore the notebooks and datasets in this repository.
Suggestions and improvements are always welcome.
