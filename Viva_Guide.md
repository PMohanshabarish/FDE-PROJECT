# Project viva guide

## What does this project do?

This project collects information from web pages and an API, cleans the data with pandas, and can load it into PostgreSQL on Supabase.

## What does ETL mean?

ETL means Extract, Transform and Load. Extracting collects the source data. Transforming cleans or reorganizes it. Loading saves the prepared records in a database or file.

## What are the project tasks?

- Used cars in Chennai, collected from CarDekho.
- Men's watches, collected from JustWatches.
- Smart televisions, collected from Flipkart.
- Hotels in Chennai, collected from OYO Rooms.
- IMDb Top 250 movie information, read from the RapidAPI endpoint.

## How does the hotel section work?

The code requests the Chennai hotel page and parses hotel cards with BeautifulSoup. For each card it reads the name, address, nightly price, star rating and rating count. It puts those values into a pandas DataFrame, extracts an area from the address and groups the nightly prices as Low, Medium or High. The cleaned table can then be saved as CSV and appended to the oyo_hotels_etl table.

The hotel page and its HTML may change. The saved screenshots show an earlier example of the selectors. Run and review the hotel cells before reporting a current row count or database result.

## Why keep raw and clean CSV files?

The raw file keeps the collected values before cleanup. The clean file stores the values after conversion and transformation. Keeping both makes it easier to inspect what changed.

## How does the movie API section work?

It loads a saved API response from data/movies_raw.csv. If a RAPIDAPI_KEY environment variable is set, it can request a new response. Keep the API key in a private environment variable, not in a notebook cell.

## What does Supabase do?

Supabase hosts the PostgreSQL database. The project uses SQLAlchemy to create tables and append rows. A connection is only needed for the database cells.

## What should be checked before a presentation?

Check that the cells ran successfully, the current website returned expected listings, the transformed prices and categories make sense, the database row counts match the current run, and the charts use the latest cleaned data.
