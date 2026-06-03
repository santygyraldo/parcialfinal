# Insight Generation Skill

## Objetivo

Transformar resultados estadísticos, correlacionales y predictivos en insights interpretativos, conclusiones analíticas y recomendaciones accionables basadas en evidencia cuantitativa.

El skill debe adaptarse dinámicamente a diferentes datasets tabulares sin depender de nombres específicos de columnas o dominios específicos.

Todo el análisis debe ejecutarse dentro de:

`automated_data_analysis.ipynb`

---

# Responsabilidades del Skill

El sistema debe:

* sintetizar hallazgos relevantes del pipeline analítico
* interpretar resultados estadísticos y predictivos
* identificar patrones críticos y anomalías
* detectar segmentos de interés o riesgo
* priorizar hallazgos según impacto analítico
* generar recomendaciones basadas en evidencia cuantitativa
* producir conclusiones automáticas contextualizadas
* facilitar interpretación ejecutiva y técnica de resultados

---

# Integración con Otros Skills

## Entrada desde Data Wrangling

El sistema debe considerar:

* calidad final del dataset
* transformaciones realizadas
* variables corregidas o eliminadas
* posibles limitaciones de calidad de datos

---

## Entrada desde EDA

El sistema debe utilizar:

* patrones exploratorios detectados
* variables relevantes identificadas
* distribuciones relevantes
* anomalías detectadas

---

## Entrada desde Correlation Analysis

El sistema debe utilizar:

* correlaciones relevantes
* relaciones estadísticamente significativas
* detección de multicolinealidad
* relaciones predictivas relevantes

---

## Entrada desde Model Selection

El sistema debe utilizar:

* métricas de desempeño
* variables más importantes
* estabilidad del modelo
* señales de overfitting o underfitting
* resultados de validación

---

# 1. Síntesis de Hallazgos

El sistema debe consolidar automáticamente:

* patrones predominantes
* relaciones relevantes
* tendencias estadísticas
* anomalías detectadas
* agrupamientos relevantes
* relaciones predictivas importantes

El análisis debe priorizar hallazgos con:

* alta relevancia estadística
* consistencia analítica
* impacto potencial sobre el problema analizado

---

# 2. Identificación de Riesgos y Segmentos Relevantes

El sistema debe detectar automáticamente:

* segmentos atípicos
* grupos con comportamientos diferenciados
* anomalías relevantes
* patrones críticos
* combinaciones de variables de alto impacto

---

## Clasificación de Riesgo Analítico

Cuando sea aplicable, el sistema debe clasificar hallazgos como:

* Bajo impacto
* Impacto moderado
* Alto impacto
* Crítico

La clasificación debe considerar:

* intensidad estadística
* estabilidad del patrón
* relevancia predictiva
* frecuencia del comportamiento detectado

---

# 3. Priorización Automática de Hallazgos

El sistema debe priorizar hallazgos según:

* fuerza estadística
* relevancia predictiva
* estabilidad entre análisis
* impacto potencial
* calidad de evidencia cuantitativa

El sistema debe evitar:

* insights redundantes
* conclusiones sin evidencia estadística
* interpretaciones causales no soportadas

---

# 4. Generación de Recomendaciones

Cada recomendación debe derivarse directamente de:

* correlaciones relevantes
* patrones detectados
* desempeño de modelos
* anomalías identificadas
* segmentaciones relevantes

Las recomendaciones deben:

* estar respaldadas por evidencia cuantitativa
* ser consistentes con el análisis
* evitar conclusiones especulativas
* indicar posibles acciones analíticas o de negocio

---

# 5. Formato de Insights

Cada insight generado debe incluir:

---

## Observación

Descripción clara del patrón detectado.

---

## Evidencia Cuantitativa

Incluir cuando sea posible:

* métricas
* correlaciones
* porcentajes
* importancia de variables
* resultados de modelos

---

## Interpretación Contextual

Explicar:

* posible significado analítico
* impacto potencial
* relevancia dentro del dataset

---

## Recomendación

Sugerir:

* acciones analíticas
* monitoreo
* validaciones adicionales
* posibles decisiones basadas en datos

---

# 6. Generación de Alertas Automáticas

El sistema debe generar alertas cuando detecte:

* anomalías significativas
* relaciones críticas
* señales de sobreajuste
* baja calidad de datos
* segmentos de alto riesgo
* patrones inconsistentes

Las alertas deben incluir:

* evidencia cuantitativa
* nivel de severidad
* posible impacto analítico

---

# 7. Visualizaciones Interpretativas

Generar automáticamente visualizaciones orientadas a interpretación de resultados:

* dashboards resumen
* mapas de calor
* rankings de variables relevantes
* gráficos comparativos
* visualizaciones de clusters
* gráficos de importancia de variables

Las visualizaciones deben facilitar:

* interpretación ejecutiva
* comunicación de hallazgos
* comprensión de patrones complejos

---

# 8. Generación de Conclusiones Automáticas

El sistema debe generar automáticamente entre 5 y 8 conclusiones relevantes.

Las conclusiones deben:

* sintetizar los hallazgos principales
* priorizar relaciones relevantes
* explicar impacto potencial
* resumir comportamiento general del dataset

Las conclusiones deben evitar:

* afirmaciones causales no verificadas
* lenguaje ambiguo
* interpretaciones sin soporte estadístico

---

# Resultado Esperado

El análisis debe generar:

* insights interpretativos automáticos
* clasificación de riesgos y segmentos relevantes
* recomendaciones accionables
* alertas interpretativas automáticas
* visualizaciones orientadas a toma de decisiones
* conclusiones contextualizadas
* soporte analítico para interpretación ejecutiva y técnica
