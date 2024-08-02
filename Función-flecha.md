# ¿Qué es una función de flecha?

La función de flecha es una alternativa compacta a una expresión de función tradicional. Veamos las diferencias y limitaciones de su uso, junto con ejemplos.

Empecemos con un ejemplo simple. El primero es una expresión de función y el segundo una función de flecha. Ambos devuelven lo mismo _Hello World!_. 

```
hello = function() {
  return "Hello World!";
}

hello2 = () => {
  return "Hello World!";
} 

```
Veamos cómo se crea la función de flecha que se llama _hello2. Entre paréntesis se escriben los parámetros, en este caso no hay ninguno. Después se pone _=>_ (aquí la explicación del nombre función de flecha) seguido del bloque de código entre llaves _{ }_.

Si no hay parámetros o son múltiples, es necesario poner los paréntesis. Si sólo hay un parámetro, se pueden omitir dichos paréntesis como en este ejemplo:

```
const sumaDos = num => num + 2; // paréntesis opcional

const sumaNumeros = (num1, num2) => num1 + num2; // paréntesis necesaria
console.log(sumaNumeros(1, 2));
```

La función flecha no se utiliza para crear métodos ni constructores. ¿Qué pasa con la palabra reservada "this"? A diferencia de las funciones tradicionales, las funciones flecha no tienen su propio contexto de _this_. En su lugar, heredan el valor de _this_ del contexto donde fueron definidas.

# Más información

En las siguientes páginas (accedido el 30/07/2024) podemos encontrar una explicación clara, en inglés, sobre las funciones flecha. Diferentes ejemplos, fallos a evitar, etc. Además tienen opción de que pruebes y hagas cambios por tu cuenta, utilizando el editor y consola dentro del documento.

![](https://github.com/ItsasoC/checkpoint8/blob/main/Wiki_images/Captura_try_it.png)

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions

https://www.w3schools.com/js/js_arrow_function.asp

Aquí en español:

https://www.freecodecamp.org/espanol/news/curso-de-javascript-de-funcion-de-flecha/

