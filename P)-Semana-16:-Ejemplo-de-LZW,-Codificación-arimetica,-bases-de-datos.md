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

* La de Jose: Nuevo Valor = NI+(NS-NI)*VO 

Donde:
* AI: Antiguo inferior
* NI: Nuevo inferior
* AS: Antiguo superior
* NS: Nuevo superior
* VO: Valor Original


***

## Bases de Datos

Grupo de entidades relacionadas entre si. 

Una entidad seria como una clase y tiene atributos.

* Modelo conceptual:

En un mapa conceptual las entidades se respresentan con un rectángulo los circulos son atributos y los rombos crean una relación entre 2 entidades. Si tengo 2 entidades: paciente y medicación, relaciono la cédula del paciente con el id del medicamento y ttodas las relaciones tienen una cardinalidad(cuantas veces puede estar una entidad en otra): paciente puede tener un estado, un estado puede tener N pacientes. 

Las entidades necesitan un identificador, si tengo 100 personas cada uno debe tener un id como la cédula para que sea único y específico a cada uno que es una llave primaria (atributo único que no se repite en una entidad)

![](https://lh3.googleusercontent.com/proxy/_yGQIe3LLDyqWDisyTZ6fOXoR3ySq_fPLB77G666KLstAS39rlFPKjEhQOLHllNCFJw43P-cq9Y1ao25f-5ZF5I)

* Modelo relacional: Se sabe quien referencia a quien 

Las entidades son tablas, las columnas son los atributos y las filas son los pacientes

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

### SQL Server

El serever se crea solo. Comandos: 

CREATE DATABASE "nombre": crear la base de datos

Para crear las tablas (entidaddes):

CREATE TABLE PACIENTE{

    Cedula INT NOT NULL,

    Nombre VARCHAR(15) NOT NULL,

    Edad INT NOT NULL,

    Region INT NOT NULL,

    PRIMARY KEY (Cedula) // Si se ponen 2 primary keys entonces cada dato se puede repetir pero ambos no

};

CREATE TABLE REGION{

    Id INT NOT NULL IDENTITY(1,1), //identity es para que crezca de uno en uno cada vez que se agrega otra region
   
    Pais VARCHAR(30) NOT NULL,

    Estado VARCHAR(30) NOT NULL,

    PRIMARY KEY (Id)

};

A la par de Execute se debe seleccionar la base de datos en la que se está trabajando


**Luego de crear las tablas se deben meter os datos Population.sql:**

INSERT INTO REGION (Pais, Estado)

VALUES

("Estados Unidos", "New York"),

("Mexico", "DF"),

("Rumania", "Bucarest");

INSERT INTO PACIENTE (Cedula, Nombre, Edad, Region)

VALUES

(1234, "Nom Breuno", 15, 3),

(1264, "Nom Bredos", 30, 2),

(3264, "Nom Bretres", 40, 1);

Ahora hace falta las referencias ALTERTABLE.sql:

ALTER TABLE PACIENTE // Tengo la tabla paciente

ADD CONSTRAINT PACIENTE_REGION_FK FOREIGN KEY(Region) //La restriccion es que cuando se inserta algo en paciente, debe existir en la tabla REGION.

REFERENCES REGION(Id); //El atributo region hace referencia a el atributo id en la tabla region


**Después se deben agregar funciones STOREPROCEDURES:**



CREATE PROCEDURE GetMedicaciones(@idPaciente INT)

AS

SELECT Id, Nombre, CasaFarmaceutica, Paciente //Con * selecciona todo, este selecciona todos estas caracteristicas de

FROM MEDICACION //esta tabla

WHERE Paciente - @idPaciente //Compara el atributo paciente de la tabla con el id que se puso y lo muestra

exec GetMedicaciones 68548954

GO


SELECT COUNT(PACIENTE.Estado) as RESULT FROM PACIENTE WHERE PACIENTE.Estado=2 //Para ver cuantas personas tienen ese estado, SUM los suma

GO

* SELECT COUNT(Cedula) AS TOTAL FROM Paciente //Cuenta la cantidad de cedulas en paciente (AS TOTAL es el nombre de la coluna)

* SELECT SUM(Cedula) AS TOTAL FROM Paciente //Suma todas la cédulas de paciente

* SELECT COUNT(Cedula) AS TOTAL FROM Paciente

   WHERE Edad < 35 // Retorna todos los pacientes mayores a 35

