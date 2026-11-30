# Visualización de datos de los Juegos Olímpicos (1896-2016) con Python

Trabajo práctico de visualización de datos con Python.

## De qué trata

Análisis y visualización de datos de atletas que compitieron en los Juegos Olímpicos modernos, desde Atenas 1896 hasta Río de Janeiro 2016. El dataset tiene 271.116 registros y 15 variables, y proviene de [sports-reference.com](https://www.sports-reference.com).

El notebook valida y limpia los datos, responde preguntas con gráficos estáticos e incluye dos aplicaciones interactivas hechas con Dash.

## Qué incluye

| Archivo | Contenido |
|---|---|
| `notebook/Proyecto_Visualizacion_Python.ipynb` | Notebook con el código, los gráficos y las conclusiones escritas. |

Los datos (`juegos_olimpicos.csv`) no están incluidos en este repositorio.

## Qué se hizo

**1. Validación y limpieza de los datos**
- Revisión de la estructura, los tipos de dato, los valores faltantes y los rangos de edad, peso y altura.
- Eliminación de 1.385 registros duplicados exactos.
- Unificación de los códigos de países que cambiaron a lo largo de la historia (Alemania y Rusia) y corrección de códigos que Plotly no reconoce.

**2. Gráficos estáticos (Matplotlib y Seaborn)**
- **Peso y altura por disciplina:** gráficos de dispersión para Boxing, Swimming, Gymnastics y Basketball, con color distinto para quienes ganaron medalla, diferenciación por sexo y rectas de regresión.
- **Edad y tipo de medalla:** histogramas, boxplots y un gráfico de líneas con la tendencia de la edad de los medallistas a lo largo del tiempo.

**3. Aplicaciones interactivas (Dash y Plotly)**
- **Medallas por país:** gráfico de barras con el ranking de países (el usuario elige cuántos mostrar, el tipo de medalla y la disciplina) y un gráfico de líneas con la evolución en el tiempo de los países y el rango de años seleccionados.
- **Participación femenina:** mapa coroplético con la proporción de mujeres por país, con filtro por uno o varios años.

Cada gráfico lleva sus observaciones escritas en el notebook.

## Cómo ejecutarlo

1. Descargar el dataset de los Juegos Olímpicos y guardarlo como `juegos_olimpicos.csv`.
2. Abrir el notebook en Google Colab o Jupyter.
3. Ajustar la ruta del archivo en la celda de carga, que en el notebook apunta al directorio de trabajo de Colab.
4. Ejecutar todas las celdas. Las aplicaciones de Dash se muestran al ejecutar sus celdas; **no se visualizan en la vista previa de GitHub**.

## Herramientas

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly Express · Dash
