# ¿Qué hace el operador de extensión en JS?

El operador de extensión (spread en inglés) en JavaScript es una sintaxis que te permite propagar los elementos de arrays, cadenas u objetos, en otro iterable o llamada a función. Se denota con tres puntos consecutivos "..." seguidos de una expresión o un iterable.

Comparemos estos dos ejemplos para entender qué hace el operador de extensión con arrays:

Ejemplo 1:
```
const array1 = [1, 2, 3];
const array2 = [...array1, 4, 5]; // Se expande array1 dentro de array2
console.log(array2); // Output: [1, 2, 3, 4, 5]
```

Ejemplo 2:
```
const array1 = [1, 2, 3];
const array2 = [array1, 4, 5]; // array1 es el primer elemento de array2
console.log(array2); // Output: [[1, 2, 3], 4, 5]
```

La diferencia de esos dos ejemplos está en que los 3 puntos "..." hacen que el primer array se incluya en el array nuevo como elementos independientes (concatenamos los arrays), en vez de incluir el array completo como el primer elemento.

Podemos hacer lo mismo con los objetos:

```
const original = { nombre: "María", apellido: "Sanchez" };
const copy = { ...original, edad: 3 }; // Copia original y agrega una nueva propiedad
console.log(copy); // Output: { nombre: "María", apellido: "Sanchez", edad: 3 }
```

Podemos también utilizar el operador de expansión para desestructurar arrays y objetos. Esto permite extraer elementos o propiedades de manera más eficiente. El el siguiente ejemplo guardamos el primer elemento en una variable y el resto será un array:

```
const array = [1, 2, 3, 4];
const [first, ...rest] = array;
console.log(first); // 1
console.log(rest); // [2, 3, 4]
```
Otro uso del operador es para desglosar los caracteres de una cadena en un array:

```
const str = "Hello";
const charArray = [...str];
console.log(charArray); // Output: ['H', 'e', 'l', 'l', 'o']
```


Por último, señalar también que se puede utilizar en funciones, para pasar número variable de argumentos. Aquí un ejemplo:

```
function sum(...numbers) {
  return numbers.reduce((acc, curr) => acc + curr, 0);
}
console.log(sum(1, 2, 3)); // Output: 6
```

## Errores comunes

El operador de extensión solo puede usarse en contextos donde se esperan múltiples argumentos o elementos. Usarlo incorrectamente dará errores.

```
const arr = [1, 2, 3];
console.log(...arr); // Error: syntax error
```

Otro ejemplo:

```
var obj = { key1: "value1" };
var array = [...obj]; // TypeError: obj is not iterable
```

# Más información

Para profundizar en operador de extensión, se recomienda visitar las siguientes páginas web (accedido el 02/08/2024):

https://www.machinet.net/tutorial-es/understanding-the-javascript-spread-operator-in-depth
https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Spread_syntax 
https://kinsta.com/es/base-de-conocimiento/operador-javascript-spread/#:~:text=El%20operador%20spread%20en%20JavaScript%20es%20una%20sintaxis%20introducida%20en,una%20expresi%C3%B3n%20o%20un%20iterable.
