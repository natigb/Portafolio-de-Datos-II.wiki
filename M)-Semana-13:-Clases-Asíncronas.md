# 01/07/2020

Se realizaron 2 quices relacionados con el problema de las N-Reinas, la clase fue asíncrona.

# 03/07/2020

Clase asíncrona. Resumen de compresión de datos, el algoritmo de código de Huffman.

## Compresión de datos

La compresión de datos es un proceso utilizado con el fin de aprovechar más eficientemente el espacio de almacenamiento o para facilitar el envío de datos entre computadores. La idea fundamental de la compresión de datos es eliminar aquellos bits que no son importantes en la información. 

Existen dos tipos de compresión de datos: con pérdida de datos y sin pérdida de datos. Dependiendo de la criticalidad o naturaleza de la información se puede usar uno u otro. Por ejemplo, para texto de utilizan métodos sin pérdida, pero para imágenes, audio y video se pueden utilizar métodos con pérdida, que realizan modificaciones imperceptibles al humano. Algunos ejemplos de ellos son la compresión del MP3, para el audio que utiliza psicoacústica para eliminar sonidos innecesarios. Para imágenes se da eliminación de algunos píxeles que no afecten visiblemente a la calidad de la imagen. Para video se pueden identificar aquellas partes que se mantengan estáticas y convertirlas a imágenes.

Además de aplicar estos distintos métodos para comprimir, siempre se pueden aplicar además algoritmos especiales que permiten una comprensión aún mayor sin pérdida. Un ejemplo de estos algoritmos es el algoritmo de Huffman.

## Algoritmo de Huffman

Es un algoritmo utilizado para ahorrar memoria. La representación de caracteres se pueden codificar en binario pero para esto se necesita obtener el código prefijo que utilice el menor número de bits posibles. 
Para lograr esto lo que se hace es que cuando un caracter es utilizado con mucha frecuencia, se le asignan un conjunto de bits con longitud corta y si son poco frecuentes se le asigna una cadena con longitud más larga. Para ello se utilizan los árboles dirigidos con raíz donde los caracteres son las etiquetan de las hojas.

**¿Qué es un código prefijo?**

Es un conjunto de cadenas binarias asociadas a un conjunto de caracteres si se cumple que la cadena no constituye el comienzo de otra. Esto porque si se tiene una cadena muy larga  no se va a saber en qué parte cortar la cadena. La idea es que cada símbolo no sea la primera parte de otro para que se pueda saber siempre dónde termina. 
Por ejemplo si establezco que x=1 y y=11 y me llega una cadena 111 no voy a saber si me está llegando xy o yx.

**¿Cómo obtener un código prefijo con árboles dirigidos con raíz?**

Los hijos izquierdos de cada vértice están etiquetados con 1 y los hijos derechos con 0.
Los vértices hojas están etiquetados con caracteres.


Se aplica la codificación de Huffman para saber con cual caracter etiquetar a cada hoja y para obtener un árbol dirigido con raíz óptimo. 
1. Primero se le asigna una frecuencia a cada caracter y se ordenan de menor a mayor en una lista. 
1. Se suman los 2 valores menores y se genera otra lista que también esté ordenada (Se sigue con este paso hasta llegar a una lista con solo 2 elementos).
1. Se genera el árbol con las listas desde la última que se generó hasta la primera:
1. Se tiene un vértice raíz y 2 hojas con los 2 elementos de la última lista.
1. Se buscan en la lista anterior los valores que se sumaron y se le ponen como hijos al nodo que representa resultado de esa suma (Se realiza este paso hasta llegar a la primera lista y tener todas las frecuencias colocadas en una hoja del árbol).
1. Se le pone el caracter que corresponde a la frecuencia.

**¿Cómo se aplica el código de Huffman en la vida real?**

El código de Huffman se aplica especialmente cuando se desea comprimir o encriptar información. Por ejemplo puede ser utilizado para la compresión de imágenes, con el fin de que estas ocupen menos espacio en la memoria. También se ve utilizado en la criptografía, por ejemplo, en protección de sistemas virtuales y de almacenamiento de información.
Otra aplicación que se le da al algoritmo es con el objetivo de agilizar el transmisión de información, por ejemplo: Si se tiene un satélite que desea enviar información a la tierra en una ventaja muy cerrada de tiempo, se puede utilizar la codificación de Huffman para disminuir el tamaño del mensaje y que así este sea más rápido de enviar.

**¿Cómo se aplica el código de Huffman a la seguridad de la información?**

Mediante el código de Huffman se puede codificar y decodificar palabras. Esto es porque al aplicar el algoritmo genera un código que relaciona  cada carácter con una cadena de bits a partir de la frecuencia que se le ha asignado. Basándose en las frecuencias se puede utilizar el algoritmo para encriptar y desencriptar la información. 

**¿Qué relevancia tiene el código de Huffman para Computadores?**

Como se trabajan con controladores que tienen poca memoria, es importante encontrar algoritmos o métodos para ahorrar la mayor cantidad de recursos posibles y tener un código óptimo. El código de Huffman es uno de estos.
Ejemplos
El código Huffman n-ario: Cuando se quiere utilizar un alfabeto más amplio.
El código Huffman adaptable: Cuando se quiere calcular la probabilidad de frecuencia basándose en información anterior.
