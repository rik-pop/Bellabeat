# Bellabeat Smart Device Usage Analysis

## Project Overview
This project analyzes smart device usage data to uncover behavioral trends that inform marketing and product strategy for Bellabeat, a women-focused wellness technology company.

Using public Fitbit fitness tracker data, the analysis explores how users engage with activity tracking, sleep monitoring, and daily wellness behaviors. Insights are translated into clear, data-backed recommendations aligned with Bellabeat’s Leaf device and mobile app ecosystem.

---

## Business Objective
Bellabeat leadership believes that understanding how consumers use smart devices can unlock new growth opportunities.

This analysis aims to:
- Identify trends in smart device usage
- Translate those trends into insights relevant to Bellabeat customers
- Provide actionable recommendations for marketing and product strategy

---

## Data Sources
**Fitbit Fitness Tracker Data (CC0: Public Domain)**  
- 30 Fitbit users  
- Daily activity, steps, calories, and sleep data  
- Source: Kaggle (Mobius dataset)

Limitations:
- Small sample size
- No demographic identifiers
- Short observation window

Findings are treated as directional insights suitable for experimentation rather than population-level inference.

---

## Tools & Skills Demonstrated
- SQL (data cleaning, joins, aggregation)
- Exploratory Data Analysis
- Behavioral segmentation
- Data visualization (Tableau / Power BI)
- Business insight translation
- Executive communication

---

## Repository Structure
/bellabeat-analysis
│
├── README.md
├── sql/
│   ├── data_cleaning.sql
│   ├── exploratory_analysis.sql
│   └── insights.sql
├── visuals/
│   └── dashboard_screenshots/
├── presentation/
│   └── Bellabeat_Executive_Insights.pdf

---

## Key Insights
- User engagement is inconsistent and habit-based
- Moderate, consistent activity correlates with better sleep
- Weekend behavior differs significantly from weekdays
- Many users underutilize available tracking features

---

## Strategic Recommendations
- Reposition marketing around consistency and habit formation
- Segment users by engagement behavior, not demographics
- Increase in-app education on underused features
- Deploy weekend-specific engagement campaigns

---

## data_cleaning.sql
-- Remove duplicate daily records
CREATE TABLE cleaned_daily_activity AS
SELECT DISTINCT *
FROM daily_activity
WHERE total_steps > 0;

-- Validate sleep data
CREATE TABLE cleaned_sleep AS
SELECT *
FROM sleep_data
WHERE total_sleep_minutes BETWEEN 60 AND 1440;

## exploratory_analysis.sql
-- Average steps by weekday
SELECT
  EXTRACT(DAYOFWEEK FROM activity_date) AS weekday,
  AVG(total_steps) AS avg_steps
FROM cleaned_daily_activity
GROUP BY weekday
ORDER BY weekday;

-- Activity vs sleep relationship
SELECT
  da.user_id,
  AVG(da.total_steps) AS avg_steps,
  AVG(sd.total_sleep_minutes) AS avg_sleep
FROM cleaned_daily_activity da
JOIN cleaned_sleep sd
  ON da.user_id = sd.user_id
 AND da.activity_date = sd.sleep_date
GROUP BY da.user_id;

## insights.sql
-- User segmentation by activity level
SELECT
  user_id,
  CASE
    WHEN AVG(total_steps) < 5000 THEN 'Low Activity'
    WHEN AVG(total_steps) BETWEEN 5000 AND 10000 THEN 'Moderate Activity'
    ELSE 'High Activity'
  END AS activity_segment
FROM cleaned_daily_activity
GROUP BY user_id;


## Author
Rik Popat
Data Analyst | SQL | BI | Business Analytics





