# Alertadata in Google Sheets

Free template with real public data (Spanish tenders, BORME company register and jobs).

## Option A: one-click import
1. Download [`alertadata-google-sheets.xlsx`](alertadata-google-sheets.xlsx).
2. In Google Drive: **New → File upload**, then open it with Google Sheets (File → Save as Google Sheets).
3. Filters and summary formulas work as they are.

## Option B: live data with IMPORTDATA
Paste into cell A1 of a new sheet (the public sample is refreshed daily):

```
=IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv")
```

Tenders only:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv"),"select * where Col2 = 'tender'",1)
```

Building permits only:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv"),"select * where Col2 = 'permit'",1)
```

Count by country:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv"),"select Col4, count(Col1) group by Col4 order by count(Col1) desc",1)
```

Columns: `title, record_type, country_code, country, location, category, organisation, source, date`.

> If your spreadsheet locale uses `;` as separator (e.g. Spain), replace `,` with `;`.

## Need every record?
Full catalogue: https://alertadata.com/catalog.html?ref=google-sheets-template  
Coupon **LAUNCH50**: 50 % off regular Gumroad packs until 2027-03-16 (not valid on Apify or the 9.90 USD Spain-Portugal pack).  
Support: soporte@alertadata.com
