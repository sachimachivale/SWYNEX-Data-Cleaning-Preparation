# 🍔 Food Delivery Data Cleaning & Preparation

### SWYNEX Internship – Task 1

## 📌 Project Overview

This project focuses on cleaning and preparing a Food Delivery dataset using Python. The main objective is to identify and handle missing values, check duplicate records, and prepare a clean dataset for further analysis.

## 🎯 Project Objectives

- Identify missing values in the dataset.
- Check for duplicate records.
- Analyze dataset structure and data types.
- Handle missing and inconsistent values.
- Verify the quality of the cleaned dataset.
- Export the cleaned dataset into CSV format.

## 📊 Dataset Information

| Description | Details |
|---|---|
| Dataset Name | Food Delivery Times |
| Total Records | 1,000 |
| Total Columns | 9 |
| File Format | CSV |

### Dataset Columns

1. Order_ID
2. Distance_km
3. Weather
4. Traffic_Level
5. Time_of_Day
6. Vehicle_Type
7. Preparation_Time_min
8. Courier_Experience_yrs
9. Delivery_Time_min

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Google Colab / Jupyter Notebook

## 🧹 Data Cleaning Process

**1. Data Loading**
- Imported the dataset using Pandas.
- Displayed the first five records.

**2. Data Inspection**
- Checked dataset shape, column names and data types.
- Used descriptive statistics to understand the dataset.

**3. Missing Value Detection**
- Identified missing values in four columns:
  - Weather: 30
  - Traffic_Level: 30
  - Time_of_Day: 30
  - Courier_Experience_yrs: 30

**4. Handling Missing Values**
- Filled missing values in Weather using Mode (Clear).
- Filled missing values in Traffic_Level using Mode (Medium).
- Filled missing values in Time_of_Day using Mode (Morning).
- Filled missing values in Courier_Experience_yrs using Median (5.0).

**5. Duplicate Checking**
- Checked duplicate records.
- No duplicate records were found.

**6. Data Verification**
- Verified missing values after cleaning.
- Confirmed that all columns contain zero missing values.
- Checked the cleaned dataset shape.

**7. Exporting Cleaned Data**
- Exported the cleaned dataset as `Food_Delivery_Cleaned.csv`.

## ✅ Final Results

- Successfully handled all identified missing values.
- No duplicate records were found.
- All missing values were resolved.
- Retained 1,000 records and 9 columns.
- Generated a cleaned CSV dataset ready for further analysis.

## 📁 Project Files

- `Food_Delivery_Data_Cleaning (1).ipynb` – Python notebook containing the data cleaning process.
- `Food_Delivery_Times.csv` – Original dataset.
- `Food_Delivery_Cleaned.csv` – Cleaned dataset.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:
- Data inspection and exploration.
- Handling missing values using Pandas.
- Checking duplicate records.
- Understanding dataset quality.
- Exporting cleaned datasets.

---

**Project completed as part of the SWYNEX Internship.**

