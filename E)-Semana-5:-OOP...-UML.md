Semana 5) OOP...
# 11/03/2020
## Continuación de OOP.
Además de la herencia hay otra forma de reutilizar un objeto. Con la composición se pueden reutilizar
funcionalidad al ensamblar objetos utilizando otros.

El acoplamiento es el grado de dependencia entre 2 módulos, métodos o clases. Puede ser in directo A
con B y B con C por lo tanto A con C y el directo , no hay nada en medio. Los sistemas con un buen
diseño deberian tener bajo acoplamiento y alta cohesión que es el grado por el que los elementos de un
módulo/clase estan juntos (tener muchos métodos en la misma clase , tienen cosas en común y tienen
tareas específicas en la misma clase). Pero hay que tener balance porque puede que por querer que haya
cohesión no se va a poder reutilizar el código.

TUTOR: DARIO M: 7:30-9:20 Y K: 1:00-3:00

Telegram: @dario1227

Número: 89696267

K-207


## UML (Unified Modeling Language)

UML es una notación formal para ingenieros en computadores. Debe ser entendido por cualquier otro.

Habían varias tecnologías y se combinaron para crear UML, sobresalieron:
* Booch
* OOSE
* OMT

**¿Porque es necesario modelar?**

Un modelo es una simplificación de la realidad (abstracción) y nos sirve
para:

* Comunicar la estructura y el co mportamiento del sistema.
* Visualizar y controlar la arquitectura del sistema.
* Entender el sistema que estamos construyendo.
* Manejar riesgos.


***


# 13/03/2020

SE HACE EL QUIZ 1

UML se compone de 3 modelos:

* Modelo funcional
* Modelo de objetos
* Modelo dinámico

Cada modelo esta compuesto por un conjunto de diagramas.

### Modelo funcional: 

Tiene el diagrama de casos de uso que:

* Captura el comportamiento de un sistema, subsistemas, clase o componetnte a como se ve para un usuario externo.

* Parte el sistema en transacciones significativas para el usuario

* Un caso de uso es una unidad de funcionalidad expresada en términos de intercambio de mensajes entre el sistema y los usuarios

![](https://www.uml-diagrams.org/examples/use-case-example-online-shopping.png)

Tiene el nombre de la operación en general (ej. Online shopping), el actor (ej. web costumer), el caso de uso (el circulo) con su nombre de caso de uso , los actores, La comunicación entre caso y actor (las lineas).

Se puede hacer una especificación de casos de uso.

Relaciones:

* Asociación: Comunicación entre un actor y un caso de uso en el que participa __________
* Extensión: La inseerción de comportamientos adicionales en un caso de uso base de la que no se conoce -----> << extend >>
* Incluir: La inserción de un comportamiento adicional en un caso base base que la describe explicitamente. -------> << include >>
* Generalización: La herencia __________|>

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Uml_classes_en.svg/300px-Uml_classes_en.svg.png)







