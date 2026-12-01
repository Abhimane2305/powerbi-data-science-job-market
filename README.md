# Data Science Job Market and Salary Analytics Dashboard (Power BI)

An interactive 3-page Power BI dashboard that answers one business question:

> **Which data science roles pay the most, and how do experience level, work mode and company size affect salary?**

Built as if for an HR consulting client that needs to advise companies on hiring and compensation strategy.

## Dashboard preview

| Overview | Salary Analysis |
|---|---|
| ![Overview](screenshots/overview.png) | ![Salary](screenshots/salary.png) |

![Insights](screenshots/insights.png)

## Key insights

1. **Seniority drives pay.** Executives average about $195K versus about $79K at entry level (roughly 2.5x). Senior roles average about $153K.
2. **Remote work is mainstream.** 43.75% of records are fully remote, 51.21% on-site and only 5.03% hybrid.
3. **Hybrid roles are paid noticeably less.** Average salary is about $78K for hybrid versus about $144K on-site and $136K remote (hybrid is a small group, so read with care).
4. **Company size matters.** Medium companies pay the most on average (about $143K), followed by large (about $118K) and small (about $78K).
5. **Core roles dominate.** Data Engineer, Data Scientist and Data Analyst are the three most common job titles.

Overall average salary is about $137.6K and the median is $135K.

## Dataset

- Source: [Data Science Salaries 2023 (Kaggle)](https://www.kaggle.com/datasets/arnabchaki/data-science-salaries-2023)
- 3,755 records, 11 columns (`ds_salaries.csv`)
- Fields: work year, experience level, employment type, job title, salary (USD), employee residence, remote ratio, company location, company size

## What I did

**1. Data preparation (Power Query)**
- Set correct data types and removed unused columns (`salary`, `salary_currency`)
- Replaced short codes with readable labels (for example EN to Entry, SE to Senior, S to Small)
- Created a `Work Mode` column from `remote_ratio` (Remote, Hybrid, On-site)
- Created sort-order columns so Experience Level and Company Size display in logical order
- Added country names for map visuals

**2. DAX measures**
- `Total Jobs`, `Avg Salary`, `Median Salary`, `Max Salary`
- `Remote %` using `CALCULATE` and `DIVIDE`
- `Exec vs Entry Multiple` using `VAR` and `RETURN`
- `Top Paying Role` using `ADDCOLUMNS`, `FILTER`, `TOPN` and `CONCATENATEX` (minimum 10 records per role)

**3. Dashboard design**
- 3 pages: Overview, Salary Analysis, Insights
- Page navigation using shapes with actions, synced slicers (Year, Experience Level, Company Size, Work Mode)
- Custom theme (`DSJobsSoft.json`) for consistent fonts, colours and card styling
- Top N and minimum-record filters so small-sample roles do not distort rankings

## Recommendations

- **Plan compensation by seniority first.** Experience level is the largest salary driver (Executive about 2.5x Entry), so salary bands should be built around levels before job titles.
- **Benchmark hybrid roles carefully.** Hybrid records average far less than remote or on-site roles, so confirm sample size before using them as a benchmark.
- **Look at company size.** Medium companies pay the most on average, so smaller firms competing for talent may need non-salary offers.

## Key DAX

```dax
Remote % =
DIVIDE(
    CALCULATE([Total Jobs], ds_salaries[Work Mode] = "Remote"),
    [Total Jobs]
)

Exec vs Entry Multiple =
VAR ExecAvg  = CALCULATE([Avg Salary], ds_salaries[Experience Level] = "Executive")
VAR EntryAvg = CALCULATE([Avg Salary], ds_salaries[Experience Level] = "Entry")
RETURN FORMAT(DIVIDE(ExecAvg, EntryAvg), "0.0") & "x"
```

## Data limitations

- Each row is a **salary record, not a job posting**.
- Records are concentrated in 2022 and 2023 (about 92%), so the year trend reflects data coverage, **not market growth**.
- About 81% of records are from US-based companies, so results lean towards the US market.
- The dataset has no unique ID, and 1,171 rows are exact duplicates of other rows. They were kept because they may be genuinely identical records, but this may slightly bias averages.

## Future improvements

- Add a Remote Work and Country page with a world map
- Compare salaries in local currency against USD
- Add a larger multi-year dataset to study real market trends

## Tools

Power BI Desktop, Power Query (M), DAX

## Repository contents

```
DS_Jobs_Project/
├── DataScienceJobs.pbix      Power BI report
├── ds_salaries.csv           Source data
├── DSJobsSoft.json           Custom Power BI theme
├── screenshots/              Dashboard images
└── README.md
```

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Download `DataScienceJobs.pbix` and open it.
3. If prompted for the data source, point it to `ds_salaries.csv`.

## Author

**[Your Name]**  |  [LinkedIn](https://www.linkedin.com/in/your-profile)  |  [Email](mailto:your@email.com)
