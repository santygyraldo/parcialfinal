# Exploratory Data Analysis (EDA) Skill

## Objetivo

Explorar automáticamente datasets estructurados para identificar patrones, relaciones estadísticas, anomalías, variables relevantes y posibles enfoques de modelado predictivo.

El análisis debe adaptarse dinámicamente a diferentes tipos de datasets sin depender de nombres específicos de columnas.

Todo el análisis debe ejecutarse dentro de:

`automated_data_analysis.ipynb`

---

# Responsabilidades

El skill debe:

* analizar la estructura general del dataset
* detectar tipos de variables automáticamente
* identificar patrones estadísticos relevantes
* detectar anomalías y distribuciones atípicas
* encontrar relaciones significativas entre variables
* identificar posibles variables objetivo
* sugerir variables predictoras relevantes
* proporcionar contexto analítico para etapas posteriores

---

# Documentación de Visualizaciones

Después de cada visualización generada, el sistema debe crear una celda Markdown explicando:

* qué muestra la gráfica
* patrones observados
* conclusiones obtenidas
* cómo aporta a la construcción o selección del modelo predictor

---

# 1. Exploración Estructural

El sistema debe identificar automáticamente:

* número de filas y columnas
* variables numéricas
* variables categóricas
* variables binarias
* variables ordinales
* cardinalidad de variables categóricas
* porcentaje de datos faltantes
* posibles inconsistencias estructurales

Debe generar un resumen estructural del dataset.

---

# 2. Análisis de Distribuciones

## Variables Numéricas

Calcular automáticamente:

* media
* mediana
* desviación estándar
* mínimo y máximo
* percentiles
* asimetría
* curtosis
* presencia de outliers

Generar visualizaciones:

* histogramas
* boxplots
* gráficos de densidad

---

## Variables Categóricas

Analizar automáticamente:

* frecuencia de categorías
* distribución porcentual
* cardinalidad
* categorías dominantes
* categorías raras

Generar:

* gráficos de barras
* tablas resumen

---

# 3. Relaciones entre Variables

El sistema debe detectar automáticamente:

* correlaciones relevantes
* relaciones lineales
* relaciones no lineales
* posibles patrones ocultos
* redundancia entre variables

Interpretar correlaciones usando:

* `|r| > 0.7` → Muy fuerte
* `|r| > 0.5` → Fuerte
* `|r| > 0.3` → Moderada
* `|r| ≤ 0.3` → Débil

---

# 4. Visualizaciones Exploratorias

Generar automáticamente:

* histogramas
* heatmaps correlacionales
* scatter plots
* pair plots
* boxplots comparativos
* gráficos de tendencia

Las visualizaciones deben facilitar la identificación de patrones y relaciones relevantes.

---

# 5. Detección de Patrones y Anomalías

El sistema debe identificar automáticamente:

* agrupamientos naturales
* segmentos diferenciados
* comportamientos atípicos
* anomalías estadísticas
* posibles relaciones relevantes para predicción

Si se detectan patrones críticos, generar alertas interpretativas.

---

# 6. Identificación de Variables Relevantes

El sistema debe identificar:

* posibles variables objetivo (target)
* variables predictoras relevantes
* variables redundantes
* variables con alto potencial predictivo
* variables con baja relevancia analítica

## Criterios de Selección

Priorizar variables según:

* correlación estadística
* importancia predictiva preliminar
* variabilidad
* calidad de datos
* capacidad explicativa

---

# 7. Recomendación Inicial de Modelos

Con base en la estructura y relaciones detectadas, el sistema debe sugerir posibles enfoques analíticos.

## Modelos de Regresión

Aplicar cuando exista una variable objetivo numérica.

Ejemplos:

* Linear Regression
* Random Forest Regressor

## Modelos de Clasificación

Aplicar cuando exista una variable objetivo categórica.

Ejemplos:

* Logistic Regression
* Decision Tree
* Random Forest Classifier

## Modelos de Clustering

Aplicar cuando no exista una variable objetivo definida.

Ejemplos:

* K-Means
* DBSCAN

---

# 8. Integración con Otros Skills

El EDA debe proporcionar información para:

* Correlation Analysis Skill
* Model Selection Skill
* Insight Generation Skill

Las variables relevantes y patrones detectados deben utilizarse como entrada para las siguientes etapas del análisis.

---

# 9. Generación de Insights

El sistema debe generar automáticamente entre 4 y 6 insights relevantes.

Cada insight debe incluir:

* observación detectada
* evidencia cuantitativa
* interpretación contextual
* posible impacto analítico

---

# Resultado Esperado

El análisis debe generar:

* resumen estructural del dataset
* visualizaciones exploratorias interpretadas
* correlaciones relevantes
* detección de patrones y anomalías
* variables relevantes para modelado
* recomendación preliminar de modelos
* alertas interpretativas
* insights contextualizados
