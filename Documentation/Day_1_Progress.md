# Day 1 – Project Progress

## Project Name
Wind Farm Aerodynamics & Telemetry Fraud Analytics

## Objective
Investigate suspicious wind turbine telemetry and contractor billing patterns to identify possible inconsistencies between wind speed, rotor RPM, power output, and maintenance invoices.

## Tools Used
- Microsoft Excel
- Power Query
- Python
- SQL
- Power BI
- GitHub

## Progress Completed

### Task 1 – Connect CSV to Power Query
- Imported `nexlyra_wind_farm_100k_iffat.csv` into Microsoft Excel.
- Opened the dataset in Power Query Editor.
- Confirmed that the data was accessible for transformation.

**Status:** Completed

### Task 2 – Create a 10% Sample
- Created a separate referenced query named `WindFarm_10_Percent_Sample`.
- Used `Table.RowCount` to calculate the total number of records.
- Used `Number.RoundDown` to calculate 10% of the dataset.
- Used `Table.FirstN` to select the sample.
- Used `Table.Buffer` to buffer the sample.
- Verified that the sample calculation returned 10,000 rows.

**Status:** 10,000-row sample calculation verified; final table restoration to be confirmed.

## GitHub Progress
- Created a GitHub repository.
- Added the project README.
- Created the Documentation folder.
- Started documenting daily project progress.

## Current Project Status
Day 1 – In Progress

More data cleaning, transformation, analysis, and documentation tasks will be added as the project progresses.

## Author
Iffat Jabin
