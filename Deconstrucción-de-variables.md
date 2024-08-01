# ¿Qué es la deconstrucción de variables?

La deconstrucción o desestructuración de variables permite extraer valores de arrays u objetos y asignarlos a variables individuales de una manera más concisa y legible.

Veamos las características y los ejemplos por separado, de arrays y de objetos.

## Decostrucción de arrays

Empecemos con un ejemplo:
```
const numeros = [56, 204];
const [first, last] = numeros; 
```

Asignamos a las variables _first_ y _second_ los valores del array. Si hay valores que queremos dejar fuera, se puede hacer de esta manera:

```
const numeros = [56, 204, 112];
const [first, ,last] = numeros; 
```

De esa manera, la del medio no hemos seleccionado.

Si elegimos menos elementos de los que hay en el array, los demás se descartarán:

```
const numeros = [56, 204, 112];
const [first, second] = numeros; 
```

En ese caso, no hemos guardado el último elemento del array.

Y al contrario, si queremos guardar más elementos de los que hay, crearemos las variables sobrantes con _undefined_:

```
const numero = [4];
const [first, second] = numero; 
```
En este caso, _second_ será _undefined_.

El último ejemplo de este subapartado será el siguiente: guardamos en una variable el primer elemento y el resto juntos, utilizando 3 punos  el nombre, por ejemplo _...rest_:
```
const numeros = [56, 204, 112];
const [first, ...rest] = numeros; 
```
En ese caso, _first=56_ y _rest=[204, 112]_.

### Ventajas: intercambio de variables

Si necesitamos hacer un intercambio de variables, donde el valor inicial de a debe estar en b y viceversa, debemos utilizar una variable auxiliar _aux_ donde guardar uno de los valores temporalmente, mientras hacemos el cambio de variables:

```
let a = 10;
let b = 5;

let aux = a;
a = b;
b = aux;
```

Sin embargo, si utilizamos desestructuración, este ejemplo es mucho más sencillo:

```
let a = 10;
let b = 5;

[a, b] = [b, a];
```

## Deconstrucción de objetos
Veamos un ejemplo de deconstrucción de un objeto:

```
const user = {
  nombre: "Itsaso",
  rol: "admin",
  edad: 34
}

const { nombre, rol, edad } = user;

console.log(nombre);
```

En caso de que haya propiedades que no existan (o tengan un valor undefined), también podemos establecerle un valor por defecto de la siguiente forma:

```
const { nombre, rol= "normal user", edad } = user;
```

En ese caso, si _rol_ no existiese en _user_, se le asignaría _normal user_.

En caso de guardar una propiedad y el resto junto, lo haríamos así:

```
const user = {
  nombre: "Itsaso",
  rol: "admin",
  edad: 34
}

const { nombre, ...rest } = user;
```

Por lo que _rest_ será un objeto con las propiedades _rol_  _edad_.

# Más información

Esta documentación se ha creado, sobre todo, utilizando los siguientes recursos (accedidos el 01/08/2024):

https://lenguajejs.com/javascript/arrays/desestructuracion-arrays/
https://lenguajejs.com/javascript/objetos/desestructuracion-objetos/
https://www.freecodecamp.org/espanol/news/desestructuracion-de-arreglos-y-objetos-en-javascript/


