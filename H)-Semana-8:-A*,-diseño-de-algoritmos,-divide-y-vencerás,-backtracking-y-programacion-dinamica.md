### 27/05/2020

Se realizan los siguientes ejercicios para entender el algoritmo A*

![](https://github.com/natigb/Portafolio-de-Datos-II/blob/master/WhatsApp%20Image%202020-05-27%20at%204.47.41%20PM.jpeg)

![](https://github.com/natigb/Portafolio-de-Datos-II/blob/master/WhatsApp%20Image%202020-05-27%20at%204.43.22%20PM.jpeg)


***

# 29/05/2020

## Diseño de algoritmos

Un diseño es un plan o dibujo producido para ver las funciones de un objeto antes de ser construido. 

Antes de hacer cualquier cosa hay que planificar e interactuar con el usuarios. Hay que saber que es el propósito, planeamiento o intención que existe detrás de una acción, hecho o objeto.

### Proceso de diseño de algoritmos.

El proceso involucra varios pasos:

- Formular el problema con precisión matemática. Tener preguntas concretas y pensar el los algoritmos para resolver el problema
- Diseñar un algoritmo para el problem
- Analizar el algoritmo para verificar si es correcto y su eficiencia.

### Tecnicas de diseño de algoritmo:

- Divide y vencerás
- Backtracking
- Programación dinámica
- Algoritmos euristicos: genetic and greedy
- Algoritmos probabilisticos


***

## Divide y vencerás

Características

Se divide el problema en partes,se resuelve el problema recursivamente en cada parte y se combinan las soluciones de los subproblemas en una solución más grande.

- Cuando el problema se hace mpas pequeño que no se recurse es el caso base
- Subproblemas independientes
- Recusivo
- Eficiente
- Naturalmente paralelo
- Ejemplos: Binary search, merge sort, quick sort, strassen (multiplicar 2 matrices), Karatsuba(Multiplica 2 numeros muy grande con con números más pequeños),  backtracking.

### Backtracking (Retroceso o vuelta atrás)

[Video de ejemplo](https://www.youtube.com/watch?v=H9HDZcqKRWg)

Si uno hace algo y se topa con una luz roja no puede continuar entonces se retrocede para ir por otro camino hasta encontrar el que se quiere.

- Forma metodológica de intentar varias seuencias de decisiones hasta encontrar la que funcione.
- se pueden ver las posibles soluciones como un arobol

**Estrategia:**

- El problema consiste de estados (nodos) y acciones( caminos que llevan a estados nuevos). Cuando se esta en un nodo se pueden ver los caminos de los nodos conectados.
- Si un nodo solo lleva al fracasose devuelve al nodo padre. Se intentan otras alternativas. Si todas fallan se necesita retoceder más.

**Caracteristicas:**

- Eiminar posibilidades sistematicamente
- Encontrar algunas o todas las soluciones
- Utilizado en lenguajes como Prolog
- El backtrackin es recursivo por naturaleza.
- Ejemplos: Problema de las n reinas, the knights tour problem, mazes, coloring graph problem


## Programacion dinámica

[Video de programacion dinamica](https://www.youtube.com/watch?v=GIyToYZl4aM)

Inventado en 1950 por Richard Bellman, matemático.

Características:

- Subestructura optima: Una solucion optima para un subproblema es una solución óptima a un problema más grande.
- Se debe resolver el mismo subproblema varias veces. 
- La diferencia con la de divide y vencerás es que despues de computar una solución, se guarda y se puede reutilizar las soluciones y en divide y venceras todos los problemas son diferentes entre ellos.
- Ejemplos: Fibonacci, Fibonacci con memoisación (Arriba hacia Abajo), Fibonacci Iterativo(Abajo hacia Arriba).




