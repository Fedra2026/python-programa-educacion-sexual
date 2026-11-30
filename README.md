# Análisis de datos para un programa de educación sexual (Python)

Trabajo práctico de análisis de datos con Python (Pandas, NumPy, Seaborn).

## De qué trata

El análisis plantea una situación de ejemplo: un nuevo proyecto de educación sexual dirigido a adolescentes del sistema educativo público necesita conocer el perfil de sus estudiantes. A partir de un dataset de **15.157 encuestas a jóvenes**, el notebook responde si la edad de inicio del programa (15 años) es adecuada o si convendría empezar antes.

El resultado está pensado para quienes planifican y dictan la educación sexual.

## Qué incluye

| Archivo | Contenido |
|---|---|
| `notebook/FedraVaz_Python.ipynb` | Notebook con el código, los gráficos y las conclusiones escritas. |

Los datos (`Educacion Sexual.xlsx`) no están incluidos en este repositorio.

## El dataset

Cada fila es una encuesta, con seis variables: identificador, edad, años de educación formal, si el joven declara tener pareja, cantidad de hijos y si pertenece a un contexto socioeconómico bajo.

## Qué se hizo

**1. Validación y preparación de los datos**
- Revisión de estructura, tipos de dato, valores nulos y duplicados por identificador.
- Renombrado de columnas, conversión de variables a booleanas y creación de la variable `tieneHijos`.

**2. Distribución de las variables**
- Edad, cantidad de hijos y contexto socioeconómico.
- Del total, 2.004 jóvenes tienen hijos (13%) y 13.153 no (87%).

**3. Detección de una variable inconsistente**
- En los años de educación aparecieron valores no razonables para la edad (por ejemplo, más años de educación de los posibles).
- Se comparó contra los años esperados por edad y, ante estas incongruencias, **se descartó la variable** del resto del análisis, dejando la decisión justificada.

**4. Análisis de los jóvenes con hijos**
- Proporción de jóvenes con hijos según tengan pareja y según su contexto socioeconómico: 14% en contextos de bajos recursos frente a 13% en el resto.

**5. Estimación de la edad del primer embarazo**
- Se estimó con un supuesto que el notebook explica: un año hacia atrás por cada hijo, más uno.
- Con los datos de ambos conjuntos unidos (`merge`), cerca del 5% de los jóvenes (688) habría tenido su primer embarazo a los 15 años o antes. En contextos de bajos recursos, la proporción es algo mayor.
- Esto sugiere evaluar si el programa debería empezar antes de los 15 años.

**6. Correlaciones**
- Mapa de calor con la correlación de Pearson entre cantidad de hijos, tener pareja y contexto socioeconómico.

**7. Dataset final**
- Versión 2 del dataset, ya transformada y documentada, exportada a Excel.

## Alcance y límites

- La edad del primer embarazo es una **estimación** a partir de un supuesto, no un dato observado.
- Las relaciones encontradas son descriptivas y no demuestran causalidad.
- La variable de pareja tiene pocos casos declarados, por lo que se interpretó con cautela.

## Cómo ejecutarlo

1. Conseguir el archivo de datos y guardarlo como `Educacion Sexual.xlsx`.
2. Abrir el notebook en Google Colab o Jupyter.
3. Ajustar la ruta de la celda de carga, que en el notebook apunta al directorio de trabajo de Colab (`/content/`).
4. Ejecutar todas las celdas.

## Herramientas

Python · Pandas · NumPy · Seaborn · Matplotlib
