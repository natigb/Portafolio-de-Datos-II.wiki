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

