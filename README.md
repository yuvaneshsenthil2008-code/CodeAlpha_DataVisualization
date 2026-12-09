# Online Retail Data Visualization & Business Insights

An end-to-end data analytics and visualization project completed as part of the **CodeAlpha Data Analytics Internship – Data Visualization Task**.

This project analyses the Online Retail dataset from the UCI Machine Learning Repository using Python and Tableau. It explores transaction data to understand revenue trends, customer purchasing behaviour, product performance and geographical sales distribution.

The project combines Python-based Exploratory Data Analysis (EDA), static and interactive visualizations, and interactive Tableau dashboards to communicate meaningful business findings.

---

## 1. Project Overview

The project focuses on analysing historical online retail transactions to understand the business's sales performance and identify patterns in customer and product behaviour.

Using Python, the dataset was cleaned, processed and explored to identify important sales trends. The findings were then presented through visualizations and Tableau dashboards.

The analysis covers:

- Monthly revenue trends.
- Revenue distribution across weekdays and hours.
- Country-wise sales performance.
- Top-performing products and customers.
- Product purchase quantity distribution.
- International revenue distribution.

  ---

## Tableau Dashboard Previews

### 1. Monthly Revenue Dashboard

![Monthly Revenue Dashboard](outputs/Tableau%20Dashboards/tableau_01_monthly_revenue_dashboard.png)

### 2. Country Revenue Dashboard

![Country Revenue Dashboard](outputs/Tableau%20Dashboards/tableau_02_country_revenue_dashboard.png)

### 3. Sales Performance Dashboard

![Sales Performance Dashboard](outputs/Tableau%20Dashboards/tableau_03_sales_performance_dashboard.png)

---


## 2. Dataset Description

**Dataset:** Online Retail Dataset  
**Source:** UCI Machine Learning Repository  
**Original File:** `Online Retail.xlsx`

The dataset contains transactional records from a UK-based online retail business.

| Attribute | Description |
|---|---|
| InvoiceNo | Unique invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price per unit (£) |
| CustomerID | Customer identification number |
| Country | Customer's country |

**Dataset Overview:**

- Original records: 541,909
- Attributes: 8
- Date range: December 2010 – December 2011
- Coverage: Multiple international markets

## 3. Technologies and Tools

| Technology | Application |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Static data visualizations |
| Seaborn | Statistical visualizations |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Analysis and development environment |
| Tableau Public | Interactive dashboard development |
| Git & GitHub | Version control and project hosting |

## 4. Data Cleaning and Preparation

Before performing the analysis, the original dataset was inspected and processed to improve data quality and ensure meaningful sales calculations.

The data preparation process included:

- Loading the Excel dataset into Pandas.
- Examining dataset dimensions, column types and missing values.
- Removing 5,268 exact duplicate records.
- Identifying cancelled transactions using invoice numbers beginning with `C`.
- Identifying records containing zero or negative quantities.
- Identifying records containing zero or negative unit prices.
- Creating a cleaned working dataset for valid sales analysis.
- Preparing a separate customer-level dataset by excluding records with missing Customer IDs.

A revenue column was calculated using:

**Revenue = Quantity × UnitPrice**

Additional date-related attributes, including month, weekday and hour, were extracted from `InvoiceDate` to support time-based analysis.

Records with missing Customer IDs were retained for general sales analysis wherever otherwise valid, but excluded from customer-specific analysis.

## 5. Python Analysis and Visualizations

Python was used to perform Exploratory Data Analysis and generate visualizations that highlight different aspects of retail performance.

| No. | Visualization | Analytical Purpose |
|---|---|---|
| 01 | Monthly Revenue Trend | Examine changes in revenue over time |
| 02 | Revenue by Weekday | Compare sales performance across weekdays |
| 03 | Hourly Sales Pattern | Identify peak sales hours |
| 04 | Top 10 Countries by Revenue | Identify major revenue-generating markets |
| 05 | Top 10 Countries Excluding UK | Compare international market performance |
| 06 | Top 10 Products by Revenue | Identify products contributing the most revenue |
| 07 | Top 10 Customers by Revenue | Examine high-value customer contributions |
| 08 | Quantity Distribution | Understand product purchase quantity patterns |
| 09 | Interactive Monthly Revenue | Explore revenue trends interactively |
| 10 | Global Revenue Distribution | Examine geographical revenue distribution |

Static visualizations were exported as PNG files, while interactive Plotly visualizations were saved as HTML files.

## 6. Tableau Dashboards

Three interactive dashboards were developed using Tableau Public to present the analysis in a more accessible and consolidated format.

### Dashboard 1 – Monthly Revenue Dashboard

Presents monthly revenue performance and highlights changes in sales over the analysis period.

### Dashboard 2 – Country Revenue Dashboard

Explores geographical sales performance through:

- Top 10 countries by revenue, including the UK.
- Top 10 international countries by revenue, excluding the UK.

### Dashboard 3 – Sales Performance Dashboard

Combines four visualizations to provide an overview of product, customer and time-based sales performance:

- Top 10 Products by Revenue.
- Top 10 Customers by Revenue.
- Revenue by Weekday.
- Hourly Sales Pattern.

The Tableau dashboards use calculated revenue fields and filters to exclude cancelled transactions and records with invalid quantities or prices.

**Data consistency note:** Python removes 5,268 exact duplicate records during preprocessing, whereas Tableau uses the original Excel dataset with valid-sale filters. Therefore, revenue totals may differ slightly between the two platforms.

## 7. Key Business Insights

The analysis revealed several patterns in the retail business:

### Monthly Revenue

- November 2011 recorded the highest monthly revenue, at approximately £1.50 million.
- December 2011 contains records only through December 9, making it a partial month rather than a complete monthly comparison.

### Country Performance

- The United Kingdom generated the largest share of overall revenue.
- The Netherlands and EIRE were among the leading international markets.

### Weekday Performance

- Thursday recorded the highest revenue among the weekdays.
- No sales activity was recorded on Saturdays in the dataset.

### Hourly Sales

- Sales activity was concentrated primarily between 9 AM and 5 PM.
- Revenue peaked around 12 PM.

### Product Performance

- Regency Cakestand 3 Tier was the highest-revenue product in the Python product analysis.
- Decorative and household products accounted for significant contributions to revenue.

### Customer Performance

- Customer revenue varied considerably.
- A relatively small group of high-value customers contributed substantial revenue.

## 8. Project Structure

```text
CodeAlpha_DataVisualization/
│
├── data/
│   └── Online Retail.xlsx
│
├── notebooks/
│   └── online_retail_visualization.ipynb
│
├── outputs/
│   ├── Python Visualizations/
│   │   ├── 01_monthly_revenue_trend.png
│   │   ├── 02_revenue_by_weekday.png
│   │   ├── 03_hourly_sales_pattern.png
│   │   ├── 04_top_10_countries_excluding_uk.png
│   │   ├── 04_top_10_countries_revenue.png
│   │   ├── 05_top_10_products_revenue.png
│   │   ├── 06_top_10_customers_revenue.png
│   │   ├── 07_quantity_distribution.png
│   │   ├── 08_interactive_monthly_revenue.html
│   │   ├── 08_monthly_revenue_preview.png
│   │   ├── 09_interactive_global_revenue_choropleth_preview.png
│   │   └── 09_interactive_global_revenue_choropleth.html
│   │
│   └── Tableau Dashboards/
│       ├── tableau_01_monthly_revenue_dashboard.png
│       ├── tableau_02_country_revenue_dashboard.png
│       └── tableau_03_sales_performance_dashboard.png
│
├── tableau/
│   ├── CodeAlpha_DataVisualization.twb
│   └── CodeAlpha_DataVisualization.twbx
│
├── README.md
└── .gitignore
```

The `outputs` directory contains exported Python visualizations, interactive HTML charts and Tableau dashboard preview images.

## 9. Running the Project

The analysis can be reproduced locally using the Jupyter Notebook.

### Prerequisites

- Python
- Jupyter Notebook
- Required Python libraries

### Clone the repository

```bash
git clone https://github.com/yuvaneshsenthil2008-code/CodeAlpha_DataVisualization.git
```

### Navigate to the project directory

```bash
cd CodeAlpha_DataVisualization
```

### Create and activate a virtual environment

For Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl jupyter ipykernel
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/online_retail_visualization.ipynb` and execute the cells sequentially.

**Dataset requirement:** Download the original Online Retail dataset from the UCI Machine Learning Repository and place `Online Retail.xlsx` inside the `data/` directory before running the notebook.

## 10. Learning Outcomes

This project provided practical experience in:

- Cleaning and preprocessing real-world transactional data.
- Performing Exploratory Data Analysis using Python.
- Analysing sales, customer and product performance.
- Creating static and interactive data visualizations.
- Developing multi-chart dashboards using Tableau.
- Identifying business patterns and communicating findings through data storytelling.
- Organizing and managing an analytics project using Git and GitHub.

## 11. Acknowledgements

- **CodeAlpha** – Data Analytics Internship.
- **UCI Machine Learning Repository** – Online Retail Dataset.
- **Python Ecosystem** – Pandas, NumPy, Matplotlib, Seaborn and Plotly.
- **Tableau Public** – Interactive dashboard development.

---

**Project:** CodeAlpha Data Analytics Internship –  Data Visualization Task   
**Domain:** Data Analytics & Visualization  
**Tools:** Python, Tableau, Jupyter Notebook  
**Repository:** [CodeAlpha_DataVisualization](https://github.com/yuvaneshsenthil2008-code/CodeAlpha_DataVisualization)
