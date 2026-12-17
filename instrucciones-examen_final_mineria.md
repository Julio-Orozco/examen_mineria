# Examen final: Aprendizaje Automático y Series de Tiempo

## Evaluación Integral de Modelado Predictivo y Pronóstico

## Parte I: Aprendizaje Automático y Selección de Modelos (60 puntos)

Para esta primera sección deberá trabajar con los conjuntos de datos `abandono_clientes.csv` (predicción de fuga o abandono de clientes) y `MuestraCredito5000V2.csv` (evaluación de riesgo crediticio). Deberá desarrollar un flujo completo de ciencia de datos aplicando las siguientes etapas:

### 1.1. Análisis Exploratorio de Datos (EDA) y Preprocesamiento (12 puntos)

- Inspeccione la estructura general de ambos conjuntos de datos: dimensiones, tipos de variables, presencia de valores faltantes, registros duplicados y detección de valores atípicos (outliers).
- Analice la distribución de la variable objetivo en cada conjunto de datos para determinar si existe desbalanceo de clases y proponga una estrategia adecuada de tratamiento si fuese necesario.
- Implemente las transformaciones pertinentes (imputación, codificación de variables categóricas y escalamiento de variables numéricas) evitando cualquier fuga de información (data leakage) entre los conjuntos de entrenamiento y prueba.

### 1.2. Importancia y Selección de Variables (10 puntos)

- Aplique al menos dos técnicas distintas para evaluar la relevancia de las variables predictoras (por ejemplo: pruebas estadísticas de asociación, análisis de correlación, importancia basada en árboles de decisión o eliminación recursiva de características).
- Identifique las variables con mayor poder predictivo en cada problema de negocio y justifique qué variables conviene conservar o descartar antes del entrenamiento final.

### 1.3. Validación Cruzada y Optimización de Hiperparámetros (18 puntos)

- Divida cada conjunto de datos en subconjuntos de entrenamiento y prueba (train/test split) manteniendo la estratificación de la variable objetivo.
- Entrene al menos tres familias diferentes de algoritmos de aprendizaje supervisado (por ejemplo: Regresión Logística, Random Forest, Gradient Boosting o Máquinas de Vectores de Soporte).
- Utilice Validación Cruzada Estratificada (k-Fold Cross-Validation) combinada con Grid Search o Random Search para optimizar los hiperparámetros clave de cada modelo. Reporte la configuración óptima encontrada y los tiempos o criterios de búsqueda utilizados.

### 1.4. Evaluación Comparativa y Selección del Mejor Modelo (20 puntos)

- Evalúe los modelos optimizados sobre el conjunto de prueba (testing) calculando múltiples métricas de desempeño: Exactitud (Accuracy), Precisión (Precision), Sensibilidad (Recall), Puntaje F1 (F1-Score) y el Área bajo la Curva ROC (ROC-AUC).
- Presente las matrices de confusión y las curvas ROC comparativas para cada conjunto de datos.
- Seleccione el mejor modelo para `abandono_clientes.csv` y para `MuestraCredito5000V2.csv`, fundamentando su elección tanto en las métricas cuantitativas como en el impacto operativo o financiero de los errores Tipo I (falsos positivos) y Tipo II (falsos negativos).

## Parte II: Análisis y Pronóstico de Series de Tiempo (40 puntos)

En esta segunda sección deberá utilizar el conjunto de datos `covid_cr` para modelar y pronosticar el comportamiento temporal de la serie epidemiológica disponible.

### 2.1. Exploración Temporal y Partición de Datos (8 puntos)

- Prepare el índice temporal de la serie, verifique la frecuencia de observación y realice una descomposición para analizar sus componentes de tendencia, estacionalidad y residuo.
- Divida la serie cronológicamente en un conjunto de entrenamiento (training) y un conjunto de prueba (testing), respetando estrictamente el orden temporal sin mezclar observaciones futuras.

### 2.2. Ajuste de Modelos de Pronóstico (16 puntos)

- **Modelo Holt-Winters:** Ajuste un modelo de suavizamiento exponencial triple evaluando las especificaciones aditiva y/o multiplicativa según las características observadas en la serie.
- **Modelo SARIMAX:** Analice la estacionariedad de la serie (mediante pruebas formales y gráficos ACF/PACF), determine los órdenes de diferenciación y ajuste un modelo SARIMAX óptimo.
- **Modelo Prophet:** Configure y ajuste un modelo Prophet incorporando los componentes estacionales pertinentes y generando las predicciones sobre el horizonte correspondiente al conjunto de prueba.

### 2.3. Métricas de Evaluación y Comparación Visual (16 puntos)

- Calcule sobre el conjunto de prueba (testing) el Coeficiente de Correlación (CORR) y la Raíz del Error Cuadrático Medio (RMSE) para cada uno de los tres modelos:

  $$
  RMSE = \sqrt{\frac{1}{n}\sum_{t=1}^{n}(y_t-\hat{y}_t)^2}
  $$

- Genere un gráfico comparativo de alta claridad donde se visualice la serie real del conjunto de prueba (testing) superpuesta con los pronósticos generados por Holt-Winters, SARIMAX y Prophet.
- Concluya cuál de los tres enfoques ofrece el mejor desempeño predictivo para `covid_cr`, analizando las fortalezas y limitaciones observadas en cada modelo.
