# ¿Qué es la programación orientada a objetos?

## Definición
Programación orientada a objetos (POO) es una metodología o estilo de programación para crear aplicaciones más robustas, flexibles y fáciles de mantener. ¿Cómo? Utilizando piezas simples y reutilizables de planos de código (clases) para crear instancias individuales (objetos), en vez de codificar una serie de instrucciones lineales. 

## Conceptos básicos
* **Clases:** una clase es una plantilla para crear objetos. Define de manera genérica cómo van a ser los objetos de un determinado tipo (atributos) y su comportamiento (métodos). 
* **Objetos:** es una instancia de una clase. Almacenamos datos específicos y contienen diferentes funcionalidades.
* **Métodos:** una serie de funciones con los comportamientos. En general, son verbos. Los métodos realizan acciones y pueden devolver información sobre un objeto o actualizar los datos de un objeto.
* **Atributos:** son propiedades, datos que tiene esa clase. En general, son sustantivos.
* **Constructor:** El constructor asigna valores a los atributos del objeto. 

En la siguiente imagen podemos ver un ejemplo de POO de la página web profile.es (link en el apartado Más Información) y se entenderá mejor los conceptos:

![profile.es](https://github.com/ItsasoC/checkpoint8/blob/main/Wiki_images/Captura_POO.png)

La clase Animal tiene dos atributos (nombre, edad), dos métodos (comer, caminar). Utilizando esta plantilla (clase Animal), se han creado dos objetos-instancias (un perro llamado Pancho y un gato llamado Paco).

Otro ejemplo: crearemos la clase llamada Persona (la primera lera en mayúscula). Llevará una función llamada contructor. Está función guarda los valores que se incluyen a la hora de crear el objeto (instancia). Tiene dos métodos: _saludar_ y _cumplirAños_. El segundo método actualiza la edad y muestra en la pantalla la felicitación.

```
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    // Método para saludar
    saludar() {
        console.log(`Hola, mi nombre es ${this.nombre} y tengo ${this.edad} años.`);
    }

    // Método para cumplir años
    cumplirAños() {
        this.edad += 1;
        console.log(`¡Feliz cumpleaños ${this.nombre}! Ahora tienes ${this.edad} años.`);
    }
}

// Crear una instancia de la clase Persona
let persona = new Persona("Juan", 30);

// Acceder y modificar atributos directamente
console.log(persona.nombre); // Output: Juan
console.log(persona.edad);   // Output: 30

// Llamar a los métodos
persona.saludar();           // Output: Hola, mi nombre es Juan y tengo 30 años.
persona.cumplirAños();       // Output: ¡Feliz cumpleaños Juan! Ahora tienes 31 años.

// Modificar atributos directamente
persona.nombre = "Carlos";
persona.edad = 35;

// Verificar los cambios
persona.saludar();           // Output: Hola, mi nombre es Carlos y tengo 35 años.
```

El mismo ejemplo con getter y setters (ver la explicación de _Encapsulamieno_ en el siguiente apartado).

```
class Persona {
    constructor(nombre, edad) {
        this._nombre = nombre;
        this._edad = edad;
    }

    // Getter para nombre
    get nombre() {
        return this._nombre;
    }

    // Setter para nombre
    set nombre(nuevoNombre) {
        if (nuevoNombre.length > 0) {
            this._nombre = nuevoNombre;
        } else {
            console.log("El nombre no puede estar vacío.");
        }
    }

    // Getter para edad
    get edad() {
        return this._edad;
    }

    // Setter para edad
    set edad(nuevaEdad) {
        if (nuevaEdad > 0) {
            this._edad = nuevaEdad;
        } else {
            console.log("La edad debe ser un número positivo.");
        }
    }

    // Método para saludar
    saludar() {
        console.log(`Hola, mi nombre es ${this._nombre} y tengo ${this._edad} años.`);
    }

    // Método para cumplir años
    cumplirAños() {
        this._edad += 1;
        console.log(`¡Feliz cumpleaños ${this._nombre}! Ahora tienes ${this._edad} años.`);
    }
}

// Crear una instancia de la clase Persona
let persona = new Persona("Juan", 30);

// Intentar cambiar los atributos con valores no válidos
persona.nombre = "";    // Output: El nombre no puede estar vacío.
persona.edad = -5;      // Output: La edad debe ser un número positivo.

// Verificar los cambios no aplicados
persona.saludar();      // Output: Hola, mi nombre es Juan y tengo 30 años.

// Cambiar los atributos con valores válidos
persona.nombre = "Carlos";
persona.edad = 35;

// Verificar los cambios aplicados
persona.saludar();      // Output: Hola, mi nombre es Carlos y tengo 35 años.
```

## Principios
* **Encapsulamiento:** sólo se puede acceder a los datos del objeto a través de propiedades y métodos privados. Existen métodos especiales llamados getters y setters que nos permiten acceder a atributos y métodos únicos. No evita por completo que los valores de los atributos internos sean modificados, pero proporciona un mecanismo para agregar control y validación cuando se acceden o modifican estos atributos. Esto permite implementar reglas y restricciones que de otro modo no serían posibles con el acceso directo.
* **Herencia:** La herencia define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias o subclases y en las clases secundarias se amplía la funcionalidad de la clase principal agregando atributos y comportamientos adicionales. La herencia puede ser simple o múltiple. El propósito principal de la herencia es seguir el principio DRY (Don't Repeat Yourself).
* **Polimorfismo:** el polimorfismo consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Dicho de otra forma, construimos métodos con el mismo nombre pero con diferente funcionalidad.
* **Abstracción:** la abstracción se basa en usar cosas simples para representar la complejidad. Se ocultan los detalles complejos al usuario. Es algo así: no es necesario que conozcas todos los detalles de cómo funciona el motor para poder conducir un coche.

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

https://medium.com/@diego.coder/fundamentos-de-la-programaci%C3%B3n-orientada-a-objetos-poo-5f8585346e92

## POO vs P. Estructurada

https://kinsta.com/es/blog/programacion-orientada-objetos-python/


## SOLID
https://medium.com/@pabloulloacastro/programaci%C3%B3n-orientada-a-objetos-solid-c40167ac6ed9

## Patrones
https://codigoencasa.com/patrones-de-diseno/

https://codigofacilito.com/articulos/listado_patrones

https://dev.to/gelopfalcon/los-7-patrones-de-diseno-de-software-mas-importantes-28l2

## Cuando construir una clase

https://mpijierro.medium.com/en-programaci%C3%B3n-orientada-a-objetos-cu%C3%A1ndo-construir-una-clase-15169dcffdf8
