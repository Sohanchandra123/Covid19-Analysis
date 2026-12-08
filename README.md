# COVID-19 Data Exploration — SQL Server

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Dataset](https://img.shields.io/badge/Data-Our%20World%20in%20Data-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Exploratory analysis of global COVID-19 **cases, deaths and vaccinations** with Microsoft SQL Server (T-SQL). The project joins two large datasets, from Our World in Data, to measure infection and mortality rates by country and continent, and tracks the vaccine rollout with rolling window calculations.

---

## Questions explored

| # | Question | Technique |
|---|----------|-----------|
| 1 | What is the likelihood of dying if you contract COVID in a given country? | Ratio of `total_deaths / total_cases` |
| 2 | What percentage of each population has been infected? | Ratio of `total_cases / population` |
| 3 | Which countries have the highest infection rate relative to population? | `GROUP BY` + `MAX` aggregates |
| 4 | Which countries and continents have the highest death counts? | `CAST`, aggregation, `NULL` filtering |
| 5 | What are the global totals and the overall case-fatality rate? | Global `SUM` over daily new cases and deaths |
| 6 | How many people have been vaccinated over time in each country? | `JOIN` + **window function** `SUM() OVER (PARTITION BY … ORDER BY …)` |
| 7 | What is the rolling percentage of the population vaccinated? | **CTE** and **temporary table** approaches |

## SQL skills demonstrated

- **Joins** across deaths and vaccinations tables on `location` + `date`
- **Window functions** for running totals
- **CTEs** (`WITH PopvsVac AS (...)`) and **temp tables** (`#PercentPopulationVaccinated`)
- **Type conversion** (`CAST … AS INT/BIGINT`) to handle text-typed numeric columns and overflow
- **Aggregations** and data-quality filtering (excluding continent-level rows where `continent IS NULL`)

## Repository structure

```
.
├── sql/
│   └── covid19_analysis.sql      # All exploration queries
├── data/
│   ├── Covid_Deaths.xlsx         # Cases & deaths by country/date
│   └── Covid_Vaccinations.xlsx   # Vaccinations by country/date
├── LICENSE
└── README.md
```

## How to run

1. Create a database named `Covid19` in SQL Server (Express or Developer edition are free).
2. Import `data/Covid_Deaths.xlsx` as table **`CovidDeaths`** and `data/Covid_Vaccinations.xlsx` as **`CovidVaccinations`**. Use the *SQL Server Import and Export Wizard* or Azure Data Studio's *Import Wizard*.
3. Open `sql/covid19_analysis.sql` in SSMS or Azure Data Studio and run the queries one at a time.

## Data source

[Our World in Data, COVID-19 dataset](https://ourworldindata.org/covid-deaths)

## License

Code: [MIT](LICENSE) © Sohan Chandra. Data © Our World in Data (CC BY 4.0).
