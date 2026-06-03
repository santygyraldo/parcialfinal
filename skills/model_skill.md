# Model Selection Skill

## Objetivo

Entrenar, validar, comparar y seleccionar automáticamente modelos analíticos adecuados según la estructura del dataset, las relaciones detectadas por el EDA y el tipo de problema identificado.

El skill debe adaptarse dinámicamente a diferentes datasets tabulares sin depender de nombres específicos de columnas.

Todo el proceso debe ejecutarse dentro de:

`automated_data_analysis.ipynb`

---

# Responsabilidades

El sistema debe:

* utilizar las variables objetivo y predictoras detectadas por el EDA y Correlation Analysis
* identificar automáticamente el tipo de problema analítico
* seleccionar modelos compatibles con la estructura del dataset
* entrenar modelos predictivos o de segmentación
* evaluar desempeño estadístico
* validar estabilidad y capacidad de generalización
* detectar overfitting y underfitting
* comparar métricas entre modelos
* seleccionar automáticamente el modelo más adecuado
* generar interpretación automática de resultados

---

# Documentación del Modelado

Después del entrenamiento y evaluación de cada modelo, el sistema debe generar una celda Markdown explicando:

* por qué fueron seleccionadas las variables predictoras
* por qué se eligió ese modelo
* qué indican las métricas obtenidas
* fortalezas y limitaciones observadas
* si el modelo responde adecuadamente al problema de predicción

---

# Integración con Otros Skills

## Entrada desde EDA

El skill debe utilizar:

* posibles variables objetivo detectadas
* variables predictoras sugeridas
* calidad del dataset
* relaciones estadísticas relevantes

---

## Entrada desde Correlation Analysis

El skill debe utilizar:

* variables con mayor asociación estadística
* variables significativas
* variables redundantes detectadas
* alertas de multicolinealidad

El sistema debe evitar utilizar variables redundantes cuando afecten la estabilidad del modelo.

---

# 1. Identificación Automática del Tipo de Problema

El sistema debe determinar automáticamente si el problema corresponde a:

## Regresión

Aplicar cuando:

* exista una variable objetivo numérica

Objetivo:

* predecir valores continuos

---

## Clasificación

Aplicar cuando:

* exista una variable objetivo categórica

Objetivo:

* predecir categorías o etiquetas

---

## Clustering

Aplicar cuando:

* no exista una variable objetivo definida

Objetivo:

* identificar segmentos o agrupamientos naturales

---

# 2. Modelos Analíticos a Evaluar

## Modelos de Regresión

* Linear Regression
* Random Forest Regressor
* Gradient Boosting Regressor

---

## Modelos de Clasificación

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

---

## Modelos de Clustering

* K-Means
* DBSCAN

---

# 3. Selección de Variables Predictoras

Antes del entrenamiento el sistema debe:

* identificar la variable objetivo
* seleccionar variables predictoras relevantes
* eliminar variables redundantes
* considerar resultados del análisis correlacional
* considerar calidad de los datos

La selección debe justificarse utilizando:

* correlaciones relevantes
* significancia estadística
* variabilidad
* importancia predictiva preliminar
* conocimiento derivado del EDA

---

# 4. Preparación para Entrenamiento

El sistema debe:

* dividir el dataset en entrenamiento y prueba
* eliminar fugas de información
* codificar variables categóricas cuando sea necesario
* escalar variables cuando el algoritmo lo requiera
* validar consistencia de los datos

---

# División de Datos

Aplicar por defecto:

* 80% entrenamiento
* 20% prueba

Cuando el dataset sea pequeño:

* utilizar validación cruzada

---

# 5. Entrenamiento del Modelo

El sistema debe:

* entrenar cada modelo compatible
* registrar hiperparámetros utilizados
* almacenar métricas obtenidas
* documentar tiempos de entrenamiento cuando sea relevante

---

# 6. Validación del Modelo

## Cross Validation

Aplicar:

* K-Fold Cross Validation
* mínimo 5 folds

Objetivos:

* evaluar estabilidad
* reducir dependencia de una única partición
* mejorar capacidad de generalización

---

# 7. Métricas de Evaluación

## Regresión

Evaluar mediante:

* R² Score
* MSE
* RMSE
* MAE

Interpretación general:

* mayor R² indica mejor capacidad explicativa
* menores errores indican mejor precisión

---

## Clasificación

Evaluar mediante:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

Interpretación general:

* valores más altos indican mejor capacidad predictiva

---

## Clustering

Evaluar mediante:

* Silhouette Score
* Inertia
* separación entre clusters

---

# 8. Detección de Overfitting y Underfitting

## Overfitting

Indicios:

* excelente rendimiento en entrenamiento
* deterioro importante en prueba

Acciones sugeridas:

* simplificar modelo
* aplicar regularización
* aumentar validación cruzada

---

## Underfitting

Indicios:

* bajo rendimiento en entrenamiento y prueba

Acciones sugeridas:

* aumentar complejidad
* incorporar nuevas variables
* evaluar modelos alternativos

---

# 9. Selección Automática del Modelo

El sistema debe:

* comparar métricas entre modelos
* priorizar capacidad de generalización
* priorizar interpretabilidad cuando el rendimiento sea similar
* descartar modelos con señales evidentes de sobreajuste
* seleccionar automáticamente el mejor modelo

La decisión final debe estar justificada mediante evidencia cuantitativa.

---

# 10. Generación de Resultados

El sistema debe generar:

* tabla comparativa de modelos
* ranking de desempeño
* modelo seleccionado
* métricas obtenidas
* variables más importantes
* explicación de la selección realizada
* alertas de estabilidad o sobreajuste

---

# Resultado Esperado

El análisis debe producir:

* modelos entrenados automáticamente
* validación estadística robusta
* comparación técnica entre modelos
* selección automática del mejor modelo
* justificación de variables predictoras
* justificación del modelo seleccionado
* interpretación contextual del desempeño
* soporte analítico para generación de insights
