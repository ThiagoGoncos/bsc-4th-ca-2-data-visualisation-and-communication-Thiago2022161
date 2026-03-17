# Online Retail Data Visualisation and Interactive Dashboard

## Project Overview

This project was developed as part of the **Data Visualisation and Communication module** at **CCT College Dublin**.

The objective of the project was to analyse the **Online Retail dataset** and create meaningful data visualisations to explore sales patterns, customer behaviour and product performance. The project also focuses on communicating data insights clearly using interactive visualisations.

The analysis was implemented in a **Jupyter Notebook using Python**, combining data cleaning, exploratory data analysis (EDA) and interactive visualisations to better understand the dataset.

---

## Dataset Description

The dataset used in this project is the **Online Retail dataset** from the **UCI Machine Learning Repository**.

It contains transactional data from a UK-based online retailer and includes information such as:

- Invoice number
- Product description
- Quantity purchased
- Unit price
- Customer ID
- Country
- Transaction date

This dataset allows the exploration of customer purchasing behaviour, product popularity and sales trends over time.

---

## Data Cleaning and Preparation

Before performing any analysis, the dataset required several data cleaning steps to ensure accuracy and consistency.

The cleaning process included:

- Handling **missing values**
- Removing **duplicate rows**
- Filtering **invalid or cancelled transactions**
- Removing rows where:
  - Quantity ≤ 0
  - UnitPrice ≤ 0
- Converting data types such as:
  - `InvoiceDate` to datetime format
  - `CustomerID` to a numeric format

New calculated features were also created to support the analysis, including:

- **TotalPrice** (Quantity × UnitPrice)
- Invoice year and month
- Day of the week
- Hour of the transaction

These additional features allowed better analysis of sales behaviour and time-based trends.

---

## Exploratory Data Analysis (EDA)

After cleaning the dataset, exploratory data analysis was performed to identify important patterns and trends.

The analysis included:

- Distribution of order quantities
- Revenue distribution across orders
- Top-selling products by quantity
- Products generating the highest revenue
- Countries with the highest sales (excluding the UK)
- Monthly revenue trends
- Daily revenue patterns
- Relationship between product price and quantity purchased
- Top customers based on total spending

This analysis helped uncover important insights about customer behaviour and product demand.

---

## Interactive Data Visualisation

To improve data exploration and communication, the project includes an **interactive dashboard** built in Jupyter Notebook.

Interactive controls allow users to dynamically explore the dataset.

The dashboard includes:

- Date range filtering
- Country selection
- Minimum order filtering

Multiple charts were created to visualise the data clearly, including:

- Monthly revenue trends
- Daily revenue patterns
- Distribution of total order values
- Top products by quantity sold
- Top customers by revenue
- Scatter plots comparing price and quantity
- Revenue distribution across customer segments
- Heatmaps showing purchase activity by weekday and hour

Interactive widgets allow the visualisations to update automatically when filters are changed.

---

## Technologies Used

The project uses several tools and libraries for data analysis and visualisation.

### Python

Python was used as the main programming language for the data analysis workflow.

### Jupyter Notebook

Jupyter Notebook was used to develop the project, combining code, visualisations and explanations in a single interactive environment.

### Pandas

Pandas was used for:

- Data cleaning
- Data transformation
- Feature creation
- Data aggregation
- Exploratory analysis

### Data Visualisation Libraries

Charts and visualisations were generated using common Python data visualisation libraries to clearly represent patterns in the dataset.

### Ipywidgets

Interactive controls were implemented using **ipywidgets**, allowing users to filter and explore the data dynamically.

---

## Key Insights

The analysis highlights several insights from the dataset:

- A small number of products generate a large portion of total revenue
- Certain countries show strong purchasing behaviour outside the UK
- Customer purchasing patterns vary across time and weekdays
- High-value customers contribute significantly to total sales
- Seasonal and monthly sales trends can be identified

These findings demonstrate how data visualisation can help transform raw transactional data into actionable insights.

---

## Learning Outcomes

This project demonstrates several important data analysis and visualisation concepts:

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Feature engineering
- Data visualisation techniques
- Interactive dashboards
- Communicating insights to stakeholders

These skills are essential for data analysis, business intelligence and data-driven decision making.

---

## Author 

This project was developed by **Thiago Goncalves da Costa** as part of the **Bachelor of Science in Computing and Information Technology** at **CCT College Dublin**.

During my studies, I used the institutional GitHub account associated with my student email:

2022161@student.cct.ie

Since institutional accounts and student emails may be deactivated after graduation, this repository was migrated to my personal GitHub account:

https://github.com/ThiagoGoncos

This ensures long-term preservation of the project, commit history, and academic work completed during the degree program.