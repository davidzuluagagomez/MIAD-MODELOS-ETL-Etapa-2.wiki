
### Creación de las tablas

``` sql
CREATE TABLE  fecha(
        date VARCHAR(255) NOT NULL,
	day_of_month INT, 
        month INT,
	year INT,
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

CREATE TABLE aeropuerto (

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
        vigencia INT,
        actual INT
        PRIMARY KEY(aeropuerto_key),
        FOREIGN KEY (sigla) REFERENCES aeropuerto(sigla));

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