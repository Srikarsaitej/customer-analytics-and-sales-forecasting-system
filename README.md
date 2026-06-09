# 📊 Customer Analytics and Sales Forecasting System

<div align="center">

### 🚀 End-to-End Data Analytics & Machine Learning Project

Transforming raw sales transactions into actionable business insights using Python, Machine Learning, and Power BI.

</div>

---

# 📌 Project Overview

The Customer Analytics and Sales Forecasting System is an end-to-end data analytics project designed to analyze customer purchasing behavior, identify revenue trends, segment customers using Machine Learning, and provide interactive business intelligence dashboards.

Using a real-world sales dataset containing over 30,000 transactions, this project demonstrates the complete analytics lifecycle from data collection and preprocessing to visualization and business insight generation.

The project helps businesses:

* Understand customer behavior
* Identify high-value customers
* Analyze sales performance
* Discover revenue trends
* Support data-driven decision making
* Improve customer targeting strategies

---

# 🎯 Business Objectives

✔ Analyze customer purchasing patterns

✔ Identify top-performing customers and cities

✔ Understand revenue contribution across customer segments

✔ Segment customers using Machine Learning

✔ Monitor business performance through interactive dashboards

✔ Generate actionable business insights

✔ Demonstrate an end-to-end Data Analytics workflow

---

# 🏗️ Project Architecture

Raw Data

⬇

Data Understanding

⬇

Data Cleaning & Preprocessing

⬇

Feature Engineering

⬇

Exploratory Data Analysis

⬇

Customer Segmentation (K-Means)

⬇

Sales Trend Analysis

⬇

Power BI Dashboard Development

⬇

Business Insights & Recommendations

---

# 📂 Project Structure

Customer_Analytics_and_Sales_Forecasting_System

├── data

│   ├── raw

│   │   └── KENT_SALES.xlsx

│   │

│   └── processed

│       ├── cleaned_sales.csv

│       ├── customer_segments.csv

│       ├── monthly_sales.csv

│       ├── top_customers.csv

│       ├── top_products.csv

│       ├── top_cities.csv

│       ├── sales_office_analysis.csv

│       └── bp_type_analysis.csv

│

├── notebooks

│   ├── 01_data_understanding.ipynb

│   ├── 02_data_cleaning_and_feature_engineering.ipynb

│   ├── 03_exploratory_data_analysis.ipynb

│   ├── 04_customer_segmentation.ipynb

│   └── 05_sales_forecasting.ipynb

│

├── powerbi

│   └── Customer_Analytics_Dashboard.pbix

│

├── reports

│   └── Customer_Analytics_Dashboard.pdf

│

├── screenshots

│   ├── dashboard_overview.png

│   └── customer_segmentation.png

│

├── README.md

├── requirements.txt

└── .gitignore

---

# 🗃️ Dataset Information

| Attribute   | Details                    |
| ----------- | -------------------------- |
| Dataset     | KENT Sales Dataset         |
| Domain      | Retail / Consumer Products |
| Records     | 30,000+ Transactions       |
| Time Period | Apr 2024 – Feb 2025        |
| Format      | Excel (.xlsx)              |

### Dataset Features

* Invoice Number
* Invoice Date
* Customer Name
* Product Details
* Quantity Sold
* Revenue
* State
* City
* Sales Office
* Business Partner Type

---

# 🛠️ Technology Stack

## Programming & Analytics

* 🐍 Python
* 🐼 Pandas
* 🔢 NumPy

## Data Visualization

* 📈 Matplotlib
* 📊 Seaborn
* 📉 Plotly

## Machine Learning

* 🤖 Scikit-Learn
* 📌 K-Means Clustering
* 📏 StandardScaler

## Business Intelligence

* 📊 Power BI Desktop

## Development Environment

* 💻 VS Code
* 📓 Jupyter Notebook
* 🌐 GitHub

---

# 🔄 Project Workflow

## 1️⃣ Data Understanding

Performed:

* Dataset exploration
* Data type validation
* Missing value analysis
* Duplicate record checks

---

## 2️⃣ Data Cleaning & Preprocessing

Performed:

* Missing value handling
* Date conversions
* Data standardization
* Data quality validation

Output:

cleaned_sales.csv

---

## 3️⃣ Feature Engineering

Created:

* YEAR
* MONTH
* MONTH_NAME

Generated customer-level metrics such as:

* Revenue
* Orders
* Quantity
* Average Order Value

---

## 4️⃣ Exploratory Data Analysis (EDA)

Performed business analysis on:

* Revenue Trends
* Top Customers
* Top Products
* Top Revenue Cities
* Sales Office Performance
* BP Type Analysis

Generated datasets for dashboard development.

---

## 5️⃣ Customer Segmentation

Applied Machine Learning to classify customers based on purchasing behavior.

### Features Used

* Revenue
* Orders
* Quantity
* Average Order Value

### Algorithm

K-Means Clustering

### Data Scaling

StandardScaler

### Cluster Selection

Elbow Method

### Final Customer Segments

| Segment                | Description                    |
| ---------------------- | ------------------------------ |
| 🔴 Low Value Customers | Low revenue and low engagement |
| 🔵 Regular Customers   | Moderate purchasing activity   |
| 🟢 Loyal Customers     | High order frequency           |
| 🟡 Premium Customers   | Highest revenue contributors   |

---

## 6️⃣ Sales Trend Analysis

Performed:

* Monthly Revenue Aggregation
* Revenue Trend Analysis
* Basic Sales Forecasting
* Forecast Evaluation

Generated:

monthly_sales.csv

---

# 📊 Power BI Dashboard

The project includes an interactive Power BI dashboard consisting of two business-focused pages.

---

## 📈 Executive Overview Dashboard

### KPIs

* Total Revenue
* Total Customers
* Total Products
* Total Orders

### Visualizations

* Monthly Revenue Trend
* Top Revenue Cities
* Top Customers
* Interactive Filters

### Dashboard Preview

![Executive Overview](screenshots/dashboard_overview.png)

---

## 👥 Customer Segmentation Dashboard

### KPIs

* Total Customers
* Average Revenue
* Average Orders
* Average Order Value

### Visualizations

* Customer Distribution by Segment
* Revenue Contribution by Segment
* Average Orders by Segment
* Average Order Value by Segment
* Top Customers Table

### Dashboard Preview

![Customer Segmentation](screenshots/customer_segmentation.png)

---

# 📈 Key Business Insights

### Customer Distribution

* 84.57% of customers belong to the Low Value segment.
* Premium customers represent less than 1% of the customer base.

### Revenue Analysis

* A small group of customers contributes a significant portion of total revenue.
* High-value customers should be prioritized for retention strategies.

### Customer Behavior

* Loyal and Premium customers demonstrate stronger purchasing patterns.
* Segmentation enables targeted marketing and customer engagement.

### Regional Performance

* Revenue concentration is higher in major cities.
* Regional sales strategies can improve overall performance.

---

# 🚀 Future Enhancements

* Streamlit Web Application
* Real-Time Data Integration
* Automated ETL Pipelines
* SQL Data Warehouse Integration
* Customer Lifetime Value Analysis
* Advanced Forecasting Models
* Cloud Deployment

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

* Data Cleaning & Transformation
* Feature Engineering
* Exploratory Data Analysis
* Customer Segmentation
* Machine Learning Implementation
* Business Intelligence Reporting
* Power BI Dashboard Development
* Business Insight Generation
* End-to-End Analytics Project Development

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Srikarsaitej/customer-analytics-and-sales-forecasting-system.git
```

Navigate to project folder:

```bash
cd Customer_Analytics_and_Sales_Forecasting_System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

# 👨‍💻 Author

## Srikar Sai Tej

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning

📧 srikartejdadi@gmail.com

🔗 https://www.linkedin.com/in/srikar-sai/

🔗 https://github.com/Srikarsaitej

---

# ⭐ If you found this project useful, consider giving it a star!
