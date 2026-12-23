# Alertadata Automation Templates (n8n & Make)

<!-- alertadata-conversion-start -->
> **Explore & Download Full Daily Data on Alertadata**
> - **Interactive live explorer:** [Search public tenders, grants & new companies in your browser](https://alertadata.com/explorer/?ref=github)
> - **Free updated samples:** [Download fresh CSV/JSON samples](https://alertadata.com/samples?ref=github)
> - **Full catalog (53 unique products):** [44 live APIs & 31 daily CSV/JSON packs](https://alertadata.com/catalog?ref=github) · [AI Agents & MCP](https://alertadata.com/agents?ref=github)
> - **Launch offer:** **50% off** with code `LAUNCH50` until 16 March 2027 on standard Gumroad full data packs (excludes Apify API plans and the $9.90 Spain & Portugal starter pack).
<!-- alertadata-conversion-end -->

Ready-to-import, free workflow templates for **n8n** and **Make** that monitor daily public tenders and building permits from [Alertadata](https://alertadata.com/?ref=templates) and route matching opportunities straight to **Google Sheets**, **Slack**, or **Email**.

- Website: [https://alertadata.com/?ref=github](https://alertadata.com/?ref=templates)
- Full catalog (EN): [https://alertadata.com/catalog?ref=github](https://alertadata.com/catalog?ref=templates)
- Catálogo completo (ES): [https://alertadata.com/es/catalog?ref=github](https://alertadata.com/es/catalog?ref=templates)
- Daily Telegram alerts: [https://t.me/alertadata](https://t.me/alertadata)

---

## Included Templates

| Platform | File | What it does |
| --- | --- | --- |
| **n8n** | [`n8n/alertadata-daily-tenders-to-google-sheets.json`](n8n/alertadata-daily-tenders-to-google-sheets.json) | Runs every morning, fetches Alertadata's JSON feed, filters by country, type, category or keyword, deduplicates, and appends/updates rows in **Google Sheets**. |
| **n8n** | [`n8n/alertadata-tenders-to-slack-email.json`](n8n/alertadata-tenders-to-slack-email.json) | Runs every morning, filters matching tenders/permits, and sends a formatted daily digest to **Slack** and/or **Email (SMTP)**. |
| **Make** | [`make/alertadata-tenders-to-sheets-slack.blueprint.json`](make/alertadata-tenders-to-sheets-slack.blueprint.json) | Downloads Alertadata's public CSV feed, parses all 9 fields, filters by country and record type, and routes matches to **Google Sheets** and **Slack** (or Email). |

---

---

## RSS & CSV Automation Workflows (`automation/`)

Ready-to-import workflows using Alertadata's daily RSS feeds (`licitaciones-espana.xml`, `subvenciones.xml`, `borme-empresas.xml`) and public CSV feed:

| Platform | File | What it does |
| --- | --- | --- |
| **n8n** | [`automation/n8n/alertadata-licitaciones-espana-rss-telegram-email.json`](automation/n8n/alertadata-licitaciones-espana-rss-telegram-email.json) | Daily Spain public tenders (PLACSP RSS) filtered by province/type/keyword -> **Telegram** & **Email (SMTP)**. |
| **n8n** | [`automation/n8n/alertadata-subvenciones-rss-sheets-email.json`](automation/n8n/alertadata-subvenciones-rss-sheets-email.json) | Daily Spain public grants (BDNS RSS) deduplicated by `guid` -> **Google Sheets** & **Email (SMTP)**. |
| **n8n** | [`automation/n8n/alertadata-borme-empresas-rss-sheets-telegram.json`](automation/n8n/alertadata-borme-empresas-rss-sheets-telegram.json) | Daily Spain BORME company filings (RSS) parsed into structured columns -> **Google Sheets** & **Telegram**. |
| **Make** | [`automation/make/alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json`](automation/make/alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json) | RSS trigger -> Router -> **Google Sheets** & **Email** (works for tenders, grants, or BORME RSS). |
| **Make** | [`automation/make/alertadata-muestra-csv-borme-sheets-telegram.blueprint.json`](automation/make/alertadata-muestra-csv-borme-sheets-telegram.blueprint.json) | HTTP GET public CSV -> Parse CSV (9 columns) -> Country/type filter -> **Google Sheets** & **Email**. |

Full bilingual setup guides: [`automation/README.md`](automation/README.md) · [`automation/n8n/README.md`](automation/n8n/README.md) · [`automation/make/README.md`](automation/make/README.md).

---

## Spreadsheet templates (Excel, Google Sheets, Power BI)

| Tool | File | What it does |
| --- | --- | --- |
| **Excel** | [`spreadsheets/alertadata-licitaciones-empresas.xlsx`](spreadsheets/alertadata-licitaciones-empresas.xlsx) | Ready-to-open workbook with 50 real Spanish tenders, 50 BORME company events and 50 job postings, filters on, and live summary formulas. |
| **Google Sheets** | [`spreadsheets/google-sheets/`](spreadsheets/google-sheets/) | One-click import workbook plus copy-paste `=IMPORTDATA()` formulas for live CSV data ([ES](spreadsheets/google-sheets/GOOGLE_SHEETS_ES.md) · [EN](spreadsheets/google-sheets/GOOGLE_SHEETS_EN.md)). |
| **Power BI** | [`spreadsheets/POWER_BI_EN.md`](spreadsheets/POWER_BI_EN.md) | Connect the free sample or a full Gumroad pack (CSV/JSONL) in 3 steps ([ES](spreadsheets/POWER_BI_ES.md)). |

---

## 1-Click Import Guide

### Import into n8n
1. Open the template JSON file in this repository and click **Download raw file** (or copy its raw URL).
2. In your n8n workspace, create a new workflow and open the top-right menu (**⋯**) -> **Import from File** (or **Import from URL**).
3. Open the **Set Filters** node and set:
   - `country_code`: e.g. `ES`, `ES,PT`, `US,CA`, or leave empty for all 12 countries.
   - `record_type`: `tender`, `permit`, or leave empty for both.
   - `category_filter` / `keyword`: optional sector or keyword filter.
4. Connect your **Google Sheets**, **Slack**, or **SMTP Email** credentials, click **Test workflow**, and toggle **Active**.

### Import into Make
1. Download [`make/alertadata-tenders-to-sheets-slack.blueprint.json`](make/alertadata-tenders-to-sheets-slack.blueprint.json).
2. In Make, create a new Scenario, click the **⋯** (More) menu on the bottom toolbar -> **Import Blueprint**, and upload the JSON file.
3. Click the filter between the Router and the destination modules to adjust `country_code` (default `ES`) and `record_type` (default `tender`).
4. Connect your Google Sheets and Slack accounts (or swap Slack for Gmail/Email), set the schedule (e.g. every day at 08:00), and turn the scenario **ON**.

---

## Public Endpoints & Schema

These templates use Alertadata's live, unauthenticated public sample feeds (no API key required):

- **JSON feed (used in n8n):** `https://alertadata.com/buscador-muestra.json`
  - Fields inside `items[]`: `t` (title), `k` (record_type: `tender` / `permit`), `c` (ISO country code), `cn_en` (country), `loc` (location), `cat_en` (category), `org` (organisation), `src` (official source), `d` (date `YYYY-MM-DD`), `a` (amount when published).
- **CSV feed (used in Make):** `https://alertadata.com/descargas/muestra-alertadata.csv`
  - Exact columns: `title,record_type,country_code,country,location,category,organisation,source,date`

### Countries & Official Sources Covered in the Free Feed

The public feed covers **12 countries** and **20 official sources** across tenders and building permits:

- **Spain (ES):** PLACSP (ES), PSCP Cataluña, ICAEN Cataluña, València Urbanismo
- **Portugal (PT):** Portal BASE (PT)
- **United States (US):** NYC DOB NOW, Chicago Dept. of Buildings, LADBS, Seattle SDCI, City of Austin
- **Canada (CA):** Toronto Open Data, Vancouver Open Data
- **Brazil (BR):** PNCP (BR)
- **Argentina (AR):** Buenos Aires Compras
- **Chile (CL):** Mercado Público (CL)
- **Colombia (CO):** SECOP II (CO)
- **Peru (PE):** OECE / SEACE (PE)
- **Uruguay (UY):** ARCE (UY)
- **Paraguay (PY):** DNCP (PY)
- **Dominican Republic (DO):** DGCP (DO)

---

## Want Full Daily Datasets or Custom Alerts?

The public feeds include a rotating sample of recent records so you can test and run your workflows immediately. When you need full daily coverage across all countries and sources (public tenders, building permits, company registries, job postings, and economic calendar):

- Browse full downloadable packs & APIs: [https://alertadata.com/catalog?ref=github](https://alertadata.com/catalog?ref=templates)
- Follow daily highlights on Telegram: [https://t.me/alertadata](https://t.me/alertadata)
- Questions or custom feeds: `soporte@alertadata.com`

---

## Guía en Español

Plantillas gratuitas listas para importar en **n8n** y **Make** que descargan cada mañana licitaciones públicas y licencias de obra desde [Alertadata](https://alertadata.com/?ref=templates), filtran por país, tipo, categoría o palabra clave y envían los resultados a **Google Sheets**, **Slack** o **correo electrónico**.

### Cómo importarlas en 1 clic

- **En n8n:** descarga cualquiera de los dos archivos de la carpeta `n8n/`, crea un flujo nuevo, pulsa el menú **⋯** -> **Import from File**, ajusta los filtros en el nodo **Set Filters** (por ejemplo `country_code = ES,PT`), conecta tu cuenta de Google Sheets, Slack o correo y activa el flujo.
- **En Make:** descarga `make/alertadata-tenders-to-sheets-slack.blueprint.json`, crea un escenario nuevo, pulsa **⋯** -> **Import Blueprint**, ajusta el filtro de país y tipo, conecta Google Sheets y Slack (o cámbialo por correo) y activa la programación diaria.

### Paquetes completos y alertas diarias

Las plantillas conectan con la muestra pública gratuita (12 países y 20 fuentes oficiales, sin clave ni registro). Si necesitas los ficheros diarios completos o alertas a medida por sector y país:

- Catálogo completo en español: [https://alertadata.com/es/catalog?ref=github](https://alertadata.com/es/catalog?ref=templates)
- Canal diario de avisos en Telegram: [https://t.me/alertadata](https://t.me/alertadata)
- Soporte: `soporte@alertadata.com`

License: [MIT](LICENSE)
