
# 14/02/2019

### Esquemas de administración de memoria:

* No administrar la memoria el todo
* Un bucket donde se meten todos los procesos

###  Jerarquía de memoria (De caro a baratos)

* Registros: Rápidos pero limitado
* Caché: Espacio limitado
* Disco magnético: CD-ROM, CD-RW DVD-RW DVD-RAM
* Cintas Magnéticas: No se usan sol en centros mas antiguos, normalmente se utilizan discos duros

CPU: Ejecuta instrucciones almacenadas en el registro. Los registros no tienen datos solo instrucciones. Si no encuentra la instrucción se va a la caché (falla de memoria caché) y si no la encuentra se va a la principal (RAM) y si no lo va a leer del disco duro.

### Administradores de memoria:

El primer modelo no permitía varios programas a la vez. Había riesgo de que el usuario podía borrar el SO. No hay separación de la memoria física. No hay abstracción. Para multiprogramación se utiliza la relocación estática (Asignar un espacio de memoria físico a los programas, tiene la desventaja que no se le permite crecer).

Mainframe eran computadores que funcionaban con SO propietarios, eran muy caros pero de poca capacidad.

Driver: Programa de bajo nivel que controla un dispositivo o una tarjeta de la computadora.


Otro esquema cada programa tiene una sección de la memoria asignado al programa. 
- La posicion final o el límite es el registro base+ el tamaño del programa y la base es donde inicia. 
- Tiene relocalización automática o dinámica. 
- Intercambio de programa: Si el tamaño del programa se incrementa va a poder crecer en el área vacía, si se compacta la memoria es tomar los espacios vacíos y juntarlos.


Si los programas crecen o son variables hay otra esquema se le asigna un margen de crecimiento y se debe contemplar la pila del programa y para los datos del programa. Si se llena debe solicitar más espacio.

### ¿Como puede un programa de 2GB cargar en una RAM de 512MB?  

El tiempo que tarda en cargar un programa  es lo que tarda buscándolo en el disco duro y liberando memoria. Si un programa está inactivo pasa los datos al disco duro.

Utiliza memoria virtual: Cada programa tiene su propia memoria virtual


