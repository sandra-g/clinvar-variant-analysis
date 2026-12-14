# Exploración comparativa de variantes genéticas en NAGLU, HEXA y GAA usando ClinVar

## Descripción

Proyecto introductorio de análisis de datos bioinformáticos utilizando Python y pandas.

Se exploran y comparan los registros de variantes genéticas de tres genes (NAGLU, HEXA y GAA) obtenidos de ClinVar, con el objetivo de identificar patrones en los tipos de variantes y sus clasificaciones clínicas germinales.

## Objetivos

- Explorar la distribución de los tipos de variantes en los tres genes.
- Analizar las clasificaciones clínicas germinales registradas.
- Comparar las clasificaciones entre SNV, deleciones y duplicaciones.
- Representar visualmente los resultados mediante gráficos.

## Herramientas utilizadas

- Python
- pandas
- Matplotlib
- Jupyter Notebook

## Fuente de datos

Los datos fueron obtenidos de [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/), una base de datos pública que recopila información sobre variantes genéticas y sus interpretaciones clínicas.

## Metodología

1. Carga de los archivos TSV correspondientes a cada gen.
2. Exploración inicial de los conjuntos de datos.
3. Revisión y selección de las columnas relevantes.
4. Análisis de la distribución de tipos de variantes.
5. Análisis de las clasificaciones germinales.
6. Comparación de las clasificaciones según el tipo de variante.
7. Visualización e interpretación de resultados.

## Principales resultados

- Las SNV, deleciones y duplicaciones representan más del 96 % de los registros de cada gen.
- Las deleciones presentan la mayor proporción de clasificaciones patogénicas o probablemente patogénicas en los tres genes.
- Las SNV presentan proporciones considerablemente menores en esta agrupación.
- Se observan patrones similares entre los genes, aunque existen diferencias en sus porcentajes.

## Limitaciones

El análisis es descriptivo y se basa en los registros disponibles en ClinVar al momento de la descarga. Las clasificaciones corresponden a las interpretaciones registradas en dicha base de datos y no constituyen una evaluación clínica independiente.

## Estructura del proyecto

```text
clinvar-variant-analysis/
│
├── data/
│   └── (archivos TSV descargados de ClinVar)
│
├── clinvar_analysis.ipynb
│
└── README.md
```

Los archivos originales de datos no se incluyen en el repositorio. Para reproducir el análisis, deben descargarse desde ClinVar y colocarse en la ubicación correspondiente.

## Objetivo de aprendizaje

Este proyecto permitió practicar un flujo de trabajo de análisis de datos bioinformáticos: obtención, exploración, limpieza, análisis comparativo y visualización de datos genéticos.