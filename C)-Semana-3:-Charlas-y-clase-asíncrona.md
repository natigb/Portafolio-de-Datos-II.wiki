# 26/02/2020
Presentación en el auditorio, charla de Machine Learning y Visualización de Datos.

# 28/02/2020

## Clase asíncrona

### [Void o puntero genérico](https://www.youtube.com/watch?v=77s9vqrTOwg)

Un puntero es una variable que guarda la dirección de memoria de otra variable.

_Por ejemplo creamos una variable:_

`int demo;`

_Luego hacemos el puntero que apunta a demo:_

`*ptr = &demo;`

_Si hacemos otra variable tipo int ahora va apuntar a la nueva variable_

`int var;`

`*ptr = &var;`

_Si la variable nueva fuera de tipo float no estaría permitido cambiar el puntero porque anteriormente fue definido como un int._

Es diferente con un void pointer o pointer generico, se podría hacer un puntero que apunte a uno genérico por medio de un cast para especificar el tipo de valor en el puntero genérico (int *).
 

### [Constructors](https://www.youtube.com/watch?v=a-jiPHY_gi4)

En C++ tenemos clases, las clases tienen datos y funciones. Un constructor es una parte de una función que inicializa objetos de la clase. Ejemplo:

`class demo{`

`int a,b,data;`

`public:`

`demo() // constructor` 

`{`

`a=5;`

`b=15;`

`data=25;`

`}`

`};`


### [Constructors 2](https://www.youtube.com/watch?v=zzLc7HVIRsQ)

El constructor debe tener el mismo nombre que la clase, es llamado cuando se crea un objeto, se debe crear en la parte pública y no tienen tipo de return ni son voids. 



### [Constructor copy](https://www.youtube.com/watch?v=uEz8ZLkw44o)

Un copy constructor es un constructor con parámetros utilizado para declarar e inicializar un objeto desde otro objeto de la misma clase ejemplo:

`example obj1(50);`

`example obj2(obj1);`

### [Overloading](https://www.youtube.com/watch?v=_2fTcwdemSo)

Sobrecarga de operador, de multiples funciones. Si tenemos 3 objetos de una clase, obj1, obj2 y obj3. 

Si decimos que tienen los datos de tipo int obj1=10, obj2=20 y obj3=obj1+obj2, el compilador va a tirar error porque sabe sumar números pero no objetos, se debe decir al compilador para que el + pueda no solo sumar números si no tmbién objetos, a esto se le llama sobrecarga del operador.


### [Unary operator overloading](https://www.youtube.com/watch?v=jcn70G4YhPw)

La sintaxis de una sobrecarga de operador es la siguiente:

`return type classname::operador operador_a_sobrecargar (lista de parámetros)`

`{`

`//cuerpo`

`}`

En general hay 2 tipos de operadores:

* Los operadores unitarios: Operan con un solo comando como ++ o --

* Los operadores binarios: Requiere de dos operadores como +,-,*

No todos los operadores se pueden sobrecargan, existen excepciones:

* Scope resolution operator ::
* Size Operator sizeof()
* Conditional Operator ?:
* Class member access operator with .operator and .*operator


### [Binary operator overloading](https://www.youtube.com/watch?v=7QVvV-dkyvE)

Se utilizan cuando por ejemplo se quieren multiplicar 2 objetos.

### [Shallow and deep copy](https://www.youtube.com/watch?v=C_nLA3hfw8E)

Se utiliza cuando se le quiere asignar el valor de un objeto a otro objeto de la misma clase. Se hace un constructor de copia



### [Paso por valor y por referencia](https://www.youtube.com/watch?v=ErMKBh1pobg)

### [Arrays](https://www.youtube.com/watch?v=IxFChpxFztg)

### [Void o puntero genérico](https://www.youtube.com/watch?v=77s9vqrTOwg)

### [Comentarios](https://www.youtube.com/watch?v=adwZupCx0Gg)

### [Clases y objetos 1](https://www.youtube.com/watch?v=WHj_PlkB9gk)

### [Clases y objetos 2](https://www.youtube.com/watch?v=4drAhgFroKc)

### [Clases y objetos 3](https://www.youtube.com/watch?v=L0TfYL9l868)

### [Clases y objetos 4](https://www.youtube.com/watch?v=Q6AGkTA-mrA)

### [Clases y objetos 5](https://www.youtube.com/watch?v=3hn4yleAokw)