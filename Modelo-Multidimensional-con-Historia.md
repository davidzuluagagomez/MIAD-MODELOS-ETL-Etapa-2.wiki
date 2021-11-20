**Estudiante:** Juan Sebastian Delgado-**Código:** 201920046  
**Estudiante:** Cristian Jiovani Herrera Almanza-**Código:** 202121440  
**Estudiante:** Ricardo Andrés Ibarra Bolívar-**Código:** 202120931  
**Estudiante:** Jornay David Zuluaga Gomez-**Código:** 202120970  

## Modelo Multidimensional propuesto
Para esta semana se cuentan con los datos actualizados de infraestructura visible. Con esto nuevos datos y con los objetivos de la semana, sobre añadirle historia al proceso, se formuló el siguiente modelo multidimensional:

![png](https://github.com/davidzuluagagomez/MIAD-MODELOS-ETL-Etapa-2/blob/main/images/historia/modelo_multidimensional_historia.JPG)

### Justificación
La dimensión aeropuerto es susceptible a cambios en el tiempo debido a remodelaciones, cambios en infraestructura, regulaciones, etc. Esta es la principal razón por la cual se encontraron datos repetidos durante el perfilamiento de datos de esta dimensión. Para manejar este problema durante entregas anteriores, se tomó el registro con datos más recientes en cuanto a construcción. Para esta entrega se relacionará una nueva dimensión llamada **AeropuertoHistoria** la cual permite, para un mismo aeropuerto, explorar las diferencias a lo largo del tiempo si estas existen. De esta manera, la tabla de hechos no cambia mucho, sin embargo, para los analistas será posible explorar con mayor detalle los aeropuertos.

### Creación de tablas
