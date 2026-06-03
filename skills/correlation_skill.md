# Correlation Analysis Skill

## Objetivo

Analizar relaciones estadísticas entre variables para identificar asociaciones relevantes, dependencias estructurales, redundancia entre variables, posibles patrones predictivos y señales analíticas útiles para modelado e interpretación de resultados.

El análisis debe adaptarse dinámicamente a diferentes datasets tabulares sin depender de nombres específicos de columnas.

Todo el análisis debe ejecutarse dentro de:

`automated_data_analysis.ipynb`

---

# Responsabilidades

El sistema debe:

* analizar relaciones entre variables numéricas y categóricas
* detectar correlaciones positivas, negativas y no lineales
* identificar variables con alta relevancia estadística
* detectar redundancia y multicolinealidad
* identificar relaciones útiles para modelado predictivo
* generar alertas interpretativas automáticas
* proporcionar contexto analítico para:
  * Model Selection Skill
  * Insight Generation Skill

El skill NO debe:

* asumir nombres específicos de columnas
* asumir variables objetivo predefinidas
* depender de un dominio específico del dataset

---

# Integración con Otros Skills

## Relación con EDA

El skill debe utilizar:

* variables relevantes detectadas por el EDA
* posibles variables objetivo
* estructura estadística del dataset
* variables independientes sugeridas

El análisis correlacional debe complementar y profundizar los hallazgos detectados en el EDA.

---

## Relación con Model Selection

El skill debe proporcionar:

* variables con mayor asociación estadística
* detección de redundancia entre predictores
* posibles problemas de multicolinealidad
* relaciones útiles para selección de variables

---

## Relación con Insight Generation

Las relaciones detectadas deben utilizarse para:

* generar conclusiones automáticas
* justificar insights cuantitativos
* explicar patrones relevantes
* generar recomendaciones analíticas

---

# 1. Detección Automática de Variables

El sistema debe identificar automáticamente:

* variables numéricas
* variables categóricas
* variables binarias
* variables ordinales

El sistema debe determinar qué combinaciones de variables son compatibles con análisis correlacional.

---

# 2. Métodos de Correlación

## Correlación de Pearson

Aplicar cuando:

* las variables sean numéricas
* existan relaciones lineales
* la distribución sea aproximadamente normal

Objetivo:

* medir fuerza y dirección de relaciones lineales

Interpretación:

* valores cercanos a 1 indican correlación positiva fuerte
* valores cercanos a -1 indican correlación negativa fuerte
* valores cercanos a 0 indican baja relación lineal

---

## Correlación de Spearman

Aplicar cuando:

* existan relaciones monotónicas
* existan outliers relevantes
* las variables no sigan distribución normal
* existan escalas ordinales

Objetivo:

* medir asociaciones basadas en rangos

Ventajas:

* mayor robustez frente a valores extremos
* mejor comportamiento en distribuciones no normales

---

## Asociación entre Variables Categóricas

Cuando existan variables categóricas relevantes, el sistema puede utilizar:

* Chi-Square Test
* Cramér's V

Objetivo:

* detectar asociaciones entre categorías

---

# 3. Interpretación de Correlaciones

Interpretar automáticamente usando:

* `|r| > 0.7` → Muy fuerte
* `|r| > 0.5` → Fuerte
* `|r| > 0.3` → Moderada
* `|r| ≤ 0.3` → Débil

El sistema debe considerar:

* dirección de la relación
* magnitud estadística
* estabilidad del patrón
* relevancia analítica

---

# 4. Validación Estadística

El sistema debe evaluar:

* significancia estadística
* estabilidad de correlaciones
* posibles relaciones espurias

## P-Value

Cuando sea aplicable, el sistema debe calcular:

* p-value asociado a correlaciones

Interpretación:

* p < 0.05 → relación estadísticamente significativa
* p ≥ 0.05 → relación no concluyente

El sistema debe evitar interpretar correlaciones como evidencia causal.

---

# 5. Detección de Multicolinealidad

El sistema debe identificar:

* variables altamente correlacionadas
* redundancia entre variables predictoras
* posibles problemas para modelos de regresión

## Reglas de Alerta

Si:

* `|r| > 0.85` entre variables predictoras

El sistema debe:

* generar alerta de multicolinealidad
* sugerir eliminación o consolidación de variables
* advertir posible inestabilidad en modelos predictivos

---

# 6. Identificación de Variables Relevantes

El sistema debe:

* detectar variables con mayor asociación estadística
* identificar relaciones con potencial predictivo
* priorizar variables relevantes para modelado
* detectar variables con baja relevancia analítica

Las relaciones detectadas deben servir como apoyo para:

* selección de variables predictoras
* reducción de dimensionalidad
* entrenamiento de modelos
* eliminación de variables redundantes

El sistema debe justificar por qué una variable es considerada relevante para el modelado utilizando:

* fuerza de asociación
* significancia estadística
* calidad de datos
* aporte potencial a la predicción

---

# 7. Análisis por Subgrupos

Cuando existan variables categóricas relevantes, el sistema debe:

* comparar correlaciones entre grupos
* detectar diferencias estructurales
* identificar segmentos diferenciados
* detectar relaciones inconsistentes entre subgrupos

Ejemplos:

* regiones
* categorías de clientes
* segmentos demográficos
* tipos de producto

---

# 8. Visualizaciones Analíticas

Generar automáticamente:

* heatmaps correlacionales
* scatter plots con línea de tendencia
* pair plots
* gráficos comparativos por subgrupos
* matrices de correlación anotadas

Las visualizaciones deben:

* facilitar interpretación estadística
* resaltar relaciones relevantes
* apoyar identificación de patrones

---

# Documentación de Visualizaciones

Después de cada visualización generada, el sistema debe crear una celda Markdown explicando:

* qué relación muestra la visualización
* intensidad y dirección de la asociación observada
* si existe evidencia de correlación relevante
* cómo aporta a la selección de variables predictoras
* posibles implicaciones para el modelo

---

# 9. Alertas Interpretativas Automáticas

El sistema debe generar alertas cuando detecte:

* correlaciones negativas fuertes
* correlaciones inesperadas
* variables redundantes
* posibles anomalías estadísticas
* relaciones inconsistentes
* señales de multicolinealidad

Las alertas deben incluir:

* evidencia cuantitativa
* posible impacto analítico
* recomendación interpretativa

---

# 10. Generación de Insights

El sistema debe generar automáticamente entre 4 y 6 insights relevantes.

Cada insight debe incluir:

* observación detectada
* evidencia cuantitativa
* interpretación contextual
* impacto potencial sobre el modelado o análisis

Los insights deben priorizar:

* relaciones estadísticamente relevantes
* patrones consistentes
* hallazgos con valor predictivo

---

# Integración con Model Selection

El skill debe entregar al Model Selection Skill:

* variables con mayor asociación estadística
* variables con significancia estadística
* variables redundantes detectadas
* posibles variables objetivo
* recomendaciones preliminares de selección de variables

Esta información deberá utilizarse para justificar la construcción y evaluación de modelos predictivos.

---

# Resultado Esperado

El análisis debe generar:

* matriz correlacional completa
* correlaciones estadísticamente relevantes
* validación de significancia
* detección de multicolinealidad
* identificación de variables relevantes
* justificación de variables predictoras
* patrones analíticos relevantes
* visualizaciones correlacionales documentadas
* alertas interpretativas automáticas
* soporte analítico para modelado e insights