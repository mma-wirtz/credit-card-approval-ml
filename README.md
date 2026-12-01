# Credit Card Approval ML

Proyecto del módulo de Aprendizaje Automático de la especialización en Big Data e Inteligencia Artificial (2026-2027).

## Objetivo

Desarrollar un modelo de clasificación binaria mediante regresión logística para predecir si una solicitud de tarjeta de crédito será rechazada.

## Tecnologías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

Credit Card Details, disponible en Kaggle:

https://www.kaggle.com/datasets/rohitudageri/credit-card-details

Los siguientes archivos deben descargarse y colocarse dentro de la carpeta `data/`:

- Credit_card.csv
- Credit_card_label.csv

Los datos originales no se incluyen en el repositorio.

## Instalación

Crear y activar un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Abrir el notebook `marino_marta_tarjetas_credito.ipynb` y seleccionar el kernel correspondiente al entorno virtual.

## Estado del proyecto

- [x] Carga y unión de datos
- [x] Análisis de duplicados
- [x] Análisis razonado de nulos
- [x] Limpieza y transformación de variables
- [ ] Codificación de variables categóricas
- [ ] División de entrenamiento y test
- [ ] Construcción del Pipeline
- [ ] Tratamiento del desbalance de clases
- [ ] Evaluación de modelos
- [ ] Matrices de confusión
- [ ] Conclusiones

## Autora

Marta Mariño Alvite