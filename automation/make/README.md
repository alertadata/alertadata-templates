# Escenarios de Alertadata para Make / Alertadata Make Blueprints

Dos planos (`.blueprint.json`) listos para importar en **Make** en menos de 1 minuto, conectados a las fuentes públicas gratuitas de [Alertadata](https://alertadata.com/?ref=make).

Two ready-to-import **Make** scenario blueprints (`.blueprint.json`) connected to [Alertadata](https://alertadata.com/?ref=make)'s free public RSS and CSV feeds.

---

## Escenarios incluidos / Included Blueprints

| Archivo / File | Fuente / Source | Flujo / Flow | Descripción / Description |
| --- | --- | --- | --- |
| [`alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json`](alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json) | `https://alertadata.com/rss/licitaciones-espana.xml` (cambiable a `subvenciones.xml` o `borme-empresas.xml`) | RSS → Router → Google Sheets + Email | Captura cada nuevo elemento del RSS oficial de Alertadata, lo registra en Google Sheets y envía alerta por correo. / Watches Alertadata's RSS feed, logs to Google Sheets, and sends an email alert. |
| [`alertadata-muestra-csv-borme-sheets-telegram.blueprint.json`](alertadata-muestra-csv-borme-sheets-telegram.blueprint.json) | `https://alertadata.com/descargas/muestra-alertadata.csv` | HTTP GET → Parse CSV → Router → Google Sheets + Email | Descarga el CSV diario (9 columnas), filtra por país (`ES`) y tipo (`tender`) y envía las coincidencias a Google Sheets y correo. / Downloads the daily CSV (9 columns), filters by country (`ES`) and type (`tender`), and routes matches to Google Sheets and email. |

---

## Importación en 1 minuto (Español)

1. Descarga cualquiera de los dos archivos `.blueprint.json` de esta carpeta.
2. En tu cuenta de **Make**, crea un **Nuevo escenario** (*Create a new scenario*).
3. En la barra inferior, pulsa el menú **⋯** (*More*) → **Import Blueprint** y selecciona el archivo descargado.
4. Haz clic en los módulos de destino (**Google Sheets** y **Email**) para conectar tus propias cuentas y elegir tu hoja de cálculo y dirección de correo.
5. Si usas el escenario RSS y prefieres subvenciones o BORME, cambia la URL del módulo 1 por:
   - `https://alertadata.com/rss/subvenciones.xml`
   - `https://alertadata.com/rss/borme-empresas.xml`
6. Configura la programación (por ejemplo, todos los días a las 08:30) y activa el escenario (**ON**).

---

## 1-Minute Import Guide (English)

1. Download either `.blueprint.json` file from this folder.
2. In **Make**, click **Create a new scenario**.
3. On the bottom toolbar, click **⋯ (More)** → **Import Blueprint** and upload the JSON file.
4. Open the **Google Sheets** and **Email** modules to connect your own accounts and pick your spreadsheet and recipient email.
5. On the RSS blueprint, you can switch the module 1 URL anytime to `https://alertadata.com/rss/subvenciones.xml` or `https://alertadata.com/rss/borme-empresas.xml`.
6. Set your daily schedule (e.g., 08:30) and turn the scenario **ON**.

---

## Paquetes completos / Full Daily Datasets

- Catálogo completo: [https://alertadata.com/es/catalog?ref=make](https://alertadata.com/es/catalog?ref=make) ([EN](https://alertadata.com/catalog?ref=make))
- Canales RSS públicos: [https://alertadata.com/es/rss/?ref=make](https://alertadata.com/es/rss/?ref=make)
- Licitaciones España en Gumroad (**50 % con cupón `LAUNCH50`** en paquetes regulares hasta el 16-03-2027): [https://alertadata.gumroad.com/l/twkwmb/LAUNCH50?ref=make](https://alertadata.gumroad.com/l/twkwmb/LAUNCH50?ref=make)
- BORME e insolvencias España en Gumroad (**50 % con cupón `LAUNCH50`** hasta el 16-03-2027): [https://alertadata.gumroad.com/l/ettka/LAUNCH50?ref=make](https://alertadata.gumroad.com/l/ettka/LAUNCH50?ref=make)
- Paquete España-Portugal Licitaciones + BORME en Gumroad (precio neto, sin cupón): [https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=make](https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=make)
- Nota: el cupón `LAUNCH50` aplica únicamente a paquetes regulares de Gumroad (no aplica en Apify ni en `espana-portugal-licitaciones-borme`).
