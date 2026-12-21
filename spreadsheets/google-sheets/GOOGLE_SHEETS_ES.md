# Alertadata en Google Sheets

Plantilla gratuita con datos públicos reales (licitaciones de España, BORME y empleo).

## Opción A: importar la plantilla en un clic
1. Descarga [`alertadata-google-sheets.xlsx`](alertadata-google-sheets.xlsx).
2. En Google Drive: **Nuevo → Subir archivo**, y ábrelo con Google Sheets (Archivo → Guardar como Hojas de cálculo de Google).
3. Los filtros y las fórmulas de resumen funcionan tal cual.

## Opción B: datos en vivo con IMPORTDATA
Pega en la celda A1 de una hoja nueva (la muestra pública se renueva cada día):

```
=IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv")
```

Solo licitaciones:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv");"select * where Col2 = 'tender'";1)
```

Solo licencias de obra:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv");"select * where Col2 = 'permit'";1)
```

Recuento por país:
```
=QUERY(IMPORTDATA("https://alertadata.com/descargas/muestra-alertadata.csv");"select Col4, count(Col1) group by Col4 order by count(Col1) desc";1)
```

Columnas: `title, record_type, country_code, country, location, category, organisation, source, date`.

> Si tu hoja está configurada en inglés (Estados Unidos), cambia `;` por `,` en las fórmulas.

## ¿Quieres todos los registros?
Catálogo completo: https://alertadata.com/catalog.html?ref=google-sheets-template  
Cupón **LAUNCH50**: 50 % en paquetes regulares de Gumroad hasta el 16-03-2027 (no aplica en Apify ni en el paquete España-Portugal de 9,90 USD).  
Soporte: soporte@alertadata.com
