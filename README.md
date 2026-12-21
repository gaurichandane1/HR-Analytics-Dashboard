# HR Analytics: Employee Attrition Dashboard (Power BI)

An interactive Power BI dashboard that explores **why employees leave** a company and which groups are most at risk, so HR can plan retention actions.

## Business Problem
Employee attrition is expensive. This project answers: *How many employees leave, who leaves the most, and which factors are linked to leaving?*

## Dataset
- **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)
- **Size:** 1,470 employees, 35 columns
- **Key columns:** Age, Attrition, Department, JobRole, MonthlyIncome, OverTime, MaritalStatus, BusinessTravel, YearsAtCompany, JobLevel, StockOptionLevel

## Tools Used
- **Power BI Desktop:** dashboard and visuals
- **Power Query:** data cleaning and transformation
- **DAX:** KPI and comparison measures
- **GitHub:** version control and portfolio

## What I Did
1. Loaded the CSV into Power BI and cleaned it in Power Query (removed constant/ID columns, fixed data types).
2. Created helper columns: `AttritionFlag` (1/0) and `AgeGroup` (18-29, 30-39, 40-49, 50+).
3. Wrote DAX measures for Total Employees, Attrition Count, Attrition %, Overtime comparison and average income (see [`docs/dax_measures.md`](docs/dax_measures.md)).
4. Built a one-page dashboard with KPI cards, six charts and four slicers (Gender, Marital Status, Education Field, Department).

## Dashboard Screenshots
![Dashboard Overview](screenshots/01_dashboard_overview.png)
![Filtered View](screenshots/02_filtered_view.png)

## Key Insights
| Area | Finding |
|---|---|
| Overall | 237 of 1,470 employees left, an attrition rate of **16.1%** |
| Overtime | Overtime workers leave at **30.5%** vs **10.4%** for others (about 3x higher) |
| Age | Employees aged 18-29 have the highest attrition (**27.9%**); ages 40-49 the lowest (9.7%) |
| Department | Sales is highest (**20.6%**), then HR (19.0%) and R&D (13.8%) |
| Job role | Sales Representatives leave at **39.8%**; Research Directors at only 2.5% |
| Marital status | Single employees leave at **25.5%** vs 12.5% married and 10.1% divorced |
| Business travel | Frequent travellers leave at **24.9%** vs 8.0% for non-travellers |
| Stock options | No stock options: **24.4%** attrition vs 9.4% with level 1 options |
| Income | Leavers earn less on average (4,787 vs 6,833 per month) |
| Tenure | Attrition is about 35% in the first two years and drops to about 10% after year 5 |

## Recommendations
- Review overtime policies and workload in high-attrition teams.
- Build onboarding and mentoring programmes for employees in their first two years.
- Review pay and stock-option plans for entry-level and sales roles.
- Run stay interviews for Sales Representatives.

## Project Structure
```
hr-analytics-powerbi/
├── README.md
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── powerbi/
│   └── HR_Attrition_Dashboard.pbix
├── screenshots/
│   ├── 00_dashboard_layout_blueprint.png
│   ├── 01_dashboard_overview.png
│   └── 02_filtered_view.png
└── docs/
    ├── dax_measures.md
    └── PowerBI_Build_Steps.pdf
```

## How to Open
1. Install Power BI Desktop (free, Windows).
2. Open `powerbi/HR_Attrition_Dashboard.pbix`.
3. If Power BI asks for the data source, point it to `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`.

## Author
**Gauri Ashok Chandane** | GitHub: [gaurichandane1](https://github.com/gaurichandane1)
