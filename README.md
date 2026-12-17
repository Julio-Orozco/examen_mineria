# Examen final: aprendizaje automático y series de tiempo

Proyecto reproducible para resolver el examen de Aprendizaje Automático y Series de Tiempo. Incluye dos problemas de clasificación supervisada y un pronóstico diario de la serie epidemiológica de Costa Rica.

## Estructura

```text
.
├── data/
│   ├── parte1/
│   │   ├── abandono_clientes.csv
│   │   └── MuestraCredito5000V2.csv
│   └── parte2/
│       └── covid19_CR_2022.csv
├── notebooks/
│   ├── parte1_aprendizaje_automatico/
│   │   ├── 01_abandono_clientes.ipynb
│   │   └── 02_riesgo_crediticio.ipynb
│   └── parte2_series_temporales/
│       └── 03_pronostico_covid.ipynb
├── outputs/
│   ├── parte1/
│   │   ├── abandono_clientes/
│   │   └── riesgo_crediticio/
│   └── parte2/
│       └── covid/
├── requirements.txt
└── README.md
```

Los CSV originales se conservan en `data/`. Los notebooks guardan tablas, pronósticos y gráficos bajo `outputs/`.

## Requisitos e instalación

Se utilizó Python 3.12.3. Las dependencias directas y sus versiones están fijadas en `requirements.txt`. Polars se usa para el EDA; Pandas se utiliza en las interfaces de modelado que lo requieren, especialmente Prophet.

En Linux, macOS o WSL, desde la carpeta raíz del proyecto:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

En VS Code, selecciona como intérprete `.venv/bin/python` y abre la carpeta raíz del proyecto.

## Ejecución

Abre Jupyter desde la raíz:

```bash
.venv/bin/jupyter notebook
```

Ejecuta cada notebook por separado con **Restart Kernel & Run All**:

1. `notebooks/parte1_aprendizaje_automatico/01_abandono_clientes.ipynb`
2. `notebooks/parte1_aprendizaje_automatico/02_riesgo_crediticio.ipynb`
3. `notebooks/parte2_series_temporales/03_pronostico_covid.ipynb`

Cada notebook carga su archivo original desde `data/` y crea o actualiza sus resultados en la carpeta correspondiente de `outputs/`.

## Resultados principales

- Parte I: tablas de métricas, búsqueda de hiperparámetros, importancia de variables, predicciones de prueba, matrices de confusión y curvas ROC.
- Parte II: descomposición y diagnósticos de estacionariedad, órdenes SARIMAX, comparación de Holt-Winters, métricas CORR/RMSE, pronósticos de prueba y gráfico comparativo.
