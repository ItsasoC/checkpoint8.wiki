# ¿Qué es una promesa en JS?

El uso de promesas en JavaScript ayuda a mejorar la experiencia del usuario al permitir que las aplicaciones web:

* Ejecuten tareas de manera asíncrona y no bloqueante.
* Manejen operaciones complejas y secuenciales de manera estructurada.
* Proporcionen actualizaciones dinámicas y respuestas rápidas.
* Manejen errores de forma clara y centralizada.
* Dividan tareas largas para mejorar el rendimiento perceptual.

## Conceptos básicos

La sintaxis del constructor para un objeto promesa es:

```
let promise = new Promise(function(resolve, reject) {
  // Ejecutor (el código productor, "cantante")
});
```

Cuando el ejecutor obtiene el resultado, debe llamar a una de estas dos callbacks:

* resolve(value) – resuelto: si el trabajo finalizó con éxito.
* reject(error) – rechazado: si ocurrió un error.

## Estados de la promesa

* **Pending, pendiente**: El estado inicial de una promesa.
* **Fulfilled, resuelto**: se ha completado con éxito.
* **Rejected, rechazado**: ha habido un error.

# Más información

Este documento está basado en los siguientes recursos en castellano y en inglés (accedidos el 03/08/2024):

https://lenguajejs.com/javascript/asincronia/promesas/

https://es.javascript.info/promise-basics

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Promises

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises
