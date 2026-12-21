# Alertadata en Power BI Desktop (3 pasos)

1. **Consigue los datos.** Muestra gratuita en vivo: `https://alertadata.com/descargas/muestra-alertadata.csv`. Paquete completo: descarga el ZIP de Gumroad y descomprímelo (incluye CSV y JSONL).
2. **Conecta.**
   - Muestra en vivo: **Obtener datos → Web**, pega la URL anterior y pulsa Aceptar. Power BI la detecta como CSV.
   - Paquete completo (CSV): **Obtener datos → Texto/CSV** y elige el archivo (codificación UTF-8, delimitador coma).
   - Paquete completo (JSONL): **Obtener datos → Texto/CSV**, elige el `.jsonl`, pulsa **Transformar datos** y en Power Query usa **Transformar → Analizar → JSON** sobre la columna y expande los campos.
3. **Ajusta y visualiza.** En Power Query marca las fechas como *Fecha* y los importes como *Número decimal*; cierra y aplica. Crea un gráfico de barras por país/región y una tabla con filtros por fecha. Para refrescar, pulsa **Actualizar** (la muestra cambia cada día).

Catálogo: https://alertadata.com/catalog.html?ref=powerbi-guide · Cupón **LAUNCH50** (50 % en paquetes regulares de Gumroad hasta el 16-03-2027; no aplica en Apify ni en el paquete España-Portugal de 9,90 USD) · soporte@alertadata.com
