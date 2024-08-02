# ¿Qué es la programación orientada a objetos?

## Definición
Es una metodología o estilo de programación para crear aplicaciones más robustas, flexibles y fáciles de mantener. ¿Cómo? Utilizando piezas simples y reutilizables de planos de código (clases) para crear instancias individuales (objetos), en vez de codificar una serie de instrucciones lineales. 

## Conceptos básicos
* Clases: una clase es una plantilla para crear objetos. Define de manera genérica cómo van a ser los objetos de un determinado tipo (atributos) y su comportamiento (métodos). 
* Objetos: es una instancia de una clase. Almacenamos datos específicos y contienen diferentes funcionalidades.
* Métodos: una serie de funciones con los comportamientos. En general, son verbos. Los métodos realizan acciones y pueden devolver información sobre un objeto o actualizar los datos de un objeto.
* Atributos: son propiedades, datos que tiene esa clase. En general, son sustantivos.

En la siguiente imagen podemos ver un ejemplo de POO de la página web profile.es (link en el apartado Más Información) y se entenderá mejor los conceptos:

![profile.es](https://github.com/ItsasoC/checkpoint8/blob/main/Wiki_images/Captura_POO.png)

La clase Animal tiene dos atributos (nombre, edad), dos métodos (comer, caminar). Utilizando esta plantilla (clase Animal), se han creado dos objetos-instancias (un perro llamado Pancho y un gato llamado Paco).

## Principios
* Encapsulamiento: sólo se puede acceder a los datos del objeto a través de propiedades y métodos privados. Existen métodos especiales llamados getters y setters que nos permiten acceder a atributos y métodos únicos.
* Herencia: La herencia define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias o subclases y en las clases secundarias se amplía la funcionalidad de la clase principal agregando atributos y comportamientos adicionales. La herencia puede ser simple o múltiple. El propósito principal de la herencia es seguir el principio DRY (Don't Repeat Yourself).
* Polimorfismo: el polimorfismo consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Dicho de otra forma, construimos métodos con el mismo nombre pero con diferente funcionalidad.
* Abstracción: la abstracción se basa en usar cosas simples para representar la complejidad. Se ocultan los detalles complejos al usuario. Es algo así: no es necesario que conozcas todos los detalles de cómo funciona el motor para poder conducir un coche.

## Ventajas

* Todos los lenguajes de programación modernos utilizan la POO (Python, Java, Ruby, C++...)
* Permite codificar más rápido
* Puedes implementar más funciones en menos tiempo sin comprometer la estabilidad de un proyecto. 
* Poder reutilizar el código.
* Que el código sea más conciso y legible.
* Evitar muchas condicionales (if-else) anidados.
* Corrección de errores en varios lugares del código.
* Proteger la información a través de la encapsulación.

Como desventaja: 
* Curva de aprendizaje larga. 

## Principios SOLID

Los principios SOLID, son 5 principios cuyas iniciales en inglés forman el acrónimo SOLID, con el objetivo de crear código reutilizable, portable y de fácil comprensión y mantenimiento.

Estos son:

* Single responsability principle
* Open-closed principle
* Liskov substitution principle
* Interface segregation principle
* Dependency inversion principle

En el documento escrito por Pablo Ulloa, (abre la página web de medium.com, del apartado Más información) se describen uno a uno todos los principios.

## Patrones de diseño

Permiten a los desarrolladores resolver problemas comunes de una manera estructurada y reutilizable, facilitando la creación de sistemas robustos, escalables y mantenibles. Conocer y aplicar estos patrones es fundamental para mejorar la calidad del código y la eficiencia del desarrollo. 

Los patrones de diseño más comunes son Singleton, Factory, Observer, etc. Otras categorías de patrones son estructurales (Adapter, Facade, etc.) y de comportamiento (Strategy, Command, etc.)


## Comparación con la programación estructurada

En esta tabla de kinsta.com (ver el link en Más Información) tenemos una buena comparación entre OOP y la programación estructurada:

![kinsta.com](https://github.com/ItsasoC/checkpoint8/blob/main/Wiki_images/Captura_comparar_OOP_estructurada.png)

# Más información

## General
https://unirfp.unir.net/revista/ingenieria-y-tecnologia/programacion-orientada-objetos/

https://profile.es/blog/que-es-la-programacion-orientada-a-objetos/

https://www.oposinet.com/temario-de-informatica/temario-1-informatica/tema-27-programacin-orientada-a-objetos/

## POO vs P. Estructurada

https://kinsta.com/es/blog/programacion-orientada-objetos-python/


## SOLID
https://medium.com/@pabloulloacastro/programaci%C3%B3n-orientada-a-objetos-solid-c40167ac6ed9

## Patrones
https://codigoencasa.com/patrones-de-diseno/

https://codigofacilito.com/articulos/listado_patrones

https://dev.to/gelopfalcon/los-7-patrones-de-diseno-de-software-mas-importantes-28l2
