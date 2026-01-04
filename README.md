🚖 Optimising NYC Taxi Operations (EDA – 2023)
📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on New York City Yellow Taxi trip data for the year 2023.
The goal is to uncover demand patterns, revenue drivers, spatial trends, and operational inefficiencies to help taxi operators optimize routing, dispatching, cab positioning, and pricing strategies.

The analysis is data-driven and focuses on real-world operational insights that can improve service efficiency and profitability.


EDA_NYC_Taxi_Analysis_Faisal_Ir…

🎯 Objectives

Identify temporal demand patterns (hourly, daily, monthly)

Analyze revenue trends and fare dynamics

Study spatial demand concentration using NYC taxi zones

Understand customer behavior (tips, payment types, passenger count)

Highlight operational inefficiencies such as congestion-prone routes

📂 Dataset Description

Source: NYC Yellow Taxi Trip Records

Year: 2023

Format: Parquet files

Files: 12 monthly datasets

Additional Data:

Taxi Zone shapefile (for spatial analysis)

Due to large data size, random sampling was applied to each monthly file before combining them into a single dataset for year-level analysis.


EDA_NYC_Taxi_Analysis_Faisal_Ir…

🛠️ Tools & Technologies

Python

Pandas / NumPy

Matplotlib / Seaborn

GeoPandas

Jupyter Notebook

🔄 Methodology
1️⃣ Data Preparation

Loaded 12 monthly Parquet files

Random sampling to reduce computational cost

Combined all samples into one dataframe

Reset index for consistency

2️⃣ Data Cleaning

Merged duplicate airport_fee columns

Handled missing values:

passenger_count → mode

RatecodeID → most frequent value

congestion_surcharge → 0

Removed invalid records (zero/negative fare, distance, tips)

Retained extreme values if logically valid (e.g., airport trips)

3️⃣ Exploratory Data Analysis

Temporal analysis (hourly, weekday vs weekend, monthly, quarterly)

Revenue and fare analysis

Distance vs fare relationship

Tip behavior analysis

Payment type distribution

Passenger count trends

Spatial analysis using taxi zones and choropleth maps

EDA_NYC_Taxi_Analysis_Faisal_Ir…

📊 Key Insights
⏰ Temporal Patterns

Peak demand during weekday commute hours (8–10 AM, 5–8 PM)

Weekends show delayed peaks, higher evening/night demand

Night trips (11 PM–5 AM) generate higher revenue per trip

🗺️ Spatial Insights

Manhattan zones dominate pickups and dropoffs

Airports and CBDs act as major demand hubs

Clear pickup vs dropoff imbalances indicate commuter flows

Congested zones show slower average speeds

💰 Pricing & Revenue

Strong positive correlation between trip distance and fare

Short trips have higher fare per mile

Night and airport trips yield higher fares due to surcharges

💳 Customer Behavior

Credit cards dominate payments

Tips are higher for:

Longer trips

Night-time rides

Off-peak hours

Tip behavior influenced by payment type and congestion levels

EDA_NYC_Taxi_Analysis_Faisal_Ir…

📌 Recommendations
🚦 Routing & Dispatch

Use congestion-aware dynamic routing

Increase fleet availability during peak hours

Optimize late-night deployments for higher revenue

🚕 Fleet Positioning

Pre-position cabs near:

CBDs

Airports

Transit hubs

Entertainment districts

Shift fleet strategy on weekends toward leisure zones

💡 Pricing Strategy

Leverage peak-hour and night-time pricing

Use zone-based congestion insights for smarter pricing

EDA_NYC_Taxi_Analysis_Faisal_Ir…

📁 Repository Structure
├── EDA_NYC_Taxi_Analysis.ipynb
├── EDA_NYC_Taxi_Analysis.pdf
├── data/
│   ├── yellow_tripdata_2023_*.parquet
│   └── taxi_zones/
├── README.md

▶️ How to Run

Clone the repository

Install dependencies:

pip install pandas numpy matplotlib seaborn geopandas


Open the notebook:

jupyter notebook EDA_NYC_Taxi_Analysis.ipynb

👤 Author

Faisal Shaikh

📌 Final Note

This project demonstrates how EDA can directly inform operational decision-making in real-world urban transportation systems, providing a strong foundation for data-driven optimization strategies.


