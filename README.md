# 📦 Supply Chain Performance Dashboard

## 📖 About the Project

Supply chains generate a large amount of data every day, but raw data alone cannot help businesses make decisions. It needs to be cleaned, analyzed, and presented in a meaningful way.

In this project, I worked with a real-world supply chain dataset containing over **10,000 shipment records**. I followed the complete data analytics process, starting with data cleaning in Python, performing exploratory data analysis (EDA), creating new features, and finally building an interactive Power BI dashboard.

The dashboard provides a quick overview of shipment performance, delivery trends, freight costs, vendor performance, and key business insights.

# 🎯 Project Objectives

- Clean and prepare the dataset for analysis.
- Explore shipment and logistics data.
- Identify trends and patterns using Python.
- Create meaningful business metrics.
- Build a professional Power BI dashboard.
- Present insights in a clear and easy-to-understand format.

# 🛠️ Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Power BI
- DAX
- GitHub

# 📂 Dataset Overview

The dataset contains more than **10,000 supply chain records** with information related to:

- Countries
- Vendors
- Products
- Shipment Modes
- Delivery Dates
- Freight Costs
- Line Item Values
- Manufacturing Sites

# 🧹 Data Cleaning

Before starting the analysis, I explored the dataset to understand its structure and identify potential data quality issues.

The following preprocessing steps were completed:

- Inspected dataset structure and column information.
- Checked missing values across all columns.
- Converted delivery-related date columns into proper date format.
- Converted **Weight (Kilograms)** and **Freight Cost (USD)** into numeric values.
- Verified missing values after each cleaning step.
- Prepared the dataset for analysis without removing useful business information.

# ⚙️ Feature Engineering

To make the analysis more meaningful, I created additional columns.

### Delivery Delay

Calculated the difference between the actual delivery date and the scheduled delivery date to measure delivery performance.

During analysis, I found that many values were negative, which indicates that shipments were delivered earlier than scheduled rather than being delayed.

### Delivery Year

Extracted the delivery year to analyze shipment trends over time.

# 📊 Exploratory Data Analysis (EDA)

After cleaning the data, I explored different parts of the dataset to better understand supply chain performance.

### Shipment Analysis

- Total shipments
- Country-wise shipment distribution
- Shipment mode distribution

### Delivery Analysis

- Average delivery delay
- Early vs delayed deliveries
- Delivery trends over time

### Cost Analysis

- Total freight cost
- Total line item value
- Vendor-wise shipment value

### Business Analysis

- Top countries by shipment volume
- Top vendors by shipment value
- Overall supply chain performance

# 📈 Power BI Dashboard

After completing the analysis in Python, I created an interactive dashboard in Power BI using a clean emerald-themed design.

## KPI Cards

- Total Shipments
- Total Freight Cost
- Average Delivery Delay
- Total Line Item Value

## Dashboard Visuals

- 📊 Country vs Total Shipments
- 🥧 Shipment Mode Distribution
- 📈 Delivery Trend Over Time
- 📉 Top 5 Vendors by Line Item Value
- 📌 Key Insights Panel

The dashboard was designed to present the most important information within a few seconds while keeping the layout clean, consistent, and easy to understand.

# 💡 Key Insights

- South Africa recorded the highest shipment volume.
- Air was the most frequently used shipment mode.
- Shipments were delivered **approximately 6 days earlier** than the scheduled delivery date on average.
- Freight costs remained low compared to the overall shipment value, indicating efficient transportation spending.

# 🚀 Skills Demonstrated

This project helped strengthen my practical skills in:

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Data Visualization
- Power BI Dashboard Design
- DAX Measures
- Business Insight Generation

# 📚 What I Learned

This project gave me hands-on experience with the complete data analytics workflow. I learned how to clean and prepare real-world data, work with missing values and different data types, create new features for analysis, perform exploratory data analysis, build DAX measures, and design a professional dashboard that communicates business insights clearly.

It also improved my understanding of how data can be transformed into meaningful information to support business decisions.

## Author

**Sania Mubeen**

LogicStack Data Analysis Internship
