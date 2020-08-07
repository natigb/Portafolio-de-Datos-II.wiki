# 29/07/2020

LZW, explicación en Excel de un ejemplo.

Quiz de LZW77 

# 31/07/2020


Examen 8 de agosto a las 3

ejericio de bases de datos, compresion,estructuras de almacenamiento y diseño de algoritmos

## Codificación Arimética

Es un algoritmo común que se utiliza en algoritmos de compresión tanto losless y lossy. Los símbolos son codificado con menos bits son los menos frecuentes. Tiene ventajas sobre otro algoritmos como Huffman.

* Convierte la cadena completa en una entrada flotante n, entre 0.0 y 0.1

* Se divide el intervalo en subintervalos en el radio de probabilidad de frecuencias de ocurrencias. Le asigna un porcentaje a los caracteres segun la frecuencia y utiliza eso para dividir las subfrecuencias.

Para calcular los límites:

* Inferior= AI+(AS-AI)*NI
* Superior= AI+(AS-AI)*NS

Donde:
* AI: Antiguo inferior
* NI: Nuevo inferior
* AS: Antiguo superior
* NS: Nuevo superior


***

## Bases de Datos

Grupo de entidades relacionadas entre si. 

Una entidad seria como una clase y tiene atributos.

* Modelo conceptual:

En un mapa conceptual las entidades se respresentan con un rectángulo los circulos son atributos y los rombos crean una relación entre 2 entidades. Si tengo 2 entidades: paciente y medicación, relaciono la cédula del paciente con el id del medicamento y ttodas las relaciones tienen una cardinalidad(cuantas veces puede estar una entidad en otra): paciente puede tener un estado, un estado puede tener N pacientes. 

Las entidades necesitan un identificador, si tengo 100 personas cada uno debe tener un id como la cédula para que sea único y específico a cada uno que es una llave primaria (atributo único que no se repite en una entidad)

![](https://lh3.googleusercontent.com/proxy/_yGQIe3LLDyqWDisyTZ6fOXoR3ySq_fPLB77G666KLstAS39rlFPKjEhQOLHllNCFJw43P-cq9Y1ao25f-5ZF5I)

* Modelo relacional: Se sabe quien referencia a quien 



Es un tipo de almacén de datos. Hay diferentes tipos:

* Centralizadas: Un solo server
* Distribuidas: Server en todas partes
* Personal: Poca info
* Comerciales: Pueden ser de cualquier tipo
* No SQL: Almacenan documentos
* Operacionales
* Relacionales: Relaciona por ejemplo personas con cursos, cursos con profesor, productos con caracteristicas etc
* En la nube: Puede ser de cualquier tipo solo estan en la nube
* Orientada a objetos: Almacena información como objetos
* Orientadas a grafos: Almacena grafos

[Mas información](https://www.tutorialspoint.com/Types-of-databases)


A una fila se le llama registro y a la columna datos (?)

[Las más populares:](https://www.keycdn.com/blog/popular-databases)
* MySQL
* Oracle
* PostgreSQL
* MongoDB
* MariaDB
* DBS

### SQL
