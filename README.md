# Movie Box Office Pipeline

End-to-end notebook that turns daily box office revenue into a small star schema (dim_movie, dim_date, fact_daily_revenue) enriched with OMDb metadata for downstream BI tools such as Power BI.

## Repository layout
- notebooks/pipeline_documented.ipynb: main, documented pipeline
- data/input/revenues_per_day.csv: source data (337,818 rows)
- data/output/: target folder for all exports and OMDb cache (created if missing)

## Source data quick facts
- Columns: id, date, title, revenue, theaters, distributor
- Rows: 337,818 covering 2000-01-01 to 2023-03-06
- Unique titles: 6,545; distributors: 362

## Requirements
- Python 3.10+
- pip packages: pandas, requests, matplotlib (only used for quick plots), plus Jupyter (e.g., `jupyterlab`). You can install them via `pip install -r requirements.txt`.

Example setup on Windows PowerShell:
```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pandas requests matplotlib jupyterlab
```

## How to run the pipeline
1) From the repo root, ensure `data/input/revenues_per_day.csv` is present.
2) Create `data/output/` if it does not exist; the notebook writes all outputs there.
3) Set `OMDB_API_KEY` in your shell to avoid committing secrets. A demo key (`4f4809c1`) remains as a fallback but is rate limited.
4) Launch Jupyter (`jupyter lab` or `jupyter notebook`) and open `notebooks/pipeline_documented.ipynb`.
5) Run all cells. The notebook caches OMDb responses in `data/output/omdb_cache.json` so reruns reuse prior calls.

## Pipeline steps (as implemented in the documented notebook)
1) Load and scan the source CSV, parsing `date` to datetime.
2) Clean theater counts by filling NaN with 0 and casting to int (treats missing as unknown/zero in aggregates).
3) Fetch OMDb metadata for each unique title using the provided API key, with a request cap of 950 per run to stay under the free-tier daily limit. Every new response is persisted to `data/output/omdb_cache.json` for reuse.
4) Flatten OMDb payloads to a consistent schema (year, genre, runtime, director, actors, imdb_rating, imdb_votes, country, language) and merge back to the daily revenue data.
5) Build `dim_movie.csv` with a surrogate `MovieKey` plus the OMDb attributes (one row per title).
6) Build `dim_date.csv` from the distinct dates with `DateKey` (YYYYMMDD) and common date parts (year, quarter, month, week, day names).
7) Build `fact_daily_revenue.csv` by attaching `MovieKey` and `DateKey` to each revenue record; sorted for readability.
8) Validation: asserts that dim tables and fact table row counts match expectations and reports any missing surrogate keys.

## Outputs
- data/output/dim_movie.csv: movie dimension with OMDb metadata and `MovieKey`
- data/output/dim_date.csv: date dimension with `DateKey`
- data/output/fact_daily_revenue.csv: fact table with surrogate keys plus revenue metrics
- data/output/omdb_cache.json: cached API responses to stay under the OMDb daily limit
- In an enterprise setup, these CSV exports would typically land in a database or data lake (e.g., warehouse table loads) instead of flat files, and BI tools like Power BI would connect to that store.

## ERD
```mermaid
erDiagram
    dim_movie {
        int MovieKey PK
        string Title
        string Year
        string Genre
        string Runtime
        string Director
        string Actors
        string imdb_rating
        string imdb_votes
        string Country
        string Language
    }

    dim_date {
        int DateKey PK
        date Date
        int Year
        int Quarter
        int Month
        int Week
        int Day
        string DayName
        string MonthName
    }

    fact_daily_revenue {
        int MovieKey FK
        int DateKey FK
        date Date
        string Title
        float Revenue
        int Theaters
        string Distributor
    }

    dim_movie ||--o{ fact_daily_revenue : "MovieKey"
    dim_date  ||--o{ fact_daily_revenue : "DateKey"
```

## Notes and caveats
- The fallback OMDb demo key is heavily rate limited; provide your own key for full coverage. If the request limit is hit, the loop stops early and downstream tables will be partial.
- OMDb returns some numeric fields as strings (e.g., `imdbVotes` with commas); the notebook keeps them as-is for now. Clean further if you need strict numeric fields.
- Filling missing `theaters` with 0 can undercount per-theater metrics; adjust the strategy if you prefer to drop or impute differently.
- Outputs are plain CSVs ready for import into BI tools; the star schema uses surrogate keys (`MovieKey`, `DateKey`) but keeps the original title/date for readability.

## Troubleshooting
- If the notebook cannot write to `data/output/`, check permissions or create the folder manually.
- Missing OMDb metadata for some titles is expected; joins are left-joins so fact rows remain but dimension columns may be null.
- Reuse `data/output/omdb_cache.json` to avoid re-hitting the API between runs or across machines.
- To regenerate outputs from scratch, remove `data/output/` (or the cache file inside) before rerunning the notebook; expect OMDb calls to replay within the daily limit.

## Suggested next steps
- Add a simple CLI wrapper to run the pipeline without Jupyter.
- Extend validation to check for negative revenue, implausible runtime values, or duplicate surrogate keys.

## License
MIT License. See `LICENSE` for details.
