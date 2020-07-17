# 15/07/2020

## Algoritmos de Compresión

Señales digitales: Son muestras continuas, no es el espectro completo.
Señales analógicas: Señales continuas que trabaja con fenomenos naturales.

La compresion lo que hace es reducir el tamaño de un archivo ya sea eliminando información relevante o eliminndo información

Tipos de compresión:

* Lossless
* Losy 

**Arimethic Coding:**Se utiliza en los algoritmos para codificar el mensaje en un solo número. Los mas frcuentes con menos bits.

### Lossy Compression

Elimina bits identificando información innecesaria y la elimina. Se pierden detalles.

Se pierde algo de información del la secuencia original. Esto quiere decir que la original no se puede volver a generar desde la comprimida.
Utiliza metodos de codificacion que util8izan aproximaciones inexactas parta representasr el contenidos. La tecnologia bien diseñada reduce el tamaño significativamente y los datos perdidos casi  no se notan.

Es común para comprimir datos de multimedia (audio, vide e imagnes) especialmente para servicios de streaming.

### Losless

Reduce bits identificacndo y eliminando datos redundantes. No hay pérdidas de información.
Permite que los  datos sean reconstruidos perfectamente.

Ejemplos: Huffman, LZ77, LZ78 y LZW.



## Huffman Code

La idea es asignar codigos binarios lo más cortos posibles a los simbolos que ocurren con más frecuencia.


***


# 17/07/2020

abfabcaecedba <- Al comprimir con Huffman

- a = 11
- b = 01
- c = 101
- d = 1000
- e = 00
- f = 1001

Explicacion del proyecto III

