# BIG DATA: ANÁLISIS DE EFECTIVIDAD DE INSTALACIONES 2026

## Proyecto 2R -- Teleservicios Contact Center

### 1. Descripción del proyecto

El presente proyecto implementa una solución de **Big Data orientada al
análisis de la efectividad de las instalaciones de Internet Hogar** de
la empresa 2R Teleservicios Contact Center.

Su finalidad es procesar, limpiar y analizar los registros comerciales
correspondientes al periodo enero-junio de 2026, identificando factores
relacionados con las instalaciones efectivas, los pedidos no
concretados, los asesores comerciales, las tecnologías y las
características de los clientes.

La solución utiliza las siguientes tecnologías:

-   **Databricks:** plataforma utilizada para desarrollar y ejecutar el
    procesamiento de datos.
-   **Apache Spark (PySpark):** motor de procesamiento utilizado para
    trabajar con DataFrames y realizar operaciones de transformación y
    análisis.
-   **Power BI:** herramienta utilizada para la elaboración del
    dashboard y la visualización de los resultados.

### 2. Estructura del repositorio

El repositorio está organizado de la siguiente manera:

-   **`01.CSVs/`**: contiene los archivos CSV correspondientes a los
    registros comerciales de enero a marzo y de abril a junio de 2026.
-   **`02_Análisis exploratorio (EDA)/`**: contiene el documento PDF del
    análisis exploratorio de datos (EDA), donde se presentan las
    características, exploraciones y hallazgos iniciales de la
    información.
-   **`03_Notebook Final/`**: contiene el notebook principal
    desarrollado en Databricks para la carga, consolidación, limpieza,
    preparación y procesamiento de los datos, así como la generación de
    las tablas analíticas.
-   **`README.md`**: documento con la descripción e instrucciones
    generales del proyecto.

### 3. Requisitos previos

Antes de ejecutar el proyecto, se recomienda disponer de:

-   Una cuenta con acceso a Databricks.
-   Un entorno de ejecución de Apache Spark en Databricks.
-   Los archivos CSV incluidos en el repositorio.
-   El notebook final del proyecto.
-   Conocimientos básicos de Python y PySpark.
-   Power BI Desktop, si se desea visualizar los resultados mediante el
    dashboard.

### 4. Paso 1: Descargar el proyecto

1.  Ingresar al repositorio de GitHub.
2.  Seleccionar **Code → Download ZIP** para descargar el repositorio
    completo.
3.  Extraer el archivo ZIP en una carpeta local.
4.  Verificar que se encuentren disponibles las carpetas `01.CSVs`,
    `02_Análisis exploratorio (EDA)` y `03_Notebook Final`.

### 5. Paso 2: Obtener los archivos de datos

El proyecto utiliza dos archivos CSV como fuentes de información:

-   `ventas_enero_marzo_2026.csv`
-   `ventas_abril_junio_2026.csv`

Procedimiento:

1.  Ingresar a la carpeta `01.CSVs/`.
2.  Identificar los dos archivos CSV.
3.  Verificar que ambos archivos se encuentren disponibles y puedan
    abrirse correctamente.
4.  Utilizar estos archivos como fuentes de datos para el procesamiento
    en Databricks.

### 6. Paso 3: Revisar el análisis exploratorio de datos (EDA)

1.  Ingresar a la carpeta `02_Análisis exploratorio (EDA)/`.
2.  Abrir el documento PDF correspondiente al análisis exploratorio.
3.  Revisar las características y estructura de los datos.
4.  Examinar los resultados de la exploración de las variables.
5.  Identificar los hallazgos y posibles problemas de calidad detectados
    durante el análisis.

Esta etapa permite comprender la información disponible y conocer sus
principales características antes de realizar el procesamiento final.

### 7. Paso 4: Ejecutar el notebook final en Databricks

1.  Ingresar a la carpeta `03_Notebook Final/`.
2.  Identificar el notebook principal del proyecto.
3.  Ingresar a Databricks.
4.  Importar el notebook en el espacio de trabajo.
5.  Verificar que las rutas de los archivos CSV correspondan a la
    ubicación configurada en Databricks.
6.  Configurar el entorno de ejecución de Apache Spark.
7.  Ejecutar las celdas del notebook en el orden establecido.

#### Procesamiento de datos

El notebook desarrolla las siguientes etapas:

1.  **Carga de datos:** lectura de los archivos CSV mediante Spark
    DataFrames.
2.  **Consolidación:** unión de los conjuntos de datos utilizando la
    función `unionByName()`.
3.  **Análisis y preparación:** revisión de la estructura,
    características y calidad de los registros.
4.  **Limpieza de datos:** tratamiento de valores nulos, revisión de
    duplicados y transformación de variables.
5.  **Capa Silver:** almacenamiento de los registros procesados en la
    tabla `tb_Silver`.
6.  **Capa Gold:** generación de tablas agregadas para facilitar el
    análisis de los indicadores del negocio.

#### Tablas generadas

**Capa Silver:**

-   `tb_Silver`: contiene los registros procesados y preparados para el
    análisis.

**Capa Gold:**

-   `gold_mes_tecnologia`: permite analizar los pedidos, instalaciones,
    pedidos no instalados y tasas de instalación según el mes y la
    tecnología.
-   `gold_motivos`: presenta la distribución de los motivos asociados a
    los pedidos no instalados.
-   `gold_asesores`: permite evaluar los pedidos, instalaciones y tasas
    de instalación por asesor y supervisor.

**Importante:** el notebook utiliza la base de datos
`bd2rteleservicios2026eneyjunio`. Se deben verificar las rutas de los
archivos, la disponibilidad del almacenamiento y los permisos
correspondientes antes de ejecutar el procesamiento.

### 8. Paso 5: Visualización de resultados

Los datos procesados en Databricks sirven como base para la elaboración
de un dashboard orientado al análisis de la efectividad de las
instalaciones de Internet Hogar.

El dashboard contempla **12 componentes visuales, distribuidos en 3
indicadores KPI y 9 gráficos**, que permiten analizar diferentes
aspectos del negocio.

Entre los principales indicadores y dimensiones de análisis se
encuentran:

-   Total de pedidos.
-   Total de instalaciones.
-   Efectividad de las instalaciones.
-   Evolución mensual de los pedidos.
-   Comparación de resultados por tecnología.
-   Principales motivos de no instalación.
-   Desempeño de los asesores comerciales.
-   Resultados por supervisor.
-   Características de los clientes y comportamiento comercial.

### 9. Verificación final

Antes de finalizar, comprobar que:

-   Los dos archivos CSV se encuentren disponibles.
-   El documento PDF del análisis exploratorio pueda visualizarse
    correctamente.
-   El notebook final se haya importado correctamente en Databricks.
-   La consolidación de los datos se haya realizado sin errores.
-   Las operaciones de limpieza y preparación hayan finalizado
    correctamente.
-   La tabla `tb_Silver` contenga los registros procesados.
-   Las tablas Gold se hayan generado correctamente.
-   Los resultados del procesamiento sean coherentes con los datos de
    entrada.
-   Los indicadores y gráficos del dashboard presenten la información
    esperada.

### 10. Resultado esperado

Al completar los pasos, se contará con una solución de Big Data
desarrollada mediante Databricks y Apache Spark, capaz de procesar,
limpiar, transformar y analizar los registros comerciales
correspondientes al periodo enero-junio de 2026.

La solución organiza la información mediante las capas Silver y Gold,
facilitando el análisis de los pedidos, las instalaciones efectivas, los
motivos de no instalación, el desempeño de los asesores y otros factores
relacionados con el comportamiento comercial.

De esta manera, se obtiene una base analítica que contribuye a
identificar factores asociados a la efectividad de las instalaciones de
Internet Hogar en 2R Teleservicios Contact Center.
