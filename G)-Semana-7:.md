# 20/05/2020

## Algoritmos de búsqueda

### Búsqueda secuencial

Se busca recorriendo una lista, array o vector hasta encontrar el elemento. Tiene una complejidad de O(n).

### Búsqueda binaria

Encuentra un número en un array ordenado. Se inicia la búsqueda en el centro del array y si es el valor que se busca retorna el índice y si no es se busca en la mitad del array dependiendo si es menor en la mitad izquierda o mayor en la ,mitad derecha. Tiene una complejidad O(log(N))

### Búsqueda por interpolación

Trata de calcular donde está el número, como buscar a un persona en un directorio telefónico. El array debe estar ordenado. Para determinar el centro: middle = low +((number-array[low])*(high- low))/(array[high]-array[low]) y luego el low=middle anterior


### Hashing

Mapea grandes conjuntos de datos a conjuntos más pequeños, es un método rápido y permite asignar un índice a un valor.

Es directo porque se aplica una fórmula al valor que le va a dar directamente el índice. Ese indice puede tener dentro una lista o un valor.

Puede mapear varias keys al mismo índice, cada slot en la tabla de hash tiene un conjunto de datos y es llamado un bucket.

La función de hashing tranforma las llaves en indices, la funcion basica de hash es una función de identidad y la funcion ideal es biyectiva o injectiva.
![](https://www.freecodecamp.org/news/content/images/2020/03/Hash_function_long.png)

* Modular arimética: Usar un número primo como divisor
* Mid-Square method: Utilizar el cuadrado de un valor, tomar r digitos del resultado y siempre va a estar 0 y (2^r)-1
* Truncaion method: Ignora parte de la lave y usa el resto como índice.
* Folding method: Divide la llave en partes y las combina con un operador arimetico y uriliza el resultado como índice.
