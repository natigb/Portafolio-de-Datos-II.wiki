# 6/5/2020

Repaso

# 8/5/2020

Repaso de UML

Generalización: Permite reemplazar el comportamiento del caso base. Es una relación más teórica

***

## Modelo de objetos:

Incluye los diagramas de clase. Se conoce también como de vista estática (por las clases). Captura la estructura de los objetos, incluye las estructuras de datos y las operaciones.

No contiene información de comportamiento dinámico.

Se representa como un cuadro con: nombre de la clase, atributos (series:String) y los métodos. Se utiliza la asociación, dependencia, generalización (herencia), realización (implementación de interfaces) y uso (x clase usa elemento de y clase).

Relaciones:

* Asociación:

**Ejemplo en presentación**

Existe la agregación (el objeto de sostiene solo) y la composición (el objeto depende del contenedor)

* Generalización:

Es la herencia, de una clase padre se derivan clases hijas.

**Ejemplo en presentación**

* Realización:

Cuando se implementa una interfaz. Por ejemplo una clase menú cuando se escoge algo implementa interfacesde que se va a hacer.

**Ejemplo en presentación**

* Diagrama de componentes:

**Ejemplo**

Por ejemplo un componente orden realiza toda las operaciones de ordenar, uno de entrega todo lo relacionado con entregas, etc.

* Diagrama deployment

See tienen los componentes, la interfaz del usuario y el enlace de comunicación. El diagrama de despliegue es poner físicamente donde van a estar los componentes(en el cliente o el servidor, etc)

***

## Modelo dinámico

Se define el diagrama de secuencias que incluye objetos y métodos.

**Ejemplo**


***

***

## PATRONES DE DISEÑO

Un patrón es una regularidad discernible en el mundo o en un diseño. Es una solución probada.

Expertos reutilizan soluciones que han funcionado en el pasado y basan diseños nuevos en experiencia pasada.

Cada patrón tiene los siguientes elementos:

- Nombre: nombre del patrón
- Problema: cuando se puede aplicar
- Solución: elementos que conforman el patron
- Consecuencias: que puede pasar cuando se aplican en diferentes escenarios


Se clasifican por su:

- Propósito: que hace el patron
- Alcance: si se aplica a clase o objetos

Categorías: **cuadro de la presentación**

- Patrones de creación:Se enfocan en encapsular. 
    - Builder: 

- Patrones estructurales: Se relacionan con la composición de clases y objetos.
    - Facade: 
    - Adapter:

- Patrones de comportamiento
    - Observer:

