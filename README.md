🗄️ E-Commerce Data Cleaning using SQL
📌 Project Overview

This project focuses on cleaning and preprocessing an uncleaned E-commerce dataset using SQL.
The dataset contained missing values, inconsistent formats, null entries, and incorrect data which were cleaned using structured SQL queries to make the data analysis-ready.

🎯 Project Objectives

Identify missing and null values

Clean inconsistent data

Standardize date formats

Handle incorrect numerical values

Prepare structured and reliable dataset for analysis

🛠️ Tools & Technologies

MySQL

SQL (Data Cleaning & Transformation)

CSV Dataset

📁 Dataset Information

Raw Dataset: Ecommerce_uncleanedData.csv

Cleaned Table Name: ecommerce_data

SQL Queries File: sql queries.txt

🗄️ Database Setup
CREATE DATABASE Ecommerce;
USE Ecommerce;
🔍 Initial Data Exploration
SHOW TABLES;
SELECT * FROM ecommerce_data;

Check total null values:

SELECT 
    COUNT(*) AS total_rows,
    SUM(category IS NULL) AS null_category,
    SUM(quantity IS NULL) AS null_quantity,
    SUM(city IS NULL) AS null_city,
    SUM(region IS NULL) AS null_region
FROM ecommerce_data;
🧹 Data Cleaning Process
1️⃣ Identifying Missing Values
SELECT *
FROM ecommerce_data
WHERE category IS NULL
   OR quantity IS NULL
   OR discount_percent IS NULL
   OR city IS NULL
   OR region IS NULL;
2️⃣ Handling Null and Empty Values

Replace NULL city:

UPDATE ecommerce_data
SET city = 'Unknown'
WHERE city IS NULL;

Replace NULL or empty region:

UPDATE ecommerce_data
SET region = 'Unknown'
WHERE region IS NULL OR region = '';

Replace NULL quantity:

UPDATE ecommerce_data
SET quantity = 1
WHERE quantity IS NULL OR quantity = '';

Replace NULL discount:

UPDATE ecommerce_data
SET discount_percent = 0.0
WHERE discount_percent IS NULL OR discount_percent = '';

Replace NULL category:

UPDATE ecommerce_data
SET category = 'Unknown'
WHERE category IS NULL OR category = '';

Replace NULL payment mode:

UPDATE ecommerce_data
SET payment_mode = 'Unknown'
WHERE payment_mode IS NULL OR payment_mode = '';
3️⃣ Fixing Incorrect Data Values

Convert negative price values to positive:

UPDATE ecommerce_data
SET price = ABS(price)
WHERE price < 0;

Standardize payment mode text:

UPDATE ecommerce_data
SET payment_mode = UPPER(payment_mode);
4️⃣ Date Format Standardization

The dataset had multiple date formats such as:

MM-DD-YYYY

DD/MM/YYYY

YYYY/MM/DD

YYYY-MM-DD

Standardized using:

UPDATE ecommerce_data
SET order_date =
CASE
    WHEN order_date LIKE '__-__-____'
        THEN STR_TO_DATE(order_date, '%m-%d-%Y')
    WHEN order_date LIKE '__/__/____'
        THEN STR_TO_DATE(order_date, '%d/%m/%Y')
    WHEN order_date LIKE '____/__/__'
        THEN STR_TO_DATE(order_date, '%Y/%m/%d')
    WHEN order_date LIKE '____-__-__'
        THEN STR_TO_DATE(order_date, '%Y-%m-%d')
    ELSE NULL
END;
✅ Final Data Validation
SELECT DISTINCT product_name FROM ecommerce_data;
SELECT * FROM ecommerce_data;
📊 Key Outcomes

Cleaned missing and inconsistent data

Standardized date and text formats

Improved data accuracy and consistency

Created analysis-ready dataset using SQL only
