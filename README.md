# ⚡ Household Electric Power Consumption Analysis

## 📌 Introduction
This project presents an **Exploratory Data Analysis (EDA)** of the **Household Electric Power Consumption** dataset. The dataset captures minute-by-minute electrical measurements from a single household over a two-year period (December 2006 to December 2008), containing **1,048,575 records** across **9 primary attributes**.

---

## 🎯 Purpose
The main objective of this analysis is to uncover daily, weekly, and seasonal electricity usage patterns, identify peak consumption hours, evaluate voltage stability, and determine which household zones (kitchen, laundry, or heating/AC) drive the highest energy demand.

---

## ❓ Problem Statement
Raw high-frequency smart meter data contains over a million rows with mixed data types, missing values (`NaN` and `?` characters), and unparsed timestamps. Without structured cleaning, feature engineering, and visual aggregation, it is difficult to identify energy-intensive appliances, peak load hours, or anomalies in household power usage.

---

## 🛠️ Tech Stack
* **Programming Language:** Python 3
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## 📊 Dataset Overview
* **File Name:** `household_power_consumption.csv`
* **Total Records:** 1,048,575 rows
* **Time Span:** 16/12/2006 to 13/12/2008
* **Key Features:**
  * `Date` & `Time`: Timestamp of each minute-averaged reading.
  * `Global_active_power`: Household global minute-averaged active power (in kilowatts).
  * `Global_reactive_power`: Household global minute-averaged reactive power (in kilowatts).
  * `Voltage`: Minute-averaged voltage (in volts).
  * `Global_intensity`: Household global minute-averaged current intensity (in amperes).
  * `Sub_metering_1`: Kitchen appliances (dishwasher, oven, microwave) in watt-hours.
  * `Sub_metering_2`: Laundry room (washing machine, tumble-drier, refrigerator, light) in watt-hours.
  * `Sub_metering_3`: Electric water-heater and air-conditioner in watt-hours.

---

## ⚙️ How We Solved the Problem (Methodology)
1. **Data Cleaning & Type Conversion:**
   * Replaced invalid `'?'` strings in `Sub_metering_1` and `Sub_metering_2` with `'0'`.
   * Converted object columns (`Global_active_power`, `Global_reactive_power`, `Voltage`, `Global_intensity`, and sub-meterings) into numeric (`float64`/`int64`) formats, identifying **4,069 missing/null records**.
2. **Feature Engineering:**
   * Parsed `Date` and `Time` into datetime objects to extract temporal features: `Hours`, `Day`, `Year`, `Day_name`, and `Month_name`.
   * Created a new aggregated metric, `Total_metering`, by summing `Sub_metering_1`, `Sub_metering_2`, and `Sub_metering_3`.
3. **Statistical & Correlation Analysis:**
   * Computed descriptive statistics (mean, median, min, max, standard deviation) and generated a correlation heatmap across all numerical variables.
4. **Temporal & Distribution Visualization:**
   * Plotted voltage distributions, scatter plots for power vs. voltage, line charts for hourly consumption trends, and bar/pie charts for daily, monthly, and yearly energy usage.

---

## 💡 Key Insights
* **Strongest Positive Correlation:** `Global_active_power` and `Global_intensity` have an almost perfect positive correlation (**0.999**), as higher current draw directly increases active power.
* **Voltage Stability & Negative Correlation:** Voltage stays tightly centered between **235V and 245V** (mean: **239.96V**), showing a moderate negative correlation (**-0.41**) with `Global_intensity` due to slight voltage drops during heavy appliance loads.
* **Highest Energy-Consuming Zone:** `Sub_metering_3` (water heater & AC) consumes the highest average energy (**5.93 Wh**), significantly more than the laundry room (`Sub_metering_2`: **1.47 Wh**) and kitchen (`Sub_metering_1`: **1.17 Wh**).
* **Peak & Off-Peak Hours:**
  * **Peak Usage:** Electricity demand spikes in the morning (**7:00 AM – 9:00 AM**) and peaks in the evening (**7:00 PM – 9:00 PM**, reaching an average of **1.99 kW** at 9:00 PM).
  * **Lowest Usage:** Consumption drops to its lowest levels overnight between **2:00 AM and 5:00 AM** (~**0.44 kW**).
* **Seasonal Trends:** Power consumption is highest during winter months (**December**: **1.64 kW**, **January**: **1.50 kW**) due to heating demands, and lowest during summer (**August**: **0.52 kW**).
* **Extreme Records:** Minimum active power (**0.076 kW**) occurred on **August 12, 2008**, while maximum active power (**10.67 kW**) occurred on **March 4, 2007**.

---

## 🏁 Conclusion
Household electricity consumption follows predictable behavioral and seasonal cycles driven primarily by climate control and water heating (`Sub_metering_3`). Shifting high-load activities (like laundry and water heating) away from the evening peak window (**7:00 PM – 9:00 PM**) can significantly balance household load and reduce peak energy costs.

---
