# 🚗 Driver Data Analysis Using Python

## 📌 Project Overview

The **Driver Data Analysis** project is a data analysis application developed using Python, Pandas, and NumPy. The main objective of this project is to analyze driver performance based on daily driving distance and average over-speeding percentage.

This project uses a driver dataset containing 4,000 records and 3 original columns. It focuses on exploring driving patterns, identifying high-distance drivers, analyzing over-speeding behavior, and categorizing drivers based on their driving activities.

Using Pandas and NumPy, the dataset is analyzed through statistical calculations, filtering, sorting, grouping, and conditional operations.

The project also creates two additional columns: `speed_category` and `Distance_Category` to classify driver behavior.

## 🎯 Project Objectives

- To understand and analyze driver-related data.
- To perform data cleaning and preprocessing.
- To identify missing values and duplicate records.
- To calculate average, minimum, and maximum values.
- To identify drivers with high daily driving distances.
- To analyze drivers with high over-speeding percentages.
- To categorize drivers based on speed percentage.
- To classify drivers based on daily driving distance.
- To perform grouping and aggregation operations.
- To analyze relationships between driving distance and over-speeding percentage.

## 🛠️ Technologies and Libraries Used

- **Programming Language:** Python
- **Platform:** Jupyter Notebook
- **Data Manipulation:** Pandas
- **Numerical Operations:** NumPy
- **Data Analysis:** Statistical Analysis
- **Visualization:** Not included in this notebook

## 📂 Dataset Information

The project uses a driver dataset named `driver.csv`.

### Dataset Overview

| Dataset Information | Details |
|---|---|
| Dataset Name | driver.csv |
| Total Records | 4,000 |
| Original Columns | 3 |
| Data Type | Numerical |
| Missing Values | 0 |
| Duplicate Records | Checked and removed |
| Analysis Tool | Pandas and NumPy |

## 📊 Original Dataset Columns

| Column Name | Description |
|---|---|
| id | Unique identification number of each driver |
| mean_dist_day | Average distance travelled by a driver per day |
| mean_over_speed_perc | Average percentage of over-speeding by a driver |

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the driver dataset using Pandas.
3. Display the first five records using `head()`.
4. Display the last five records using `tail()`.
5. Check the dataset column names.
6. Check the number of rows and columns.
7. Identify the data types of each column.
8. Check missing values.
9. Create a copy of the original dataset.
10. Remove duplicate records.
11. Generate descriptive statistical information.
12. Calculate the average daily driving distance.
13. Calculate the average over-speeding percentage.
14. Identify maximum and minimum values.
15. Sort drivers based on daily driving distance.
16. Sort drivers based on over-speeding percentage.
17. Filter drivers with over-speeding above 50%.
18. Filter drivers with daily driving distance above 100.
19. Identify drivers satisfying both conditions.
20. Create speed categories using Pandas `cut()`.
21. Count drivers in each speed category.
22. Calculate average distance for each speed category.
23. Calculate maximum distance for each speed category.
24. Perform group-based statistical aggregation.
25. Calculate correlation between driving distance and over-speeding.
26. Create a distance category using NumPy `where()`.
27. Display the final processed dataset.
28. Count drivers in each distance category.
29. Display unique categories.

# 💻 IMPLEMENTATION – STEP-BY-STEP CODE

## Step 1: Import Required Libraries

```python
import pandas as pd
import numpy as np
```

**Explanation:**

- Pandas is used for loading, cleaning, manipulating, and analyzing data.
- NumPy is used for numerical calculations and conditional operations.

## Step 2: Load the Dataset

```python
df = pd.read_csv("driver.csv")

df
```

**Explanation:**

The `read_csv()` function loads the driver dataset into a Pandas DataFrame.

**Output:**

```text
[4000 rows x 3 columns]
```

## Step 3: Display the First Five Records

```python
df.head()
```

**Explanation:**

The `head()` function displays the first five records of the dataset.

## Step 4: Display the Last Five Records

```python
df.tail()
```

**Explanation:**

The `tail()` function displays the last five records of the dataset.

## Step 5: Check Column Names

```python
df.columns
```

**Output:**

```text
Index([
    'id',
    'mean_dist_day',
    'mean_over_speed_perc'
], dtype='str')
```

**Explanation:**

The `columns` attribute displays all the column names available in the dataset.

## Step 6: Check Dataset Shape

```python
df.shape
```

**Output:**

```text
(4000, 3)
```

**Explanation:**

- 4000 represents the total number of rows.
- 3 represents the total number of columns.

## Step 7: Check Data Types

```python
df.dtypes
```

**Output:**

```text
id                        int64
mean_dist_day           float64
mean_over_speed_perc      int64
```

**Explanation:**

The `dtypes` attribute identifies the data type of each column.

## Step 8: Check Missing Values

```python
df.isnull().sum()
```

**Output:**

```text
id                      0
mean_dist_day           0
mean_over_speed_perc    0
```

**Explanation:**

The `isnull().sum()` function checks the number of missing values in each column.

The dataset contains no missing values.

## Step 9: Create a Copy and Remove Duplicates

```python
data = df.copy()

data = data.drop_duplicates()
```

**Explanation:**

- `copy()` creates a separate copy of the original dataset.
- `drop_duplicates()` removes duplicate records.

This helps maintain data quality during analysis.

## Step 10: Generate Statistical Summary

```python
data.describe()
```

**Explanation:**

The `describe()` function generates descriptive statistical information.

It provides:

- Count
- Mean
- Standard deviation
- Minimum
- 25% percentile
- 50% percentile
- 75% percentile
- Maximum

**Important Results:**

| Statistical Measure | Mean Distance | Over-Speeding % |
|---|---:|---:|
| Count | 4000 | 4000 |
| Mean | 76.04 | 10.72 |
| Minimum | 15.52 | 0 |
| Maximum | 244.79 | 100 |

## Step 11: Calculate Average Daily Driving Distance

```python
data["mean_dist_day"].mean()
```

**Output:**

```text
76.0415225
```

**Explanation:**

The `mean()` function calculates the average daily driving distance of all drivers.

## Step 12: Calculate Average Over-Speeding Percentage

```python
data["mean_over_speed_perc"].mean()
```

**Output:**

```text
10.721
```

**Explanation:**

This calculates the average over-speeding percentage across all drivers.

## Step 13: Find Maximum and Minimum Values

```python
data["mean_dist_day"].max()

data["mean_dist_day"].min()

data["mean_over_speed_perc"].max()

data["mean_over_speed_perc"].min()
```

**Explanation:**

- `max()` identifies the highest value.
- `min()` identifies the lowest value.

These functions help understand the range of driving distance and over-speeding percentages.

**Results:**

| Column | Minimum | Maximum |
|---|---:|---:|
| mean_dist_day | 15.52 | 244.79 |
| mean_over_speed_perc | 0 | 100 |

## Step 14: Sort Drivers by Daily Driving Distance

```python
data.sort_values(
    by="mean_dist_day",
    ascending=False
).head(10)
```

**Explanation:**

The `sort_values()` function sorts the records based on daily driving distance.

- `ascending=False` sorts values in descending order.
- `head(10)` displays the top 10 drivers.

**Purpose:** Identify drivers travelling the highest daily distances.

## Step 15: Sort Drivers by Over-Speeding Percentage

```python
data.sort_values(
    by="mean_over_speed_perc",
    ascending=False
).head(10)
```

**Explanation:**

This identifies the top 10 drivers with the highest over-speeding percentages.

It helps analyze drivers who frequently exceed the speed limit.

## Step 16: Filter Drivers with Over-Speeding Above 50%

```python
data[data["mean_over_speed_perc"] > 50]
```

**Output:**

```text
104 rows
```

**Explanation:**

This condition filters drivers whose average over-speeding percentage is greater than 50%.

A total of 104 drivers satisfy this condition.

## Step 17: Filter Drivers with Daily Distance Above 100

```python
data[data["mean_dist_day"] > 100]
```

**Output:**

```text
800 rows
```

**Explanation:**

This condition identifies drivers whose average daily driving distance is greater than 100.

A total of 800 drivers satisfy this condition.

## Step 18: Apply Multiple Filtering Conditions

```python
data[
    (data["mean_dist_day"] > 100) &
    (data["mean_over_speed_perc"] > 50)
]
```

**Output:**

```text
90 rows
```

**Explanation:**

This filtering operation identifies drivers who satisfy both conditions:

- Daily driving distance greater than 100.
- Over-speeding percentage greater than 50%.

The `&` operator represents the logical AND condition.

A total of 90 drivers satisfy both conditions.

## Step 19: Create Speed Categories Using Pandas cut()

```python
data["speed_category"] = pd.cut(
    data["mean_over_speed_perc"],
    bins=[-1, 5, 10, 20, 50, 100],
    labels=["0-5", "6-10", "11-20", "21-50", "51-100"]
)
```

**Explanation:**

The `pd.cut()` function divides numerical values into different categories.

The over-speeding percentage is classified into five groups:

| Speed Category | Range |
|---|---|
| 0-5 | 0 to 5 |
| 6-10 | 6 to 10 |
| 11-20 | 11 to 20 |
| 21-50 | 21 to 50 |
| 51-100 | 51 to 100 |

The newly created column is named `speed_category`.

## Step 20: Count Drivers in Each Speed Category

```python
data["speed_category"].value_counts()
```

**Output:**

```text
0-5       1729
6-10      1368
21-50      431
11-20      368
51-100     104
```

**Explanation:**

The `value_counts()` function calculates the number of drivers belonging to each speed category.

## Step 21: Calculate Average Distance by Speed Category

```python
data.groupby(
    "speed_category",
    observed=True
)["mean_dist_day"].mean()
```

**Output:**

```text
speed_category
0-5        59.352435
6-10       73.845351
11-20     154.182582
21-50      62.762970
51-100    160.915962
```

**Explanation:**

The `groupby()` function groups drivers according to their speed categories.

The `mean()` function calculates the average daily driving distance for each group.

## Step 22: Find Maximum Distance by Speed Category

```python
data.groupby(
    "speed_category",
    observed=True
)["mean_dist_day"].max()
```

**Explanation:**

This operation identifies the maximum daily driving distance within each speed category.

## Step 23: Perform Grouping and Aggregation

```python
data.groupby(
    "speed_category",
    observed=True
).agg({
    "mean_dist_day": ["mean", "max", "min"],
    "mean_over_speed_perc": ["mean", "max", "min"]
})
```

**Explanation:**

The `groupby()` and `agg()` functions perform multiple statistical calculations for each speed category.

The following measurements are calculated:

- Mean daily distance
- Maximum daily distance
- Minimum daily distance
- Mean over-speeding percentage
- Maximum over-speeding percentage
- Minimum over-speeding percentage

## Step 24: Calculate Correlation

```python
data[
    [
        "mean_dist_day",
        "mean_over_speed_perc"
    ]
].corr()
```

**Output:**

```text
                       mean_dist_day  mean_over_speed_perc
mean_dist_day              1.000000              0.266897
mean_over_speed_perc       0.266897              1.000000
```

**Explanation:**

The `corr()` function calculates the correlation between numerical columns.

The correlation value between daily driving distance and over-speeding percentage is approximately **0.267**.

This indicates a weak positive linear relationship between the two variables.

## Step 25: Create Distance Categories Using NumPy

```python
data["Distance_Category"] = np.where(
    data["mean_dist_day"] > 100,
    "High Distance",
    "Low Distance"
)
```

**Explanation:**

The `np.where()` function creates a new categorical column based on a condition.

Two categories are created:

- High Distance: Drivers travelling more than 100 units per day.
- Low Distance: Drivers travelling 100 units or less per day.

The new column is named `Distance_Category`.

## Step 26: Display the Final Dataset

```python
data.head()
```

**Explanation:**

This displays the first five records of the final processed dataset, including the newly created categorical columns.

## Step 27: Count Distance Categories

```python
data["Distance_Category"].value_counts()
```

**Output:**

```text
Low Distance     3200
High Distance     800
```

**Explanation:**

The `value_counts()` function calculates the number of drivers in each distance category.

## Step 28: Display Unique Distance Categories

```python
data["Distance_Category"].unique()
```

**Output:**

```text
['Low Distance', 'High Distance']
```

**Explanation:**

The `unique()` function displays the distinct categories available in the column.

## Step 29: Display Unique Speed Categories

```python
data["speed_category"].unique()
```

**Output:**

```text
['21-50', '6-10', '11-20', '51-100', '0-5']
```

**Explanation:**

This identifies all unique speed categories created during the analysis.

# 📊 FINAL OUTPUT COLUMNS

After completing the data analysis, two additional columns are created.

| Column Name | Description | Category |
|---|---|---|
| id | Unique driver identification number | Original |
| mean_dist_day | Average daily driving distance | Original |
| mean_over_speed_perc | Average over-speeding percentage | Original |
| speed_category | Groups drivers based on over-speeding percentage | New |
| Distance_Category | Classifies drivers based on daily driving distance | New |

## 📌 Output Column Explanation

### 1. speed_category

This column classifies drivers based on their average over-speeding percentage.

- 0-5
- 6-10
- 11-20
- 21-50
- 51-100

### 2. Distance_Category

This column classifies drivers according to their daily driving distance.

- High Distance: More than 100.
- Low Distance: 100 or less.

# 📈 KEY FINDINGS

| Analysis | Result |
|---|---:|
| Total Drivers | 4000 |
| Average Daily Distance | 76.04 |
| Average Over-Speeding Percentage | 10.72 |
| Drivers with Over-Speeding Above 50% | 104 |
| Drivers with Distance Above 100 | 800 |
| Drivers Satisfying Both Conditions | 90 |
| Low Distance Drivers | 3200 |
| High Distance Drivers | 800 |

## 🔍 Important Observations

- The dataset contains 4,000 driver records.
- No missing values were identified.
- The average daily driving distance is approximately 76.04.
- The average over-speeding percentage is approximately 10.72%.
- A total of 104 drivers have an over-speeding percentage above 50%.
- A total of 800 drivers travel more than 100 distance units per day.
- A total of 90 drivers satisfy both high-distance and high-over-speeding conditions.
- The majority of drivers belong to the Low Distance category.
- The correlation between daily distance and over-speeding percentage is approximately 0.267.

# 🚀 HOW TO RUN THE PROJECT

### Step 1: Clone the Repository

```bash
git clone https://github.com/poornimag2020/REPOSITORY-NAME.git
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Load the Dataset

Keep the `driver.csv` dataset in the same working directory as the notebook.

### Step 5: Open the Notebook

Open `driver.ipynb` in Jupyter Notebook.

### Step 6: Execute the Code

Run all cells sequentially to perform the complete driver data analysis.

### Step 7: View the Results

Explore the statistical summaries, filtered records, speed categories, distance categories, and correlation results.

# 🔮 FUTURE ENHANCEMENTS

- Add graphical visualizations using Matplotlib and Seaborn.
- Identify driving behavior patterns using clustering algorithms.
- Build a driver performance dashboard using Streamlit.
- Apply Machine Learning algorithms for driver behavior classification.
- Analyze high-risk driving patterns.
- Generate automated driver performance reports.

# 🎓 LEARNING OUTCOMES

Through this project, I gained practical experience in:

- Python programming.
- Data loading and exploration using Pandas.
- Data cleaning and duplicate removal.
- Missing value analysis.
- Descriptive statistical analysis.
- Sorting and filtering DataFrames.
- Conditional operations.
- Grouping and aggregation.
- Creating categories using `pd.cut()`.
- Creating conditional columns using `np.where()`.
- Correlation analysis using Pandas.
- Working with real-world datasets.

This project strengthened my understanding of data analysis and demonstrated how Python can be used to identify meaningful patterns and insights from real-world driver data.

# 👩‍💻 AUTHOR

**Poornima G**

Aspiring Data Scientist | Python | Machine Learning | Deep Learning

- **GitHub:** [github.com/poornimag2020](https://github.com/poornimag2020)
- **LinkedIn:** [linkedin.com/in/poornima-g](https://www.linkedin.com/in/poornima-g-/)

# 🔖 HASHTAGS

#Python #Pandas #NumPy #DataAnalysis #DriverDataAnalysis #PythonProject #DataScience #DataAnalytics #DataCleaning #DataPreprocessing #JupyterNotebook #StatisticalAnalysis #DataManipulation #LearningPython

---

⭐ If you find this project useful, feel free to star the repository!
