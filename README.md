# Análisis Exploratorio de Datos (EDA) – Transacciones Comerciales 2022–2025

## Descripción del proyecto

Este proyecto tiene como objetivo realizar un proceso de limpieza, preparación y análisis exploratorio de un conjunto de datos de transacciones comerciales correspondientes al período 2022–2025.

A través de Python y sus principales librerías de análisis de datos, se busca evaluar la calidad de la información, identificar inconsistencias, tratar valores faltantes y atípicos, y obtener información relevante sobre el comportamiento de las ventas.

## Dataset

El conjunto de datos contiene información sobre transacciones comerciales, clientes, productos, sucursales, regiones y resultados económicos.

- **Registros iniciales:** 18.045
- **Columnas iniciales:** 36
- **Período:** 2022–2025
- **Variables seleccionadas para el análisis:** 25

[Consultar dataset](Sales_transactions_2022_2025.csv)

## Herramientas y tecnologías

- **Python:** lenguaje utilizado para el procesamiento y análisis.
- **Pandas:** manipulación, limpieza y agrupación de datos.
- **NumPy:** operaciones y herramientas de cálculo.
- **Google Colab:** entorno de desarrollo y ejecución del notebook.

## Etapas del proyecto

### 1. Carga y diagnóstico de datos

- Importación del dataset desde GitHub.
- Exploración inicial de los registros.
- Análisis de dimensiones y tipos de datos.
- Obtención de estadísticas descriptivas.
- Identificación de valores faltantes por columna.

### 2. Selección de variables

Se seleccionaron 25 columnas consideradas relevantes para el análisis, priorizando información relacionada con clientes, productos, transacciones y resultados comerciales.

### 3. Limpieza y tratamiento de datos

- Análisis de valores nulos y evaluación de su impacto.
- Eliminación de registros con datos faltantes en variables seleccionadas.
- Identificación y eliminación de 43 registros duplicados.
- Estandarización de nombres de categorías y subcategorías.
- Detección y tratamiento de valores atípicos e inconsistencias.

### 4. Tratamiento de valores atípicos

Se aplicaron criterios de validación para detectar registros inconsistentes:

- **Edad de clientes:** se estableció un rango de 15 a 90 años.
- **Cantidad de productos:** se eliminaron registros con cantidades menores o iguales a cero.
- **Descuentos:** se descartaron registros con descuentos iguales o superiores al 100%.

### 5. Transformación de datos

- Conversión de la edad a tipo entero.
- Conversión de fechas y horarios a formatos temporales.
- Verificación de los tipos de datos resultantes.
- Preparación del DataFrame para su posterior análisis.

### 6. Análisis exploratorio y agregación comercial

Se realizaron agrupaciones mediante `groupby()` para obtener indicadores comerciales:

- Cantidad de unidades vendidas por categoría de producto.
- Cantidad de transacciones por región.
- Monto promedio de ventas por categoría.

Los resultados se ordenaron de mayor a menor para facilitar su interpretación y comparación.

## Resultados

Luego del proceso de limpieza y filtrado, el dataset pasó de 18.045 a 17.367 registros.

Entre los principales resultados del análisis de unidades vendidas por categoría se destacan:

| Categoría | Unidades vendidas |
|---|---:|
| Electronics | 17.484 |
| Office Supplies | 9.700 |
| Furniture | 6.082 |
| Appliances | 3.732 |

## Cómo ejecutar el proyecto

1. Clonar o descargar este repositorio.
2. Abrir el notebook en Google Colab o Jupyter Notebook.
3. Ejecutar las celdas en orden.

El dataset se encuentra alojado en el mismo repositorio y se importa directamente desde GitHub mediante una URL.

## Acceso al notebook

[04 - Limpieza y análisis exploratorio](04_Entregable_4_Limpieza_y_analisis_exploratorio.ipynb)

---

**Proyecto desarrollado como parte de mi formación en Data Science.**
