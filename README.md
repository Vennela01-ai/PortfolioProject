COVID-19 Data Exploration Project (SQL)

This project focuses on analyzing the global impact of the COVID-19 pandemic using real-world data. The goal was to understand how the virus spread across countries, the severity of outbreaks, and the progress of vaccination efforts. I used SQL to clean, explore, and derive insights from the dataset.

Objective

To analyze COVID-19 case trends, death rates, and vaccination progress across different countries and continents by transforming, aggregating, and joining multiple datasets.

Process & Techniques Used

Data Understanding

Worked with two datasets:
CovidDeaths (cases, deaths, population)
CovidVaccinations (vaccination counts and progress)

Data Cleaning

Checked for missing/incorrect values.

Filtered out irrelevant records (e.g., null locations, continents).

Ensured date formats and numerical values were consistent.

Exploratory Data Analysis (SQL Queries)

Calculated daily and total cases and deaths.

Computed Death Rate (%) to understand severity:

Death Rate = (Total Deaths / Total Cases) × 100

Computed Infection Rate (%) based on population:

Infection Rate = (Total Cases / Population) × 100

Identified countries and continents with highest death and infection ratios.

Used GROUP BY and ORDER BY for ranking and comparisons.

Vaccination Analysis

Joined the deaths and vaccination datasets using country + date.

Used Window Functions to calculate running total of vaccinations over time.

Calculated % of population vaccinated for each location.

Data Visualization Preparation

Created a SQL View to store all processed vaccination data.

This view can directly be imported into Power BI / Tableau for dashboards.

Key Insights

Identified regions where COVID-19 impact was highest.

Compared death rates across countries and continents to understand health outcomes.

Analyzed how quickly different regions rolled out vaccinations.

Observed relationship between vaccination progress and decreasing case severity over time.

Skills Demonstrated

SQL Joins

CTEs (Common Table Expressions)

Window Functions (SUM OVER)

Aggregations & Grouping

Views Creation

Data Cleaning & Exploration Thinking
