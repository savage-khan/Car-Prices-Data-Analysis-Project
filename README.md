# 🚗 Car Prices Data Analysis Project

## 📌 Project Overview

This project performs an exploratory data analysis (EDA) on the **Car Prices Dataset (`car_prices.csv`)** using Python, Pandas, Matplotlib, and Seaborn.

The objective is to understand the factors affecting car prices, identify trends, handle missing values and anomalies, perform statistical analysis, and generate business insights from historical vehicle sales data.

---

# 📂 Dataset Information

The dataset contains information about used car sales including:

| Feature      | Description                       |
| ------------ | --------------------------------- |
| year         | Manufacturing year of the vehicle |
| make         | Car brand/manufacturer            |
| model        | Vehicle model                     |
| trim         | Vehicle trim level                |
| body         | Vehicle body type                 |
| transmission | Transmission type                 |
| state        | State where vehicle was sold      |
| condition    | Vehicle condition score           |
| odometer     | Mileage/Odometer reading          |
| color        | Exterior color                    |
| interior     | Interior color                    |
| sellingprice | Final selling price               |

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

---

# 1️⃣ Data Loading & Inspection

### Tasks Performed

* Loaded `car_prices.csv` into a Pandas DataFrame.
* Displayed first 5 rows.
* Examined dataset dimensions.
* Reviewed column names and data types.
* Generated dataset summary using `info()` and `describe()`.

### Objective

To understand the overall structure of the dataset before performing analysis.

---

# 2️⃣ Data Cleaning & Preprocessing

## Missing Value Analysis

### Tasks Performed

* Counted null values per column.
* Calculated missing value percentages.
* Visualized missing values using:

  * Bar Chart
  * Heatmap

### Missing Value Strategy

| Missing Percentage  | Action Taken          |
| ------------------- | --------------------- |
| < 30%               | Imputed values        |
| Numeric Columns     | Median Imputation     |
| Categorical Columns | Mode Imputation       |
| > 30%               | Candidate for removal |

---

## Duplicate Record Handling

### Tasks Performed

* Identified duplicate records.
* Removed duplicate rows.
* Verified dataset integrity after cleaning.

---

# 3️⃣ Feature Engineering

## Car Age Creation

A new feature was created:

```python
car_age = 2025 - year
```

### Purpose

Vehicle age is a critical factor influencing resale value.

---

# 4️⃣ Descriptive Statistical Analysis

## Car Price Analysis

Calculated:

* Average Selling Price
* Minimum Selling Price
* Maximum Selling Price

### Insight

The dataset contains vehicles ranging from low-cost economy cars to high-end luxury vehicles.

---

## Color Analysis

Performed:

* Extraction of unique car colors.
* Frequency analysis of colors.

### Insight

Neutral colors such as Black, White, Silver, and Gray are generally the most common.

---

## Brand & Model Analysis

Calculated:

* Number of unique car brands.
* Number of unique car models.

### Insight

The market contains a highly diverse set of manufacturers and vehicle models.

---

# 5️⃣ Query-Based Analysis

## High Value Vehicles

### Query

Cars with:

```text
sellingprice > $165,000
```

### Outcome

Identified premium and luxury vehicle segments.

---

## Most Frequently Sold Models

### Query

Top 5 most sold car models.

### Insight

Certain models dominate the used-car market due to reliability and popularity.

---

## Average Selling Price by Brand

### Analysis

Calculated average selling price for each manufacturer.

### Insight

Luxury brands consistently showed higher average selling prices.

---

## Minimum Selling Price by Interior

### Analysis

Grouped vehicles by interior color and found minimum selling price.

### Insight

Interior color alone is not a strong determinant of resale value.

---

## Highest Odometer by Year

### Analysis

Determined maximum odometer reading for each manufacturing year.

### Insight

Older vehicles generally exhibit significantly higher mileage.

---

## Condition & Mileage Filter

### Query

Cars having:

```text
Condition ≥ 48
Odometer > 90,000
```

### Insight

Identified well-maintained vehicles despite high usage.

---

# 6️⃣ Advanced Business Analysis

## State-Wise Pricing Analysis

### Question

Which state consistently has higher prices for newer vehicles?

### Method

* Filtered cars with:

```text
year > 2013
```

* Calculated average and median selling price by state.

### Insight

States with higher purchasing power and larger luxury vehicle markets generally showed higher average resale values.

---

## Value-for-Money Brands

### Question

Which brands offer excellent-condition cars at lower prices?

### Method

* Selected top 20% condition-score vehicles.
* Calculated average selling price by make.

### Insight

Certain brands provide excellent-condition vehicles at significantly lower average prices, making them strong value-for-money options.

---

# 7️⃣ Correlation Analysis

## Numerical Feature Correlation

Analyzed relationships among:

* sellingprice
* year
* odometer
* condition
* car_age
* other numerical variables

### Visualization

* Correlation Matrix
* Heatmap

### Key Findings

#### Positive Correlations

* Year ↗ Selling Price
* Condition ↗ Selling Price

#### Negative Correlations

* Odometer ↘ Selling Price
* Car Age ↘ Selling Price

### Conclusion

Vehicle age and mileage are among the strongest predictors of resale value.

---

# 8️⃣ Visualization Analysis

## Average Selling Price by Year

### Visualization

Line Chart

### Findings

* Newer vehicles command higher prices.
* Selling price generally increases with model year.
* Depreciation strongly affects older vehicles.

---

## Average Selling Price by Odometer

### Visualization

* Scatter Plot
* Odometer Range Bar Chart

### Findings

* Strong negative relationship observed.
* Vehicles with lower mileage achieve higher prices.
* High-mileage vehicles sell at discounted values.

---

## Cars Sold by State

### Visualization

Bar Chart

### Findings

* Sales volume varies significantly across states.
* Top 3 states accounted for a large share of vehicle transactions.

---

## Average Selling Price by Condition Range

### Visualization

Condition grouped into bins of size 5.

### Findings

* Better condition generally leads to higher resale prices.
* Price increases as condition score improves.
* Relationship is positive but not perfectly linear.

---

## Selling Price Distribution by Color

### Visualization

Box Plot

### Analysis Performed

* Before Outlier Removal
* After Outlier Removal (IQR Method)

### Findings

* Outliers were present due to luxury vehicles.
* Color alone has limited impact on vehicle price.
* Factors such as:

  * Make
  * Model
  * Year
  * Odometer
  * Condition

  have significantly greater influence.

---

# 📊 Key Business Insights

### 1. Vehicle Age Matters

Newer vehicles consistently command higher selling prices.

---

### 2. Mileage Strongly Affects Value

Higher odometer readings significantly reduce resale prices.

---

### 3. Condition Drives Pricing

Vehicles with higher condition scores achieve higher market values.

---

### 4. Luxury Brands Retain Value

Premium manufacturers maintain higher average resale prices.

---

### 5. State-Level Market Differences Exist

Certain states consistently exhibit higher resale values.

---

### 6. Color Has Limited Impact

Vehicle color contributes less to pricing than age, mileage, condition, and brand.

---

### 7. Excellent Value-for-Money Brands Exist

Some manufacturers offer excellent-condition vehicles at comparatively lower prices.

---

# 📈 Future Improvements

Possible extensions to this project:

* Predictive Modeling of Selling Price
* Machine Learning Regression Models
* Price Forecasting
* Feature Importance Analysis
* Customer Segmentation
* Vehicle Recommendation System
* Interactive Power BI / Tableau Dashboard

---

# 🎯 Conclusion

This project successfully explored the used-car market through comprehensive data cleaning, exploratory analysis, visualization, and business intelligence techniques.

The analysis confirms that vehicle pricing is primarily influenced by:

1. Vehicle Age
2. Odometer Reading
3. Condition Score
4. Manufacturer (Make)
5. Geographic Location (State)

The insights generated can help dealerships, buyers, and analysts make more informed pricing and purchasing decisions.

