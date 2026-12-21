# Alertadata in Power BI Desktop (3 steps)

1. **Get the data.** Free live sample: `https://alertadata.com/descargas/muestra-alertadata.csv`. Full pack: download the ZIP from Gumroad and unzip it (CSV and JSONL included).
2. **Connect.**
   - Live sample: **Get data → Web**, paste the URL above, click OK. Power BI detects it as CSV.
   - Full pack (CSV): **Get data → Text/CSV** and pick the file (UTF-8, comma delimiter).
   - Full pack (JSONL): **Get data → Text/CSV**, pick the `.jsonl`, click **Transform data**, then in Power Query use **Transform → Parse → JSON** on the column and expand the fields.
3. **Shape and visualise.** In Power Query set dates to *Date* and amounts to *Decimal number*; Close & Apply. Build a bar chart by country/region and a table with date slicers. Click **Refresh** to reload (the sample changes daily).

Catalogue: https://alertadata.com/catalog.html?ref=powerbi-guide · Coupon **LAUNCH50** (50 % off regular Gumroad packs until 2027-03-16; not valid on Apify or the 9.90 USD Spain-Portugal pack) · soporte@alertadata.com
