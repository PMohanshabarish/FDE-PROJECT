# ETL Pipeline Through Web Scraping and API Calling

**P. Mohan Shabarish**  
PRN 250200199 · Section 2 · Sai University, Chennai

This project demonstrates an ETL pipeline with Python. It collects listings from websites, cleans and organizes the data with pandas, and can save the results to a PostgreSQL database on Supabase. A separate section reads IMDb Top 250 movie data from an API.

## Project files

- The Jupyter notebook contains the extraction, transformation, database, analysis and dashboard code.
- The PDF presentation summarizes the project and shows example outputs.
- The data folder contains raw and cleaned CSV snapshots for cars, watches, televisions and movies.
- The dashboards folder contains saved charts for cars, watches, televisions and movies.
- `requirements.txt` lists the Python packages.
- `verify.sql` contains read-only checks for the PostgreSQL tables.
- `Viva_Guide.md` has short explanations of the project.
- `data/SOURCES.md` credits the supplied CSV snapshots.

## Datasets

| Dataset | Source | Raw rows | Clean rows |
| --- | --- | ---: | ---: |
| Used cars in Chennai | CarDekho | 20 | 20 |
| Men's watches | JustWatches | 16 | 16 |
| Smart televisions | Flipkart | 48 | 44 |
| IMDb Top 250 movies | RapidAPI | 250 | 250 |
| OYO hotels in Chennai | OYO Rooms | Created when Task 4 is run | Created when Task 4 is run |

The first four rows describe the supplied CSV snapshots. Task 4 contains beginner-level code to collect hotel names, addresses, nightly prices, star ratings and rating counts. Running the Task 4 cells creates `data/task4_oyo_hotels.csv`, `data/hotels_clean.csv` and `dashboards/task4_oyo_hotels.png`. Those hotel outputs have not been generated yet.

## Run the notebook

Install Python 3.10 or newer, then run:

    python -m pip install -r requirements.txt
    jupyter notebook

Open the notebook and run cells from top to bottom. If saved HTML is absent from the cache folder, the scraping code requests the current web page. Website content and HTML selectors can change over time.

The movie task uses `data/movies_raw.csv` when `RAPIDAPI_KEY` is not set. To request fresh API data, set `RAPIDAPI_KEY` as a private environment variable. Keep API keys and database credentials out of notebook cells. The Supabase load cells append rows to the project tables.

## Database tables

The notebook creates `fde_cars`, `fde_watches`, `fde_televisions`, `oyo_hotels_etl` and `fde_movies` in PostgreSQL. A Supabase connection is only needed for the database cells. The saved CSV files and analysis can be reviewed without connecting to Supabase.

## Data source and reuse

The supplied CSV snapshots are credited in `data/SOURCES.md` and were taken from the reference repository linked there. That repository snapshot did not include a license file. Check the data owner's terms before publishing or redistributing those CSV files.
