# connectatel-analysis
Proyecto Sprint 7 - Análisis del comportamiento y segmentación de clientes de ConnectaTel mediante Python.
# Análisis de clientes de ConnectaTel

## Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en Latinoamérica. El objetivo es comprender cómo los usuarios utilizan los servicios de llamadas y mensajes, identificar patrones de consumo, detectar comportamientos atípicos y crear segmentos de clientes que permitan apoyar decisiones comerciales.

El análisis utiliza información registrada hasta el año 2024.

## Datasets utilizados

Se trabajó con tres fuentes de información:

- `plans.csv`: información de los planes disponibles, incluyendo precio, minutos, mensajes y beneficios incluidos.
- `users_latam.csv`: información de los clientes, como edad, ciudad, fecha de registro, plan contratado y churn.
- `usage.csv`: registros del uso real de los servicios, incluyendo llamadas, mensajes, duración y longitud.

## Etapas del análisis

El proyecto incluye las siguientes etapas:

1. Carga y exploración inicial de los datasets.
2. Identificación de valores nulos, sentinels y fechas fuera de rango.
3. Limpieza y estandarización de los datos.
4. Agregación del uso por usuario.
5. Análisis estadístico de las principales variables.
6. Visualización de distribuciones y detección de outliers mediante boxplots e IQR.
7. Segmentación de clientes por edad y nivel de uso.
8. Generación de insights y recomendaciones comerciales para ConnectaTel.

## Principales hallazgos

La mayoría de los clientes presenta un nivel de uso medio y se concentra principalmente en el segmento de adultos entre 30 y 59 años.

Se detectaron usuarios con consumos superiores al comportamiento habitual, especialmente en minutos de llamada. Estos valores fueron conservados porque pueden representar clientes reales de alto consumo y oportunidades comerciales para planes con mayores beneficios.

También se encontró que los planes Básico y Premium presentan patrones similares en cantidad de llamadas y mensajes, por lo que estas variables no deberían utilizarse de forma aislada para definir la oferta comercial.

## Cómo ejecutar el proyecto

1. Descargar o clonar este repositorio.
2. Abrir el archivo `analisis_connectatel_sprint7.ipynb` en Jupyter Notebook o Google Colab.
3. Asegurarse de tener instaladas las librerías:
   - pandas
   - numpy
   - seaborn
   - matplotlib
4. Ejecutar las celdas en orden desde el inicio hasta el final.

## Reproducción del análisis

El notebook contiene el proceso completo de exploración, limpieza, transformación, visualización, detección de outliers, segmentación e interpretación de los datos.

Para reproducir el análisis es necesario contar con los archivos:

- `plans.csv`
- `users_latam.csv`
- `usage.csv`

y mantener las rutas utilizadas en el notebook o modificarlas según la ubicación de los archivos.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Jupyter Notebook
