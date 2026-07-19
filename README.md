# 🛍️ Retail Sales Data Analysis (EDA)

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-blue?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

---

# 📖 Project Overview

This project presents a comprehensive **Exploratory Data Analysis (EDA)** of a retail sales dataset using **Python** and industry-standard data analysis libraries.

The objective is to transform raw transactional data into meaningful business insights by identifying customer purchasing behavior, sales trends, demographic patterns, and product performance.

The analysis follows a structured data analytics workflow including data inspection, cleaning, feature engineering, statistical analysis, visualization, and business recommendations.

---

# 🎯 Project Objectives

- Perform data cleaning and preprocessing
- Explore customer demographics
- Analyze monthly and quarterly sales trends
- Evaluate product category performance
- Identify relationships between numerical variables
- Generate actionable business recommendations
- Present findings using professional visualizations

---

# 📂 Dataset Information

The dataset contains retail transaction records with customer and sales information.

### Dataset Columns

| Column | Description |
|---------|-------------|
| Transaction ID | Unique transaction identifier |
| Date | Purchase date |
| Customer ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Purchased product category |
| Quantity | Number of units purchased |
| Price per Unit | Price of one unit |
| Total Amount | Total purchase amount |

---
## 📈 Monthly Sales Trend

The chart below illustrates the monthly sales performance throughout the year, helping identify seasonal demand patterns and peak business periods.
<p align="center">
    <img src="images/monthly%20sales%20.png" alt="Monthly Sales" width="850">
</p>

**Key Insight:** Monthly sales exhibit noticeable fluctuations, highlighting periods of higher customer demand that can inform inventory planning and marketing strategies.

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 📁 Project Structure

```
Retail-Sales-EDA/
│
├── data/
│   └── Retail Sales Dataset.csv
│
├── notebooks/
│   └── Retail_Sales_EDA.ipynb
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

---

# 📊 Exploratory Data Analysis Workflow

## 1️⃣ Data Inspection

- Dataset Overview
- Shape
- Data Types
- Missing Values
- Duplicate Records

---

## 2️⃣ Data Cleaning

- Removed duplicate records
- Handled missing values
- Converted Date column to datetime format
- Validated numerical columns

---

## 3️⃣ Feature Engineering

Created several new features including:

- Year
- Month
- Month Name
- Quarter
- Week
- Day
- Day Name
- Customer Age Groups

---

## 4️⃣ Descriptive Statistics

Calculated:

- Mean
- Median
- Mode
- Standard Deviation

for all numerical variables.

---

## 5️⃣ Time Series Analysis

Visualizations include:

- Monthly Sales Trend
- Quarterly Sales Trend

Purpose:

- Identify seasonal demand
- Detect business growth patterns

---

## 6️⃣ Customer Analysis

Performed analysis on:

- Gender Distribution
- Customer Age Distribution
- Customer Age Groups

Purpose:

- Understand customer demographics
- Identify target customer segments

---

## 7️⃣ Product Analysis

Analysis includes:

- Revenue by Product Category
- Quantity Sold
- Sales Distribution

Purpose:

- Identify top-performing product categories
- Support inventory planning

---

## 8️⃣ Correlation Analysis

Generated a correlation heatmap to identify relationships between numerical variables.

---

## 9️⃣ Advanced Visualization

Created an additional business-focused visualization showing:

- Sales by Product Category across Days of the Week

This provides deeper operational insights beyond standard EDA.

---

# 📈 Key Insights

Some important findings include:

- Customer purchasing behavior varies across age groups.
- Certain product categories generate significantly higher revenue.
- Sales fluctuate across different months and quarters.
- Quantity purchased has a strong influence on total sales revenue.
- Customer demographics provide opportunities for targeted marketing campaigns.

---

# 💼 Business Recommendations

Based on the analysis, the following recommendations are proposed:

### 1. Optimize Inventory

Increase inventory for high-performing product categories before peak demand periods.

---

### 2. Target Marketing Campaigns

Focus advertising efforts on the dominant customer age groups and purchasing demographics.

---

### 3. Improve Low Performing Categories

Introduce promotions and bundle offers for categories with lower sales.

---

### 4. Seasonal Planning

Prepare inventory and marketing campaigns based on historical monthly and quarterly sales trends.

---

### 5. Data-Driven Decision Making

Continuously monitor sales performance using dashboards to improve forecasting accuracy.

---

# 📷 Sample Visualizations

The notebook contains professional visualizations including:

- Monthly Sales Trend
- Quarterly Sales Trend
- Customer Age Distribution
- Gender Distribution
- Revenue by Product Category
- Correlation Heatmap
- Sales Heatmap
- Product Performance Charts

---

# 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/Retail-Sales-EDA.git
```

Move into the project directory

```bash
cd Retail-Sales-EDA
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Retail_Sales_EDA.ipynb
```

Run all cells.

---

# 📌 Future Improvements

- Interactive Dashboard using Plotly
- Power BI Dashboard
- Customer Segmentation using Machine Learning
- Sales Forecasting
- Customer Lifetime Value Prediction
- Recommendation System

---

# 🎓 Learning Outcomes

This project demonstrates practical skills in:

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis
- Feature Engineering
- Statistical Analysis
- Business Intelligence
- Data Visualization
- Business Recommendation Writing

---

# 📄 License

This project is intended for educational and portfolio purposes.

---

# 👨‍💻 Author

**Roman Hussain**

**AI & Machine Learning Enthusiast**

- Python
- Data Analysis
- Machine Learning
- Data Science
- AI Engineering

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!