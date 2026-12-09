# B142 Data Integration: UK Road Safety Pipeline (Spark / Databricks)

Spark pipeline that ingests, cleans and integrates the UK road safety (STATS19) collision,
vehicle and casualty files, writes the result to Parquet and answers questions with Spark SQL.

- Student: Muhammad Awad Nadeem
- Repository: https://github.com/Awad265/B142-DataIntegration
- Report: B142_Report.pdf
- Video demonstration: (link to be added)

## Dataset

UK Road Safety Data, Department for Transport (STATS19), Open Government Licence v3.0.
Last 5 years files (2021 to 2025):

- Collisions: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-collision-last-5-years.csv
- Vehicles: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-vehicle-last-5-years.csv
- Casualties: https://data.dft.gov.uk/road-accidents-safety-data/dft-road-casualty-statistics-casualty-last-5-years.csv
- Data guide: https://assets.publishing.service.gov.uk/media/6ab2a71d997a4b2950cced58/dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx
- Dataset page: https://www.gov.uk/government/statistical-data-sets/road-safety-open-data



| Table | Rows | Key |
|---|---|---|
| Collisions | 513,801 | collision_index |
| Vehicles | 937,265 | collision_index, vehicle_reference |
| Casualties | 652,821 | collision_index, vehicle_reference, casualty_reference |

## How to run

Environment: Databricks Free Edition (serverless compute), Unity Catalog.

The whole pipeline is in one notebook, `B142_Data_Integration`, split into parts 00 to 07.

1. Run the first cells (part 00) to create the schema and the volume, then upload the three CSV files
   and the data guide (.xlsx) to the volume `b142.road_safety.raw`.
2. Run the notebook with Run all. It installs `openpyxl` with `%pip` at the start to read the data guide.

| Part | What it does |
|---|---|
| 00_setup | Creates the schema and volume |
| 01_explore | File listing, row and column counts, counts by year, key and orphan checks |
| 02_clean | Cleans collisions, vehicles and casualties; saves the three cleaned tables |
| 03_integrate | Builds the code lookup table from the data guide, joins the three tables, decodes codes |
| 04_etl_parquet | Writes Parquet partitioned by collision_year; size and timing comparison with CSV |
| 05_analytics | Spark SQL queries |
| 06_visuals | Charts saved to figures/ |
| 07_json_output | Writes yearly severity counts as nested JSON, reads them back and flattens them |

Tables created: `b142.road_safety.collision_clean`, `vehicle_clean`, `casualty_clean`,
`code_lookup`, `casualty_full` (one row per casualty, 97 columns).
Parquet output: `/Volumes/b142/road_safety/curated/casualty_full`.
JSON output: `/Volumes/b142/road_safety/curated/json/severity_by_year`.

## Cleaning decisions

- Columns ending in `_historic` are dropped (old 2011 specification data); the newer columns hold the
  converted data for all years. Also dropped: `local_authority_district`.
- `-1` means "Data missing or out of range" in the data guide and is set to null, except:
  - `junction_control` is set to 0 when `junction_detail` is 0 (no junction), the remaining `-1` become null.
  - `speed_limit` 99 (unknown) is set to null.
  - `propulsion_code` -1 is kept because the guide labels it "Undefined".
- `age_of_vehicle` is empty for 2025 and should not be used for that year.
- `driver_distance_banding` and `casualty_distance_banding` only have data for 2024 and 2025.
- `enhanced_casualty_severity` is filled in gradually (missing in 48% of casualties in 2021, 14% in 2025).
- `vehicle_location_restricted_lane` -1 is ambiguous (may include "not on carriageway" from the old coding).
- Codes are decoded with a lookup table built from the DfT data guide (casualty_type 23 has two labels
  in the guide and is merged).
- Row counts are unchanged by cleaning and by the casualty to vehicle join (652,821 casualties before and after).

## Results

Integrated Parquet (62.6 MB) against the three raw CSV files (255.1 MB). Query timings at this size
(about 650,000 rows) were within noise, so no speed advantage is claimed.

![Fatal or serious share by year](figures/fig1_ksi_by_year.png)
![Casualties by hour of day](figures/fig2_casualties_by_hour.png)
![Fatal or serious share by light conditions](figures/fig3_light_conditions.png)
![Fatal or serious share by casualty type](figures/fig4_casualty_type.png)
