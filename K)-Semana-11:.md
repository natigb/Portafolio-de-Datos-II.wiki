# 17/06/2020

## Algoritmos de euristica
* Encuentram soluciones que estan garantizadas a estar muy cerca de la optima
* Se sacrifica la precisión por el funcionamiento
* Ejemplos: algoritmos geneticos


### Algoritmos genéticos

Se inspiran en el proceso evolutivo biologico y se basa en conceptpos como la seleccion natural, herencia genetica y mutaciones. Muchos de los principios se basna en la teoria de Darwin y lo impulsó Holland.
* Son adaptativos, se da por repeticiones.
* Representan ena explotacion inteligente de una busqueda aleatoria utilizada para resolver problemas de optimización
* No es completamente aleatorio porque hace una busqueda historica para escoger.

* Representación genetica del dominio de solucion
* Funcion fitness para evaluar el dominio de solucion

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

1-1-1-0-0-1-0-1-1-0-0--0--0--1--0--1

0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15

0 = don't choose this product
1 = choose this product

➔ Sweet Cookies
➔ Apple
➔ Integral Cookies
➔ Hamburguer
➔ Salad + Chicken
➔ Chocolat Bar
➔ Chicken and Rice
➔ Rice and Beans + Eggs

**Representación típica de soluciones:** Array de bits (Bit Vectors).




