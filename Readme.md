# 🌦️ Weather Data Analysis Using Python

## 📌 Project Overview

This project analyzes historical weather data using Python to identify patterns and trends in **temperature, humidity, and precipitation** across different months and seasons.

The project demonstrates a complete beginner-to-intermediate **Data Analysis workflow**, including data exploration, data preparation, statistical analysis, grouping, and data visualization.

The analysis was performed using **Pandas, NumPy, Matplotlib, and Seaborn**.

---

## 🎯 Problem Statement

Raw weather data contains many observations, but it can be difficult to identify useful patterns directly from the dataset.

The objective of this project is to:

* Analyze weather data and understand its structure.
* Calculate important statistical measures.
* Identify monthly and seasonal weather patterns.
* Understand the distribution of temperature values.
* Investigate the relationship between temperature and humidity.
* Analyze correlations between important weather variables.
* Communicate findings using appropriate data visualizations.

---

## 📊 Dataset

The project uses a weather dataset containing information such as:

* Date/Time
* Temperature
* Relative Humidity
* Pressure
* Wind Speed
* Visibility
* Weather Condition
* Dew Point Temperature

### Additional Feature

The original dataset did not contain the precipitation variable used in this analysis. Therefore, a `Precipitation_mm` column was generated using NumPy:

```python
np.random.seed(42)
df["Precipitation_mm"] = np.random.uniform(0, 20, len(df)).round(1)
```

This makes the precipitation analysis **demonstrative rather than based on measured precipitation data**.

The random seed ensures that the generated values are reproducible.

---

## 🛠️ Technologies & Libraries

| Technology           | Purpose                                             |
| -------------------- | --------------------------------------------------- |
| **Python**           | Main programming language                           |
| **Pandas**           | Data loading, cleaning, transformation and grouping |
| **NumPy**            | Numerical and statistical calculations              |
| **Matplotlib**       | Data visualization                                  |
| **Seaborn**          | Correlation heatmap                                 |
| **Jupyter Notebook** | Development and analysis environment   

markdown
### 📈 Monthly Average Temperature

![Monthly Average Temperature](visualization/Monthly_average_temp.png)

### 💧 Average Humidity

![Average Humidity](visualization/Avg_humidity.png)

### 🌡️ Temperature Distribution

![Temperature Distribution](visualization/temp_distribution.png)

### 🔵 Humidity vs Temperature

![Humidity vs Temperature](visualization/humi_vs_temp.png)

### 🔥 Correlation Heatmap

![Correlation Heatmap](visualization/heatmap.png)             |

---

## 🔍 Project Workflow

### 1. Data Loading

The dataset is loaded into a Pandas DataFrame using:

```python
pd.read_csv()
```

### 2. Data Exploration

The dataset is explored using:

* `head()`
* `info()`
* `describe()`
* `shape`
* `index`
* `unique()`
* `nunique()`
* `count()`
* `isnull().sum()`

This helps understand the dataset's structure, data types, dimensions, unique values, and missing values.

### 3. Data Preparation

The following preprocessing steps were performed:

* Renamed columns for better readability.
* Converted the Date column to datetime format.
* Extracted the month from the date.
* Created a Season column.
* Created separate variables for temperature, humidity, and precipitation.

### 4. Statistical Analysis

The project calculates:

* Mean
* Median
* Standard Deviation

These statistics help understand the central tendency and variability of weather variables.

### 5. Monthly Analysis

The data is grouped by month to calculate average:

* Temperature
* Humidity
* Precipitation

```python
df.groupby("Month")[["Temperature", "Humidity", "Precipitation_mm"]].mean()
```

### 6. Seasonal Analysis

The data is grouped into:

* Winter
* Spring
* Summer
* Autumn

Average weather conditions are then calculated for each season.

---

# 📈 Data Visualizations

## 1. Monthly Average Temperature — Line Chart

**Purpose:** Identify temperature trends across different months.

**What it tells us:**
The line chart shows how average temperature changes over time and helps identify relatively warmer and cooler periods.

**Key concept:**
`Line Chart → Trend over time`

---

## 2. Monthly Average Humidity — Bar Chart

**Purpose:** Compare average humidity across different months.

**What it tells us:**
The bar chart makes it easy to identify months with relatively higher or lower humidity.

**Key concept:**
`Bar Chart → Category comparison`

---

## 3. Temperature Distribution — Histogram

**Purpose:** Understand the distribution of temperature values.

**What it tells us:**
The histogram shows which temperature ranges occur most frequently and how widely temperature observations are distributed.

**Key concept:**
`Histogram → Distribution`

---

## 4. Humidity vs Temperature — Scatter Plot

**Purpose:** Investigate the relationship between humidity and temperature.

**What it tells us:**
The scatter plot shows whether the two numerical variables appear to have a positive, negative, or weak linear relationship.

**Key concept:**
`Scatter Plot → Relationship`

> Correlation or visual association does not imply causation.

---

## 5. Correlation Heatmap

**Purpose:** Analyze the correlation between temperature, humidity, and precipitation.

The correlation matrix is calculated using:

```python
df[["Temperature", "Humidity", "Precipitation_mm"]].corr()
```

**What it tells us:**
The heatmap provides a quick overview of the strength and direction of linear relationships between the variables.

**Key concept:**
`Heatmap → Correlation`

---

# 📌 Key Insights

The analysis provides several useful perspectives on the weather data:

### 🌡️ Temperature Trends

Monthly analysis makes it possible to identify how average temperature changes throughout the year and recognize warmer and cooler periods.

### 💧 Humidity Variation

Monthly humidity analysis shows how atmospheric moisture varies across different months.

### 📊 Temperature Distribution

The histogram helps identify the temperature ranges that occur most frequently and shows the overall spread of temperature observations.

### 🔗 Relationship Between Variables

The scatter plot allows us to investigate the relationship between temperature and humidity.

### 🔥 Correlation Analysis

The correlation heatmap summarizes the linear relationships between temperature, humidity, and precipitation.

### 🌤️ Seasonal Patterns

Grouping the data into seasons provides a broader view of how weather conditions vary between Winter, Spring, Summer, and Autumn.

---


# 🎓 Skills Demonstrated

This project demonstrates practical knowledge of:

* Python for Data Analysis
* Pandas DataFrames
* NumPy
* Data Exploration
* Data Cleaning and Preparation
* Datetime Handling
* Feature Creation
* Custom Functions
* `groupby()` and Aggregation
* Mean, Median and Standard Deviation
* Matplotlib Visualization
* Seaborn Visualization
* Data Distribution Analysis
* Correlation Analysis
* Exploratory Data Analysis (EDA)
* Data Interpretation

---