# ETL Pipeline Through Web Scraping and API Calling

**Viva guide for P.Mognesh**  
PRN 250200196 · Section 2 · Foundations of Data Engineering

## The pipeline

**What does your project do?**

I collect product listings, clean the values in Python and save the results in Supabase. I scrape cars, phones, smart TVs and watches. I also request the IMDb Top 250 movie list through RapidAPI.

**What does ETL mean?**

Extract means reading data from a source. Transform means cleaning or calculating values. Load means writing the results to a database. For example, I read `31,000kms`, convert it to the integer `31000` and store it in `km_driven`.

**How does scraping differ from an API call?**

Requests downloads the response. For a web page, BeautifulSoup finds product details inside the HTML. For the movie API, `response.json()` gives me 250 structured movie records. I keep the IMDb ID, title, year, genres, runtime, rating, votes and available score and earnings fields.

**Why use pandas?**

A DataFrame holds rows and columns. I keep the original values in `raw` and the transformed values in `clean`. I can compare their first rows with `head()` and check types and missing values with `info()`.

## Examples to demonstrate

**How do you get the exact price of a car?**

CarDekho rounds the displayed price in lakhs. I match each listing link to the page’s structured data to get the rupee amount. For example, ₹334,139 rounds to ₹3.34 lakh. I keep both values.

**Why filter phones after searching for phones under ₹30,000?**

The results can include expensive models. I remove the rupee sign and commas, then keep prices above zero and below ₹30,000. I convert a 12-month handset warranty to one year. A separate accessory warranty does not extend it.

**How do you handle repeated smart TVs?**

I match full titles by product URL, then keep the first listing for each model ID across the two pages. This prevents counting the same model twice. A later listing may have a different price.

**Does a two-year TV warranty cover every part for two years?**

Some listings offer one year on the TV plus one extra year on the panel. I record the advertised duration once and check the original wording for what it covers.

**How do you clean watch prices and ratings?**

For a Guess Phoenix showing ₹15,996 and a crossed-out ₹19,995, I keep ₹15,996. When a watch has zero reviews, I leave its rating empty. Counting the displayed 0.00 as a score would pull down the average.

**How do you check the movie data?**

I check that the API returned 250 rows and 250 distinct IMDb IDs. I clean the year and rating as numbers, retain blank values where the API has no budget or score, and compare each saved Supabase row with the clean CSV. The notebook reads `RAPIDAPI_KEY` from the environment and never saves the key in a cell. Without a key, it uses the saved API response CSV.

**How do you avoid inserting the same movie batch twice?**

The notebook creates `fde_movies` with the IMDb ID as its primary key. It inserts the data only when the table is empty. If all 250 rows are already there, it checks every saved value against the clean data and skips the insert. A partial table stops so I can review it instead of risking duplicate rows.

## Loading and checking

**How does Python connect to Supabase?**

Supabase hosts PostgreSQL. SQLAlchemy manages the connection and pg8000 lets Python communicate with PostgreSQL. I keep login details out of shared code.

**Why use `if_exists="append"` in `to_sql()`?**

It adds new rows while preserving the rows already stored. Running the same load twice can create duplicates, so I check the table before repeating it. Removing duplicates in pandas only checks the current DataFrame.

**How do you prove the load worked?**

I use `SELECT COUNT(*)` before and after loading. The increase should equal `len(clean)`. I also use `SELECT` to compare saved values with the DataFrame and inspect the rows in Supabase Table Editor. A matching count alone cannot prove the prices or units are correct.

**What changed when you used the mid-semester phone URL?**

The first page had 24 listings. Six cost at least ₹30,000. I loaded the other 18 into fde_midsem_phones and checked them against my cleaned CSV. One listing lacked a processor and a front camera value. I excluded it only from calculations that need those fields.
