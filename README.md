# Kamoke Weather vs Load-Shedding Analysis

## Problem Statement
Does weather affect load-shedding in Kamoke? This project analyzes daily weather data to find the relationship between temperature, humidity, and load-shedding hours.

## Dataset
The dataset contains daily records with the following columns:

- **Date** - Date of the record
- **Max_Temp** - Maximum temperature of the day (°C)
- **Min_Temp** - Minimum temperature of the day (°C)
- **Humidity_Percent** - Humidity percentage
- **Load_Shedding_Hours** - Total load-shedding hours in a day
- **Electricity_Units_Used** - Electricity units consumed

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning & Preparation
- Converted the `Date` column from string to datetime format
- Filled missing values in `Humidity_Percent`, `Load_Shedding_Hours`, and `Electricity_Units_Used` with their median
- Created new columns:
    - `Month` - Extracted from Date
    - `Weekday` - Extracted from Date
    - `Temp_Range` - Calculated as `Max_Temp - Min_Temp`

## Analysis & Visualizations

### 1. Bar Chart: Average Load-Shedding by Weekday
Compared average load-shedding hours across all 7 days of the week to check if any specific weekday is affected more.

### 2. Scatter Plot: Max Temperature vs Load-Shedding Hours
Checked if hotter days have more load-shedding hours.

### 3. Histogram: Distribution of Max Temperature
Analyzed how frequently different temperature ranges occur in Kamoke.

### 4. Box Plot: Load-Shedding Hours by Month
Compared load-shedding distribution month by month to find the worst months.

### 5. Heatmap: Correlation of All Numeric Columns
Measured the correlation between temperature, humidity, electricity usage, and load-shedding hours.

## Key Findings
- Load-shedding hours increase during hotter months
- There is a positive relationship between Max Temperature and Load-Shedding Hours
- Electricity units used also increase with temperature
- Humidity shows a weaker relationship with load-shedding compared to temperature

## Conclusion
Temperature is a major factor behind load-shedding in Kamoke. As temperature rises, electricity demand increases, which leads to more load-shedding hours, especially in summer months.

## How to Run This Project
1. Clone this repository
2. Install the required libraries: `pip install pandas numpy matplotlib seaborn`
3. Open the Jupyter Notebook file
4. Run all cells from top to bottom

## Author
**Haram Qurban Ali**  
Data Analyst | Python | SQL | Power BI | Streamlit  
GitHub: [@haramdataanalyzes](https://github.com/haramdataanalyzes)
