# 🚲 Seoul Bike Rental Analysis Dashboard

A Power BI report exploring how season, time of day, weather and holidays affect bike rentals in Seoul.

<img width="1087" height="611" alt="image" src="https://github.com/user-attachments/assets/7e7405ca-9f31-4e51-9294-70ecf99a6b6d" />


## 📌 Purpose
To find when bike demand rises or falls, so that bike availability and maintenance can be planned better.

## 🛠️ Tech Stack
- 📊 **Power BI Desktop**: report and visuals
- 📗 **Excel**: dataset
- 📁 **Files**: `.pbix` (report), `.xlsx` (data), `.pptx` (presentation), `.jpg` (preview)

## 🗂️ Data Source
Seoul Bike Sharing Demand dataset (UCI Machine Learning Repository).
- 8,760 hourly records, 14 columns
- Rented bike count, date, hour, weather, season, holiday and functioning day

## ✨ Features / Highlights

### Business Problem
Bike demand changes a lot with time and weather. Poor planning can mean too few bikes at busy hours and idle bikes at quiet ones.

### Goal
Identify the main patterns in rental demand through one simple dashboard.

### Key Visuals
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

### 💡 Business Impact & Insights
- Keep more bikes available around 8 AM and 5–7 PM
- Schedule major maintenance in winter or late night (around 4–5 AM)
- Use weather forecasts to plan bike supply
- Try holiday and winter offers to lift demand

*Note: the 96.5% non-holiday share is mainly because there are far more non-holiday hours. The average comparison is fairer.*

## 🖥️ How to View
1. Download the `.pbix` file
2. Open it in Power BI Desktop
