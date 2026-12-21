# Flujos de Alertadata para n8n / Alertadata n8n Workflows

Tres flujos completos listos para importar en **n8n** que consumen los canales RSS oficiales y gratuitos de [Alertadata](https://alertadata.com/es/rss/?ref=n8n).

Three ready-to-import **n8n** workflows connected to [Alertadata](https://alertadata.com/rss/?ref=n8n)'s free daily RSS feeds.

---

## Flujos incluidos / Included Workflows

| Archivo / File | Fuente RSS / Feed | Destino / Destination | Descripción / Description |
| --- | --- | --- | --- |
| [`alertadata-licitaciones-espana-rss-telegram-email.json`](alertadata-licitaciones-espana-rss-telegram-email.json) | `https://alertadata.com/rss/licitaciones-espana.xml` | Telegram + Correo (SMTP) | Filtra por provincia, tipo de contrato o palabra clave y envía resumen diario. / Filters by province, contract type, or keyword and sends a daily digest. |
| [`alertadata-subvenciones-rss-sheets-email.json`](alertadata-subvenciones-rss-sheets-email.json) | `https://alertadata.com/rss/subvenciones.xml` | Google Sheets + Correo (SMTP) | Extrae organismo, programa y estado (BDNS), guarda sin duplicados por `guid` y avisa por correo. / Extracts body, program, and status (BDNS), deduplicates in Google Sheets, and emails alerts. |
| [`alertadata-borme-empresas-rss-sheets-telegram.json`](alertadata-borme-empresas-rss-sheets-telegram.json) | `https://alertadata.com/rss/borme-empresas.xml` | Google Sheets + Telegram | Extrae sociedad, acto registral, provincia, boletín y registro del BORME hacia Google Sheets y Telegram. / Parses company, registry act, province, bulletin, and registry code from BORME to Google Sheets and Telegram. |

---

## Cómo importar en n8n (Español)

1. Abre el archivo `.json` que quieras y pulsa **Download raw file** (o copia su URL en bruto).
2. En tu instancia de n8n, crea un flujo nuevo y abre el menú superior derecho (**⋯**) → **Import from File** (o **Import from URL**).
3. Abre el nodo **Configurar filtros** y define tus filtros opcionales (déjalos vacíos para recibir todos los registros del día).
4. Conecta tus credenciales de **Google Sheets**, **Telegram** o **SMTP** (los archivos no incluyen claves ni datos personales).
5. Pulsa **Test workflow**, revisa la salida y cambia el interruptor a **Active**.

### Columnas recomendadas para Google Sheets
- **Subvenciones:** `guid`, `fecha`, `titulo`, `organismo`, `programa`, `estado`, `fuente`, `enlace`
- **BORME:** `guid`, `fecha`, `sociedad`, `acto`, `provincia`, `boletin`, `registro`, `enlace`

---

## How to Import into n8n (English)

1. Open any `.json` workflow above and click **Download raw file** (or copy its raw GitHub URL).
2. In n8n, create a new workflow, click the top-right **⋯** menu → **Import from File** (or **Import from URL**).
3. Open **Configurar filtros** to set optional filters (leave blank to capture all daily items).
4. Connect your own **Google Sheets**, **Telegram**, or **SMTP** credentials (no secrets or personal data are stored in the templates).
5. Click **Test workflow**, verify the output, and toggle **Active**.

---

## Datos completos / Full Daily Datasets

Los canales RSS muestran los últimos 25 registros diarios de cada vertical. Para acceder a todos los registros diarios completos (CSV, JSONL y API):

- Catálogo completo: [https://alertadata.com/es/catalog?ref=n8n](https://alertadata.com/es/catalog?ref=n8n) ([EN](https://alertadata.com/catalog?ref=n8n))
- Licitaciones España en Gumroad (**50 % con cupón `LAUNCH50`** en paquetes regulares hasta el 16-03-2027): [https://alertadata.gumroad.com/l/twkwmb/LAUNCH50?ref=n8n](https://alertadata.gumroad.com/l/twkwmb/LAUNCH50?ref=n8n)
- BORME e insolvencias España en Gumroad (**50 % con cupón `LAUNCH50`** hasta el 16-03-2027): [https://alertadata.gumroad.com/l/ettka/LAUNCH50?ref=n8n](https://alertadata.gumroad.com/l/ettka/LAUNCH50?ref=n8n)
- Paquete España-Portugal Licitaciones + BORME en Gumroad (precio neto, sin cupón): [https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=n8n](https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=n8n)
- Nota: el cupón `LAUNCH50` aplica únicamente a paquetes regulares de Gumroad (no aplica en Apify ni en `espana-portugal-licitaciones-borme`).
