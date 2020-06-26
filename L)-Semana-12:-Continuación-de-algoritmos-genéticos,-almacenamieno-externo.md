# 26/06/2020

## Continuacion de algoritmos genéticos:

Se crea un algoritmo genetico que diga cuantas capas debe tener la red neuronal y despues se entrena la red y se analiza si es funcional y si no se busca otra solución. Se utlizan para muchascosas por ejemplo:
- Analizar imágenes
- Crear programas con programción genética que mezclan instrucciones del programa y geera un programa funcional.

No es completamente aleatorio porque se ejecuta, se mide el fitness y de ahí se escogen otras cosas

Estrategia:

Descripción general:


## Algoritmos Greedy

Es ir construyendo una solucion en pequeos pasos escogiendo que se va a hacer en cada paso, es ávaro es decir lo mejor que puedo obtener en ese momento no a largo plazo con esperanza que esa solución llegue a la optima. 
- A veces no da la optima
- Depende de la funcion de la euristica
- Es rápido

Estrategia:
- Se tiene un conjunto candidato para crear la solucion
- Una fiuncios de selection
- Una de feasibility
- Una funcion objetiva

- Un ejemplo es Dijkstra que busca la mejor opción en el punto en que se encuentra, compara en función de los vecinos.
- Encontrar la suma más larga, encuentra la inmediata no la mejor solución necesariamente.

## Algoritmos probabilisticos

- Utilizan números aleaorios para decidir cual es el siguiente pas
- Requiere muchos recursos encontrar la solución optima
- Aun con la misma entrada el comportamiento puede variar por se aleatorio

### Probabilistico vs deterministic

- En un deterministico (Como las máquinas de estado) siempre con la misma entrada se encuentra la misma en el probabilistico no pero este puede encontrar varias soluciones. Aun siendo deterministico no significa que la solución sea correcta o segura porque el hardware puede fallar.

Categorias

1. Las Vegas:
    - Producen resultados correctos o optimos
    - Si no la encuentran reportan fallos
1. Monte Carlo
    - Produce el resultado optimo o correcto con probabilidad
    - Retorna una respuesta incorrecta si no la encuentra

Ejemplos:
- Hashing
- Sorting
- Searching
- Load Balancing
- Minimum spanning trees
- Shortest path

# Web Development

La diferencia entre una pag web y una aplicacion web es que la pag muestra informacion y en la aplicacion se puede hacer cosas, hace procesamiento, tienen bases de datos.

Algunos componentes de una aplicacion web:
- Base de datos
- Comunicacion (cliente-servidor, distribuida(no hay servidor))
- Interfaz


Esamos acostumbrados a solicitar datos, recibe respuestas, se presentan datos que son conexiones sincronas

La forma asincrona se pueden enviar varias solicitudes sin interferir

![](https://eloquentjavascript.net/img/control-io.svg)

**Ajax:** Se pueden hacer solicitudes asíncronas al servidor sin interferir con el comportamiento de la página.

**Web frameworks:** Una abstraccion en la que un software propocrciona una fundación o base que se puede cambiar. Ej: Django (Python), Express (nodeJS, Angular(JS), Ionic (Para apps móviles)

**Toolkits:** Son un conjunto de herramientas de softwere o una biblioteca o colección de bibliotecas para llevar a cabo determinadas tareas o para un proposito particular.

**Web Server:** Un servidor donde se puede alojar páginas, contenido web como html, xml, css y lo muestra con http. Paginas estáticas

**Web application server:** Tiene la capacidad de ejecutar codigo en diferentes lenguajes y despliega los resultados de forma web. Contenido dinámico.

- Una página web es un documento apto para vista www y un web browser
- La pagina se escribe en HTML,XML,JS para que se pueda renderizar al usr
- Se habla de paginas estáticas que no cambia a no ser que se edite 
- Las páginas dinamica cambia el contenido segun la lógica. Se genera desde el server.


- Una aplicacion web es software que se puede correr en un web browsre
- Se compone de capas:
    - UI Layer
    - Logic Layer
    - Data Layer
- Se necesitan componentes:
    - Browser
    - DB Server
    - Aplicacion de servidor como Tomcat

**Web 1.0** paginas completas en el server se envian al browser

**Web 2.0** da mas poder al browser, mayor funcionalidad de lado del cliente, usa Javascript, UI mas interactivo.


# 26/06/2020

## Estructuras de almacenamiento externo

Aunque nosotros trabajemos con estructuras pequeñas, cuando hay estructuras que manejan millones de datos es importante tomar en cuenta el almacenamiento. Si la estructura de datos como tal incluye los archivos y hay muchos archivos la memoria no la puede contener, de ahí surgen estructuras que puedan almacenar en un disco externo.

Los disposi de almacenamiento de las compu tipicamente tienen memoria principal y secundario (disco duro, SSD...). La diferencia entre ambos f

Hard Disk Drive
- Hard Disk, Hard Drive o HDD
- No es volatil
- Almacena datos en platos rigidos de superficie magnética que rotan rapidamente.
- HDD esta sellado en una unidad que contiene unn numero de discos en una pila
- Los headers de escritura y lectura se posicionan encima y bajo cada disco o plato.
- Es mejor comprar discos de estado solido porue los HDD se dañan muy facilmente por picos de voltaje y por golpes.
- Se les llama de acceso directo, se busca primero el plato, luego la pista y los de estado solido son de acceso aleatorio
- Los platos son circulares montados encima de otro y hay una aguja en cada plato
- Estan hechos de aluminio cubiertos de una placa de cobalto
- Cada plato tiene pistas y cada pista se divide en sectores que están agrupados en clusters.
- Entre cada sector hay una división
- La pista externa es la 0
- Tienen cabezas de lectura y escritura que convierten impulsos en bits
- El plato tiene mas de 200 pistas en cada lado
- El disco tiene 200 cilindros.
- Cada sector tiene un almacienamiento fijo.
- Para acceder informacion
    - localizar disco
    - Pista
    -  
- Tiempo de acceso= tiempo posicionamiento+ activacion de los heads+ delay de rotacion+ 

![](https://www.tldp.org/LDP/sag/html/hd-schematic.png)

- Tipos:
    - ATA : SATA fue una mejora (Serial- ATA), PATA está obsoleto(Parallel-ATA)
    - IDE: Integrated Device Electronics, prcticamente obsoletos
    - SCSI (Small Computer System Interface: Conectar l compu a un dispositivo, eran muy caros pero están en desuso.

- Disk Arrays:
    - Data Striping: 
    - Mirroring: Replica lo de un disco a otro HDD en tiempo real para asegurinad la disponibilidad continua
    - Farity Bit/ Check Bit: Para checkear la información. Paridad par o paridad impar
    - RAID 0: Redundancia a nivel de software no de hardware, no hay paridad, no mirroring.
    - RAID 1: Si hay mirroring, no hay pridad, no striping, los datos de escriben en 2 discos
    - RA}ID 2: No es utilizado en practica, bit level striping, discos giran sincronizados
    - RAID 3: Mas robustos, el giro de los discso sincronizzado. paridad
    - Raid 4: Equivalente al 5 pero los bits de paridad se guardan en un solo drive, los archivos se distribuyen entre los drives y cada uno opera de forma independiente, I/O de forma paralela.
    - RAID 5: Block level striping, distribu de paridad, se utilixan idealmente 5 dicos y se borra la info de 3 la info queda en 2 discos. Con 2 puede operar pero no es tan bueno. Lee rapido y escribe lento. Lo ideal es que todos los RAIDS sean del mismo tamaño, esntre mas mas eficiente.
    - RAID 6:
    - RAID 10: 4 discos, excelente redundancia y desempeño, mejor opcion para aplicaciones de mision critica. 

### File Systems
 Es un elemento central de la computadora, el SO provee una abstracción: Archivos

Los archivos son unidades logicas de informacion creadas por procesos

La informacion se almacena de forma persistente y el SO tiene un sistema manejdorde archivos.

Hay diferentes tipos, los más utilizados:
- Ext2, Ext3(Linux)
- NFTS (Windows)

REquerimientos del sistema d archivos:
- Persistente
- Rapido
- Tamaño
- Compartir
- Proteccion
- Facil acceso
- Acceso aleatorio, que se pueda accedr a cualquiera

Terminologia:
- Disco: almacenamiento permanente
- Bloques o sectores: La unidad mas pequeña que se puede escribir en un disco. El bloque FS ....
- Particiones: Conjunto de bloques
- Volumen: Coleccion de bloques
- Superbloque

El disco duro se divide en bloques que se alojan en pistas.

Un archivo es un mecanisco de abstraccion, 
- Secuencia de bytes.
- Arbol de registros. 

Tipos de archivos:
- Regulares
- Directorios
- De caracter especial (de sistema o de drivers)
- Bloques de archivo
- Los archivos binarios (.exe)
- Archivos de archivo (bibliotecas)

Se pueden acceder de forma secuencial: Va leyendo byte por byte

.

.

.

Alocacion contigua: Todos los bloques de un archivo están a la par

Alocacion de listas enlazadas: Mantiene los archivos en una lista enlazada de bloques.

i- Nodes: usan 15 punteros, 12 para los bloques de datos y 13th ara los bloques indirecto el 14 ... La ventaja es que los i nodos estan en memoria cuando esta el archivo abierto

Importante:
- Hotspare
- Rebuild drive
- Raid Controler
- Softwere Drive
- Hardare Drive




