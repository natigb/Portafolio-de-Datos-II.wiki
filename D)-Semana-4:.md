# 4/03/2019

## Acerca de C++

Se usa include para incluir el codigo de otros archivos y namespace para incluir algunas funciones que se hicieron con  :: .

Un constructor cuando se crea un objeto de la clase se llama de inmediato,  puede ser con argumentos o sin argumentos y también un constructor para hacer copias.  

##  Punteros (Continuación)

Para poner un  valor a un puntero se utiliza & y para asignar el puntero un * entonces:

int var = 55;

int *ptr  = &var;  

cout << &var; Devuelve la dirección de memoria en la que se encuentra

cout << var; Devuelve el valor.

cout << ptr; Devuleve la dirección de memoria a la que apunta

cout << *ptr; Devuelve el valor al que apunta

cout << &ptr;  Devuelve la posición de memoria donde está guardado el puntero  

### Copy constructor

El copy se utiliza para inicializar un objeto desde otro objeto, se le pasa un valor como parámetro y se le asigna a una variable definida.

* Shallow copy: Cuando 2 punteros apuntan a la misma variable.

*  Deep coopy: Se hace una copia de  la posición de memoria, de los valores dentro. Se crrea un puntero con su propio espacio y luego se le asigna el valor. Entonces el valor queda en una nueva posición de memoria.

Si se crea un array y se crea un puntero que lo apunte, apunta al primer elemento y como las  posiciones en memoria están seguidas, dependiendo del índice sabe en donde posicionarse.

Por ejemplo:

int *vec;
vec  = (int *) malloc(sizeof(int) * 3); //Para que apunte a 3 espacios seguidos de memoria.

El tamaño de un puntero es de 2 bytes al igual que un integer.

* Para hacer un swap: *
 
void exchange(int *px, int *py)
{

int temp;

temp = *px;

*px=*py;

*py=temp;      

cout << “px: “  << px << “py: ” << py;
                     
}

Una referencia: si se declara la variable con &.

Al pasar un parámetro por valor  se pasa una copia y se puede crear otra variable, si se pasa por referencia entonces la variable original  si se ve afectada al hacer los cambios.

Para hacer peticiones al heap en C se usa malloc y free  y en C++ se utiliza new y delete.

int *ptr; Apunta al heap

ptr = malloc(sizeof(int)); Apunta a una posición de memoria

*ptr = 42; Se le agrega el valor

free(ptr); El puntero existe pero no está apuntando a nada