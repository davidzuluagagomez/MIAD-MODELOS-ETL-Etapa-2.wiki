# Proyecto Final Modelos ETL

**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Diagrama Modelo Multidimensional

El modelo multidimensional propuesto para el proceso ETL es el siguiente:

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Modelo_ETL_Final.PNG)

Se puede observar primero la tabla de Hechos, la cual esta asociada a las variables de medida de los vuelos como lo son carga a bordo, pasajeros, sillas, carga ofrecida y los id que permitirán hacer conexiones con las otras dimensiones. La información histórica de esta tabla de hechos se encuentra comprendida entre los periodos de 2010 y 2018. Esta tabla de hechos evoluciono conforme ha ido avanzando este proyecto, ya que al inicio se contaban con problemas de missing, valores repetidos y valores extremos en las variables de medias, estos inconvenientes se han ido solucionando en las diferentes etapas del proyecto y en esta etapa final (Etapa 3) los datos ya no cuentan con dichos problemas.

También se pueden observar las diferentes dimensiones asociadas: Dimensión Fecha (Fechas, Meses, Años, días) esta información sirve para análisis de tiempo como series de tiempo, Dimensión Empresa (Información de la empresa que hace el vuelo), Dimensión Tipo Equipo (Característica del vuelo), Tipo Vuelo (Característica del Vuelo), Dimensión Aeropuerto (Información acerca del aeropuerto de salida y entrante de los vuelos, ubicación del aeropuerto, características del aeropuerto) esta información puede ser utilizada para análisis descriptivos de la infraestructura de los aeropuertos, mapas de calor, análisis departamentales o regionales sobre los vuelos o aeropuertos, etc. Nótese que la dimensión de aeropuerto cuenta con 3 variables adicionales (Vigencia, Fecha Inicio, Fecha Fin) esta información permitirá que sea una dimensión con historia ya que se contaba con fechas de construcción de los aeropuertos en las cuales al analizar hacen que cambien algunas características de estos, por ende se decide ajustarla a una dimensión con historia (Tipo 2). 

Finalmente, se crea una dimensión adicional con la información económica de los departamentos, esta información es añadida principalmente para realizar análisis relacionados con la economía de las zonas donde se encuentran los departamentos y ver si esta información pude influir en el número de vuelos, pasajeros, carga transportada, infraestructura y otras variables de interés de los tomadores de decisión.

## Diagrama Arquitectura de Componentes del Proyecto

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Diagrama%20Arquitectura.jpeg)

### Data Acquisition Later

En esta etapa de la arquitectura del proyecto se realiza la obtención y descarga de los datos. La información se obtiene principalmente de dos fuentes, la primera es Infraestructura visible quienes son el cliente y con el fin de obtener análisis sobre estos datos y construir un modelo ETL suministran las tablas con la información de vuelos, aeropuertos, cobertura. La segunda fuente de datos es la página web [[datos.gov.co|https://www.datos.gov.co/]] donde se obtuvo la dimensión económica la cual es una nueva fuente de datos integrada, con el fin de obtener nuevos análisis relacionados a la economía de las distintas regiones y relacionarla con la información de vuelos y aeropuertos.

### Staging Área

En esta etapa de la arquitectura del proyecto se realiza el procesamiento, tratamiento y transformaciones necesarias para limpiar la información (Eliminación de duplicados, datos faltantes, renombrar variables, filtros, caracteres extraños, perfilamiento, estadísticas descripticas, etc.). Esta etapa se realizo en Spark y Python. Al final los datos son transformados a formatos adecuados para poder ser cargados con el fin de integrarlos más adelante y almacenarlos en una bodega de datos. 

### Data Warehouse

En esta etapa de la arquitectura del proyecto se integran las diferentes dimensiones y las tablas de hechos en bases de datos de Microsoft SQL Server, donde se crean las relaciones entre las diferentes fuentes por medio de llaves.

### Bussines Transformation Layer 

En esta etapa de la arquitectura del proyecto se aplican el conjunto de reglas y procesos establecidos sobre los datos como lo son encoding, transformaciones, creación de variables, marcas, etc. Todo esto para que la información sea establecida de una manera adecuada para la ultima capa la cual es el análisis.

### Reportes y Análisis.

En esta ultima etapa de la arquitectura del proyecto se realizan los reportes y análisis requeridos por parte del cliente o del negocio,  estos análisis generados fueron cubos OLAP y tableros de control en la herramienta de Power BI. Entre los resultados que se observaran más adelante en el tablero de control, se pueden identificar las respuestas a las preguntas iniciales realizadas por Infraestructura Visible, así como unos análisis adicionales propuesto por el grupo de trabajo sobre la dimensión económica.

## Tablero de Control sobre el Proyecto Final

A continuación se puede observar imágenes de la documentación de nuevos análisis basados en la nueva dimensión creada, estos análisis se verán reflejados en el tablero de control sumado a los análisis propuestos por Infraestructura Visible.

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%201.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%202.PNG)

El tablero de control esta dividido en dos partes, una parte contempla los análisis requeridos por parte de Infraestructura Visible y la segunda parte son los análisis propuestos a partir de la dimensión económica. 

### Tablero de Control Vuelos y Aeropuertos

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Tablero_Vuelos.PNG)

El tablero de control que tenemos muestra una evolución de los vuelos año a año desde el 2010 hasta el 2016, con datos parciales entre 2017 y 2018, se puede ver como ha evolucionado en aumento la cantidad de pasajeros transportados a lo largo de estos años igual que la carga ofrecida. Hicimos gráficas de barras con la división por el aeropuerto de origen y como se distribuye en cada año

Con el tablero de control podemos determinar la relación entre las sillas disponibles y la cantidad de pasajeros a lo largo del tiempo, también se ve la evolución que se tiene con la carga abordo y la carga ofrecida en los aviones, la última nos muestra como mientras en los pasajeros y el numero de sillas la relación es casi uno a uno; en la carga ofrecida frente a la carga abordo, existe una enorme brecha, en este punto hay una oportunidad de negocio pues se está desaprovechando estos espacios. 

En la parte superior derecha nos muestra el mapa de Colombia con todos los aeropuertos que se encuentran en el país, vemos como hay una fuerte concentración en la región andina, al seleccionar cada uno de estos puntos, podemos ver cómo cambian todos los demás gráficos de la página 1.

### Tablero de Control Sobre Dimensión Económica

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Tablero_PIB.PNG)

Basados en los análisis propuestos se pueden tomar algunas decisiones o acciones en la organización como lo son analizar el comportamiento de la infraestructura de los aeropuertos a partir de las variables macroeconómicas como lo son el PIB e índice de Gini, esta variable puede dar indicios del crecimiento y progreso de las regiones y de sus aeropuertos, además de evaluar el volumen de carga y pasajeros transportados en un rango de fecha. Lo cual es importante ya que se puede generar alertas y pronósticos a futuro de aeropuertos a los cuales su infraestructura y capacidad se encuentran al máximo y generar sugerencia de crecimiento de los aeropuertos para aprovechas al máximo su potencial.

### Link Video y Tablero de Control

Para mas información se puede ingresar a los siguientes enlaces para observar un video gerencial realizado para Infraestructura Visible sobre los análisis solicitados, además también se pude tener acceso al tablero de control para un análisis mas detallado.

[[Link Video tablero de control final|https://youtu.be/EeyoGSD7du8]]

[[descarga tablero de control|https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/tablero_final%20Modelado%20de%20datos%20y%20ETL.pbix]]

[[Versión en la web tablero de control|https://app.powerbi.com/groups/me/reports/f2b5ca9c-6a2f-4b0d-aa3f-d6896fb70464/ReportSectionb674cf06d6752ba80792]]

### link Evaluación de pares en Padlet

[[Evaluación grupo 21|https://uniandes.padlet.org/miadvirtualmde/ra9u17mr6swgm3qv]]

a continuación mostramos el pantallazo de la retroalimentación.

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/retroalimentacion%20grupo%2021.PNG)

