# 🏙️ Smart City & Urban Mobility Analytics Dashboard

**Power BI Individual Project | Urban Planning | Transportation Analytics**

## 📌 1. Project Overview

The **Smart City & Urban Mobility Analytics Dashboard** is an interactive Power BI project developed to analyze traffic patterns and understand how traffic volume changes across different time periods and weather conditions.

The project uses the Metro Interstate Traffic Volume dataset to explore hourly traffic trends, identify peak and low-traffic periods, compare weekday and weekend patterns, and study relationships between weather conditions and traffic volume.

The main objective is to transform raw traffic data into meaningful insights that can support data-driven urban mobility planning and traffic-management decisions.

## 🎯 2. Business Problem

Traffic patterns change throughout the day depending on time, day of the week, and weather conditions.

Urban planners and traffic-management teams need to understand:

- When does traffic volume reach its highest and lowest levels?
- Which days experience higher average traffic?
- How does traffic volume change during different hours?
- Are traffic patterns different on weekdays and weekends?
- How is traffic volume associated with different weather conditions?
- What patterns can help support better traffic-management planning?

This project explores these questions through interactive dashboards and data analysis.

## 🎯 3. Project Objectives

- Analyze historical traffic volume patterns.
- Identify peak and low-traffic hours.
- Compare traffic across weekdays and weekends.
- Understand hourly, daily, monthly, and yearly trends.
- Explore the relationship between weather conditions and traffic volume.
- Build interactive dashboards using Power BI.
- Create DAX measures to calculate important traffic KPIs.
- Present business insights through visualizations.

## 📂 4. Dataset Information

**Dataset Name:** Metro Interstate Traffic Volume

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/rajeevw/metro-interstate-traffic-volume

The dataset contains hourly traffic observations along with date/time and weather-related information.

### Important Dataset Columns

| Column | Description |
|---|---|
| Date_Time | Date and time of observation |
| Traffic_Volume | Recorded traffic volume |
| Temp | Temperature |
| Rain_1h | Rainfall in the previous hour |
| Snow_1h | Snowfall in the previous hour |
| Clouds_All | Cloud coverage percentage |
| Weather_Main | Main weather category |
| Weather_Description | Detailed weather description |

*Column names above are descriptive. Check the actual names in your Power BI model.*

## 🛠️ 5. Tools & Technologies

- **Power BI Desktop:** Dashboard development and data visualization.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculated measures and analytical calculations.
- **Microsoft Excel:** Dataset inspection and preparation.
- **Git & GitHub:** Project version control and portfolio publishing.

## 🔄 6. Project Workflow

The project follows these stages:

1. **Data Collection:** Download the Metro Interstate Traffic Volume dataset from Kaggle.
2. **Data Inspection:** Understand the dataset structure, columns, data types, and missing values.
3. **Data Cleaning:** Review and prepare data using Power Query.
4. **Data Transformation:** Prepare date, time, weekday, month, and other analytical fields.
5. **Data Modeling:** Organize the data and create calculated columns and measures.
6. **DAX Calculations:** Develop measures for traffic KPIs and comparisons.
7. **Dashboard Development:** Build three interactive report pages.
8. **Business Analysis:** Interpret traffic patterns and weather-related relationships.
9. **Documentation:** Document the project workflow, measures, and findings.
10. **GitHub Publishing:** Maintain the project files and documentation in GitHub.

## 📊 7. Dashboard Pages

### Page 1 – Traffic Overview

**Purpose:** Provides an overall understanding of traffic volume and historical trends.

Key elements:
- Total Traffic Observations.
- Average Traffic Volume.
- Maximum Traffic Volume.
- Total Traffic Volume.
- Average traffic by year.
- Average traffic by hour.
- Traffic comparison by weather condition.
- Weekday vs. weekend analysis.

**Business Value:** Helps understand overall traffic behavior and identify broad traffic patterns.

### Page 2 – Peak Hours & Traffic Patterns

**Purpose:** Analyzes traffic volume across different hours and days.

Key elements:
- Highest Average Traffic Hour.
- Lowest Average Traffic Hour.
- Average traffic by weekday.
- Average traffic by peak period.
- Hourly traffic patterns by day of the week.
- Average traffic by hour of the day.

**Business Value:** Helps identify recurring high-traffic periods and understand daily traffic patterns for traffic-management planning.

### Page 3 – Weather & Traffic Relationship

**Purpose:** Explores the relationship between weather conditions and traffic volume.

Key elements:
- Average traffic by weather condition.
- Temperature-based traffic analysis.
- Rainfall and traffic comparison.
- Snowfall and traffic comparison.
- Traffic volume distribution.

**Business Value:** Helps explore how different weather conditions are associated with traffic-volume changes.

## 📐 8. DAX Measures & Calculations

The project uses DAX measures to calculate important traffic indicators.

| Measure | Purpose |
|---|---|
| Total Observations | Counts traffic records |
| Average Traffic Volume | Calculates average traffic |
| Maximum Traffic Volume | Identifies the highest traffic volume |
| Selected Period Traffic | Calculates traffic for the selected reporting period |
| Traffic Difference from Overall Average | Compares selected traffic with the overall average |
| Traffic Ranking | Ranks traffic hours or categories |

Additional calculated columns are used where required for time periods, weekday ordering, temperature ranges, and traffic categories.

*Refer to `Documentation/DAX_Measures.md` for the measure documentation. Add the exact DAX formulas from your Power BI model before publishing.*

## 💡 9. Key Business Insights

The dashboard supports analysis of the following areas:

1. **Hourly Traffic Patterns:** Understand how traffic volume changes throughout the day and identify high- and low-traffic hours.
2. **Weekday and Weekend Comparison:** Examine differences in average traffic across weekdays and weekends.
3. **Weather Relationships:** Compare average traffic volume across weather categories and precipitation conditions.
4. **Time-Based Trends:** Explore how traffic volume changes across years, months, and days.
5. **Traffic Distribution:** Categorize observations into different traffic-volume ranges.

### Potential Business Recommendations

- Use recurring peak-hour patterns to support traffic-management planning.
- Consider weekday and weekend differences when planning traffic operations.
- Review weather-related traffic patterns when analyzing unusual traffic changes.
- Use historical trends to support future urban mobility discussions.

## 🎛️ 10. Dashboard Features

- Interactive slicers and filters.
- KPI cards for important traffic indicators.
- Time-based traffic analysis.
- Weather-based comparisons.
- Multiple visualization types.
- Cross-filtering between visuals.
- Interactive report navigation.

## 📁 11. GitHub Project Structure

```text
Smart-City-Urban-Mobility-Analytics/
│
├── README.md
│
├── Data/
│   ├── Raw/
│   └── Cleaned/
│
├── Dashboard/
│   └── Smart_City_Urban_Mobility.pbix
│
├── Screenshots/
│   ├── Page1_Traffic_Overview.png
│   ├── Page2_Peak_Hours.png
│   └── Page3_Weather_Analysis.png
│
└── Documentation/
    ├── DAX_Measures.md
    ├── Data_Cleaning_Steps.md
    └── Business_Insights.md
```

## ⚙️ 12. How to Use This Project

1. Clone or download this GitHub repository.
2. Open the `.pbix` file using Power BI Desktop.
3. If required, update the dataset source path in Power Query.
4. Apply changes and refresh the data.
5. Explore all three dashboard pages.
6. Use slicers and filters to analyze different traffic periods and weather conditions.

## ⚠️ 13. Project Limitations

- The dataset represents traffic observations from a specific monitoring location, not an entire city's road network.
- The dataset does not contain detailed accident records or public transportation ridership information.
- Weather comparisons identify associations and do not establish that weather directly causes traffic changes.
- The dashboard reflects the historical period available in the dataset.

## 🏁 14. Conclusion

The Smart City & Urban Mobility Analytics Dashboard demonstrates how Power BI, Power Query, and DAX can be used to transform raw traffic data into interactive visual insights.

By analyzing traffic patterns across different hours, days, and weather conditions, the project provides a structured view of urban traffic behavior and supports data-driven discussions around mobility and traffic management.

## 👨‍💻 15. Author

**Banka Yogesh Varma**

Aspiring Data Analyst

**Technical Skills:** Power BI | SQL | Python | Excel | DAX | Data Cleaning | Data Visualization

- GitHub: https://github.com/YOGESHVA
- Project Repository: https://github.com/YOGESHVA/Smart-City-Urban-Mobility-Analytics

---

⭐ If you find this project useful, feel free to explore the dashboard and documentation.