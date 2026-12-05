# 🚲 Seoul Bike Rental Data Analysis Dashboard
An interactive Power BI report built to explore bike rental demand in Seoul, focusing on seasons, hourly trends, weather and holidays.

## 📝 Short Description / Purpose
The Seoul Bike Rental Dashboard is a visual and analytical Power BI report that studies 8,760 hourly records to show when and why bike demand changes. It is intended for bike-sharing operators, city transport planners and data analysts who want to plan bike supply better.

## 🛠️ Tech Stack
- 📊 **Power BI Desktop**: report and visuals
- 📗 **Excel**: dataset
- 📁 **Files**: `.pbix` (report), `.xlsx` (data), `.pptx` (presentation), `.jpg` (preview)

## 🗂️ Data Source
Seoul Bike Sharing Demand dataset (UCI Machine Learning Repository).
- 8,760 hourly records, 14 columns
- Rented bike count, date, hour, weather, season, holiday and functioning day

## ✨ Features / Highlights

### • Business Problem
Bike demand changes a lot with time and weather. Poor planning can mean too few bikes at busy hours and idle bikes at quiet ones.

### • Goal of the Dashboard
Identify the main patterns in rental demand through one simple dashboard.

### • Walkthrough of Key Visuals
| Question | Visual | Finding |
|---|---|---|
| Total rentals? | Card | 6.17M |
| Demand by season? | Column | Summer 2.28M (highest), Winter 0.49M (lowest) |
| Peak time? | Line | 6 PM is the highest, with a morning peak at 8 AM |
| Effect of temperature? | Scatter | Average demand rises up to 25–30°C, then falls |
| Holiday vs non-holiday (average per hour)? | Column | 500 vs 715 |
| Effect of rain? | Scatter | Average per hour: 163 with rain vs 739 without |
| Holiday share of total? | Donut | Holidays 3.5%, non-holidays 96.5% |
| Season contribution? | Waterfall | Summer 37%, Autumn 29%, Spring 26%, Winter 8% |

### • Business Impact & Insights
- Keep more bikes available around 8 AM and 5–7 PM
- Schedule major maintenance in winter or late night (around 4–5 AM)
- Use weather forecasts to plan bike supply
- Try holiday and winter offers to lift demand

*Note: the 96.5% non-holiday share is mainly because there are far more non-holiday hours. The average comparison is fairer.*

## 📸 Screenshots / Demo
Dashboard preview:

<img width="1085" height="608" alt="Seoul Bike Rental Data Analysis Report screenshot" src="https://github.com/user-attachments/assets/04bf34af-0d3b-4944-9910-8bf6ce36e23a" />


## 🖥️ How to View
1. Download the `.pbix` file
2. Open it in Power BI Desktop
