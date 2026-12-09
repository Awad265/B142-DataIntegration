# B142 Data Integration: UK Road Safety Pipeline (Spark / Databricks)

Spark pipeline that ingests, cleans and integrates the UK road safety (STATS19) collision,
vehicle and casualty files, writes the result to Parquet and answers questions with Spark SQL.

## Dataset

UK Road Safety Data, Department for Transport (STATS19), Open Government Licence v3.0.
Last 5 years files (2021 to 2025):

- Collisions: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-collision-last-5-years.csv
- Vehicles: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-vehicle-last-5-years.csv
- Casualties: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-casualty-last-5-years.csv
- Data guide: https://assets.publishing.service.gov.uk/media/6ab2a71d997a4b2950cced58/dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx
- Dataset page: https://www.gov.uk/government/statistical-data-sets/road-safety-open-data


## How to run

Environment: Databricks Free Edition (serverless compute), Unity Catalog.

The whole pipeline is in one notebook, `B142_Data_Integration`, split into parts 00 to 07.

1. Run the first cells (part 00) to create the schema and the volume, then upload the three CSV files
   and the data guide (.xlsx) to the volume `b142.road_safety.raw`.
2. Run the notebook with Run all. It installs `openpyxl` with `%pip` at the start to read the data guide.

## Results

Integrated Parquet (62.6 MB) against the three raw CSV files (255.1 MB). Query timings at this size
(about 650,000 rows) were within noise, so no speed advantage is claimed.

![Fatal or serious share by year](figures/fig1_ksi_by_year.png)
![Casualties by hour of day](figures/fig2_casualties_by_hour.png)
![Fatal or serious share by light conditions](figures/fig3_light_conditions.png)
![Fatal or serious share by casualty type](figures/fig4_casualty_type.png)
