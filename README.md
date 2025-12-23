# 🌡️ IoT Sensor Data Analysis & Anomaly Detection

##📌 Project Overview

This project performs exploratory data analysis (EDA) and statistical anomaly detection on real-world IoT environmental sensor data.
Using Pandas, NumPy, Matplotlib, and Seaborn, the project analyzes sensor behavior over time and identifies abnormal readings that may indicate sensor faults or environmental risks.

The project simulates a smart monitoring system commonly used in:

Smart buildings

Industrial IoT

Environmental monitoring

Predictive maintenance

##📂 Dataset
link:https://www.kaggle.com/datasets/garystafford/environmental-sensor-data-132k
Source: Kaggle – IoT Environmental Sensor Telemetry Data

File Used: iot_telemetry_data.csv

Data Type: Time-series IoT sensor readings

Sensor Variables

temp – Temperature

humidity – Humidity

lpg – Gas level

smoke – Smoke level

co – Carbon Monoxide

light – Light detection (binary)

motion – Motion detection (binary)

device – Sensor device ID

ts – Timestamp

##🛠️ Tools & Libraries

Python

Pandas – data cleaning & feature engineering

NumPy – statistical calculations & anomaly detection

Matplotlib – time-series visualization

Seaborn – distributions & heatmaps

##🔍 Project Workflow
###1️⃣ Data Understanding

Inspected dataset structure (head, info, describe)

Checked missing values and data types

Verified sensor variables and timestamps

###2️⃣ Data Cleaning & Formatting

Removed missing values

Removed duplicate records

Converted:

light and motion → integer

ts → datetime format

Sorted data by timestamp for time-series analysis

###3️⃣ Feature Engineering

Created time-based features from timestamps:

hour

day_of_week

month

These features enable temporal pattern analysis.

###4️⃣ Sensor Distribution Analysis

Visualized distributions for:

Temperature

Humidity

LPG gas

Used histograms with KDE to understand:

Normal operating ranges

Skewness and spread

###5️⃣ Correlation Analysis

Computed correlation matrix between:

Temperature

Humidity

LPG

Smoke

CO

Visualized relationships using a heatmap to identify sensor dependencies

###6️⃣ Rolling Statistics

Calculated rolling mean and rolling standard deviation for temperature

Used rolling windows to:

Smooth noise

Observe short-term trends

Improve anomaly detection reliability

###7️⃣ Time-Series Trend Analysis

Plotted temperature over time

Compared raw temperature values with rolling mean

Identified temporal patterns and sudden fluctuations

###8️⃣ Statistical Analysis

Using NumPy, calculated:

Mean temperature

Median temperature

Variance of temperature

These statistics define normal sensor behavior.

###9️⃣ Anomaly Detection (Z-Score Method)

Applied Z-score technique to:

Temperature

Humidity

LPG

Smoke

CO

Marked values as anomalies when:

|Z| > 3


Created anomaly flags for each sensor

###🔴 Anomaly Visualization

Highlighted temperature anomalies on time-series plots

Red points indicate abnormal sensor readings

Helps identify:

Sensor malfunction

Environmental spikes

###🔢 Aggregation Analysis

Calculated average sensor readings by hour:

Temperature

Humidity

LPG

Smoke

CO

Computed anomaly rate per device to assess sensor reliability

###🔥 Heatmap Analysis

Created heatmap of:

Hour vs Day of Week

Mean temperature values

Reveals daily and hourly environmental patterns

##📊 Key Insights

Sensor readings follow clear daily and hourly patterns

Most values lie within normal ranges, with occasional anomalies

Rolling averages effectively smooth sensor noise

Certain devices report anomalies more frequently, indicating potential calibration issues

Temperature shows correlation with other environmental factors

##📁 Project Structure
iot-sensor-data-analysis/
│
├── data/
│   └── iot_telemetry_data.csv
│
├── notebooks/
│   └── IoT_Sensor_Data_Analysis.ipynb
│
├── visuals/
│   └── sensor_plots.png
│
├── requirements.txt
└── README.md

##🚀 Future Enhancements

Advanced anomaly detection (Isolation Forest, LOF)

Sensor health scoring

Real-time dashboard

Predictive maintenance alerts

ML-based anomaly classification
