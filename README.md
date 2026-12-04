# Credit Card Approval ML

Proyecto de Machine Learning desarrollado en el módulo de Aprendizaje Automático de la especialización en Big Data e Inteligencia Artificial (2026-2027).

## Objetivo

Desarrollar un modelo de clasificación binaria mediante regresión logística para predecir el rechazo de solicitudes de tarjetas de crédito, prestando especial atención al desbalance de clases, la prevención de fugas de información y la evaluación del coste de los errores.

## Dataset

Credit Card Details – Binary Classification Problem.

https://www.kaggle.com/datasets/rohitudageri/credit-card-details

- 1.548 solicitantes.
- 1.373 solicitudes aprobadas (88,70 %).
- 175 solicitudes rechazadas (11,30 %).
- 17 variables predictoras después de la limpieza.
- 35 variables después del preprocesamiento.

## Metodología

- Carga y unión de datos mediante pandas.
- Análisis exploratorio y tratamiento razonado de valores nulos.
- Limpieza y transformación de variables.
- One-Hot Encoding, codificación binaria y Target Encoding.
- División estratificada por grupos de perfiles idénticos.
- Pipeline de preprocesamiento mediante ColumnTransformer.
- Target Encoding con cross-fitting por grupos.
- Regresión logística con y sin ponderación de clases.
- Validación cruzada estratificada por grupos.
- Optimización del umbral mediante TunedThresholdClassifierCV.
- Evaluación mediante métricas de clasificación, matrices de confusión y curvas ROC y Precision-Recall.

## Modelos evaluados

1. DummyClassifier.
2. Regresión logística base.
3. Regresión logística balanced.
4. Regresión logística base con umbral optimizado.
5. Regresión logística balanced con umbral optimizado.

## Resultados

El modelo seleccionado mediante validación cruzada es la regresión logística base con un umbral de clasificación optimizado de 0,260.

| Métrica | Resultado sobre test |
|---|---:|
| Accuracy | 90,00 % |
| Precision | 75,00 % |
| Recall | 17,14 % |
| F1-score | 0,2791 |
| ROC AUC | 0,6844 |
| Average Precision | 0,3242 |
| Especificidad | 99,27 % |
| Coste total | 60 |

La optimización utiliza una función de coste hipotética:

Coste = FP + 2 × FN

El modelo seleccionado consigue reducir el coste un 14,29 % respecto al DummyClassifier sobre el conjunto de test.

Aunque presenta una mejora respecto al modelo de referencia, su capacidad de detección de solicitudes rechazadas sigue siendo limitada. El proyecto constituye una prueba de concepto académica y no un sistema preparado para tomar decisiones financieras autónomas.

## Tecnologías

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git y GitHub

## Instalación y ejecución

Clonar el repositorio:

```bash
git clone https://github.com/mma-wirtz/credit-card-approval-ml.git
cd credit-card-approval-ml
```

Crear y activar un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Descargar el dataset de Kaggle y colocar los siguientes archivos dentro de la carpeta data/:

- Credit_card.csv
- Credit_card_label.csv

Abrir marino_marta_tarjetas_credito.ipynb en VS Code o Jupyter Notebook, seleccionar el entorno virtual como kernel y ejecutar todas las celdas en orden.

## Reproducibilidad

El proyecto se ha desarrollado y ejecutado utilizando Python 3.14.4 y scikit-learn 1.9.1.

Se recomienda utilizar la misma versión de Python para garantizar la compatibilidad con las dependencias especificadas en requirements.txt.

El proyecto utiliza random_state=42 en las operaciones aleatorias.

El preprocesamiento, el entrenamiento y la optimización del umbral se realizan exclusivamente sobre los datos de entrenamiento.

Los datos originales no se incluyen en el repositorio.

## Estado

Proyecto finalizado.

## Autora

Marta Mariño Alvite

Especialización en Big Data e Inteligencia Artificial.