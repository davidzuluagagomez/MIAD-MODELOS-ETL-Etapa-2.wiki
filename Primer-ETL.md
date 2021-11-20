**Estudiante:** Ricardo Andrés Ibarra Bolívar  
**Código:** 202120931

### Diagrama del proceso ETL
El proceso ETL puede representarse con el siguiente diagrama:
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/etl/diagrama_etl.jfif)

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
data_vuelos = "df_vuelos.csv"
data_aeropuertos = "df_aeropuertos.csv"
data_cobertura = "cobertura.csv"

df_vuelos = spark.read.csv(data_vuelos,inferSchema =True,header=True)
df_aeropuertos = spark.read.csv(data_aeropuertos,inferSchema =True,header=True)
df_cobertura = spark.read.csv(data_cobertura,inferSchema =True,header=True)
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
dimension_aeropuerto = df_aeropuertos.dropDuplicates(["sigla"])
dimension_aeropuerto = dimension_aeropuerto.withColumn("aeropuerto_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
dimension_aeropuerto = dimension_aeropuerto.select("aeropuerto_key", "sigla", 'nombre','municipio',\
                                                   'departamento','categoria','latitud', 'longitud',\
                                                   'propietario','explotador','longitud_pista','ancho_pista',\
                                                   'elevacion','resolucion','fecha_construccion','clase','tipo',\
                                                   'gcd_departamento','gcd_municipio')
```

#### Crear la dimensión centros poblados (cobertura)


```python
dimension_cobertura = df_cobertura.join(df_aeropuertos.select("nombre", "sigla"),\
                                        df_cobertura.Aeropuerto == df_aeropuertos.nombre,  "left")
dimension_cobertura = dimension_cobertura.dropDuplicates(["Centro Poblado"])
dimension_cobertura = dimension_cobertura.withColumn("centro_poblado_key",\
                            row_number().over(Window.orderBy(monotonically_increasing_id()))-1)
dimension_cobertura = dimension_cobertura.withColumnRenamed("Centro Poblado", "centro_poblado")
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
path = "dimensiones/"

dimension_empresas.write.csv(path+"aeropuerto.csv")
dimension_equipos.write.csv(path+"fecha.csv")
dimension_tipo_vuelo.write.csv(path+"empresa.csv")
dimension_aeropuerto.write.csv(path+"tipo_vuelo.csv")
dimension_cobertura.write.csv(path+"tipo_equipo.csv")
dimension_fecha.write.csv(path+"cobertura.csv")

HechoVuelo.write.csv(path+"fact_vuelo.csv")
```

### Parte 5: Poblar las tablas en la base de datos
Las tablas se poblaron utilizando los mismos scripts que se utilizaron para los datos de prueba:

#### Poblar tabla empresa
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[empresa]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\empresa.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

#### Poblar tabla fecha
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[fecha]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\fecha.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

#### Poblar tabla tipo_vuelo
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[tipo_vuelo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\tipo_vuelo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

#### Poblar tabla tipo_equipo
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[tipo_equipo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\tipo_equipo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

#### Poblar tabla aeropuerto
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[aeropuerto]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\aeropuerto.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
``` 

#### Poblar tabla centro_poblado
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[centro_poblado]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\cobertura.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

#### Poblar tabla fact_vuelo
``` sql
BULK INSERT [InfraestructuraVisible].[dbo].[fact_vuelo]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\fact_vuelo.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```
