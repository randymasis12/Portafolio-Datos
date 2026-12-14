# Portafolio de análisis de datos

Proyectos de análisis de datos con R y Python. Cada informe incluye el código, los gráficos y las conclusiones.

## Proyectos

| Proyecto | Herramientas | Informe | Código |
|---|---|---|---|
| Análisis descriptivo de ensayos clínicos | R, tidyverse, ggplot2, R Markdown | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Analisis-descriptivo.html) | [.Rmd](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Analisis-descriptivo.Rmd) |
| Predicción de ensayos clínicos detenidos | R, tidymodels, ranger | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Prediccio%CC%81n-de-ensayos-detenidos.html) | [.Rmd](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Prediccio%CC%81n-de-ensayos-detenidos.Rmd) |
| Detección de fraude en transacciones financieras | Python, pandas, scikit-learn | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Deteccion-de-fraude.html) | [.ipynb](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/fraude.ipynb) |

## Detección de fraude en transacciones financieras

**Pregunta:** ¿se pueden detectar transacciones fraudulentas y dónde se concentra el riesgo?

**Datos:** muestra de 267,450 transacciones etiquetadas (385 fraudes, 0.14 %) del conjunto sintético [Financial Transactions Dataset: Analytics](https://www.kaggle.com/) de Caixabank Tech (Kaggle, Apache 2.0). Los datos no se incluyen en este repositorio por su tamaño.

**Qué hice:** carga por partes y muestreo, limpieza y unión de cinco tablas, exploración, variables nuevas, regresión logística y gradient boosting con validación cruzada, ajuste del umbral de alerta.

**Resultados:**
- Las compras en línea tienen una tasa de fraude de 0.84 %, unas 35 veces la de las transacciones con banda.
- El gradient boosting alcanza un PR AUC de 0.39 en prueba (azar: 0.0014), muy por encima de la regresión logística (0.18).
- Con el umbral elegido se detecta el 81 % de los fraudes, con una precisión de 9.5 %, útil para priorizar revisiones.

**Limitaciones:** datos sintéticos, solo 77 fraudes en el conjunto de prueba, separación aleatoria y no por fecha.

## Ensayos clínicos

Análisis descriptivo y predictivo (¿qué ensayos terminan detenidos?) sobre un conjunto de ensayos clínicos de patrocinadores públicos. Ver los informes en la tabla.

## Próximamente

Dashboard en Power BI con los resultados del proyecto de fraude.
