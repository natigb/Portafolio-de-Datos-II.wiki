# 19/02/2020
 
Se cancelaron las clases

***

# 21/02/2020

_Extra clase 1: Miércoles de semana 4_

_Para Linux Virtual Box_

_Para IDE de C: Code Blocks_

_Repaso de heap y stack._

[Data Types in C++](https://www.geeksforgeeks.org/c-data-types/)

C no es portable debido a que compila el programa a código nativo y Java tiene una máquina virtual (la maquina virtual lo convierte), Python es interpretado entonces es necesario tener Python para correrlo. Un programa en C se puede correr en cualquier máquina si tiene el mismo sistema operativo, la misma arquitectura y x64 o 32.


### Continuación del uso del heap

Cuando se utiliza el heap y se asigna un espacio de memoria pero no se libera se le llama un memory leak.
Cuando la memoria no tiene los datos continuos es una memoria fragmentada.
Si se necesitan asignar espacios continuos de memoria y no hay, se debe compactar la memoria. El SO se encarga de relocalizar los datos y compactarlo pero es una acción cara. 

- Se utiliza el heap si se necesita control y:
    - Si se necesitan grandes bloques de memoria ( arrays o estructuras largos).
    - Si se necesita mantener la variable por mucho tiempo.
    - Si necesita una estructura que crezca de manera dinámica.

- Se utiliza el stack si:
    - Se necesitan variables pequeñas de tipos conocidos.
    - Se sabe que las variables no van a crecer de forma dinámica.
    - Se necesita cierta variable solo en el tiempo que van a ser utilizadas.

Cuadro de ventajas y desventajas de ambos

**Heap:**

- Ventajas:
    1. El programador controla mejor
    1. El tamaño puede controlarse
- Desventajas:
    1. Mas trabajo
    1. Mas bugs

**Stack:**
- Ventajas:
    1. Conveniente, memoria independiente temporal
    1. Eficiente de tiempo y espacio
    1. Copias locales, menos daños  

- Desventajas:
    1. Las variables existen en un scope, tamaño limitado
    1. Comunicación restringida


## Punteros

Un puntero es una referencia a la memoria

[Punteros](http://cslibrary.stanford.edu/106/)

[Punteros2](http://cslibrary.stanford.edu/104/)

### Estructura de los punteros

1. Allocate two pointers x and y. Allocating the pointers does not allocate any pointees.

![](http://cslibrary.stanford.edu/106/1.gif)

2. Allocate a pointee and set x to point to it. Each language has its own syntax for this. What matters is that memory is dynamically allocated for one pointee, and x is set to point to that pointee.	

![](http://cslibrary.stanford.edu/106/2.gif)

3. Dereference x to store 42 in its pointee. This is a basic example of the dereference operation. Start at x, follow the arrow over to access its pointee.

![](http://cslibrary.stanford.edu/106/3.gif)	

4. Try to dereference y to store 13 in its pointee. This crashes because y does not have a pointee -- it was never assigned one.

![](http://cslibrary.stanford.edu/106/4.gif)	

5. Assign y = x; so that y points to x's pointee. Now x and y point to the same pointee -- they are "sharing".	

![](http://cslibrary.stanford.edu/106/5.gif)

6. Try to dereference y to store 13 in its pointee. This time it works, because the previous assignment gave y a pointee.

![](http://cslibrary.stanford.edu/106/6.gif)


### Hay cosas que solo con punteros

* Asignar memoria
* Liberar memoria
* Apuntar a 2 variable. En java se usaban como variables estáticas, todas las variables apuntan a la misma posición de memoria
* Un puntero guarda la posición de memoria, una referencia a un valor.

Un puntero es un tipo especial de dato. Se declara con un asterisco (int*, double*, etc) y se le debe declarar cuanta memoria se le va a asignar. El puntero necesita el mismo espacio que un entero. Para asignar un valor al puntero se utiliza "&" y para obtener el valor apuntado por el puntero se utiliza "*"

`int foo = 10;`

`int *foo_ptr = &foo;`
