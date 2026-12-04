# How to run the KNIME workflow

1. Download the 12 monthly files of 2025 (`fhvhv_tripdata_2025-01.parquet` to `fhvhv_tripdata_2025-12.parquet`, "High Volume For-Hire Vehicle Trip Records") from the [TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) into one folder.
2. Download `zone_pair_min_miles.csv` from this repository.
3. Import `uber_2025_cleaning_and_sampling.knwf` into KNIME.
4. Set these paths:
   - **List Files/Folders:** the folder from step 1
   - **CSV Reader:** `zone_pair_min_miles.csv`
   - **Parquet Writer** on the upper output of Loop End: where to save `uber_2025_clean_sample_1pct.parquet`
   - **Parquet Writer** on the lower output of Loop End: where to save `uber_2025_clean.parquet`
5. Run the workflow. It takes about 5 hours and needs about 12 GB of memory for KNIME.

If the two output files already exist, the writers stop with an error. Move or delete the old files first.
