**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Nuevas Fuentes de Datos

Después de analizar diferentes fuentes de datos se escogieron dimensiones que se creen pueden aportar a solucionar los diversos análisis solicitados por el cliente y nuevos análisis que permitan ampliar el horizonte del estudio. Con estas fuentes de datos identificadas se crearan nuevas dimensiones las cuales son: Económica, Demográfica y Precipitación. A continuación se hará una breve descripción de cada una:

### Económica

Esta fuente de datos se encuentra disponible en el IDEAM y contiene información de periodos mensuales de variables Macroeconómicas como lo son el PIB (Valor monetario de los bienes y servicios producidos en cada departamento), PIB per cápita (PIB Departamental dividido entre el total de la población), PIB Transporte (Valor monetario de los bienes o servicios generados por transporte de personas u objetos), Porcentaje PIB Comercio (Porcentaje del PIB generado por el sector comercio, alojamiento o servicios de comida), Porcentaje PIB Transporte (Porcentaje PIB Departamental generado por transporte de personas y objetos), Coeficiente de Gini (Medición del grado de desigualdad del ingreso de los habitantes del departamento). Esta información económica permitirá hacer análisis relacionados con la evolución de la infraestructura de los aeropuertos, comportamiento del número de pasajeros y carga a bordo en los vuelos y como se ven estas afectadas o relacionadas con la economía de departamento o la zona.

### Demográfica

La fuente de datos contiene información demográfica de departamento en periodos mensuales como lo son la Población total del Departamento donde esta ubicado el aeropuerto, Población de Hombres, Población de Mujeres, Número de personas secuestradas, Número de personas desplazadas, Tasa de Homicidios por cada 1000 habitantes, Tasa de hurtos por cada 1000 habitantes, Tasa de violencia intrafamiliar, inversión en transporte. Esta información permitirá análisis sobre el comportamiento asociado a los departamentos o zonas donde se encuentran los aeropuertos y analizar si el comportamiento o tendencia del numero de vuelos, carga transportada o la misma infraestructura de los aeropuertos se ven relacionadas con el incremento de la población, también se puede analizar si indicadores o tasas de inseguridad afectan el numero de pasajeros transportados entre aeropuertos ya que están pueden llegar a disminuir el interés de viajar a zonas con altas tasas por parte de los pasajeros o decrecimiento del comercio en estas mismas.  

### Precipitación

La fuente de datos contiene información climatológica de las estaciones de precipitación ubicadas en las distintas zonas del país, la información se encuentra mensual y cuenta con variables como lo son el Departamento, Municipio, Latitud y Longitud de la ubicación del sensor, Fecha de la observación, valor observado, Nombre estación, Zona Hidrográfica, Descripción, Unidad de Medida. Esta información permitirá realizar análisis espacio temporales y mapas de calor sobre la información de vuelos y aeropuertos con la que se cuenta, además de generar tableros de control de mapas mostrando las asociaciones de las fechas de los vuelos y las precipitaciones generadas en el país, por ejemplo, se puede analizar esta información en los diferentes meses del año y encontrar patrones que no se ven a simple vista asociados a la información.      


## Análisis descriptivo de fuentes de datos seleccionadas.

Las dos fuentes de datos que utilizaremos para agregar a nuestro modelo ETL serán, la dimensión Económica y dimensión Demográfica. Los datos están desde el año 2003 hasta el 2020 en los 34 departamentos, evidentemente se utilizaran solo los años y departamentos que tenemos en el modelo ETL. Estas fuentes de datos se encuentran mensualmente y se actualizan con la misma periodicidad. 

### diccionario Dimensión Económica

|       id      | label                                             | definicion                                                                                                                                                                                                                                                                   | unidades              |
|:-------------:|---------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| departamento  | Departamento                                      | Entidad territorial                                                                                                                                                                                                                                                          |                       |
| ano           | Año                                               | Año en el cual se midió el indicador                                                                                                                                                                                                                                         |                       |
| pib           | PIB                                               | Valor monetario de todos los bienes y servicios producidos en los departamentos y la nación.                                                                                                                                                                                 | Miles de Millones COP |
| pib_cap       | PIB per cápita                                    | PIB departamental o nacional dividido en el total de población del departamento o la nación, respectivamente.                                                                                                                                                                | COP                   |
| pib_trans     | PIB - Transporte, almacenamiento y comunicaciones | Valor monetario de todos los bienes y servicios finales generados por el transporte de personas y objetos, el almacenamiento de productos y por la prestación de servicios de telecomunicaciones                                                                             | Miles de Millones COP |
| por_pib_com   | % Comercio, reparación, restaurantes y hoteles    | Porcentaje del PIB nacional o departamental generado en el sector comercio, alojamiento, servicios de comida y por concepto de reparación de vehículos del departamento o la nación, respectivamente                                                                         | %                     |
| por_pib_trans | % Transporte, almacenamiento y comunicaciones     | Porcentaje del PIB nacional o departamental generado por el transporte de personas y objetos, el almacenamiento de productos y por la prestación de servicios de telecomunicaciones del departamento o la nación, respectivamente                                            | %                     |
| coef_gini     | Coeficiente de Gini                               | Medición del grado de desigualdad de la distribución del ingreso entre los habitantes de la entidad territorial para el periodo de referencia. El coeficiente de Gini es un número entre 0 y 1, en donde 1 representa la perfecta desigualdad y 0 la igualdad en el ingreso. |                       | 

### diccionario dimensión demográfica 

|        id       | label                                                         | definicion                                                                                                                                                    | unidades           |
|:---------------:|---------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
|   departamento  | Departamento                                                  | Entidad territorial                                                                                                                                           |                    |
| ano             | Año                                                           | Año en el cual se midió el indicador                                                                                                                          |                    |
| poblacion_total | Población total                                               | Proyecciones de población construidas por el DANE tomando como base los resultados ajustados de población del Censo 2005 y la conciliación censal 1985 - 2005 |                    |
| hombres         | Población total hombres                                       | Proyección de población masculina para la entidad territorial                                                                                                 |                    |
| mujeres         | Población total mujeres                                       | Proyección de población femenina para la entidad territorial                                                                                                  |                    |
| per_secues      | Número de personas secuestradas                               | Número de personas secuestradas en la entidad territorial                                                                                                     |                    |
| per_despl       | Número de personas desplazadas                                | Número de personas desplazadas en la entidad territorial                                                                                                      |                    |
| homicidios      | Tasa de homicidios (por cada 100.000 habitantes)              | Homicidios por cada                                                                                                                                           | 100.000 habitantes |
| hurtos          | Tasa de hurtos (por cada 100.000 habitantes)                  | Hurtos anuales por cada                                                                                                                                       | 100.000 habitantes |
| violencia_intra | Tasa de violencia intrafamiliar (por cada 100.000 habitantes) | Casos reportados de violencia intrafamiliar reportados por cada                                                                                               | 100.000 habitantes |
| inv_trans       | Inversión - Transporte                                        | Inversión obligada reportada por la entidad territorial en el FUT, destinada a transporte.                                                                    | Millones COP       |

Las siguientes tablas muestran la cantidad de registros tanto para la dimensión económica como la demográfica:

| Dimensión Económica  |     |   
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 8   |

| Dimensión Demográfica |     |
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 11  |

### Descriptivos dimensión Económica 

| variable      | n   | mean              | sd                 | median  | min     | max      | range    | faltantes | Completitud       | registros_unicos |
|---------------|-----|-------------------|--------------------|---------|---------|----------|----------|-----------|-------------------|------------------|
| departamento | 612 | 17.5              | 9.81873355589055   | 17.5    | 1       | 34       | 33       | 0         | 1                 | 34               |
| ano           | 612 | 2011.5            | 5.19237133985358   | 2011.5  | 2003    | 2020     | 17       | 0         | 1                 | 18               |
| pib           | 462 | 24727.7012987013  | 74084.6565194343   | 7348    | 78      | 635471   | 635393   | 150       | 0.754901960784314 | 458              |
| pib_cap       | 455 | 9704816.63076923  | 7070130.46918354   | 7735919 | 2139892 | 44901756 | 42761864 | 157       | 0.743464052287582 | 456              |
| pib_trans     | 462 | 1543.06060606061  | 4578.65262989153   | 458.5   | 4       | 40154    | 40150    | 150       | 0.754901960784314 | 381              |
| por_pib_com   | 462 | 12.3218981601732  | 5.98322225032305   | 11.535  | 2.8     | 39.67    | 36.87    | 150       | 0.754901960784314 | 398              |
| por_pib_trans | 462 | 6.71342550865801  | 2.40812091175655   | 6.485   | 1.71    | 18.4     | 16.69    | 150       | 0.754901960784314 | 346              |
| coef_gini     | 312 | 0.511217948717949 | 0.0380360794825453 | 0.51    | 0.43    | 0.62     | 0.19     | 300       | 0.509803921568627 | 21               |

### Descriptivos dimensión Demográfica

| variable        | n   | mean             | sd               | median      | min   | max           | range         | faltantes | Completitud       | registros_unicos |
|-----------------|-----|------------------|------------------|-------------|-------|---------------|---------------|-----------|-------------------|------------------|
| departamento    | 612 | 17.5             | 9.81873355589055 | 17.5        | 1     | 34            | 33            | 0         | 1                 | 34               |
| ano             | 612 | 2011.5           | 5.19237133985358 | 2011.5      | 2003  | 2020          | 17            | 0         | 1                 | 18               |
| poblacion_total | 374 | 2835733          | 8097744.09219837 | 1022795.5   | 38328 | 50911747      | 50873419      | 238       | 0.611111111111111 | 374              |
| hombres         | 374 | 1400081.84491979 | 3995150.62877045 | 510694.5    | 19911 | 25138964      | 25119053      | 238       | 0.611111111111111 | 375              |
| mujeres         | 374 | 1435651.15508021 | 4102672.47895827 | 513279.5    | 18417 | 25772783      | 25754366      | 238       | 0.611111111111111 | 375              |
| per_secues      | 510 | 47.1843137254902 | 187.235616744835 | 8           | 0     | 2809          | 2809          | 102       | 0.833333333333333 | 116              |
| per_despl       | 510 | 17500.4509803922 | 55415.4700637076 | 4677        | 0     | 480197        | 480197        | 102       | 0.833333333333333 | 489              |
| homicidios      | 503 | 37.9179220079523 | 27.6916833142284 | 30.09       | 0     | 195.4         | 195.4         | 109       | 0.821895424836601 | 490              |
| hurtos          | 502 | 225.771133864542 | 161.919839307463 | 195.825     | 5.23  | 1114.38       | 1109.15       | 110       | 0.820261437908497 | 502              |
| violencia_intra | 503 | 70.8643469980119 | 63.9953612911189 | 50.44       | 0     | 382.51        | 382.51        | 109       | 0.821895424836601 | 490              |
| inv_trans       | 238 | 108488693153.782 | 351147006312.484 | 14202860000 | 0     | 3293135000000 | 3293135000000 | 374       | 0.388888888888889 | 229              |

## Perfilamiento de Datos

#### 0. Importar librerías


```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col
from pyspark.sql.types import IntegerType
from pyspark.sql.functions import when
from pyspark.ml.stat import Correlation
from pyspark.ml.feature import VectorAssembler
from pyspark.sql.types import StructType, StructField, IntegerType
```

#### 1. Inicias la sesión de spark


```python
spark = SparkSession.builder.appName("Perfilamiento de datos").getOrCreate()
```

#### 2. Leer y explorar los datos


```python
path = "../data/dim_economica.csv"
df = spark.read.option("encoding", "ISO-8859-1").csv(path,inferSchema =True,header=False, sep = ";")
df = df.toDF("id_economica", "departamento", "year", "pib", "pib_cap", "pib_trans", "por_pib_com","por_pib_trans","coef_gini")

df.show(5)
```

    +------------+------------+----+---+-------+---------+-----------+-------------+---------+
    |id_economica|departamento|year|pib|pib_cap|pib_trans|por_pib_com|por_pib_trans|coef_gini|
    +------------+------------+----+---+-------+---------+-----------+-------------+---------+
    |           7|    Amazonas|2009|355|4988267|       40|      19,72|        11,27|     NULL|
    |           8|    Amazonas|2010|382|5304303|       40|      19,11|        10,47|     NULL|
    |           9|    Amazonas|2011|409|5613659|       42|      19,56|        10,27|     NULL|
    |          10|    Amazonas|2012|443|6010936|       42|      19,86|         9,48|     NULL|
    |          11|    Amazonas|2013|477|6399163|       44|      20,13|         9,22|     NULL|
    +------------+------------+----+---+-------+---------+-----------+-------------+---------+
    only showing top 5 rows
    



```python
df.printSchema()
```

    root
     |-- id_economica: integer (nullable = true)
     |-- departamento: string (nullable = true)
     |-- year: integer (nullable = true)
     |-- pib: string (nullable = true)
     |-- pib_cap: string (nullable = true)
     |-- pib_trans: string (nullable = true)
     |-- por_pib_com: string (nullable = true)
     |-- por_pib_trans: string (nullable = true)
     |-- coef_gini: string (nullable = true)
    


#### 3. Transformar las columnas de PIB en FLOAT


```python
from pyspark.sql.functions import *

float_cols = ["pib", "pib_cap","pib_trans","por_pib_com", "por_pib_trans", "coef_gini"]

for columna in float_cols:
    df = df.withColumn(columna, regexp_replace(columna, ',', '.'))
    df = df.withColumn(columna,col(columna).cast("float"))
    
df.show(10)
```

    +------------+------------+----+-------+-----------+---------+-----------+-------------+---------+
    |id_economica|departamento|year|    pib|    pib_cap|pib_trans|por_pib_com|por_pib_trans|coef_gini|
    +------------+------------+----+-------+-----------+---------+-----------+-------------+---------+
    |           7|    Amazonas|2009|  355.0|  4988267.0|     40.0|      19.72|        11.27|     null|
    |           8|    Amazonas|2010|  382.0|  5304303.0|     40.0|      19.11|        10.47|     null|
    |           9|    Amazonas|2011|  409.0|  5613659.0|     42.0|      19.56|        10.27|     null|
    |          10|    Amazonas|2012|  443.0|  6010936.0|     42.0|      19.86|         9.48|     null|
    |          11|    Amazonas|2013|  477.0|  6399163.0|     44.0|      20.13|         9.22|     null|
    |          12|    Amazonas|2014|  523.0|  6937444.0|     50.0|      19.12|         9.56|     null|
    |          13|    Amazonas|2015|  563.0|  7384284.0|     57.0|      19.72|        10.12|     null|
    |          14|    Amazonas|2016|  611.0|  7926007.0|     57.0|      20.29|         9.33|     null|
    |          25|   Antioquia|2009|67432.0|1.1260151E7|   4140.0|      13.15|         6.14|     0.56|
    |          26|   Antioquia|2010|71337.0|1.1760133E7|   4297.0|       13.6|         6.02|     0.56|
    +------------+------------+----+-------+-----------+---------+-----------+-------------+---------+
    only showing top 10 rows
    


#### 4. Explorar valores vacíos


```python
import builtins
round2 = getattr(builtins, "round")

for name in df.columns:
    # Calculate NaN values
    filter_string = "{} is NULL".format(name)
    null_vals = df.filter(filter_string).count()
    
    # Calculate total registers
    total = df.count()
    
    # Percentage missing values
    perc = round2(100*null_vals/total,2)
    
    
    frase = "La columna {} tiene {} valores faltantes de {}: {}% de valores faltantes".format(name, null_vals, total, perc)
    print(frase)
```

    La columna id_economica tiene 0 valores faltantes de 272: 0.0% de valores faltantes
    La columna departamento tiene 0 valores faltantes de 272: 0.0% de valores faltantes
    La columna year tiene 0 valores faltantes de 272: 0.0% de valores faltantes
    La columna pib tiene 8 valores faltantes de 272: 2.94% de valores faltantes
    La columna pib_cap tiene 9 valores faltantes de 272: 3.31% de valores faltantes
    La columna pib_trans tiene 8 valores faltantes de 272: 2.94% de valores faltantes
    La columna por_pib_com tiene 8 valores faltantes de 272: 2.94% de valores faltantes
    La columna por_pib_trans tiene 8 valores faltantes de 272: 2.94% de valores faltantes
    La columna coef_gini tiene 80 valores faltantes de 272: 29.41% de valores faltantes


#### 5. Completar valores faltantes con la media


```python
from pyspark.sql.functions import avg, col, when
from pyspark.sql.window import Window

def fill_mean_grouped(df, numeric_col, grouped_col):
    w = Window().partitionBy(grouped_col)
    df = df.withColumn(numeric_col,when(col(numeric_col)<0,None).otherwise(col(numeric_col)))
    df = df.withColumn(numeric_col,when(col(numeric_col).isNull(),avg(col(numeric_col)).over(w)).otherwise(col(numeric_col)))
    
    return df

df = fill_mean_grouped(df, "pib", "year")
df = fill_mean_grouped(df, "pib_cap", "year")
df = fill_mean_grouped(df, "pib_trans", "year")
df = fill_mean_grouped(df, "por_pib_com", "year")
df = fill_mean_grouped(df, "por_pib_trans", "year")
df = fill_mean_grouped(df, "coef_gini", "year")
```


```python
df.show(20)
```

    +------------+------------+----+--------+-----------+---------+-----------+-------------+---------+
    |id_economica|departamento|year|     pib|    pib_cap|pib_trans|por_pib_com|por_pib_trans|coef_gini|
    +------------+------------+----+--------+-----------+---------+-----------+-------------+---------+
    |           7|    Amazonas|2009|   355.0|  4988267.0|     40.0|      19.72|        11.27|0.5109896|
    |           8|    Amazonas|2010|   382.0|  5304303.0|     40.0|      19.11|        10.47|0.5109896|
    |           9|    Amazonas|2011|   409.0|  5613659.0|     42.0|      19.56|        10.27|0.5109896|
    |          10|    Amazonas|2012|   443.0|  6010936.0|     42.0|      19.86|         9.48|0.5109896|
    |          11|    Amazonas|2013|   477.0|  6399163.0|     44.0|      20.13|         9.22|0.5109896|
    |          12|    Amazonas|2014|   523.0|  6937444.0|     50.0|      19.12|         9.56|0.5109896|
    |          13|    Amazonas|2015|   563.0|  7384284.0|     57.0|      19.72|        10.12|0.5109896|
    |          14|    Amazonas|2016|   611.0|  7926007.0|     57.0|      20.29|         9.33|0.5109896|
    |          25|   Antioquia|2009| 67432.0|1.1260151E7|   4140.0|      13.15|         6.14|     0.56|
    |          26|   Antioquia|2010| 71337.0|1.1760133E7|   4297.0|       13.6|         6.02|     0.56|
    |          27|   Antioquia|2011| 80476.0|1.3098714E7|   4508.0|      13.44|          5.6|     0.54|
    |          28|   Antioquia|2012| 86367.0|1.3881315E7|   4659.0|      13.16|         5.39|     0.53|
    |          29|   Antioquia|2013| 92613.0|  1.47005E7|   5347.0|      13.26|         5.77|     0.53|
    |          30|   Antioquia|2014|101659.0|1.5938679E7|   5858.0|      13.19|         5.76|     0.56|
    |          31|   Antioquia|2015|110194.0|1.7067672E7|   6670.0|      13.51|         6.05|     0.52|
    |          32|   Antioquia|2016|119822.0|1.8335826E7|   6832.0|      13.86|          5.7|     0.51|
    |          43|      Arauca|2009|  4895.0|2.0019876E7|    108.0|       3.41|         2.21|0.5109896|
    |          44|      Arauca|2010|  5032.0|2.0327946E7|    101.0|       3.64|         2.01|0.5109896|
    |          45|      Arauca|2011|  6007.0|2.3973436E7|    103.0|        3.4|         1.71|0.5109896|
    |          46|      Arauca|2012|  5866.0|2.3134108E7|    102.0|        3.7|         1.74|0.5109896|
    +------------+------------+----+--------+-----------+---------+-----------+-------------+---------+
    only showing top 20 rows
    


#### 5. Estadísticas descriptivas de las columnas numéricas


```python
df.toPandas().drop("id_economica", axis = 1).describe()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>year</th>
      <th>pib</th>
      <th>pib_cap</th>
      <th>pib_trans</th>
      <th>por_pib_com</th>
      <th>por_pib_trans</th>
      <th>coef_gini</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>272.000000</td>
      <td>272.000000</td>
      <td>272.00</td>
      <td>272.000000</td>
      <td>272.000000</td>
      <td>272.000000</td>
      <td>272.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2012.500000</td>
      <td>30906.699219</td>
      <td>11820710.00</td>
      <td>1863.393799</td>
      <td>12.267549</td>
      <td>6.364834</td>
      <td>0.510989</td>
    </tr>
    <tr>
      <th>std</th>
      <td>2.295511</td>
      <td>87198.179688</td>
      <td>7712695.50</td>
      <td>5280.707520</td>
      <td>6.017344</td>
      <td>2.258829</td>
      <td>0.031277</td>
    </tr>
    <tr>
      <th>min</th>
      <td>2009.000000</td>
      <td>133.000000</td>
      <td>3236482.00</td>
      <td>11.000000</td>
      <td>3.150000</td>
      <td>1.710000</td>
      <td>0.430000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2010.750000</td>
      <td>3694.250000</td>
      <td>6850729.25</td>
      <td>139.000000</td>
      <td>9.000000</td>
      <td>5.380000</td>
      <td>0.500000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2012.500000</td>
      <td>10069.500000</td>
      <td>9938392.50</td>
      <td>591.500000</td>
      <td>11.830000</td>
      <td>6.115000</td>
      <td>0.510990</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2014.250000</td>
      <td>22506.750000</td>
      <td>13183895.75</td>
      <td>1529.750000</td>
      <td>14.300000</td>
      <td>7.390000</td>
      <td>0.520000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2016.000000</td>
      <td>635471.000000</td>
      <td>44901756.00</td>
      <td>40154.000000</td>
      <td>39.669998</td>
      <td>13.980000</td>
      <td>0.620000</td>
    </tr>
  </tbody>
</table>
</div>



#### 6. Evolución de  variables numéricas por año


```python
for columna in float_cols:
    x_var = "sum({})".format(columna)
    df.groupBy("year").sum(columna).orderBy("year", ascending=True).toPandas().plot(kind='bar', x='year', y=x_var)
```


    
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_0.png)
      
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_1.png)
    
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_2.png)
     
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_3.png)
    
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_4.png)
   
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/output_17_5.png)
    



```python

```

## Modelo Multidimensional propuesto
Para esta semana se añade una nueva dimensión al modelo: la dimensión "economía". Con esta dimensión se podrán ver indicadores económicos de los departamentos durante los años comprendidos entre el 2009 y el 2016.

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/modelo.JPG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/diagrama_etl.JPG)

### Justificación
La dimensión económica se puede relacionar directamente con la tabla de hechos de vuelos o con la dimensión aeropuertos. Esto permite encontrar relaciones entre indicadores económicos y los datos de estas dos tablas, como por ejemplo, pasajeros, carga transportada o número de vuelos para el caso de la tabla de hechos y, por otro lado, ancho de pista, longitud de pista y número de aeropuertos para el caso de la dimensión aeropuertos. En anteriores análisis solo contábamos con las características físicas de los aeropuertos como forma de relacionarlos con el número de vuelos, carga y pasajeros. Con esta nueva dimensión las relaciones serían más acordes a lo que se espera encontrar.

### Crear la tabla en MS SQL Server
El script para la creación de esta nueva dimensión es el siguiente:

``` sql
CREATE TABLE dim_economica (

   id_economica INT,
   departamento VARCHAR(255),
   ano FLOAT,
   pib FLOAT,
   pib_cap FLOAT,
   pib_trans FLOAT,
   por_pib_com FLOAT,
   por_pib_trans FLOAT,
   coef_gini FLOAT,
   PRIMARY KEY (id_economica));
```

### Poblar la tabla en MS SQL server
Los datos de esta dimensión se perfilaron y cargaron en un archivo csv en el perfilamiento. Se puede consultar el proceso en el siguiente link: https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/wiki/Perfilamiento-Dimensi%C3%B3n-Econ%C3%B3mica

El script para poblar la tabla es el siguiente:

``` sql
BULK INSERT [Etapa2].[dbo].[dim_economica]
FROM 'C:\datos_perfilados_infraestructura\dimensiones\dim_economica.csv'
WITH
(
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',  --CSV field delimiter
    ROWTERMINATOR = '\n'   --Use to shift the control to next row
)
```

### Resultados
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/EJEMPLO_DIM_ECONOMICA.JPG)

Vale aclarar que la relación entre la dimensión aeropuerto y la dimensión económica no se realizó explícitamente durante la creación de esta tabla en SQL. Sin embargo, esta relación sigue presente debido a la similitud de los nombres en ambas tablas como se evidencia a continuación:
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/ejemplo_dim_economica2.JPG)

## Documentación de nuevos análisis

A continuación se puede observar imágenes de la documentación de nuevos análisis basados en la nueva dimensión creada.

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%201.PNG)

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/Requerimiento%20Analitico%202.PNG)

Ubicación del archivo en Padlet:

https://uniandes.padlet.org/miadvirtualmde/f3wmt7riahy36tcn

Basados en los análisis propuestos se pueden tomar algunas decisiones o acciones en la organización como lo son analizar el comportamiento de la infraestructura de los aeropuertos a partir de las variables macroeconomicas como lo son el PIB e índice de Gini, esta variable puede dar indicios del crecimiento y progreso de las regiones y de sus aeropuertos, además de evaluar el volumen de carga y pasajeros transportados en un rango de fecha. Lo cual es importante ya que se puede generar alertas y pronósticos a futura de aeropuertos a los cuales su infraestructura y capacidad se encuentran al máximo y generar sugerencia de crecimiento hacia el futuro.