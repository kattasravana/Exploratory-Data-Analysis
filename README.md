# SQL Exploratory Data Analysis (EDA) Project

Exploring a sales data warehouse with SQL to understand its structure,
key metrics, and top and bottom performers.

## Objectives
- Profile the database structure and data boundaries
- Separate dimensions from measures
- Calculate headline business KPIs
- Compare performance across categories and rank top and bottom performers

## Tech Stack
SQL Server | SSMS | GitHub

## Analysis Workflow
| Step | Script | Techniques |
|------|--------|-----------|
| Database exploration | `01_database_exploration.sql` | `INFORMATION_SCHEMA` |
| Dimensions exploration | `02_dimensions_exploration.sql` | `DISTINCT` |
| Date exploration | `03_date_exploration.sql` | `MIN`, `MAX`, `DATEDIFF` |
| Measures exploration | `04_measures_exploration.sql` | `SUM`, `AVG`, `COUNT` |
| Magnitude analysis | `05_magnitude_analysis.sql` | `GROUP BY` |
| Ranking analysis | `06_ranking_analysis.sql` | `ORDER BY`, `TOP`, `RANK` |

## Key Insights
- Business Key Metrics  
![Key metrics report](Docs/key_metrics_report.png.png)

- Top 5 products
![Revenue by Top 5 products](Docs/ranking_by_revenue.png)

- Revenue by Category
![Revenue by Category](Docs/Revenue_by_category.png)

## How to Run
1. Clone the repo
2. Run `scripts/00_init_database.sql` and load the CSVs from `datasets/`
3. Run the scripts in numbered order

## Credits
Based on the Data With Baraa SQL bootcamp project by Baraa Khatib Salkini.

## About Me
**Sravan** | Aspiring Data Analyst
[LinkedIn](https://linkedin.com/in/sravana-satya-kumar-katta-29b262239)
