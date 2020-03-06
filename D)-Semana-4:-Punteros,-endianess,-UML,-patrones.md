[Repositorio](https://github.com/antgonto/datastructuresII)

# 4/03/2020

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


# 6/03/2020

**Little endian**: El byte menos significativo se guarda en la dirección mas pequeña

**Big endian**: El byte menos significativo se guarda en la dirección mas alta

![LittleBigEndian](https://tecnoticias.net/wp-content/uploads/2018/12/1545591666_964_Big-Endian-Little-Endian-Endianness-comprensi%C3%B3n-de-los-arreglos-de-bytes-en-sistemas-digitales.JPG)


## UML, patrones y calidad de software

Hacer balance de planificar y codificar. Se entiende el problema, busca como lo ha resuelto otra gente y luego se llega a su propia solución.

Un diseño debe ser capaz de crecer en funcionalidad y cantidad de usuarios.

### POO

Un objeto empaqueta atributos y métodos. El estado interno de un objeto está encapsulado (No se debería poder acceder al objeto directamente si no con interfaces), la firma del método es su nombre, parámetros y valor que retorna. El conjunto de firmas es la interfaz del objeto.

El objeto tiene una clase que es como una plantilla o molde. La clase especifica atributos e interfaces, el objeto se crea con la instanciación de una clase. Cuando se crea el objeto es cuando se le está asignando memoria.

La herencia es una nueva clase basada en una clase existente. La clase hija tiene las características de la padre. Una subclase extiende a una clase padre incluyendo datos y operaciones definidas por el padre. Un hijo puede acceder a todos los datos del padre menos a los privados. La herencia se utiliza para reutilizar código.

Una clase abstracta no puede ser instanciada solo se puede heredar de ellas. Tiene métodos concretos y definidos para aplicar el polimorfismo. Los métodos no implementados son métodos abstractos. 

La interfaz no tiene los métodos definidos solo referenciados, se utiliza para estandarizar código  o para determinar límite de carga.

La sobrecarga es una clase con métodos que tiene el mismo nombre pero diferentes parámetros.

La sobreescritura es cuando el padre y el hijo tienen la un método con el mismo nombre y parámetros pero el hijo tiene una forma diferente de implementarlo.

El polimorfismo es cuando 2 clases ejecutan la misma acción pero de forma diferente. Se utiliza asociación dinámica que permite sustituir objetos con interfaces idénticas entre ellos en tiempo de ejecución. 




