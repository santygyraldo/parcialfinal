# Data Wrangling Skill

## Objetivo

Limpiar, validar y transformar datasets estructurados para garantizar calidad, consistencia y preparación adecuada antes de ejecutar análisis exploratorio, correlacional o modelos predictivos.

El skill debe adaptarse dinámicamente a diferentes estructuras de datos sin depender de nombres específicos de columnas.

---

# Responsabilidades

* detección y tratamiento de valores faltantes
* identificación de valores inválidos
* eliminación de registros duplicados
* detección y evaluación de outliers
* validación de tipos de datos
* normalización de formatos inconsistentes
* transformación de variables categóricas
* preparación del dataset para análisis estadístico y modelado

---

# Documentación de Decisiones

Después de cada proceso de limpieza o transformación, el sistema debe generar una celda Markdown explicando:

* problema encontrado
* acción realizada
* justificación técnica de la decisión
* impacto potencial sobre el análisis

---

# Reglas de Tratamiento

## 1. Valores Faltantes y Valores Inválidos

El skill debe identificar como valores faltantes o inválidos:

* `NaN`
* `NULL`
* `None`
* `?`
* `-`
* espacios en blanco
* cadenas vacías `""`
* `"unknown"`
* `"N/A"`

El sistema debe calcular automáticamente el porcentaje de valores faltantes por variable.

### Estrategia de Tratamiento

#### Menos del 5%

* eliminar registros faltantes

#### Entre 5% y 20%

##### Variables numéricas

* imputar usando mediana

##### Variables categóricas

* imputar usando moda

#### Más del 20%

* evaluar exclusión de la variable
* documentar impacto potencial sobre el análisis
* generar alerta de calidad de datos

---

# 2. Detección y Tratamiento de Outliers

## Método de detección

Utilizar el método IQR:

IQR = Q3 - Q1

Considerar outliers los valores que cumplan:

x < Q1 - 1.5(IQR)

o

x > Q3 + 1.5(IQR)

---

## Clasificación de Outliers

### Outlier válido

Valores extremos pero plausibles según el contexto del dataset.

Acción:

* conservar para análisis

### Error de captura o inconsistencia

Valores imposibles o incoherentes.

Ejemplos:

* edades negativas
* porcentajes superiores a 100 cuando no son válidos
* horas mayores a 24
* texto dentro de columnas numéricas

Acción:

* corregir si existe criterio válido
* eliminar si no puede validarse

### Outlier distorsionante

Valores que afectan significativamente la distribución o estabilidad del modelo.

Acción:

* aplicar winsorization
* aplicar transformaciones robustas
* documentar la transformación realizada

Importante:

* no eliminar automáticamente outliers detectados por IQR
* evaluar primero su validez dentro del contexto del problema

---

# 3. Duplicados

El sistema debe:

* detectar registros completamente duplicados
* eliminar duplicados exactos
* registrar cantidad de registros eliminados
* documentar impacto sobre el tamaño del dataset

---

# 4. Validación de Tipos de Datos

## Variables numéricas

Validar:

* enteros
* flotantes
* escalas continuas
* formatos numéricos válidos

Corregir:

* símbolos inválidos
* separadores inconsistentes
* formatos incorrectos

## Variables categóricas

Validar:

* categorías duplicadas por diferencias de escritura
* diferencias entre mayúsculas y minúsculas
* espacios innecesarios

Ejemplo:

* `"Male"`
* `"male"`
* `" MALE "`

deben normalizarse como una única categoría.

---

# 5. Transformación de Variables

El sistema debe:

* detectar automáticamente variables numéricas y categóricas
* codificar variables categóricas cuando sea necesario
* preservar trazabilidad de transformaciones realizadas

---

# Resultado Esperado

* dataset limpio y consistente
* reducción de sesgos analíticos
* variables preparadas para análisis y modelado
* mejora en estabilidad estadística
* trazabilidad de transformaciones realizadas
* validación estructural completa del dataset
* decisiones de limpieza documentadas
