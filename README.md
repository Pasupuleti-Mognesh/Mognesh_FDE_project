# ETL Pipeline Through Web Scraping and API Calling

P.Mognesh, PRN 250200196, Section 2

[Private GitHub repository](https://github.com/Pasupuleti-Mognesh/Mognesh_FDE_project)

## What to open

- The FDE_project notebook contains the five executed tasks, SQL checks and Supabase Table Editor screenshots.
- The PowerPoint is editable. The PDF contains the same 20 slides for Classroom.
- The data folder holds the raw and cleaned CSVs from 15 December 2026. The listings can change.
- verify.sql lists read-only queries to inspect each table and count its rows.
- requirements.txt lists the Python packages. Viva_Guide.md explains the steps with examples.

## Results

| Source | Extracted | Cleaned | Verified in Supabase |
|---|---:|---:|---:|
| Flipkart TVs | 48 | 44 | 44 |
| CarDekho cars | 20 | 20 | 20 |
| Flipkart phones | 24 | 17 | 17 |
| JustWatches | 16 | 16 | 16 |
| DummyJSON sample laptops | 5 | 5 | 5 |
| Total | 113 | 102 | 102 |

The run used HTML saved during the live scrape and a live DummyJSON call. The scripts removed four repeated TV model IDs and seven phones that failed the price limit. SQL counts and comparisons against pandas confirmed the results.

## Running the project

1. Open the executed notebook to read the saved results without writing anything.
2. For a new run, install Python 3.13 and run `python -m pip install -r requirements.txt`, followed by `jupyter notebook`.
3. Run the cells in order. The notebook requests live listings when the private HTML cache is absent. The CSVs preserve the original run. Run in a copy if you want to keep them unchanged.
4. At the hidden prompt, enter your own Supabase Session pooler URI with a URL-encoded password, or set FDE_DATABASE_URL privately. Keep the URI out of notebook cells. The connection checks the [Supabase certificate](https://supabase.com/docs/guides/platform/ssl-enforcement).
5. Each full run appends a new batch to five tables. Rerunning one load cell with the same batch identifier stops before writing. Check the current batch and the overall table counts separately.
