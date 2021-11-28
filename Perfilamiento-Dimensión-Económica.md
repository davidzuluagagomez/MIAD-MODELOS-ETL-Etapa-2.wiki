**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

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

