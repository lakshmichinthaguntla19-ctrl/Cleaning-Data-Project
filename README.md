# Cleaning Data Project – New York City Airbnb Open Data

## Project Overview

This project focuses on data cleaning using the New York City Airbnb Open Data dataset. Data cleaning is an essential step in data analysis that improves data quality by handling missing values, removing duplicates, standardizing data, and identifying potential outliers.

## Objective

The main objective of this project is to prepare a clean and reliable dataset for further analysis by ensuring data integrity, consistency, and accuracy.

## Dataset

Dataset: New York City Airbnb Open Data

The dataset contains information about Airbnb listings in New York City, including host details, room types, prices, availability, reviews, and neighborhood information.

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

## Data Cleaning Steps Performed

### 1. Data Loading

* Loaded the Airbnb dataset using Pandas.
* Examined the structure and data types of the dataset.

### 2. Missing Value Handling

* Filled missing values in the `name` column with "Unknown".
* Filled missing values in the `host_name` column with "Unknown".
* Filled missing values in the `reviews_per_month` column with 0.
* Filled missing values in the `last_review` column with "No Review".

### 3. Duplicate Removal

* Checked for duplicate records.
* No duplicate records were found in the dataset.

### 4. Data Standardization

* Removed unnecessary leading and trailing spaces from text columns.
* Ensured consistent formatting of categorical data.

### 5. Outlier Detection

* Visualized the `price` column using a boxplot.
* Identified the presence of extreme price values for further investigation.

### 6. Cleaned Dataset Creation

* Saved the cleaned dataset as `AB_NYC_2019_Cleaned.csv`.

## Results

* Successfully handled missing values.
* Verified data consistency and integrity.
* Standardized text fields.
* Checked for duplicates and outliers.
* Generated a cleaned dataset ready for analysis.

## Conclusion

Data cleaning significantly improves dataset quality and reliability. The cleaned Airbnb dataset can now be used for exploratory data analysis, visualization, and machine learning tasks with greater confidence.

