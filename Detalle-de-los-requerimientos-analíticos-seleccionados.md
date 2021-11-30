**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Mockups asociados a los análisis propuestos
<br>
Para la propuesta de tablero de control se propone definir 2 secciones, la primera contiene datos propios de la infraestructura de vuelos y aeropuertos, donde se relacionan graficos de diferentes KPIs que describen el comportamiento del flujo de pasajeros y cargas a través del tiempo en los distintos lugares geográficos. Para Esto se hará uso de gráficos de barras, de lineas y un mapa con el cual el usuario podrá rápidamente relacionar los datos geograficamente e identificar los lugares con mayor tráfico aéreo.
<br>

![mockup 1](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/mockup1.jpg)
<br>

La segunda parte tiene contemplado relacionar este comportamiento con indicadores económicos de cada región geográfica con el fin de identificar las posibles relaciones que existan entre estos y la cantidad los vuelos, por medio de graficos de barras, de lineas y una tabla comparativa.
<br>

![mockup 2](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/mockup2.jpg)

## Justificación de la nueva dimensión en el tablero de control
Como se justificó en [Perfilamiento dimensión económica](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/wiki/Modelo-Multidimensional-con-Nueva-Fuente), la dimensión económica permitirá relacionar datos económicos de los departamentos con la tabla de hechos y la tabla de aeropuertos. En anteriores análisis solo contábamos con las características físicas de los aeropuertos como forma de relacionarlos con el número de vuelos, carga y pasajeros. Con esta nueva dimensión las relaciones serían más acordes a lo que se espera encontrar.

## Presentación de la nueva sección del tablero de control
La siguiente imagen muestra la nueva pestaña del tablero de control construido en Power BI en la cual se incluye la dimensión economíca: 
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/tablero_nueva_fuente.JPG)

### PIB por Año
En la primera columna de gráficas, se puede analizar la evolución del PIB durante los años comprendidos en la dimensión. La primera gráfica muestra una tendencia creciente.
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/pib_year.JPG)
La segunda gráfica muestra el PIB generado por el sector transporte durante el mismo período de tiempo. También muestra una tendencia creciente. La última gráfica muestra el porcentaje promedio (por departamento) que representa el sector transporte en el PIB total cada año.

### PIB por Departamento
Esta segunda columna de gráficas muestra la misma información de la primera, pero, esta vez con el aporte individual de cada departamento en el total del PIB
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/pib_departamento.JPG)

### PIB y tabla de hechos
La tercera columna de gráficas relaciona el PIB año a año con indicadores extraídos de la tabla de hechos: número de vuelos, número de pasajeros y carga transportada. Se observa una estrecha relación entre estos indicadores y el PIB.
![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/nuevas_fuentes/pib_vs.JPG)