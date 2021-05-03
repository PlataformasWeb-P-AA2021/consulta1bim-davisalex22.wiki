                                                                       Gestores NoSQL

Las Bases de Datos NoSQL (“Not Only SQL”) pertenecen al modelo no relacional. 
Las principales características y ventajas de este tipo son:

* SQL no es el lenguaje de consulta/modificación de datos principal, aunque sí lo soportan, de ahí el nombre No Sólo SQL.
* Los datos no tienen que almacenarse en tablas.
* Generalmente, su arquitectura es distribuida almacenándose la información en más de una máquina del sistema. Por lo tanto, los sistemas que las soportan tienen una mayor escalabilidad horizontal (a mayor número de nodos mayor rendimiento) y también mayor tolerancia ante fallos en los distintos nodos.
* Son más eficientes en el procesamiento de los datos que las BBDD relacionales, por eso son la elección para aplicaciones que hacen un uso intensivo de estos (“streaming”, etc.).
* Utilizan lo que se conoce como consistencia eventual que consiste en que los cambios realizados en los datos serán replicados a todos los nodos del sistema, lo cual aumenta el rendimiento de estos sistemas en contraposición a las propiedades ACID de las BBDD relacionales (“Atomicity, Consistency, Isolation and Durability” – Atomicidad, Consistencia/Integridad, Aislamiento y Durabilidad).


***

# ¿Quién y para qué se usa Neo4j?
<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/neo4j.png" width="400" height="200" />
</div>
Neo4j fue desarrollado por Neo Technology, una startup sueca con base en Malmö y San Francisco Bay Area en Estados Unidos. Es un software libre de Base de datos orientada a grafos, implementado en Java descrito como un motor de persistencia embebido, basado en disco, completamente transaccional y que almacena datos estructurados en grafos en lugar de en tablas.

## Empresas que trabajan con Neo4j
* Ebay: para la logística de los servicios de entrega (planificación de itinerarios).
* Airbnb: portal interno para que los empleados de la empresa puedan explorar los datos de clientes y reservas.
* IBM: análisis de impacto o recomendaciones en tiempo real en base a los datos.
* Otros usuarios: Microsoft, UBS, Walmart, NASA, etc

<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/ventajasydesventajas.PNG" width="700" height="400" />
</div>

## Arquitectura
###  **High Available Cluster:**   
Es la arquitectura que ofrece desde sus inicios Neo4j, que trata de garantizar al máximo la accesibilidad a
los datos aunque varios nodos caigan.
* Todas las instancias, tanto la principal como las
secundarias, tienen una copia completa de toda
la base de datos creada con Neo4j.
* Todas las instancias se comunican
constantemente con el resto para coordinarse y
conocer su estado (flechas verdes en la imagen).
* Las instancias secundarias se comunican con la
principal para obtener actualizaciones de los
datos (flechas azules en la imagen).
* Las lecturas se pueden hacer sobre cualquier
instancia, garantizando la accesibilidad
(disponibilidad)
<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/highcluster.PNG" width="400" height="300" />
</div>

###  **Casual Cluster:** 
Introducida por primera vez en la versión 3.1 de
Neo4j, su principal objetivo es dotar de una mayor escalabilidad a la
base de datos y una mayor eficiencia de las operaciones de lectura
mediante la deslocalización de los nodos, que pueden estar
distribuidos en diferentes espacios geográficos.

<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/casualcluster.PNG" width="400" height="300" />
</div>

* En la arquitectura Casual Cluster existen dos tipos de componentes:

**Core Servers:** su principal cometido es el de salvaguardar los datos, siguiendo el protocolo Raft (https://raft.github.io/). De esta
 forma, la escritura de datos recibida por parte de una aplicación cliente se propaga desde un Core Server al resto, y se considera
 exitosa si, al menos, la mitad más uno de los Core Servers la ha efectuado con éxito.

**Read replicas:** el cometido de estas réplicas es el de escalar la carga de trabajo de las operaciones de lectura. Contienen réplicas delos datos almacenados en los Core Servers, y pueden recibir peticiones de lectura por parte de los clientes. Cada determinadotiempo (usualmente, milisegundos), lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos.
* Otros usuarios: Microsoft, UBS, Walmart, NASA, etc
## Modelo de Datos
Neo4j es una base de datos orientada a grafos que se compone de dos elementos fundamentales:

**Nodos**, que representan entidades con un concepto de identidad único. Por ejemplo,
pueden representar personas en la base de datos.

**Relaciones**, que representan conexiones o interacciones entre los diferentes nodos. Por
ejemplo, una relación puede representar una conexión de amistad entre dos personas
representadas como nodos.

Tanto los nodos como las relaciones pueden contener propiedades, que son equivalentes a las columnas de las tablas en el modelo relacional:

Siguiendo el ejemplo anterior, un nodo que representa a una persona podría tener como propiedades el nombre de la misma o su fecha de nacimiento.
Una relación de amistad entre nodos que representan a personas podría tener como propiedades, por ejemplo, la fecha en la que comenzó dicha amistad.
Las relaciones son unidireccionales: por ejemplo, si una amistad entre dos personas es recíproca, habrán de existir dos relaciones entre los mismos nodos, una en cada sentido.

<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/modeloDatos.PNG" width="500" height="300" />
</div>

El proceso de modelado consiste en crear una estructura gráfica que exprese las preguntas que queremos hacer de nuestro dominio, por ello se debe:
1. Identificar las preguntas del dominio.
2. Identificar las entidades y las relaciones que aparecen en estas preguntas.
3. Traducirlas en expresiones Cypher.

## Lenguaje de consulta y manipulación de datos: Cypher
Cypher es el lenguaje desarrollado por Neo4j para la creación de bases de datos así como para realizar operaciones de inserción, modificado, borrado y consulta de los datos.
* Es un lenguaje declarativo, inspirado en SQL.
* Orientado a la descripción de patrones en grafos.
### Tipos de datos

<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/tipoDato.PNG" width="620" height="300" />
</div>

### Operadores

<div align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/images/operadores.PNG" width="800" height="600" />
</div>

## Conclusiones

* La herramienta Neo4j es recomendable para importar de una base de datos una cantidad limitada de registros y trabajar con ellos de manera intensiva, puesto que las limitaciones de su mantenimiento hacen necesaria la recarga completa de los datos cada vez que necesitemos trabajar con datos distintos. Sin embargo, se desaconseja el uso de neo4j como base de datos persistente debido a sus problemas de actualización y borrado y recomendando su uso de manera visualización puntuales y temporal.

* Neo4j ayuda a crear sistemas de ese tipo con velocidad, agilidad, rendimiento y todo eso sin perder flexibilidad y escalabilidad con los datos, esto debido a que utiliza grafos de propiedad para extraer valor añadido de los datos de cualquier empresa con gran rendimiento.

## Bibliografía

BBVA. (2021). Qué es Neo4j y para qué sirve una base de datos orientada a grafos. Obtenido de https://www.bbva.com/es/que-es-neo4j-y-para-que-sirve-una-base-de-datos-orientada-a-grafos/#:~:text=Neo4j%20ayuda%20a%20crear%20sistemas,%3A%20empleados%2C%20clientes%20y%20productos.

Zorrilla, M., & García, D. (2017). Gestores NoSQL – Neo4j. Obtenido de https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davisalex22/blob/main/REA/NoSQL_Tema2_Neo4j.pdf





