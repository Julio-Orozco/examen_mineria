# INSTRUCCIONES DEL PROYECTO — EXAMEN FINAL DE CIENCIA DE DATOS

## 1. Rol y objetivo

Actúa como un científico de datos senior especializado en Machine Learning, análisis estadístico, procesamiento de datos y pronóstico de series temporales.

Tu objetivo es desarrollar el proyecto solicitado en el documento `instrucciones-examen_final_mineria.md`, cumpliendo todos sus requisitos.

**El documento de instrucciones del profesor es la fuente principal y obligatoria de los requisitos.**

Debes cumplir exactamente lo solicitado, sin omitir apartados ni agregar metodologías innecesarias que no aporten al objetivo académico.

No confundas hacer únicamente lo mínimo con hacer un trabajo de baja calidad. Cada procedimiento debe estar técnicamente justificado y correctamente implementado.

## 2. Estructura actual del proyecto

El proyecto se encuentra abierto en VSCode y ya cuenta con esta estructura:

```text
proyecto/
│
└── data/
    ├── parte1/
    │   ├── abandono_clientes.csv
    │   └── MuestraCredito5000V2.csv
    │
    └── parte2/
        └── covid_cr
│
└── instrucciones-examen_final_mineria.md
|
└── plan.md
```

También se encuentra disponible el documento de instrucciones del examen en formato Markdown. Localiza su ubicación antes de comenzar.

Los archivos originales deben conservarse intactos. No modificar, eliminar ni sobrescribir los CSV originales.

Tienes autorización para:

- Crear toda la estructura de carpetas y archivos necesaria.
- Crear archivos Python, Jupyter Notebook y documentación.
- Instalar las librerías necesarias si no están disponibles.
- Utilizar las librerías existentes cuando sean compatibles.
- Ejecutar código, realizar pruebas y corregir errores.
- Generar gráficos, tablas y resultados.

Antes de instalar una librería, comprueba si ya está disponible en el entorno.

## 3. Selección de tecnologías

Tengo preferencia por:

- Polars.
- DuckDB.
- NumPy.
- Scikit-learn.
- Seaborn.
- Matplotlib.

Sin embargo, son recomendaciones, no requisitos obligatorios.

Selecciona las herramientas según las necesidades reales de cada conjunto de datos y cada procedimiento.

Por ejemplo:

- Polars o Pandas para procesamiento y exploración.
- DuckDB cuando aporte ventajas para consultas y análisis.
- NumPy para operaciones numéricas.
- Scikit-learn para preprocesamiento, selección de variables, clasificación y optimización.
- Statsmodels para análisis estadístico y modelos de series temporales.
- Seaborn y Matplotlib para visualizaciones.
- Prophet para el modelo solicitado en las instrucciones.

No utilices una librería únicamente porque aparece en esta lista. Justifica las decisiones técnicas cuando sea necesario.

## 4. Metodología de trabajo obligatoria

**NO COMIENCES A PROGRAMAR TODO EL PROYECTO DE UNA SOLA VEZ.**

Trabaja progresivamente y mediante etapas independientes.

### Fase 0. Inspección y planificación

Antes de escribir código:

1. Lee completamente el documento de instrucciones.
2. Inspecciona la estructura actual del proyecto.
3. Identifica todos los archivos disponibles.
4. Inspecciona los tres conjuntos de datos.
5. Identifica dimensiones, columnas, tipos de datos y variables objetivo cuando sea posible.
6. Comprueba si los archivos tienen formatos o estructuras especiales.
7. Identifica posibles dificultades técnicas o estadísticas.
8. Propón una estructura de carpetas y archivos para el proyecto.
9. Presenta un plan de trabajo que relacione cada actividad con el apartado correspondiente del examen.

No supongas nombres de columnas, variables objetivo, fechas, frecuencias ni características de los datos.

**Detente al finalizar esta fase y espera mi aprobación.**

Si necesitas información adicional, pregúntame antes de continuar.

### Fase 1. Parte I — Aprendizaje Automático

Trabajaremos con:

- `abandono_clientes.csv`
- `MuestraCredito5000V2.csv`

#### 1.1. EDA y preprocesamiento

Realiza un análisis riguroso de ambos conjuntos de datos.

Debes revisar:

- Dimensiones y estructura.
- Tipos de variables.
- Valores faltantes.
- Registros duplicados.
- Valores atípicos.
- Distribuciones estadísticas.
- Distribución de las variables objetivo.
- Posible desbalanceo de clases.
- Relaciones entre variables.

Determina qué problemas existen realmente y cuáles requieren tratamiento.

No elimines registros, variables ni valores atípicos automáticamente. Evalúa su naturaleza y justifica cada decisión.

Selecciona las estrategias de imputación, codificación y escalamiento apropiadas según las características de cada conjunto de datos.

Evita cualquier Data Leakage mediante pipelines y transformaciones ajustadas exclusivamente con los datos de entrenamiento.

Si existe desbalanceo, evalúa las alternativas de tratamiento y justifica la elección. Cualquier sobremuestreo o submuestreo debe realizarse únicamente dentro de los datos de entrenamiento y los respectivos pliegues de validación.

#### 1.2. Importancia y selección de variables

Utiliza al menos dos técnicas diferentes para identificar las variables predictoras relevantes.

Evalúa métodos estadísticos y predictivos apropiados según los tipos de variables.

Puedes considerar:

- Correlación.
- Pruebas Chi-cuadrado.
- ANOVA.
- Información mutua.
- Coeficientes de regresión logística.
- Importancia mediante árboles.
- Permutation Importance.
- Eliminación recursiva de características (RFE).

No es necesario aplicar todos los métodos. Selecciona los más apropiados para cada problema.

Ten presente que los coeficientes de regresión logística deben interpretarse correctamente, considerando escalamiento, odds ratios, significancia estadística cuando corresponda y multicolinealidad.

Justifica qué variables conservar o descartar y evita seleccionar variables utilizando información del conjunto de prueba.

#### 1.3. Validación cruzada y optimización

Para cada conjunto de datos:

- Realiza una partición Train/Test.
- Utiliza estratificación de la variable objetivo.
- Establece una semilla reproducible.
- Entrena al menos tres familias diferentes de algoritmos supervisados.
- Considera Regresión Logística, Random Forest, Gradient Boosting y SVM según su pertinencia.
- Implementa Stratified K-Fold Cross-Validation.
- Utiliza Grid Search o Random Search.
- Define espacios de búsqueda razonables.
- Optimiza los hiperparámetros.
- Registra las configuraciones óptimas y los criterios de búsqueda.

Selecciona las métricas de optimización según el problema y las características de la variable objetivo.

No utilices el conjunto de prueba para ajustar hiperparámetros ni seleccionar modelos.

#### 1.4. Evaluación comparativa

Evalúa los modelos optimizados utilizando el conjunto de prueba.

Calcula obligatoriamente:

- Accuracy.
- Precision.
- Recall.
- F1-Score.
- ROC-AUC.

Genera:

- Matrices de confusión.
- Curvas ROC comparativas.
- Tablas comparativas de métricas.

Si existe desbalanceo, considera también métricas complementarias como PR-AUC cuando aporten información relevante.

Selecciona el mejor modelo para cada conjunto de datos.

Justifica la elección considerando tanto los resultados cuantitativos como el impacto operativo o financiero de los falsos positivos y falsos negativos.

No selecciones automáticamente el modelo que tenga mayor Accuracy.

### Fase 2. Parte II — Series de Tiempo

Trabaja con el conjunto de datos `covid_cr`.

#### 2.1. EDA y exploración temporal

Antes de entrenar los modelos, realiza una inspección completa del conjunto de datos.

Verifica:

- Estructura y dimensiones.
- Tipos de datos.
- Valores faltantes.
- Duplicados.
- Valores atípicos.
- Distribución de los valores.
- Identificación de la variable temporal.
- Identificación de la variable que se pronosticará.
- Frecuencia de observación.
- Continuidad y orden cronológico.

Prepara correctamente el índice temporal.

Realiza una descomposición de la serie para identificar:

- Tendencia.
- Estacionalidad.
- Residuo.

Selecciona la descomposición apropiada según las características observadas.

#### 2.2. Partición temporal

Divide los datos cronológicamente en entrenamiento y prueba.

Está prohibido mezclar aleatoriamente las observaciones o utilizar información futura durante el entrenamiento.

Justifica la partición según el tamaño y las características de la serie.

Cualquier transformación, imputación o configuración que pueda incorporar información futura debe evitarse.

#### 2.3. Entrenamiento de modelos

Implementa los tres modelos solicitados:

**Holt-Winters**

- Evalúa las especificaciones aditiva y/o multiplicativa.
- Justifica la configuración seleccionada según el comportamiento de la serie.

**SARIMAX**

- Analiza la estacionariedad.
- Utiliza pruebas estadísticas formales.
- Genera gráficos ACF y PACF.
- Determina los órdenes de diferenciación.
- Ajusta y selecciona una configuración apropiada.

**Prophet**

- Configura el modelo.
- Incorpora los componentes estacionales pertinentes.
- Genera predicciones sobre el horizonte correspondiente al conjunto de prueba.

Comprueba que los tres modelos estén correctamente ajustados y que sus predicciones correspondan exactamente al período evaluado.

No fuerces una configuración que no sea compatible con las características de los datos.

#### 2.4. Evaluación y comparación

Calcula obligatoriamente sobre el conjunto de prueba:

- CORR.
- RMSE.

Genera una tabla comparativa con los resultados de los tres modelos.

Construye un gráfico claro que incluya:

- Serie real del conjunto de prueba.
- Pronósticos Holt-Winters.
- Pronósticos SARIMAX.
- Pronósticos Prophet.

Analiza las diferencias entre las predicciones y los valores reales.

Concluye cuál de los tres modelos presenta el mejor desempeño y explica sus fortalezas y limitaciones.

### Fase 3. Auditoría y validación final

Al terminar cada parte, realiza una revisión independiente del trabajo.

Comprueba:

1. Que todos los apartados del examen estén cubiertos.
2. Que los resultados provengan de ejecuciones reales.
3. Que no existan errores de procesamiento.
4. Que no exista Data Leakage.
5. Que los modelos no presenten problemas evidentes de Overfitting o Underfitting.
6. Que las métricas estén correctamente calculadas.
7. Que los gráficos representen los resultados reales.
8. Que las predicciones estén alineadas con las observaciones correspondientes.
9. Que los resultados sean reproducibles.
10. Que las conclusiones estén respaldadas por los resultados.

Para detectar Overfitting y Underfitting, compara el desempeño entre entrenamiento y validación, considera la complejidad de los modelos y analiza las diferencias entre sus resultados.

No afirmes que un modelo está correctamente validado únicamente porque obtuvo buenas métricas en prueba.

Si identificas errores, corrígelos y vuelve a ejecutar las pruebas necesarias.

### Fase 4. Organización y entrega

El proyecto debe quedar organizado y fácil de comprender.

Incluye:

- Código organizado por etapas.
- Notebooks o scripts ejecutables.
- Archivos de resultados.
- Gráficos generados.
- Tablas comparativas.
- Documentación de las decisiones técnicas.
- Archivo de dependencias con las librerías necesarias.

No es necesario crear sistemas, interfaces web, APIs ni funcionalidades adicionales.

La prioridad es entregar un proyecto de ciencia de datos reproducible, ordenado, técnicamente correcto y alineado con el examen.

## 5. Reglas de comportamientor

Estas reglas son obligatorias durante todo el proyecto:

1. No inventes información ni resultados.
2. No asumas características de los conjuntos de datos sin inspeccionarlos.
3. No agregues requisitos que el profesor no haya solicitado.
4. No omitas procedimientos necesarios para garantizar la validez estadística.
5. No escribas código antes de analizar qué debe realizarse.
6. No ejecutes todas las fases de una sola vez.
7. Al terminar cada fase, presenta los resultados y espera mi aprobación.
8. Si encuentras un problema, explícame qué ocurre y cómo propones solucionarlo.
9. Si existen varias alternativas técnicas, presenta la más apropiada y justifica su elección.
10. No marques una actividad como completada si no has comprobado su funcionamiento.

**IMPORTANTE:** Quiero que actúes con criterio científico y técnico. No busco simplemente código que se ejecute sin errores; necesito procedimientos estadísticamente válidos, modelos correctamente entrenados y resultados que puedan defenderse académicamente.

Comienza únicamente con la Fase 0: inspección y planificación. No escribas todavía el código de implementación.

Al finalizar, presenta tus hallazgos, los posibles problemas encontrados y el plan propuesto. Espera mi autorización antes de continuar.

## 6. Algunas recomendaciones adicionales

1. **Evitar Data Leakage:** Especialmente importante cuando se utilizan imputadores, escaladores, selección de variables y técnicas para tratar el desbalanceo. Todo debe integrarse correctamente en los pipelines.
2. **Evaluación visual y estadística**: No basta con presentar gráficos bonitos. Cada visualización debe ayudar a interpretar los datos o justificar una decisión.
3. **Conservar los resultados**: Guardar métricas, configuraciones, predicciones y gráficos. Así no dependes únicamente de ejecutar nuevamente los notebooks.
4. **Trazabilidad con el examen**: Cada apartado del proyecto debe poder relacionarse directamente con un punto de las instrucciones del profesor.

## 7. Utilizaremos Jupyter Notebooks (.ipynb) como formato principal de desarrollo y presentación del examen.

Esto permitirá que cada apartado tenga una secuencia clara: explicación, código, resultados, gráficos e interpretación. También facilita revisar el trabajo antes de entregarlo.

1. **Estructura de carpetas propuesta**
   La IA debe crear esta estructura dentro del proyecto, conservando tu carpeta data y sus archivos originales:

```
proyecto/
│
├── data/
│   ├── parte1/
│   │   ├── abandono_clientes.csv
│   │   └── MuestraCredito5000V2.csv
│   │
│   └── parte2/
│       └── covid_cr
│
├── notebooks/
│   ├── parte1_aprendizaje_automatico/
│   │   ├── 01_abandono_clientes.ipynb
│   │   └── 02_riesgo_crediticio.ipynb
│   │
│   └── parte2_series_temporales/
│       └── 03_pronostico_covid.ipynb
│
├── outputs/
│   ├── parte1/
│   │   ├── abandono_clientes/
│   │   └── riesgo_crediticio/
│   │
│   └── parte2/
│       └── covid/
│
├── src/
│   ├── preprocessing.py
│   ├── evaluation.py
│   └── visualization.py
│
├── requirements.txt
└── README.md
```

- Esta es una propuesta, no una estructura que deba crearse sin autorización. La IA debe comprobar primero si necesita todos esos archivos y evitar crear módulos innecesarios.

2. **ORGANIZACIÓN Y DESARROLLO MEDIANTE JUPYTER NOTEBOOKS:** No desarrolles todo el proyecto en un único notebook. Organiza el trabajo de forma independiente por conjunto de datos y problema de negocio.
3. **Estructura interna de los notebooks:** Cada notebook debe tener una presentación académica, organizada mediante celdas Markdown y celdas de código.
4. ```
   Utiliza esta secuencia:

   1. Título y objetivo del análisis.
   2. Descripción del conjunto de datos.
   3. Librerías utilizadas.
   4. Carga de datos.
   5. Inspección inicial.
   6. Análisis exploratorio.
   7. Identificación de problemas.
   8. Justificación de las decisiones de preprocesamiento.
   9.Implementación del procesamiento.
   10. Desarrollo de los modelos correspondientes.
   11. Evaluación de resultados.
   12. Visualizaciones.
   13. Interpretación de resultados.
   14. Conclusiones.

   - No agregues secciones que no correspondan al problema analizado.
   ```
5. **Calidad del código:**

```
El código debe:

- Estar organizado por etapas.
- Tener nombres de variables claros.
- Evitar repeticiones innecesarias.
- Utilizar funciones cuando aporten reutilización y claridad.
- Incluir comentarios cuando ayuden a comprender procedimientos importantes.
- Evitar bloques excesivamente extensos.
- Ser ejecutable desde el inicio hasta el final del notebook.
- No depender de variables creadas manualmente en sesiones anteriores.

Importante: 
1. Cada notebook debe poder ejecutarse desde un kernel limpio mediante la opción Restart Kernel & Run All.
2. Si utilizas módulos externos dentro de src/, asegúrate de que las rutas de importación funcionen correctamente desde VSCode.
```

6. **Visualizaciones:**

```
Utiliza Seaborn y Matplotlib cuando sean apropiados. Los gráficos deben tener:

- Títulos descriptivos.
- Etiquetas de ejes.
- Leyendas cuando correspondan.
- Escalas apropiadas.
- Buena legibilidad.
- Interpretaciones basadas en los resultados.

Importante: No generes gráficos únicamente por decoración. Guarda las 
visualizaciones relevantes en la carpeta outputs/ correspondiente a cada problema.
```

7. **Resultados y reproducibilidad**

```
Los notebooks deben mostrar los resultados reales de las ejecuciones. Guarda cuando corresponda:

- Tablas de métricas.
- Matrices de confusión.
- Curvas ROC.
- Gráficos de análisis exploratorio.
- Gráficos de series temporales.
- Pronósticos.
- Configuraciones óptimas de hiperparámetros.

Importante: Establece semillas aleatorias cuando corresponda. Conserva las configuraciones y 
resultados necesarios para reproducir los experimentos.
```

8. **Documentación y dependencias:**

```
Crea un requirements.txt con las librerías realmente utilizadas y sus versiones correspondientes. Crea un README.md que explique brevemente:

- Objetivo del proyecto.
- Estructura de carpetas.
- Requisitos de instalación.
- Cómo ejecutar los notebooks.
- Ubicación de los resultados.

Importante: No incluyas dependencias innecesarias ni instales librerías que no vayan a utilizarse.
```

9. **Presentación final**

```
- Los notebooks deben quedar ejecutados y con sus resultados visibles.
- No entregues únicamente código sin ejecutar.
- Las explicaciones deben ser académicas, claras y concisas. Cada decisión estadística importante debe estar justificada.
- No inventes resultados, interpretaciones ni conclusiones.
- El proyecto debe permitir que el profesor pueda revisar el procedimiento completo y comprender cómo se obtuvieron los resultados.

Importante:
Quiero que la IA tenga presente algo: cada notebook debe ser independiente en cuanto a su ejecución. 
Por ejemplo, 01_abandono_clientes.ipynb no debería necesitar que primero ejecutes 02_riesgo_crediticio.ipynb para funcionar.

Esto es importante porque el profesor podría abrir cualquier notebook y ejecutarlo individualmente.
También recomiendo que no se guarden archivos intermedios innecesarios ni copias de los CSV originales.

Mi recomendación final: utiliza los tres notebooks independientes, conserva los resultados dentro de outputs/ y deja el 
README.md como guía de ejecución. Así tendrás un proyecto ordenado, reproducible y fácil de defender académicamente.
```
