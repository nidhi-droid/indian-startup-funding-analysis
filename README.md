# 📊 Indian Startup Funding Analysis (2015–2019)

An end-to-end Data Analytics and Business Intelligence project that explores Indian startup funding trends between 2015 and 2019 using Python, Pandas, Jupyter Notebook, and Power BI.

The project analyzes **3,035 startup funding deals** to understand investment patterns, funding distribution, industry trends, investor activity, and geographical growth across India's startup ecosystem.

---

## 🎯 Project Overview

India's startup ecosystem experienced significant growth between 2015 and 2019. However, funding patterns varied across industries, cities, investors, and years.

This project aims to analyze historical startup funding data and extract meaningful business insights that can help understand:

- How startup funding changed over the years.
- Which cities attracted the highest number of investments.
- Which industries received the maximum funding.
- Which investors were most active.
- How funding stages were distributed.
- How investment activity evolved over time.

---

## 🎯 Project Objectives

- Analyze historical Indian startup funding data.
- Clean and preprocess raw datasets.
- Identify trends and patterns using Exploratory Data Analysis (EDA).
- Analyze funding distribution across cities and industries.
- Identify major investors and funding stages.
- Build an interactive Power BI dashboard.
- Present business insights through data visualization.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Jupyter Notebook | Exploratory Data Analysis |
| Microsoft Excel | Initial data inspection and preprocessing |
| Power BI | Interactive dashboard development |
| DAX | Measures and business calculations |
| CSV | Dataset storage |

---

## 📂 Project Structure

```text
indian-startup-funding-analysis/
│
├── assets/
│   ├── Page1_Overview.png
│   └── Page4_Trends.png
│
├── data/
│   ├── startup_funding_raw.csv
│   ├── startup_funding_cleaned.csv
│   └── startup_funding_final.csv
│
├── docs/
│   └── data_model.png
│
├── notebook/
│   └── EDA_Indian_Startup_Funding.ipynb
│
├── powerbi/
│   └── Indian_Startup_Funding_Dashboard.pbix
│
└── README.md
```

---

## 📦 Dataset Description

**Dataset:** Indian Startup Funding

**Source:** [Kaggle – Indian Startup Funding Dataset](https://www.kaggle.com/datasets/sudalairajkumar/indian-startup-funding)

- Original records: 3,035
- Original columns: 11
- Time period: 2015–2019
- Data includes startup names, funding dates, industries, locations, investors, and funding amounts.

The dataset contains historical investment information collected from startup-related news and funding sources.

---

## 🧹 Data Cleaning and Preprocessing

Data preprocessing was performed to improve data quality and consistency.

### 1. Initial Data Cleaning

- Standardized column names using snake_case.
- Handled inconsistent and missing values.
- Standardized city names.
- Cleaned inconsistent location entries.
- Prepared categorical columns for analysis.

### 2. Python Data Cleaning

Using Python and Pandas:

- Standardized industry categories.
- Handled duplicate startup names.
- Converted funding dates into datetime format.
- Extracted year, month, and quarter.
- Converted funding amount values into numeric format.
- Handled missing values in categorical and numerical columns.
- Removed irrelevant columns where appropriate.

### 3. Dataset Versions

| File | Description |
|---|---|
| startup_funding_raw.csv | Original dataset |
| startup_funding_cleaned.csv | Preprocessed dataset |
| startup_funding_final.csv | Final dataset prepared for analysis |

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using Python and Pandas to understand the dataset and identify meaningful patterns.

Key analysis areas include:

- Year-wise startup funding distribution.
- Industry-wise funding activity.
- City-wise startup distribution.
- Investor participation.
- Funding stage analysis.
- Funding amount distribution.
- Missing value analysis.
- Startup funding trends over time.

---

## 🔍 Key Business Insights

The analysis highlights several interesting findings:

| Business Metric | Finding |
|---|---|
| Peak Deal Year | 2016 – 992 deals |
| Peak Capital Year | 2017 |
| Dominant Startup City | Bengaluru |
| Top Industry | Consumer Internet |
| Most Active Individual Investor | Ratan Tata |
| Major Funding Stage | Seed Funding |
| Total Funding Deals | 3,035 |

### Important Observations

- 2016 recorded the highest number of funding deals.
- 2017 witnessed a significant increase in capital deployed despite fewer deals.
- Bengaluru emerged as a major startup funding hub.
- Consumer Internet accounted for a substantial share of funding activity.
- Seed funding represented a major portion of investment deals.

These observations help understand the changing dynamics of India's startup ecosystem.

---

## 📈 Power BI Dashboard

An interactive Power BI dashboard was developed to present startup funding insights through visualizations and KPIs.

### Dashboard Preview

![Overview Dashboard](assets/Page1_Overview.png)

![Trends Dashboard](assets/Page4_Trends.png)

### Dashboard Analysis Areas

**1. Overview**
- Total funding deals.
- Total funding amount.
- Average deal size.
- Top startup city.
- Leading industry.

**2. Geography**
- City-wise startup funding distribution.
- Comparison of major startup hubs.
- Geographical investment patterns.

**3. Investors**
- Investor activity.
- Funding distribution across investors.
- Funding stage analysis.

**4. Trends**
- Year-wise funding trends.
- Industry-wise investment movement.
- Monthly funding activity.
- Deal volume versus capital deployed.

---

## 🏗️ Data Modelling – Star Schema

A star schema data model is used to organize funding information into fact and dimension tables.

![Data Model](docs/data_model.png)

### Why Star Schema?

- Separates transactional information from descriptive attributes.
- Simplifies relationships between tables.
- Improves analytical query organization.
- Makes reporting and DAX calculations easier to manage.

The fact table stores funding-related measures, while dimension tables provide descriptive information such as startup, investor, date, and industry.

---

## 📐 DAX and Business Calculations

DAX measures are used in Power BI to calculate important business metrics.

Examples include:

- Total Funding Deals.
- Total Funding Amount.
- Average Deal Size.
- Year-over-Year Growth.
- Top Performing City.
- Top Industry.

These calculations help create dynamic KPIs and interactive visualizations.

---

## 🚀 How to Run the Project

### Prerequisites

Install the following tools:

- Python 3.x
- Jupyter Notebook
- Microsoft Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone https://github.com/nidhi-droid/indian-startup-funding-analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd indian-startup-funding-analysis
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebook/EDA_Indian_Startup_Funding.ipynb
```

Run the notebook cells sequentially to explore the data cleaning and analysis workflow.

### Step 5: Open Power BI Dashboard

Navigate to the `power