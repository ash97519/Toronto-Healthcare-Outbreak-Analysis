# Toronto Healthcare Outbreak Analysis (2024–2025)

## Overview
This project analyzes disease outbreaks across Toronto healthcare institutions from
October 10, 2024 to October 9, 2025. The goal is to identify seasonal patterns, outbreak
severity, environmental influences, and dominant causative agents to support
data-driven planning for Public Health Ontario (PHO) and the City of Toronto.

## Objectives
- Identify months with above-average outbreak counts.
- Analyze outbreak severity using duration metrics.
- Examine relationships between minimum temperature and outbreaks.
- Identify dominant causative agents during high-risk months.
- Provide actionable, seasonally informed recommendations.

## Data Sources
- City of Toronto: Healthcare outbreak records (dates, locations, causes)
- Government of Canada: Daily weather data (Toronto Pearson Airport – YYZ)

## Data Preparation
- Filtered both datasets to the study timeframe.
- Appended 2024 and 2025 data into consolidated tables.
- Created calculated DAX column for outbreak duration:
  Duration of Outbreak (Days) =
  DATEDIFF([Date Outbreak Began], [Date Declared Over], DAY)
- Built date-based relationships between outbreak and weather tables.

## Data Quality
- Weather data: 365 daily records, no missing rows
- Outbreak data: ~1,000 records, no deletions required
- High confidence due to government-maintained sources

## Measures & KPIs
- Outbreaks by Month
- Average Monthly Outbreak Count
- Average Outbreak Duration
- Average Duration by Month
- Minimum Temperature on Outbreak Days
- Outbreak Count by Causative Agent
- Outbreak Count by Type of Outbreak

## Dashboards

1. **Number of Outbreaks by Month (with yearly average reference)**  

This dashboard shows the number of outbreaks by month using a column chart, making it easy to compare which months have more outbreaks. An average line highlights months that are above or below the yearly average. Users can select one or more months using the slicer, which updates the dashboard. The total outbreaks card displays the total number of outbreaks for the selected months, while the map updates to show how outbreak locations change based on the selected time period.

<img width="975" height="410" alt="image" src="https://github.com/user-attachments/assets/92041dea-fb2e-46ce-b18e-0c7caca1a532" />

&nbsp;
2. **Average Outbreak Duration by Month**  

This dashboard focuses on how long outbreaks last throughout the year. A column chart displays the average outbreak duration by month, with an average line highlighting months where outbreaks last longer than usual. Users can filter the data using a month slicer or an outbreak duration slider. The dashboard also shows the average outbreak duration and the total number of outbreak days for the selected filters. A map is included to show how outbreak locations increase or decrease as different months or duration ranges are selected.

<img width="975" height="496" alt="image" src="https://github.com/user-attachments/assets/e2bd22ff-440a-41e4-b13e-28dcfb11cdba" />

&nbsp;

3. **Outbreak Causes and Types (Nov–Mar focus), Geospatial maps of outbreak locations**  

This dashboard explores the causes of outbreaks and how they relate to time and weather. Users can filter the data by selecting months between November and March. Tables display the most common causative agents and group them by outbreak type based on where they affect the body. A line chart shows changes in average minimum temperature over time, helping users see how colder months align with outbreak patterns.

<img width="975" height="722" alt="image" src="https://github.com/user-attachments/assets/f5d4ce74-9266-4448-9986-557ef74d7a3e" />
 
## Results Analysis & Recommendations (Summary)

Analysis of outbreak data across a 12-month period reveals clear seasonal patterns in outbreak frequency, duration, and causative agents. Outbreak counts peak in December, February, and March, indicating increased system pressure during colder months and supporting the assumption of seasonality. In contrast, outbreak severity, measured by duration, is highest in November, December, February, March, and August, showing that months with fewer outbreaks can still experience prolonged and resource-intensive events. August appears to be an outlier, likely influenced by external factors, highlighting the limitation of a single-year dataset.

Colder months (November–March) consistently show below-average minimum temperatures, which align with higher outbreak frequency and longer durations. This suggests a potential relationship between environmental conditions and outbreak activity. Additionally, outbreaks during high-risk months are driven by a small number of recurring causative agents, likely respiratory and gastrointestinal pathogens, indicating predictable seasonal pathogen patterns.

### Recommendations
To improve outbreak preparedness and response, Public Health Ontario (PHO) and the City of Toronto should adopt seasonally informed planning, including:
- Increasing surveillance, staffing, and resource allocation ahead of peak winter months
- Preparing pathogen-specific response kits (e.g., respiratory and gastrointestinal)
- Implementing weather-adjusted operational strategies to reduce system strain and improve response times

These targeted measures can support more efficient outbreak management and better allocation of public health resources during high-risk periods.
