# Online Retail Data Visualization & Business Insights

A data analytics and visualization project developed as part of the **CodeAlpha Data Analytics Internship – Task 3**.

This project explores an online retail dataset using Python and Tableau to identify sales trends, understand customer and product performance, and uncover meaningful business insights through visual analytics.

---

## 1. Project Overview

The objective of this project is to transform raw online retail transaction data into meaningful visualizations that help understand business performance.

The project combines Python-based exploratory analysis and visualization with interactive Tableau dashboards.

The analysis focuses on:

- Monthly revenue trends.
- Sales performance across weekdays and hours.
- Revenue distribution across countries.
- Top-performing products.
- High-value customers.
- Product quantity distribution.

## 2. Dataset Description

**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Original file:** `Online Retail.xlsx`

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

**Dataset statistics:**

- Original records: 541,909
- Attributes: 8
- Date range: December 2010 – December 2011
- Countries: Multiple international markets

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Static visualizations |
| Seaborn | Statistical visualizations |
| Plotly | Interactive visualizations |
| Jupyter Notebook | Analysis environment |
| Tableau Public | Interactive dashboards |
| Git & GitHub | Version control and project hosting |

## 4. Data Cleaning and Preparation

The original dataset was examined to identify missing values, duplicate records, cancellations and invalid transactions.

The Python workflow included:

1. Loading the Excel dataset using Pandas.
2. Inspecting dataset dimensions and column data types.
3. Identifying and removing 5,268 exact duplicate records.
4. Identifying cancelled transactions using invoice numbers beginning with `C`.
5. Identifying transactions with zero or negative quantities.
6. Identifying transactions with zero or negative unit prices.
7. Creating a working dataset for valid sales analysis.
8. Creating a customer-specific dataset by excluding records with missing Customer IDs.

A new calculated column was created:

**Revenue = Quantity × UnitPrice**

Additional date-based attributes were derived for monthly, weekday and hourly analysis.

Missing Customer IDs were retained for general sales analysis but excluded from customer-specific analysis.

## 5. Python Visualizations

The following visualizations were developed using Python.

| No. | Visualization | Purpose |
|---|---|---|
| 01 | Monthly Revenue Trend | Understand monthly revenue changes |
| 02 | Revenue by Weekday | Compare sales across weekdays |
| 03 | Hourly Sales Pattern | Identify peak sales hours |
| 04 | Top 10 Countries by Revenue | Identify major revenue-generating countries |
| 05 | Top 10 Countries Excluding UK | Examine international market performance |
| 06 | Top 10 Products by Revenue | Identify best-performing products |
| 07 | Top 10 Customers by Revenue | Identify high-value customers |
| 08 | Quantity Distribution | Understand purchase quantity patterns |
| 09 | Interactive Monthly Revenue | Explore monthly revenue interactively |
| 10 | Global Revenue Distribution | Visualize international revenue distribution |

Static charts were exported as PNG images, while interactive visualizations were saved as HTML files.

## 6. Tableau Dashboards

Three dashboards were developed using Tableau Public.

### Dashboard 1 – Monthly Revenue Dashboard

Focuses on monthly revenue performance and provides a view of how revenue changes over time.

### Dashboard 2 – Country Revenue Dashboard

Compares revenue across countries, including:
- Top 10 countries overall.
- Top 10 international countries excluding the UK.

### Dashboard 3 – Sales Performance Dashboard

Combines four visualizations:

- Top 10 Products by Revenue.
- Top 10 Customers by Revenue.
- Revenue by Weekday.
- Hourly Sales Pattern.

The dashboards use calculated revenue fields and a valid-sale filter to exclude cancelled transactions and invalid quantity or price records.

**Note:** The Python workflow additionally removes exact duplicate records. Tableau uses the original Excel source with the valid-sale filter, so some revenue totals may differ slightly between the two tools.

## 7. Key Business Insights

The analysis revealed several interesting patterns:

**Monthly Revenue**
- November 2011 recorded the highest monthly revenue, approximately £1.50 million.
- December 2011 contains only records through December 9, so it represents a partial month.

**Country Performance**
- The United Kingdom contributes the largest share of overall revenue.
- The Netherlands and EIRE are among the leading international markets.

**Weekday Performance**
- Thursday recorded the highest revenue among weekdays.
- Saturday had no recorded sales activity in the dataset.

**Hourly Sales**
- Sales activity is concentrated primarily between 9 AM and 5 PM.
- Revenue peaked around 12 PM.

**Product Performance**
- Regency Cakestand 3 Tier was the highest-revenue product in the Python product analysis.
- Several decorative and household products also contributed significantly to revenue.

**Customer Performance**
- Customer revenue varies considerably, with a small number of high-value customers contributing substantial revenue.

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
└── README.md
└── .gitignore
```

The outputs folder also contains the interactive HTML visualizations and their preview images.

## 9. How to Run the Project

### Prerequisites

- Python installed.
- Visual Studio Code or another Jupyter-compatible environment.
- Required Python libraries.

### Step 1 – Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### Step 2 – Navigate to the project

```bash
cd CodeAlpha_DataVisualization
```

### Step 3 – Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### Step 4 – Install dependencies

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl jupyter ipykernel
```

### Step 5 – Open the notebook

```bash
jupyter notebook
```

Open:

`notebooks/online_retail_visualization.ipynb`

Run the notebook cells sequentially to reproduce the analysis and visualizations.

**Note:** Place the original dataset in the `data/` directory before running the notebook.

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Identifying sales and customer trends.
- Creating static and interactive visualizations.
- Developing multi-chart Tableau dashboards.
- Communicating analytical findings through data storytelling.
- Organizing and managing a data analytics project using Git and GitHub.

## 11. Acknowledgements

- **CodeAlpha** – Data Analytics Internship.
- **UCI Machine Learning Repository** – Online Retail Dataset.
- **Python, Pandas, Matplotlib, Seaborn and Plotly** – Data analysis and visualization tools.
- **Tableau Public** – Interactive dashboard development.

---

**Project:** CodeAlpha Data Analytics Internship – Task 3  
**Domain:** Data Analytics & Visualization  
**Tools:** Python, Tableau, Jupyter Notebook  
**Repository:** CodeAlpha_DataVisualization