# ETL Pipeline Through Web Scraping and API Calling

P.Mognesh, PRN 250200196, Section 2

[Private GitHub repository](https://github.com/Pasupuleti-Mognesh/Mognesh_FDE_project)

## What to open

- The FDE_project notebook contains the five executed tasks, SQL checks and Supabase Table Editor screenshots.
- The PowerPoint is editable. The PDF contains the same 25 slides for Classroom.
- The data folder holds the raw and cleaned CSVs from 15 December 2026. The listings can change.
- verify.sql lists read-only queries to inspect each table and count its rows.
- requirements.txt lists the Python packages. Viva_Guide.md explains the steps with examples.

## Results

| Source | Extracted | Cleaned | Verified in Supabase |
|---|---:|---:|---:|
| Flipkart TVs | 48 | 44 | 44 |
| CarDekho cars | 20 | 20 | 20 |
| Flipkart phones | 24 | 18 | 18 |
| JustWatches | 16 | 16 | 16 |
| IMDb Top 250 via RapidAPI | 250 | 250 | 250 |
| Total | 358 | 348 | 348 |

The run used HTML saved during the live scrape and a live RapidAPI Top 250 Movies call. The scripts removed four repeated TV model IDs and six phones that failed the price limit. The four web tables were previously verified in Supabase. Supabase contains 250 unique movie rows alongside the 98 cleaned rows from the four web tables.

The movie API section also answers 15 exploratory questions and includes a four-chart Matplotlib dashboard. The four assigned mid-semester datasets each answer their 16 questions, including a four-chart dashboard.

## Running the project

1. Open the executed notebook to read the saved results without writing anything.
2. For a new run, install Python 3.13 and run `python -m pip install -r requirements.txt`, followed by `jupyter notebook`.
3. Run the cells in order. The notebook requests live listings when the private HTML cache is absent. Set `RAPIDAPI_KEY` in your environment for a new RapidAPI request; otherwise it uses the saved live API response CSV. The CSVs preserve the original run. Run in a copy if you want to keep them unchanged.
4. At the hidden prompt, enter your own Supabase Session pooler URI with a URL-encoded password, or set FDE_DATABASE_URL privately. Keep the URI out of notebook cells. The connection checks the [Supabase certificate](https://supabase.com/docs/guides/platform/ssl-enforcement).
5. Each full run appends a new batch to the project tables. Rerunning one load cell with the same batch identifier stops before writing. Check the current batch and the overall table counts separately.

## Mid-semester work

The four web datasets follow Tasks 1 (cars), 2 (watches), 3 (televisions) and 6 (phones). Each section answers 16 questions. The dashboards folder contains the four saved figures. The analysis cells can run from their cleaned CSV files. The separate midsem1 notebook covers Task 6.


