**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Modelo Multidimensional propuesto
Para esta semana se cuentan con los datos actualizados de infraestructura visible. Con esto nuevos datos y con los objetivos de la semana, sobre añadirle historia al proceso, se formuló el siguiente modelo multidimensional:

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/historia/modelo_multidimensional_historia.JPG)

### Justificación
La dimensión aeropuerto es susceptible a cambios en el tiempo debido a remodelaciones, cambios en infraestructura, regulaciones, etc. Esta es la principal razón por la cual se encontraron datos repetidos durante el perfilamiento de datos de esta dimensión. Para manejar este problema durante entregas anteriores, se tomó el registro con datos más recientes en cuanto a construcción. Para esta entrega se relacionará una nueva dimensión llamada **AeropuertoHistoria** la cual permite, para un mismo aeropuerto, explorar las diferencias a lo largo del tiempo si estas existen. De esta manera, la tabla de hechos no cambia mucho, sin embargo, para los analistas será posible explorar con mayor detalle los aeropuertos.

### Scripts de creación de tablas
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