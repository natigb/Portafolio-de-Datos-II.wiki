# 17/06/2020

## Algoritmos de euristica
* Encuentram soluciones que estan garantizadas a estar muy cerca de la optima
* Se sacrifica la precisión por el funcionamiento
* Tambien llamados algoritmos de apriximación
* Ejemplos: algoritmos geneticos


### Algoritmos genéticos

Se inspiran en el proceso evolutivo biologico y se basa en conceptos como la seleccion natural, herencia genetica y mutaciones. Muchos de los principios se basna en la teoria de Darwin y lo impulsó John Henry Holland.

* Son algoritmos de euristica adaptativos basados en seleccion natural y genética, se da por repeticiones.
* Representan ena explotacion inteligente de una busqueda aleatoria utilizada para resolver problemas de optimización
* No es completamente aleatorio porque hace una busqueda historica para escoger.
* Utiliza técnicas inspiradas en el proceso evolutivo como herencia, mutacion, selección y recombnación.
* Representación genetica del dominio de solucion
* Funcion fitness para evaluar el dominio de solucion

Algunos conceptos:
1. Celda: Contiene cromosomas
2. Cromosomas: Conjunto de genes
3. Genotipo: Mezcla genetica
4. Fenotipo: La manifestacion visible de esa combinacion
5. Reproducción: Cobinar genes padres
6. Mutación: Cambios durante la reproduccion.
7. Individuo: Cualquier posible solucion
8. Fitness: Funcion utilizada para seleccionar al mejor individuo. Cuantas veces se puede reproducir antes de morir
9. Población: Grupo de individuos
10. Espacio de busqueda: Todas las posibles soluciones de un problema
11. Genoma: Coleccion de cromosomas para un individuo

![](https://freecontent.manning.com/wp-content/uploads/evolutionary-algorithms_03.png)

![](https://miro.medium.com/max/1112/1*vIrsxg12DSltpdWoO561yA.png)

Problema de la mochila con algoritmos geneticos:

Para seleccionar los padres:

- Roulete Wheel: Mas fitness más espacio en la ruleta.

Representación de soluciones:

-> Bit Vectors:
* Tipo especializado para trabajar con bit arrays(valores booleanos)
* No hay desperdicio de espacio
* Se trabaja con bytes para respresentar un bit array
* Guardan espacio cuando se van a tranferir datos en la red. Uso eficiente de recursos.
* Utilizaddo para compresión y ncriptación.

-> Fitness
* Se define sobre la representación genética
* Mide la calidad de una solución
* Define cuales soluciones tienen más probabilidad de sobrevivir y reproducirse
 

# 19/06/2020
Problema de las reinas

[N Queen Problem](https://www.geeksforgeeks.org/n-queen-problem-backtracking-3/)


