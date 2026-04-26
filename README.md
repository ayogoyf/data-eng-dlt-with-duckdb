# NYC Taxi Pipeline

Ingests NYC yellow taxi trips from a paginated JSON API into DuckDB using dlt's REST source. Built as part of the DE Zoomcamp dlt workshop.

The API has no scaffold so the source config is defined inline. Pagination is page-number based and terminates on the first empty page. Output lands in a local DuckDB file.

## Run

```bash
pip install "dlt[duckdb]"
python ny_taxi_pipeline.py
```

Then inspect:

```bash
dlt pipeline ny_taxi_pipeline show
```

## Notes

`refresh="drop_sources"` is on for clean development runs. Drop it before moving to incremental loads.