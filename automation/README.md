# Flujos de Automatización Alertadata (n8n y Make) / Automation Workflows

Plantillas gratuitas, válidas y listas para importar en **n8n** y **Make** conectadas a las fuentes públicas reales de [Alertadata](https://alertadata.com/?ref=n8n) (sin clave API ni registro previo).

Ready-to-import, free workflow templates for **n8n** and **Make** powered by [Alertadata](https://alertadata.com/?ref=n8n) live public RSS feeds and CSV/JSON sample endpoints (no API key required).

---

## Fuentes públicas reales utilizadas / Verified Public Sources

- **RSS Licitaciones España (PLACSP):** `https://alertadata.com/rss/licitaciones-espana.xml`
- **RSS Subvenciones públicas (BDNS):** `https://alertadata.com/rss/subvenciones.xml`
- **RSS Empresas y actos registrales (BORME):** `https://alertadata.com/rss/borme-empresas.xml`
- **RSS Empleo:** `https://alertadata.com/rss/empleo.xml`
- **RSS Licitaciones Europa:** `https://alertadata.com/rss/licitaciones-europa.xml`
- **Muestra diaria CSV (12 países, 9 columnas):** `https://alertadata.com/descargas/muestra-alertadata.csv`
- **Buscador público JSON:** `https://alertadata.com/buscador-muestra.json`
- **Cifras diarias JSON:** `https://alertadata.com/cifras.json`

---

## Contenido / Included Workflows

### n8n (`automation/n8n/`)
1. [`alertadata-licitaciones-espana-rss-telegram-email.json`](n8n/alertadata-licitaciones-espana-rss-telegram-email.json) — Alerta diaria de nuevas licitaciones de España desde RSS hacia Telegram y correo electrónico (SMTP).
2. [`alertadata-subvenciones-rss-sheets-email.json`](n8n/alertadata-subvenciones-rss-sheets-email.json) — Seguimiento diario de nuevas subvenciones públicas (BDNS) hacia Google Sheets y correo.
3. [`alertadata-borme-empresas-rss-sheets-telegram.json`](n8n/alertadata-borme-empresas-rss-sheets-telegram.json) — Registro automático de nuevas empresas y actos del BORME hacia Google Sheets y Telegram.

Ver guía detallada en español e inglés: [`automation/n8n/README.md`](n8n/README.md).

### Make (`automation/make/`)
1. [`alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json`](make/alertadata-licitaciones-subvenciones-rss-sheets-email.blueprint.json) — Escenario RSS → Google Sheets y Correo electrónico (válido para Licitaciones, Subvenciones o BORME).
2. [`alertadata-muestra-csv-borme-sheets-telegram.blueprint.json`](make/alertadata-muestra-csv-borme-sheets-telegram.blueprint.json) — Escenario HTTP CSV → Parse CSV → Google Sheets y Correo con filtro por país y tipo.

Ver guía de importación en 1 minuto (ES/EN): [`automation/make/README.md`](make/README.md).

---

## Paquetes completos / Full Daily Datasets

- Catálogo completo (ES): [alertadata.com/es/catalog](https://alertadata.com/es/catalog?ref=n8n) · Full catalog (EN): [alertadata.com/catalog](https://alertadata.com/catalog?ref=n8n)
- Licitaciones España (Gumroad, 50 % con cupón `LAUNCH50` hasta 16-03-2027): [Comprar en Gumroad](https://alertadata.gumroad.com/l/twkwmb/LAUNCH50?ref=n8n)
- BORME e insolvencias España (Gumroad, 50 % con cupón `LAUNCH50` hasta 16-03-2027): [Comprar en Gumroad](https://alertadata.gumroad.com/l/ettka/LAUNCH50?ref=n8n)
- Paquete España-Portugal Licitaciones + BORME (Gumroad, precio neto sin cupón): [Ver en Gumroad](https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=n8n)
- Canal diario de avisos en Telegram: [t.me/alertadata](https://t.me/alertadata) · Soporte: `soporte@alertadata.com`
