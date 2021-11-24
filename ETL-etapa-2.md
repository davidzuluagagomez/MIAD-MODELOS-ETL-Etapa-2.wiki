**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Diagrama del proceso ETL
El proceso ETL puede representarse con el siguiente diagrama:
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/historia/ModeloConHistoria.JPG)  
El diagrama es el mismo utilizado para el primer proceso ETL ([Proceso ETL](Proceso-ETL)) pero esta vez adaptado a los nuevos datos proporcionados por la organización y añadiendo la dimensión aeropuerto con historia.


## Creación de las dimensiones para el modelo
### Parte 1: Carga de datos
#### Importar las librerias


```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col
from pyspark.sql.types import IntegerType
from pyspark.sql.functions import when
from pyspark.ml.stat import Correlation
from pyspark.ml.feature import VectorAssembler
from pyspark.sql.functions import row_number, monotonically_increasing_id
from pyspark.sql.window import Window

import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import matplotlib.ticker as mtick
import pandas as pd
from datetime import datetime as dt
```

#### Iniciar sesión Spark


```python
spark = SparkSession.builder.appName("Creación de dimensiones").getOrCreate()
```

#### Leer los datos


```python
data_vuelos = "../data/vuelos.csv"
data_aeropuertos = "../data/aeropuertos.csv"
data_cobertura = "../data/cobertura.csv"

df_vuelos = spark.read.csv(data_vuelos,inferSchema =True,header=True)
df_aeropuertos = spark.read.csv(data_aeropuertos,inferSchema =True,header=True)
df_cobertura = spark.read.option("encoding", "ISO-8859-1").csv(data_cobertura,inferSchema =True,header=True, sep = ";")
```

### Parte 2: Creación de dimensiones

#### Crear la dimensión Empresa


```python
dimension_empresas = df_vuelos.select('empresa').distinct()

dimension_empresas = dimension_empresas.withColumn("empresa_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
dimension_empresas = dimension_empresas.select("empresa_key", "empresa")
```

#### Crear la dimensión TipoEquipo


```python
dimension_equipos = df_vuelos.select('tipo_equipo').distinct()

dimension_equipos = dimension_equipos.withColumn("equipo_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
dimension_equipos = dimension_equipos.select("equipo_key", "tipo_equipo")
```

#### Crear la dimensión TipoVuelo


```python
dimension_tipo_vuelo = df_vuelos.select('tipo_vuelo').distinct()

dimension_tipo_vuelo = dimension_tipo_vuelo.withColumn("tipo_vuelo_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
dimension_tipo_vuelo = dimension_tipo_vuelo.select("tipo_vuelo_key", "tipo_vuelo")
```

#### Crear la dimensión Aeropuerto


```python
import pyspark.sql.functions as F
from pyspark.sql.window import Window

dimension_aeropuerto = df_aeropuertos.withColumn("row_number",\
                    F.row_number().over(Window.partitionBy(df_aeropuertos.sigla).orderBy(df_aeropuertos.Ano.desc(),\
                    df_aeropuertos.fecha_construccion.desc()))).filter(F.col("row_number")==1).drop("row_number")


dimension_aeropuerto = dimension_aeropuerto.withColumn("aeropuerto_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)

dimension_aeropuerto = dimension_aeropuerto.select("aeropuerto_key", "sigla", 'nombre','municipio',\
                                                   'departamento','categoria','latitud', 'longitud',\
                                                   'propietario','explotador','longitud_pista','ancho_pista',\
                                                   'elevacion','resolucion','fecha_construccion','clase','tipo',\
                                                   'gcd_departamento','gcd_municipio', "Ano")

```

#### Crear la dimensión centros poblados (cobertura)


```python
dimension_cobertura = df_cobertura.join(df_aeropuertos.select("nombre", "sigla"),\
                                        df_cobertura.Aeropuerto == df_aeropuertos.nombre,  "left")
dimension_cobertura = dimension_cobertura.dropDuplicates(["Nombre centro poblado"])
dimension_cobertura = dimension_cobertura.withColumnRenamed("Nombre centro poblado", "centro_poblado")
dimension_cobertura = dimension_cobertura.withColumnRenamed("Codigo Centro Poblado", "centro_poblado_key")
dimension_cobertura = dimension_cobertura.select('centro_poblado_key','centro_poblado','Aeropuerto','Distancia(Km)',\
                                                 'Cobertura','Aerodromo','D_Aerodromo','Regional','D_Regional',\
                                                 'Nacional','D_Nacional','Internacional','D_Internacional',\
                                                 'Tipo_Cobertura','nombre','sigla')
```

#### Crear la dimensión Fecha


```python
df_fechas = df_vuelos.toPandas()[["ano", "mes"]]
df_fechas.columns = ["year", "month"]
df_fechas = df_fechas.sort_values(["year", "month"]).drop_duplicates().reset_index(drop=True)
df_fechas[["year", "month"]] = df_fechas[["year", "month"]].astype("str")
df_fechas["date"] = df_fechas[["year", "month"]].agg("-".join, axis =1)
df_fechas["date"] = pd.to_datetime(df_fechas["date"])
df_fechas['srt_date'] = df_fechas['date'].dt.strftime('%Y-%m-%d %H:%M')
df_fechas['day_of_month'] = df_fechas.date.dt.day
df_fechas['day_of_week'] = df_fechas.date.dt.weekday
df_fechas['hour'] = df_fechas.date.dt.hour
df_fechas['minute'] = df_fechas.date.dt.minute
df_fechas['day_of_year'] = [i.timetuple().tm_yday for i in df_fechas['date']]

def get_quarter(month):
    if month in [1, 2, 3]:
        q = "Q1"
    elif month in [4, 5, 6]:
        q = "Q2"
    elif month in [7, 8, 9]:
        q = "Q3"
    elif month in [10, 11, 12]:
        q = "Q3"
    else:
        q = "NA"
    return q

df_fechas['quarter'] = [get_quarter(int(i)) for i in df_fechas['month']]
df_fechas['date'] = df_fechas['srt_date']
df_fechas = df_fechas.drop(["srt_date"], axis = 1)

df_fechas = df_fechas[["date", "day_of_month", "month", "year", "hour", "minute", "day_of_week", "day_of_year", "quarter"]]

dimension_fecha= spark.createDataFrame(df_fechas)
```

### Parte 3: Creación de la tabla de hechos

#### Añadir el id (key) de la empresa


```python
vuelos_idEmpresa = df_vuelos.join(dimension_empresas, df_vuelos.empresa==dimension_empresas.empresa).drop("empresa")
```

#### Añadir el id (key) del tipo de equipo


```python
vuelos_idEquipo = vuelos_idEmpresa.join(dimension_equipos,\
                                        vuelos_idEmpresa.tipo_equipo==dimension_equipos.tipo_equipo).drop("tipo_equipo")
```

#### Añadir el id (key) del tipo de vuelo


```python
vuelos_idTipoVuelo = vuelos_idEquipo.join(dimension_tipo_vuelo,\
                                        vuelos_idEquipo.tipo_vuelo==dimension_tipo_vuelo.tipo_vuelo).drop("tipo_vuelo")
```

#### Añadir el id (date) de la fecha


```python
df_pd = vuelos_idTipoVuelo.toPandas()
df_pd["ano"] = df_pd["ano"].astype("str")
df_pd["mes"] = df_pd["mes"].astype("str")
df_pd["date"] = df_pd[["ano", "mes"]].agg("-".join, axis =1)
df_pd["date"] = pd.to_datetime(df_pd["date"])
df_pd['date'] = df_pd['date'].dt.strftime('%Y-%m-%d %H:%M')
df_pd = df_pd.drop(["ano", "mes"], axis = 1)

cols_to_drop = ["year", "month", "day_of_month", "hour", "minute", "day_of_week", "day_of_month", "day_of_year", "quarter"]

vuelos_fecha_pd = df_pd.merge(df_fechas, how="left",left_on="date", right_on="date").drop(cols_to_drop, axis = 1)

vuelos_fecha= spark.createDataFrame(vuelos_fecha_pd)
```

#### Añadir el id (key) de Origen y de Destino


```python
dimension_aeropuerto_lite = dimension_aeropuerto.select("sigla", "aeropuerto_key")

vuelos_idOrigen=vuelos_fecha.join(dimension_aeropuerto_lite,\
                                  vuelos_fecha.origen==dimension_aeropuerto_lite.sigla).drop("sigla")
df_vuelos_idOrigen = vuelos_idOrigen.withColumnRenamed("aeropuerto_key", "aeropuerto_origen_key")



vuelos_idDestino=df_vuelos_idOrigen.join(dimension_aeropuerto_lite,\
                                         df_vuelos_idOrigen.destino==dimension_aeropuerto_lite.sigla).drop("sigla")
vuelos_idDestino = vuelos_idDestino.withColumnRenamed("aeropuerto_key", "aeropuerto_destino_key")
```

#### Eliminar la coluna tráfico porque solo tiene valores de N


```python
HechoVuelo = vuelos_idDestino.drop("trafico")
```

#### Ordenar por date


```python
HechoVuelo = HechoVuelo.orderBy("date")
```

#### Crear columna para el id de los vuelos


```python
HechoVuelo = HechoVuelo.withColumn("vuelo_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
```

#### Ordenar las columnas


```python
HechoVuelo = HechoVuelo.select("vuelo_key","aeropuerto_origen_key", "aeropuerto_destino_key", "date",\
                               "tipo_vuelo_key","equipo_key", "empresa_key", "carga_bordo", "pasajeros",\
                               "carga_ofrecida", "sillas", "vuelos")
```

### Parte 4: Guardar los datos


```python
path = ""

dimension_empresas.toPandas().to_csv(path+"empresa.csv", index = False)
dimension_equipos.toPandas().to_csv(path+"tipo_equipo.csv", index = False)
dimension_tipo_vuelo.toPandas().to_csv(path+"tipo_vuelo.csv", index = False)
dimension_aeropuerto.toPandas().to_csv(path+"aeropuerto.csv", index = False)
dimension_cobertura.toPandas().to_csv(path+"cobertura.csv", index = False)
dimension_fecha.toPandas().to_csv(path+"fecha.csv", index = False)

HechoVuelo.toPandas().to_csv(path+"fact_vuelo.csv", index = False)
```


## Crear tablas en Microsoft SQL Server
``` sql
CREATE TABLE  fecha(
    date VARCHAR(255) NOT NULL,
	day_of_month INT,
    year INT, 
    month INT,
	hour INT,
	minute INT,
	day_of_week INT,
	day_of_year INT,
	quarter VARCHAR(255),
    PRIMARY KEY (date));

CREATE TABLE empresa(
    empresa_key INT NOT NULL,
	empresa VARCHAR(255),
    PRIMARY KEY(empresa_key));

CREATE TABLE tipo_equipo(
    equipo_key INT NOT NULL,
	TipoEquipo VARCHAR(255),
    PRIMARY KEY(equipo_key));

CREATE TABLE tipo_vuelo(
    tipo_vuelo_key INT NOT NULL,
	TipoVuelo VARCHAR(255),
    PRIMARY KEY(tipo_vuelo_key));

CREATE TABLE aeropuerto(
    aeropuerto_key INT NOT NULL,
	sigla VARCHAR(255) NOT NULL UNIQUE,
	nombre VARCHAR(255),
	municipio VARCHAR(255),
	departamento VARCHAR(255),
	categoria VARCHAR(255),
	latitud VARCHAR(255),
	longitud VARCHAR(255),
	propietario VARCHAR(255),
	explotador VARCHAR(255),
	longitud_pista FLOAT,
	ancho_pista FLOAT,
	elevacion FLOAT,
	resolucion VARCHAR(255),
	fecha_construccion VARCHAR(255),
	clase VARCHAR(255),
	tipo VARCHAR(255),
	gcd_departamento VARCHAR(255),
	gcd_municipio VARCHAR(255),
	Ano VARCHAR(255),
    PRIMARY KEY(aeropuerto_key));

CREATE TABLE centro_poblado(
    centro_poblado_key INT NOT NULL,
	centro_poblado VARCHAR(255),
	aeropuerto VARCHAR(255),
	distancia_Km VARCHAR(255),
	cobertura VARCHAR(255),
	aerodromo VARCHAR(255),
	d_aerodromo VARCHAR(255),
	regional VARCHAR(255),
	d_regional VARCHAR(255),
	nacional VARCHAR(255),
	d_nacional VARCHAR(255),
	internacional VARCHAR(255),
	d_internacional VARCHAR(255),
	tipo_cobertura VARCHAR(255),
        PRIMARY KEY(centro_poblado_key),
	FOREIGN KEY (regional) REFERENCES aeropuerto(sigla));

CREATE TABLE fact_vuelo (
    vuelo_key INT NOT NULL, 
    aeropuerto_origen_key INT,
	aeropuerto_destino_key INT,
    date_key VARCHAR(255),
    tipo_vuelo_key INT,
    equipo_key INT,
	empresa_key INT,
    carga_bordo FLOAT,
    pasajeros INT,
    carga_ofrecida FLOAT,
    sillas INT,
    vuelos INT,
    PRIMARY KEY (vuelo_key),
    FOREIGN KEY (aeropuerto_origen_key) REFERENCES aeropuerto(aeropuerto_key),
    FOREIGN KEY (aeropuerto_destino_key) REFERENCES aeropuerto(aeropuerto_key),
    FOREIGN KEY (date_key) REFERENCES fecha(date),
    FOREIGN KEY (tipo_vuelo_key) REFERENCES tipo_vuelo(tipo_vuelo_key),
    FOREIGN KEY (empresa_key) REFERENCES empresa(empresa_key));
```

## Poblar tablas en Microsoft SQL Server
``` sql
BULK INSERT [ETAPA2].[dbo].[empresa]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\empresa.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[fecha]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\fecha.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[tipo_vuelo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\tipo_vuelo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[tipo_equipo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\tipo_equipo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[aeropuerto]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\aeropuerto.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[centro_poblado]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\cobertura.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)

BULK INSERT [ETAPA2].[dbo].[fact_vuelo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\fact_vuelo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

## Estadísticas descriptivas de las tablas
### Aeropuerto
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/stats/AeropuertosStats.JPG)

### Cobertura (Centros Poblados)
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/stats/CoberturaStats.JPG)

### Vuelos(Tabla de hechos)
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/stats/HechoVueloStats.JPG)

### Fecha
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/stats/FechaStats.JPG)

### Tablero de control

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/historia/Tablero%20de%20control.jpeg)

Todo El tablero de control que tenemos muestra una evolución de los vuelos año a año desde el 2010 hasta el 2016, se puede ver como ha evolucionado en aumento la cantidad de pasajeros transportados a lo largo de estos años igual que la carga ofrecida. Hicimos también en las gráficas de barras una división por el aeropuerto de origen y como se distribuye en cada año.

Con el tablero de control podemos determinar la relación entre las sillas disponibles y la cantidad de pasajeros a lo largo del tiempo, también se ve la evolución que se tiene con la carga abordo y la carga ofrecida en los aviones, la última nos muestra como casi toda la carga ofrecida ha sido utilizada en estos años.

En la parte superior derecha nos muestra el mapa de Colombia con todos los aeropuertos que se encuentran en el país, vemos como hay una fuerte concentración en la región andina, al seleccionar cada uno de estos puntos, podemos ver cómo cambian todos los demás gráficos de la página 1.

### Comentarios Retroalimentación Grupo 9

En padlet se hicieron los comentarios hacia el grupo 8 de su respectivo proceso ETL Etapa 2, adémas de agregar un pdf con los comentarios en los lugares exactos donde se evidencia oportunidades de mejora; La calificación final cualitativa de este grupo fue **buena**. Se adjunta imágenes y el link donde se pueden encontrar.

Padlet/Análisis sin y con manejo de historia Grupo E/Grupo 9.

https://uniandes.padlet.org/miadvirtualmde/svewkvftqdyyzzpp 

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/etl/Comentarios_1.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/etl/Comentarios_2.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/etl/Comentarios_3.PNG)