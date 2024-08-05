# ¿Qué hacen async y await por nosotros?

## Introducción

En Javascript existen varias formas de gestionar la asincronía, donde las más populares son las siguientes:

* Mediante callbacks: la forma más clásica de gestionar la asincronía en Javascript.
* Mediante promesas: una forma más moderna y actual de gestionar la asincronía.	Ver el apartado de _Promesas_ en este mismo Wiki.
* Mediante async/await: veremos en este documento
* Mediante top-level await: es una variación de la anterior, donde no es necesario usar async en determinados contextos.

## async y await

Se utilizan _async_ y _await_ para gestionar promesas de otra manera. En lugar de gestionarla con _.then()_, lo haremos con la palabra reservada _await_. La diferencia está en que _await_ detiene la ejecución y no continúa. Se espera a que se resuelva la promesa. A diferencia del _.then()_, aquí tenemos un código bloqueante. Por ejemplo:

```
const response = await fetch("/mi_documento.txt");
const data = await response.text();
console.log(data);

console.log("Aquí seguiría el código después de resolver la promesa.");
```


En la página web https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function tenemos este ejemplo que podemos modificar y ejecutar en la misma página. 

```
function resolveAfter2Seconds() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve('resolved');
    }, 2000);
  });
}

async function asyncCall() {
  console.log('calling');
  const result = await resolveAfter2Seconds();
  console.log(result);
  // Expected output: "resolved"
}

asyncCall();
```

_async_ es utiliza para declarar una función asincrónica y devuelve una promesa automáticamente. _await_ se utiliza dentro de funciones _async_ para esperar la resolución de una promesa. Pausa la ejecución de la función _async_ hasta que la promesa se resuelva o se rechace.

## Manejo de Errores

El manejo de errores en funciones _async_ se realiza mediante _try...catch_:

```
async function obtenerDatos() {
    try {
        let respuesta = await fetch('https://api.example.com/data');
        if (!respuesta.ok) {
            throw new Error('Error en la red');
        }
        let datos = await respuesta.json();
        console.log(datos);
    } catch (error) {
        console.error('Error:', error);
    }
}

obtenerDatos();
```

_await fetch(...)_ espera la resolución de la promesa devuelta por _fetch_. Si _fetch_ falla o la respuesta no es _ok_, se lanza un error.

_await respuesta.json()_ espera la resolución de la promesa devuelta por el método _json_ de la respuesta. Por último, cualquier error en la operación asincrónica es capturado por el bloque _catch_.


# Más información

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

https://lenguajejs.com/javascript/asincronia/async-await/

https://www.youtube.com/watch?v=V_Kr9OSfDeU 

