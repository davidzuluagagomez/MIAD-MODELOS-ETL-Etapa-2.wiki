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

la cantidad de registros que tienen ambas bases es de 612 observaciones, desagregadas por departamento y año.

| Dimensión Económica  |     |   
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 8   |

| Dimensión Demográfica |     |
|:--------------------:|-----|
|        # Filas       | 612 |
|      # Columnas      | 11  |
