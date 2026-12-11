# 🛒 Zepto E-commerce SQL Data Analysis Project
This project focuses on analyzing an e-commerce inventory dataset inspired by Zepto using SQL and PostgreSQL.

The objective is to explore product inventory, analyze pricing and discounts, clean raw data, and generate meaningful business insights using SQL queries.

This project demonstrates practical SQL skills and an understanding of how data analysis can support business decision-making in the e-commerce and retail industry.

 📌 Project Overview

> Explore and understand the structure of an e-commerce inventory dataset.
> Identify missing values, duplicate records, and pricing inconsistencies.
> Perform data cleaning and transformation using SQL.
> Analyze product availability, pricing, discounts, and inventory.
> Generate business insights through SQL queries.

🛠️ Tools & Technologies

PostgreSQL
pgAdmin 4
SQL
CSV Dataset

📁 Dataset Overview

The dataset was sourced from [Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv) and was originally scraped from Zepto’s official product listings.

Each row represents a product SKU (Stock Keeping Unit). The dataset contains product information, pricing details, discounts, inventory quantities, and availability status.

🧾 Columns:
- **sku_id:** Unique product identifier 
- **name:** Product name 

- **category:** Product category

- **mrp:** Maximum Retail Price

- **discountPercent:** Discount percentage

- **discountedSellingPrice:** Final selling price

- **availableQuantity:** Units available in inventory

- **weightInGms:** Product weight in grams

- **outOfStock:**  Product availability status

- **quantity:** package quantity

## 🔧 Project Workflow

### 1. Database & Table Creation
We start by creating a SQL table with appropriate data types:
1. Database Creation
Created a PostgreSQL database and table.
Defined appropriate data types and constraints.
Prepared the database for CSV data import.
2. Data Import
Imported the CSV dataset into PostgreSQL using pgAdmin.
Verified successful data loading.

3. Exploratory Data Analysis (EDA)
Calculated the total number of records.
Identified distinct product categories.
Checked for missing values.
Analyzed product availability.
Identified duplicate product names and multiple SKUs.

4. Data Cleaning
Identified records with invalid pricing values.
Removed products with zero MRP or selling price where appropriate.
Converted pricing values from paise to Indian rupees.
Ensured consistency in the dataset.

5. Business Analysis
Performed SQL analysis to answer business-related questions:

📊 Key Business Findings
The analysis helped explore:

1.Product pricing and discount patterns.

2.Inventory availability across categories.

3.Potential inventory value and revenue opportunities.

4.Value-for-money products based on price per gram.

5.Categories offering attractive customer discounts.


```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

### 2. Data Import
- Loaded CSV using pgAdmin's import feature.

 - If you're not able to use the import feature, write this code instead:
```sql
   \copy zepto(category,name,mrp,discountPercent,availableQuantity,
            discountedSellingPrice,weightInGms,outOfStock,quantity)
  FROM 'data/zepto_v2.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```
- Faced encoding issues (UTF-8 error), which were fixed by saving the CSV file using CSV UTF-8 format.


## 👨‍💻 About the Author
Hi, I'm Anubhav Mishra, an aspiring Data Analyst and sportsperson.

I'm passionate about working with data, solving business problems, and developing my analytical skills.

I'm currently building my skills in SQL, Excel, Python, and data visualization while working on practical projects.


