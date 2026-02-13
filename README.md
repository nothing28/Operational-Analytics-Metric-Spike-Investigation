# Operational Analytics & Metric Spike Investigation

**Advanced SQL Project** | MySQL | Window Functions | Cohort Analysis | KPI Monitoring

![09529f0d-6132-4ad8-be96-e40a07a92164](https://github.com/user-attachments/assets/0619409b-21c7-4321-babd-3a995a187a3a)
  


## Project Overview

Analyzed weekly user engagement, growth, and retention metrics using advanced SQL techniques (window functions, rolling averages, cohort analysis) to investigate and explain sudden KPI **spikes** (or drops).  

The goal was to identify performance fluctuations, root causes of anomalies, and support data-driven operational decisions for product and engineering teams.

**Key Technologies Used**  
- **SQL** (MySQL) – Advanced queries with CTEs, window functions (ROW_NUMBER, LAG, LEAD, SUM OVER), rolling calculations  
- Cohort Analysis & KPI Monitoring  
- Data Modeling & Interpretation  
- (Visualized results in Power BI / Excel for dashboards – screenshots included)

**Business Impact**  
Quick identification of metric anomalies → faster root-cause analysis → improved operational efficiency and user experience.

## Problem Statement

Sudden unexplained spikes (or drops) appeared in key performance indicators:  
- Weekly user engagement  
- User growth rate  
- Retention rates  
- Throughput / activity metrics  

These fluctuations can signal bugs, feature launches, marketing campaigns, external events, or operational issues. The task was to systematically investigate them.

## Approach & Design

1. **Data Understanding**  
   - Tables: events (user actions with timestamps), users (signup/attributes), devices, etc.  
   - Time-based granular data (daily → aggregated to weekly)

2. **Key Analyses Performed**  
   - Weekly user engagement per device / overall  
   - User growth over time (new signups)  
   - Weekly retention & cohort-based retention  
   - 7-day rolling averages for smoothing & spike detection  
   - Throughput metrics (events per user, active users)  
   - Anomaly detection via comparison to baselines / historical trends

3. **SQL Techniques Highlighted**  
   - Window functions for rolling calculations  
   - Cohort grouping (by signup week)  
   - Date truncation & extraction  
   - CTEs for modular, readable queries  
   - Aggregation with GROUP BY + HAVING for filtering spikes

## Key Insights (with Visual Examples)

Here are the main findings from the analysis:

**1. Weekly Engagement Trend**  
Sudden spike in week 31 → 1685 active users (highest observed). Correlated with a product update or seasonal event.

**2. 7-Day Rolling Average & Spike Detection**  
Rolling averages helped smooth noise → clear identification of a throughput spike mid-quarter (possible server-side optimization or campaign).

**3. Cohort Retention Heatmap**  
Retention dropped sharply after week 20 cohort → possible onboarding friction or feature regression.

**4. Overall Conclusion**  
- Spikes often tied to external events (campaigns, releases) or internal changes.  
- Retention decay patterns suggest need for improved user activation flows.  
- Recommendations: automated anomaly alerts + deeper drill-down dashboards.

## SQL Highlights (Excerpts)

```sql
-- Example 1: Weekly User Engagement
SELECT 
    DATE_TRUNC('week', occurred_at) AS week_start,
    COUNT(DISTINCT user_id) AS weekly_active_users
FROM events
GROUP BY 1
ORDER BY 1;

-- Example 2: 7-Day Rolling Average Throughput
WITH daily_throughput AS (
    SELECT 
        DATE(occurred_at) AS dt,
        COUNT(*) AS events
    FROM events
    GROUP BY 1
)
SELECT 
    dt,
    AVG(events) OVER (ORDER BY dt ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS rolling_7d_avg
FROM daily_throughput;

-- Example 3: Cohort Retention (simplified)
SELECT 
    first_week,
    retention_week,
    COUNT(DISTINCT user_id) AS retained_users
FROM (
    -- logic to assign cohort & retention week
) sub
GROUP BY 1, 2;
