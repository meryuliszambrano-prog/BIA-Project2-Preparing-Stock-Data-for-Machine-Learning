# Proyecto 2: Preparación de Datos Bursátiles para Machine Learning

**BIA 240 - Data Analytics and Artificial Intelligence Project**
Diploma in Business Intelligence Analyst, Willis College | Diciembre 2026
**Autora:** Meryulis Zambrano

🇬🇧 [English version](README.md)

---

## Descripción general

Este proyecto es la segunda parte de una serie de tres proyectos que usan datos reales y diarios del mercado de valores de NASDAQ y NYSE (1970–2018):

| Proyecto | Enfoque |
|---|---|
| Proyecto 1 | Análisis exploratorio de datos (EDA) |
| **Proyecto 2** | **Preparación de datos para machine learning (este repositorio)** |
| Proyecto 3 | Construcción y evaluación de modelos de machine learning |

A partir de los hallazgos del Proyecto 1, este proyecto limpia los datos, crea nuevas variables que describen el movimiento reciente del precio y la volatilidad, combina los dos datasets, codifica las variables categóricas y guarda un dataset final listo para el modelado. **En este proyecto no se construye ningún modelo.**

## Dataset

Fuente: *Daily Historical Stock Prices (1970 - 2018)*, Kaggle.

| Archivo | Contenido | Filas |
|---|---|---|
| `historical_stocks.csv` | Una fila por valor: ticker, exchange (bolsa), name, sector, industry | 6,460 |
| `historical_stock_prices.csv` | Datos diarios de negociación: open, close, adj_close, low, high, volume, date | 20,973,889 |

Los datos originales **no se incluyen** en este repositorio porque el archivo de precios pesa cerca de 1.9 GB.

## Proceso de trabajo

**1. Limpiar y preparar los datos**
- Se convirtió `date` a datetime y se ordenaron los precios por `ticker` y `date`.
- Se eliminó la fila de encabezado accidental ("Symbol") encontrada dentro del archivo de valores.
- Se revisaron los valores inusuales identificados en el Proyecto 1:

| Observación | Decisión |
|---|---|
| Valores muy altos de `close` (SCON, CODA, TVIX, TOPS) | Conservados (lo más probable es que sean ajustes por reverse split) |
| Valores imposibles de `adj_close` (AAN, ELJ) | Marcados; `adj_close` se excluyó del dataset final |
| Inconsistencias lógicas (`high` < `low`, `close` fuera del rango) | Conservadas y marcadas (`quality_issue`) |
| Rendimientos diarios extremos (> +100% o < -100%) | Conservados y marcados (`extreme_return`); algunos se deben a ajustes por split inconsistentes |

**2. Crear variables** (calculadas por separado para cada ticker)

| Variable | Descripción |
|---|---|
| `price_change` | Cambio del precio de cierre con respecto al día de negociación anterior |
| `daily_return` | Cambio porcentual del precio de cierre (rendimiento diario) |
| `close_lag_1` | Precio de cierre del día de negociación anterior |
| `ma_5`, `ma_20` | Promedios móviles de 5 y 20 días del precio de cierre |
| `volatility_20` | Desviación estándar móvil de 20 días de los rendimientos diarios |
| `hl_range_pct` | Rango alto-bajo porcentual: `(high - low) / close` (variable adicional) |

**3. Combinar y organizar los datos**
- Se unieron `exchange`, `sector` e `industry` usando `ticker` como llave, comprobando que la unión no duplicara registros de precios.
- Se eliminaron los primeros 20 días de negociación de cada ticker, donde las variables de rezago y móviles no pueden existir (en lugar de llenarlas con cero o con valores del futuro).
- Se reemplazaron los valores faltantes de `sector`/`industry` (sobre todo ETFs y fondos) con la categoría "Unknown" (desconocido).
- Se aplicó one-hot encoding a `exchange` y `sector`.

**4. Preparar y guardar el dataset final**
- Se revisaron las filas, columnas, tipos de datos, valores faltantes, registros duplicados de ticker + fecha y el rango de fechas.
- Se guardó el resultado como `stock_prepared.csv`, escrito en bloques de 1,000,000 de filas para ahorrar memoria, y comprimido como `stock_prepared.zip` por su tamaño.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Project2_MeryulisZambrano.ipynb` | Notebook principal (inglés) |
| `Project2_MeryulisZambrano_ES.ipynb` | El mismo notebook con explicaciones en español |
| `Project2_MeryulisZambrano.pdf` | Reporte técnico |
| `README.md` / `README_ES.md` | Descripción del proyecto (inglés / español) |

El dataset preparado es demasiado grande para GitHub (3.6 GB), así que está guardado en Google Drive como un archivo comprimido que contiene `stock_prepared.csv`: **[Descargar stock_prepared.zip (697 MB)](https://drive.google.com/file/d/1nK5gIz2l5-Mf-forX1iQ4rnhaUnKq5K0/view?usp=sharing)**

## Cómo ejecutarlo

1. Descarga el dataset de Kaggle y guarda el archivo zip en Google Drive como `Daily Historical Stock Prices (1970 - 2018).zip`.
2. Abre el notebook en **Google Colab** y ejecuta todas las celdas (**Runtime → Run all**).
3. El notebook conecta Google Drive, descomprime los datos, los prepara y guarda `stock_prepared.zip` en Drive.

Algunos pasos tardan varios minutos por el tamaño de los datos (unos 21 millones de filas). Para que quepa en la memoria de una sesión normal de Colab, las columnas de texto se guardan como categorías, las columnas que no se usan se eliminan temprano y el CSV se escribe en bloques.

## Herramientas

Python · pandas · NumPy · Matplotlib · Google Colab · Google Drive

## Uso de IA

Se utilizaron herramientas de IA (Claude) para apoyar el desarrollo del código, la revisión del código, las visualizaciones y la redacción del reporte.
