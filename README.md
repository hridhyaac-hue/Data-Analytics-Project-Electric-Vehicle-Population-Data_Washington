# Data Analytics Project – Electric Vehicle Population Data (Washington)

## Electric Vehicle Adoption and Sustainable Transportation Analytics

## 1. Project Overview

The transportation industry is undergoing a significant transformation with the increasing adoption of Electric Vehicles (EVs). Growing environmental concerns, climate change, greenhouse gas emissions and dependence on fossil fuels have encouraged governments and automobile manufacturers to promote sustainable transportation through electric mobility.

This project focuses on analyzing Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs) registered in Washington State. The analysis uses the **Electric Vehicle Population Data** published by the Washington State Department of Licensing (DOL).

The primary objective is to explore EV adoption patterns, understand the geographical distribution of registered vehicles, compare different vehicle types and manufacturers, and identify trends in electric vehicle technology and sustainable transportation.

The dataset contains **300,142 records and 16 columns**, including vehicle identification, county, city, model year, manufacturer, vehicle model, electric vehicle type, Clean Alternative Fuel Vehicle (CAFV) eligibility, electric range, legislative district and electric utility information.

The project involves data collection, data cleaning, preprocessing, feature engineering, exploratory data analysis (EDA), statistical analysis and data visualization to extract meaningful insights from the dataset.

## 2. Project Objectives

- Analyze the overall distribution of electric vehicles registered in Washington State.
- Identify the leading electric vehicle manufacturers based on registration counts.
- Compare Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs).
- Examine EV registration trends across different model years.
- Analyze electric driving range and identify differences between vehicle types.
- Study the relationship between vehicle age and electric range.
- Explore geographical EV distribution across counties and cities.
- Identify missing values, unusual records and significant patterns in the dataset.
- Present meaningful insights through static and interactive visualizations.

## 3. Dataset Description

**Dataset:** Electric Vehicle Population Data – Washington

**Source:** Washington State Department of Licensing (DOL)

**Dataset Size:** 300,142 rows × 16 columns

The dataset includes the following information:

- Vehicle Identification Number (VIN)
- County and City
- State and Postal Code
- Model Year
- Vehicle Manufacturer (Make)
- Vehicle Model
- Electric Vehicle Type
- Clean Alternative Fuel Vehicle (CAFV) Eligibility
- Electric Range
- Legislative District
- DOL Vehicle ID
- Vehicle Location
- Electric Utility
- 2020 GEOID

These attributes are used to understand vehicle characteristics, manufacturer distribution, electric driving range and geographical adoption patterns.

## 4. Tools and Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and execution environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations and calculations |
| Matplotlib | Static data visualization |
| Seaborn | Statistical data visualization |
| Plotly | Interactive data visualization |
| GitHub | Project version control and repository hosting |

## 5. Project Workflow

The project follows a structured data analytics workflow:

### 5.1 Data Collection and Understanding
- Load the dataset into Python using Pandas.
- Examine the dataset structure, dimensions and column names.
- Understand numerical and categorical variables.
- Inspect data types and identify missing values.

### 5.2 Data Cleaning and Preprocessing
- Identify and handle missing values.
- Check for duplicate records.
- Correct inappropriate data types.
- Examine zero electric range values and unusual records.
- Apply suitable data cleaning and preprocessing techniques.

### 5.3 Feature Engineering
- Create a new Vehicle Age column using the model year.
- Categorize vehicles based on electric driving range.
- Prepare filtered datasets for specific analyses.
- Create additional derived variables wherever required.

### 5.4 Exploratory Data Analysis (EDA)
- Analyze vehicle distribution by manufacturer.
- Examine BEV and PHEV population distribution.
- Study vehicle registration patterns across model years.
- Explore electric range distribution.
- Analyze EV adoption across counties and cities.
- Compare vehicle characteristics and identify important trends.

### 5.5 Statistical Analysis
- Calculate mean, median, standard deviation, minimum and maximum values.
- Analyze electric range distribution and skewness.
- Compare BEVs and PHEVs based on electric range and vehicle age.
- Perform correlation analysis to understand relationships between numerical variables.
- Identify significant patterns and anomalies.

### 5.6 Data Visualization
Create meaningful visualizations using Matplotlib, Seaborn and Plotly.

**Static Visualizations:**
- Bar Charts
- Pie Charts
- Histograms
- Box Plots
- Scatter Plots
- Line Charts
- Correlation Heatmaps
- Subplots and Combined Dashboards

**Interactive Visualizations using Plotly:**
- Interactive Bar Charts
- Interactive Histograms
- Interactive Scatter Plots
- Interactive Pie Charts
- Interactive Heatmaps
- Combined Interactive Dashboards

Interactive visualizations allow users to explore the data using hover information, zooming, filtering through legends and other interactive features.

## 6. Key Findings and Insights

The analysis revealed several important insights:

- **Manufacturer Distribution:** Tesla is the leading manufacturer, accounting for 122,291 vehicles (40.74% of the total dataset).
- **Vehicle Type Distribution:** BEVs account for 80.58% of registered vehicles, while PHEVs represent 19.42%.
- **Model Year Trends:** Model year 2023 has the highest combined vehicle count, with 61,487 records.
- **Electric Range:** The average positive electric range is approximately 105.27 miles, with a median of 44 miles.
- **Zero Electric Range:** Approximately 65.66% of records have an electric range of zero, requiring separate consideration during range analysis.
- **BEV vs PHEV Comparison:** BEVs have a significantly higher average electric range (200.37 miles) compared to PHEVs (32.27 miles).
- **Geographical Distribution:** King County has the highest number of registered electric vehicles, followed by Snohomish and Pierce counties.

These findings provide insights into EV adoption patterns, manufacturer representation, electric driving capabilities and geographical distribution in Washington State.

## 7. Challenges and Observations

During the data cleaning and analysis process, several data-related challenges were identified:

- Handling missing values across categorical and numerical columns.
- Identifying and interpreting zero electric range records.
- Managing different data types and converting columns appropriately.
- Handling future model-year records while calculating vehicle age.
- Understanding differences between BEV and PHEV electric range distributions.
- Selecting appropriate visualizations for large datasets.
- Interpreting statistical relationships without assuming causation.

These challenges helped improve the understanding of real-world datasets and the importance of proper data preprocessing before performing analysis.

## 8. Conclusion

The Electric Vehicle Population Data – Washington project provides a detailed analysis of electric vehicle registrations and adoption patterns in Washington State.

Through Python-based data cleaning, preprocessing, exploratory data analysis, statistical calculations and visualization, the project identifies important trends in manufacturer distribution, vehicle types, model years, electric driving range and geographical adoption.

The analysis highlights the dominance of BEVs, the leading position of Tesla in the dataset and the significant difference in electric driving range between BEVs and PHEVs.

Overall, this project demonstrates the practical application of Python data analytics techniques in transforming raw data into meaningful insights and supporting data-driven understanding of sustainable transportation.

## 9. Future Scope

The project can be further enhanced through:

- Developing an interactive dashboard using Power BI.
- Performing advanced manufacturer and vehicle model comparisons.
- Analyzing EV adoption trends using updated registration datasets.
- Integrating charging station and electricity infrastructure datasets.
- Applying regression analysis and machine learning techniques to estimate electric driving range.
- Conducting deeper geographical analysis of EV adoption patterns.

## 10. Project Repository

This repository contains the Python notebook, data analysis workflow, visualizations and project documentation related to Electric Vehicle Population Data – Washington.

**Project Category:** Data Analytics

**Programming Language:** Python

**Domain:** Electric Vehicles and Sustainable Transportation

**Status:** Data Analysis and Visualization Completed
