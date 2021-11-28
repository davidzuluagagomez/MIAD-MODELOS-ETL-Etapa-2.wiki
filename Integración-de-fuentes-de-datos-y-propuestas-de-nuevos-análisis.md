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

las dos fuentes de datos que utilizaremos para agregar a nuestro modelo ETL serán, la dimensión Económica y dimensión Demográfica.

los datos están desde el año 2003 hasta el 2020 en los 34 departamentos, evidentemente se utilizaran solo los años y departamentos que tenemos en el modelo ETL. 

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

las siguientes tablas muestran la cantidad de registros tanto para la dimensión económica como la demográfica

| Dimensión Económica  |     |   
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 8   |

| Dimensión Demográfica |     |
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 11  |

### descriptivos dimensión Económica 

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

### descriptivos dimensión Demografica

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

