**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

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
   PRIMARY KEY (id_economica)
   FOREIGN KEY (departamento) REFERENCES aeropuerto(departamento));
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

