# Portafolio de análisis de datos

Proyectos de análisis de datos con R y Python. Cada informe incluye el código, los gráficos y las conclusiones.

## Proyectos

| Proyecto | Herramientas | Informe | Código |
|---|---|---|---|
| Análisis descriptivo de ensayos clínicos | R, tidyverse, ggplot2, R Markdown | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Analisis-descriptivo.html) | [.Rmd](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Analisis-descriptivo.Rmd) |
| Predicción de ensayos clínicos detenidos | R, tidymodels, ranger | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Prediccio%CC%81n-de-ensayos-detenidos.html) | [.Rmd](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Prediccio%CC%81n-de-ensayos-detenidos.Rmd) |
| Detección de fraude en transacciones financieras | Python, pandas, scikit-learn | [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Deteccion-de-fraude.html) | [.ipynb](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/fraude.ipynb) |

---

## 1. Ensayos clínicos: análisis descriptivo

**Pregunta:** ¿cómo se distribuyen los ensayos clínicos según su fase, estado, patrocinador y tamaño?

**Datos:** 3,087 registros de revisiones y 14 variables, que quedan en 3,070 ensayos únicos tras conservar la revisión más reciente de cada uno. Fuente: (https://www.kaggle.com/datasets/bitemporal/biotech-clinical-trial-revisions-fda?).

**Qué hice:** limpieza de los datos (revisiones duplicadas, valores faltantes, clasificación de patrocinadores), tablas resumen y gráficos con ggplot2, en un informe de R Markdown.

**Herramientas:** R, tidyverse (readr, dplyr, stringr, lubridate, ggplot2), R Markdown.

---

## 2. Ensayos clínicos: predicción de ensayos detenidos

**Pregunta:** ¿se puede predecir qué ensayos terminan detenidos (terminados anticipadamente o suspendidos) a partir de sus características?

**Tipo de análisis:** clasificación binaria supervisada. Solo cerca del 3.5 % de los ensayos están detenidos, así que la clase es muy desbalanceada.

**Qué hice:** regresión logística y random forest con tidymodels, separación estratificada en entrenamiento y prueba, validación cruzada de 5 particiones, interpretación con razones de momios y gráfico de importancia de variables.

**Resultados:**
- AUC en validación cruzada de 0.75 (regresión logística) y 0.70 (random forest). La logística rinde un poco mejor, pero la diferencia es pequeña frente al error.
- Con una sola partición ambos modelos dieron 0.73, un resultado inestable porque el conjunto de prueba tiene solo 30 ensayos detenidos.
- Las variables más influyentes son el tamaño del ensayo (inscripción) y el número de ensayos del patrocinador.

**Limitaciones:** solo 108 ensayos detenidos en total, el tamaño de inscripción es el valor actual (no el planificado), faltan variables relevantes y la predicción no implica causalidad.

**Herramientas:** R, tidymodels (recipes, parsnip, rsample, yardstick), ranger.

---

## 3. Detección de fraude en transacciones financieras

**Pregunta:** ¿se pueden detectar transacciones fraudulentas y dónde se concentra el riesgo?

**Datos:** [Financial Transactions Dataset: Analytics](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets), de ComputingVictor en Kaggle, creado por Caixabank Tech para el AI Hackathon 2024 (licencia Apache 2.0). Son datos **sintéticos**. No se incluyen en este repositorio por su tamaño: para reproducir el proyecto hay que descargarlos de Kaggle.

**Qué hice:** lectura por partes del archivo de transacciones y muestreo de 267,450 transacciones etiquetadas (385 fraudes, 0.14 %), limpieza y unión de cinco tablas, exploración, creación de variables, regresión logística y gradient boosting con validación cruzada, y ajuste del umbral de alerta.

**Resultados:**
- Las compras en línea tienen una tasa de fraude de 0.84 %, unas 35 veces la de las transacciones con banda (0.02 %).
- El gradient boosting alcanza un PR AUC de 0.39 en prueba (azar: 0.0014), frente a 0.18 de la regresión logística.
- Con el umbral elegido se detecta el 81 % de los fraudes, con una precisión de 9.5 %: sirve para priorizar qué revisar, no para bloquear automáticamente.

**Limitaciones:** datos sintéticos, solo 77 fraudes en el conjunto de prueba, separación aleatoria (no por fecha) y umbral elegido con el mismo conjunto de prueba.

**Herramientas:** Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter.

- 📊 **Dashboard interactivo (Tableau Public):** [Ver dashboard](https://public.tableau.com/app/profile/daniel.masis.carrillo/viz/Detecciondefraude/Resume)
- 📄 **Informe completo (Python):** [Ver informe](https://github.com/randymasis12/Portafolio-Datos/blob/3d7e784a6822e33c7772135f908f44f957db8171/Deteccion-de-fraude.html)
- 📓 **Notebook:** `fraude.ipynb`
