# How to run the KNIME workflow

1. Install the **KNIME Extension for Big Data File Formats**, which provides the Parquet Reader and Parquet Writer: in KNIME, open the extension installer, search for "Big Data File Formats", install it and restart KNIME.
2. Download the 12 monthly files of 2025 (`fhvhv_tripdata_2025-01.parquet` to `fhvhv_tripdata_2025-12.parquet`, "High Volume For-Hire Vehicle Trip Records") from the [TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) into one folder.
3. Download `zone_pair_min_miles.csv` from this repository.
4. Import `uber_2025_cleaning_and_sampling.knwf` into KNIME.
5. Set these paths:
   - **List Files/Folders:** the folder from step 2
   - **CSV Reader:** `zone_pair_min_miles.csv`
   - **Parquet Writer** on the upper output of Loop End: where to save `uber_2025_clean_sample_1pct.parquet`
   - **Parquet Writer** on the lower output of Loop End: where to save `uber_2025_clean.parquet`
6. Run the workflow. It takes about 5 hours and needs about 12 GB of memory for KNIME.

If the two output files already exist, the writers stop with an error. Move or delete the old files first.
