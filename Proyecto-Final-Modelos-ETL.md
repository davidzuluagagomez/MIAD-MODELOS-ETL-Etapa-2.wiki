# Proyecto Final Modelos ETL

## Diagrama Modelo Multidimensional

El modelo multidimensional propuesto para el proceso ETL es el siguiente:

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Modelo_ETL_Final.PNG)

Se puede observar primero la tabla de Hechos, la cual esta asociada a las variables de medida de los vuelos como lo son carga a bordo, pasajeros, sillas, carga ofrecida y los id que permitirán hacer conexiones con las otras dimensiones. La información histórica de esta tabla de hechos se encuentra comprendida entre los periodos de 2010 y 2018. Esta tabla de hechos evoluciono conforme ha ido avanzando este proyecto, ya que al inicio se contaban con problemas de missing, valores repetidos y valores extremos en las variables de medias, estos inconvenientes se han ido solucionando en las diferentes etapas del proyecto y en esta etapa final (Etapa 3) los datos ya no cuentan con estos problemas. También se pueden observar las diferentes dimensiones asociadas: Dimensión Fecha (Fechas, Meses, Años, días) esta información sirve para análisis de tiempo como series de tiempo, Dimensión Empresa (Información de la empresa que hace el vuelo), Dimensión Tipo Equipo (Característica del vuelo), Tipo Vuelo (Característica del Vuelo), Dimensión Aeropuerto (Información acerca del aeropuerto de salida y entrante de los vuelos, ubicación del aeropuerto, características del aeropuerto) esta información puede ser utilizada para análisis descriptivos de la infraestructura de los aeropuertos, mapas de calor, análisis departamentales o regionales sobre los vuelos o aeropuertos, etc. Nótese que la dimensión de aeropuerto cuenta con 3 variables adicionales (Vigencia, Fecha Inicio, Fecha Fin) esta información permitirá que sea una dimensión con historia ya que se contaba con fechas de construcción de los aeropuertos en las cuales al analizar hacen que cambien algunas características de estos, por ende se decide ajustarla a una dimensión con historia (Tipo 2). Por último, se crea una dimensión adicional con la información económica de los departamentos, esta información es añadida principalmente para realizar análisis relacionados con la economía de las zonas donde se encuentran los departamentos y ver si esta información pude influir en el número de vuelos, pasajeros, infraestructura, etc.

## Diagrama Arquitectura de Componentes del Proyecto

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Diagrama%20Arquitectura.jpeg)

### Data Acquisition Later

En esta etapa de la arquitectura del proyecto se realiza la obtención y descarga de los datos. La información se obtiene principalmente de dos fuentes, la primera es Infraestructura visible quienes son el cliente y con el fin de obtener análisis sobre estos datos y construir un modelo ETL suministran las tablas con la información de vuelos, aeropuertos, cobertura. La segunda fuente de datos es la página web datos.gov.co donde se obtuvo la dimensión económica la cual es una nueva fuente de datos integrada, con el fin de obtener nuevos análisis relacionados a laeconomia de las distintas regiones y relacionarla con la información de vuelos y aeropuertos.

### Staging Área

En esta etapa de la arquitectura del proyecto se realiza el procesamiento, tratamiento y transformaciones necesarias para limpiar la información (Eliminación de duplicados, datos faltantes, renombrar variables, filtros, caracteres extraños, perfilamiento, estadísticas descripticas, etc.). Esta etapa se realizo en Spark y Python. Al final los datos son transformados a formatos adecuados para poder ser cargados con el fin de integrarlos más adelante y almacenarlos en una bodega de datos. 

### Data Warehouse

En esta etapa de la arquitectura del proyecto se integran las diferentes dimensiones y las tablas de hechos en bases de datos de Microsoft SQL Server, donde se crean las relaciones entre las diferentes fuentes por medio de llaves.

### Bussines Transformation Layer 

En esta etapa de la arquitectura del proyecto se aplican el conjunto de reglas y procesos establecidos sobre los datos como lo son encoding, transformaciones, creación de variables, marcas, etc. Todo esto para que la información sea establecida de una manera adecuada para la ultima capa la cual es el análisis.

### Reportes y Análisis (Quedo mal el nombre en el gráfico).

En esta ultima etapa de la arquitectura del proyecto se realizan los reportes y análisis requeridos por parte del cliente o del negocio,  estos análisis generados fueron cubos de OLAP y tableros de control en la herramienta de Power BI. Entre los resultados que se observaran mas adelantes en el tablero de control se pueden identificar las respuestas a las preguntas iniciales realizadas por Infraestructura Visible, así como unos análisis adicionales propuesto por el grupo de trabajo sobre la dimensión económica.

## Tablero de Control sobre el Proyecto Final

A continuación se puede observar imágenes de la documentación de nuevos análisis basados en la nueva dimensión creada, estos análisis se verán reflejados en el tablero de control sumado a los análisis propuestos por Infraestructura Visible.

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%201.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%202.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Tablero_Vuelos.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Tablero_PIB.PNG)