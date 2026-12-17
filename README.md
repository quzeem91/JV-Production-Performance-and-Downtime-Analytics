# JV Production Performance & Downtime Analytics

An interactive Power BI report for monitoring oil and condensate production against target and examining downtime across assets, regions, joint ventures, and product types. It pinpoints production shortfalls and flags reliability issues for operational teams to investigate.

[![JV3 Production Performance Dashboard — Executive Summary](Assets/executive-summary.png)](https://app.powerbi.com/view?r=eyJrIjoiNDBlMWRkYTYtNGE1ZS00NDRlLWE3ZjctYjJiODE5MDBmODk4IiwidCI6IjViMmFkZmYyLTdkMzctNDcyMS05M2FiLTYyNGZmMDYyNmRjMCJ9)

## Business question

How closely is production meeting target, and which regions, assets, and downtime patterns are associated with performance gaps?

**Reporting period:** January 2023–December 2025  

## Report Objectives

- Compare actual production with target and track achievement over time.
- Identify regional and asset-level performance differences.
- Make planned and unplanned downtime visible alongside production.
- Provide interactive filtering by year, product, and operational dimensions.


## Report pages



### Executive Summary

[![JV3 Production Performance Dashboard — Executive Summary](Assets/executive-summary.png)](https://app.powerbi.com/view?r=eyJrIjoiNDBlMWRkYTYtNGE1ZS00NDRlLWE3ZjctYjJiODE5MDBmODk4IiwidCI6IjViMmFkZmYyLTdkMzctNDcyMS05M2FiLTYyNGZmMDYyNmRjMCJ9)


### Downtime Analysis

[![JV3 Production Performance Dashboard — Downtime Analysis](Assets/downtime-analysis.png)](https://app.powerbi.com/view?r=eyJrIjoiNDBlMWRkYTYtNGE1ZS00NDRlLWE3ZjctYjJiODE5MDBmODk4IiwidCI6IjViMmFkZmYyLTdkMzctNDcyMS05M2FiLTYyNGZmMDYyNmRjMCJ9)

## Data model

The model uses `FactProduction` as the production and downtime fact table, related to asset, product, and date dimensions.

| Table | Role | Example fields |
|---|---|---|
| `FactProduction` | Production and downtime fact table | `Date`, `AssetID`, `ProductID`, `ActualProduction`, `TargetProduction`, `PlannedDowntimeHours`, `UnplannedDowntimeHours`, `TotalDowntimeHours`, `ProductionDays` |
| `DimAsset` | Asset and operating context | `AssetID`, `AssetName`, `JVName`, `Operator`, `Region`, `AssetType` |
| `DimProduct` | Product attributes | `ProductID`, `ProductName`, `Unit` |
| `Date` | Date filtering and time grouping | `Date`, `Year`, `Month`, `MonthNum` |
| `_Measures` | Central measure table | Production and downtime measures |
| `DimParam` | Field parameter table | `DimParam`, `DimParam Fields`, `DimParam Order` |

Active many-to-one relationships connect `FactProduction` to `DimAsset`, `DimProduct`, and `Date`, with single-direction filtering toward the fact table.




## Access Report & Project Files📥

-  **Interactive Report:** 📊 [Open Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiNDBlMWRkYTYtNGE1ZS00NDRlLWE3ZjctYjJiODE5MDBmODk4IiwidCI6IjViMmFkZmYyLTdkMzctNDcyMS05M2FiLTYyNGZmMDYyNmRjMCJ9)
-  **Power BI File:** 💻 [Download PBIX](Assets/jv-production-and-downtime-report.pbix)



## 👨‍💻 Author

**Quzeem Olamide**

Data & BI Analyst

🌐 [Portfolio](https://quzeem91.github.io) · 💼 [LinkedIn](https://linkedin.com/in/olamidequzeem91) · 🐙 [GitHub](https://github.com/quzeem91)



