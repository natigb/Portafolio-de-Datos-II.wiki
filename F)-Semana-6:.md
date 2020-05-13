# 13/5/2020

## Calidad de software

La calidad de software se refiere a :
- La calidad del proceso de crear el software: Seguir un proceso documentado y lineamientos.
- La calidad del producto.

Se tiene como objetivo asegurar o garantizar que el ciente reciba lo esperado-

### Aseguramiento de calidad (QA) y Contorl de calidad (QC)


**Aseguramiento de calidad:** Conjunto de actividades para asegurar que el desarrollo y el mantenimiento sea adecuado.

**Control de calidad:** Evalución o verificación de la calidad de un prooducto desarrollado. Si solo se aplicara esta se aplicarian pruebas si tener una vision de como evitar los defectos en el proceso. 

**Testing:** Pruebas del producto final. Es una de las tecnicas para el QC

### ISO (International Standard Organization)

Es una organización que se dedica a crear estándares. Define la calidad como el grado en el que un conjunto de caracteristicas inherentes cumplen con requisitos funcionales y no funcionales. Existen muchos estándares relacionados con la calidad de software.

**ISO/IEC 9126-1 Software quality:** Estándar de calidad dde software aceptado. Tienen com objetivo tomar en cuenta los cesgos que pueden afectar la percepción o entrega de un proyecto de desarrollo de software. Define los atributos de calidad internos (estructura, arquitectura y software: elementos estáticos del software) y los externos ( comportamiento bajo determinadas circunstancias del software):
* Funcionalidad: que tanto coincide con lo que se espera: precisión, interoperabilidad, seguridad, compliancia(que este conforme lo que se espera que haga), suitability . 
* Confianza: tolerancia a fallas, recuperabilidad, compliancia.
* Usabilty: que pueda ser utilizado, entendible, aprendible, operativo, atractivo, compliancia
* Eficiencia: comportamiento en el tiempo, utilización de recursos, eficiente, compliancia.
* Mantenibilidad: Que el software pueda ser cambiado, analizado, probado, que sea estable, compliancia.
* Portabilidad: que sea instalable en varios SO, adaptable a entornos, existir con otros softwares o versiones anteriores, reemplazable, compliancia.

La mayoría de veces un software sufre cambios de complejidad, se convierte de bajo mantenimiento, es un misterio para los programadores, etc.

## Testing: 
El proceso de ejecutar un programa con laintencion de encontrar errores. Si no se prueba el código se dejan errores potenciales que pueden salir más caros, se debe invertir dinero en las etapas de proceso para evitar invertir mas a futuro. 

Hay 2 tipos:
* Caja negra: Se mete un dato y espera el resultado sin conocer lo que está pasando dentro. Se basa en las especificaciones del programa
![](https://reqtest.com/wp-content/uploads/2019/08/black-box-testing-small.png)
* Caja blanca: Se sabe lo que está dentro. Logic driven testing. Se enfoca en ejecutar las partes principales partes del código y prueban todos los principales caminos. 

Tiene muchos tipos: instalación, compatibilidad, regresión, seguridad.

También se aplican en distintos niveles: 
* Prueba de unidad: De caja blanca






