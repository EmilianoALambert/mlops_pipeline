# MLOps Pipeline — Credit Risk Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Descripción

Proyecto Integrador del Módulo 5 de Ciencia de Datos de Soy Henry. El proyecto propone desarrollar un pipeline de Machine Learning bajo principios de MLOps para estimar el comportamiento de pago de operaciones crediticias a partir de información histórica financiera, demográfica y crediticia.

## Objetivo de negocio

Apoyar la evaluación del riesgo crediticio mediante la identificación de operaciones con mayor probabilidad de no cumplir sus pagos a tiempo. El modelo se plantea como herramienta de apoyo a la toma de decisiones, no como mecanismo automático de aprobación o rechazo.

## Objetivos técnicos

- Gestionar el código y sus versiones mediante Git y GitHub.
- Realizar la carga, comprensión y análisis exploratorio de datos (EDA).
- Implementar Feature Engineering reproducible.
- Entrenar, comparar y evaluar modelos de clasificación supervisada.
- Implementar monitoreo y detección de Data Drift, con visualización mediante Streamlit.
- Desplegar el modelo mediante FastAPI y Docker.
- Aplicar buenas prácticas de MLOps, automatización y documentación.

## Dataset

El dataset fue proporcionado por Soy Henry como material académico.

> **Aclaración sobre la consigna:** la estructura solicitada indica `Base_de_datos.csv`, pero el archivo entregado es `Base_de_datos.xlsx`. Se conservará el formato Excel original y se realizará la lectura directamente mediante `pandas.read_excel()` y `openpyxl`, sin una conversión intermedia a CSV. Esta adaptación se reflejará en los notebooks y scripts que requieran acceso a los datos.

| Característica | Valor |
|---|---|
| Archivo de origen | Base_de_datos.xlsx |
| Hoja | Hoja1 |
| Registros | 10.763 |
| Variables | 23 |
| Predictores candidatos | 22 |
| Variable objetivo | Pago_atiempo |
| Problema | Clasificación binaria |
| Clase 1 | 10.252 (95,25%) |
| Clase 0 | 511 (4,75%) |
| Fecha mínima | 26/11/2024 |
| Fecha máxima | 26/04/2026 |
| Filas duplicadas exactas | 0 |
| Variables con valores faltantes | 7 |

La interpretación preliminar de las etiquetas es 1 = pago a tiempo y 0 = pago no realizado a tiempo; su significado y horizonte de observación deberán confirmarse. La inspección inicial identificó desbalance de clases, categorías infrecuentes, valores faltantes e inconsistencias de formato en `tendencia_ingresos`.

La evaluación priorizará la detección de la clase minoritaria mediante Recall, Precision, F1, ROC-AUC y métricas de la curva Precision-Recall. Se considerará la dimensión temporal para la validación y se revisará la disponibilidad de las variables al momento de predecir, para evitar fuga de información (Data Leakage).

El archivo original se conservará sin modificaciones. Su publicación en el repositorio público queda sujeta a la autorización correspondiente. Si no se autoriza, deberá colocarse localmente en la raíz del proyecto.

## Estructura inicial

```text
mlops_pipeline/
├── src/
│   ├── Cargar_datos.ipynb
│   ├── comprension_eda.ipynb
│   ├── ft_engineering.py
│   ├── model_training_evaluation.py
│   ├── model_deploy.py
│   └── model_monitoring.py
├── Base_de_datos.xlsx
├── requirements.txt
├── requirements-lock.txt
├── .gitignore
└── readme.md
```

Los notebooks y scripts se completarán progresivamente durante los avances. Se conserva la nomenclatura de la estructura solicitada, con la adaptación del formato del dataset y la incorporación de `requirements-lock.txt` para registrar las versiones instaladas.

## Tecnologías

Python 3.12.3, Pandas, NumPy, Openpyxl, Jupyter, Seaborn, Scikit-learn, XGBoost, FastAPI, Pydantic, Uvicorn, Git y GitHub. Streamlit y Docker se incorporarán en los avances correspondientes.

## Instalación y ejecución local

Desde una terminal Linux, clonar el repositorio y crear el entorno virtual:

```bash
git clone https://github.com/EmilianoALambert/mlops_pipeline.git
cd mlops_pipeline
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

`requirements.txt` conserva las dependencias oficiales entregadas por Henry. Como alternativa, para instalar las versiones registradas en el entorno de desarrollo:

```bash
python -m pip install -r requirements-lock.txt
```

El archivo de versiones no garantiza por sí solo la portabilidad entre distintos sistemas operativos o versiones de Python.

Registrar el kernel e iniciar Jupyter Notebook:

```bash
python -m ipykernel install --user --name mlops_pipeline --display-name "Python (MLOps Pipeline)"
jupyter notebook
```

Seleccionar el kernel **Python (MLOps Pipeline)** al abrir los notebooks de `src/`. El archivo Excel debe estar ubicado en la raíz del proyecto.

## Estrategia de versionamiento

- `main`: rama de versiones estables, según el gráfico de versionamiento de la consigna.
- `developer`: desarrollo de funcionalidades.
- `certification`: validación y certificación de componentes.

Se utilizarán etiquetas Git para identificar las versiones del proyecto y Pull Requests para integrar los cambios. La versión inicial prevista, `v1.0.0`, corresponde a la configuración del entorno y la estructura base, sin modelos entrenados. Se adopta `main` como rama principal; la consigna también menciona `master`, por lo que se deberá confirmar la nomenclatura requerida por la validación automatizada.

## Hoja de ruta

- [x] Configuración del entorno de desarrollo.
- [x] Creación de la estructura inicial.
- [x] Inspección preliminar del dataset.
- [ ] Publicación de la versión v1.0.0.
- [ ] Avance 1: carga de datos y EDA.
- [ ] Avance 2: Feature Engineering, entrenamiento y evaluación.
- [ ] Avance 3: monitoreo, Streamlit y CI/CD.
- [ ] Avance 4: despliegue mediante FastAPI y Docker.
- [ ] Extra credit: evaluación de calidad de código mediante SonarCloud.

## Autor

Emiliano Lambert — Proyecto académico de Ciencia de Datos, Soy Henry, Módulo 5.
