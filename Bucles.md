# ¿Qué tipo de bucles hay en JS?

En JavaScript, existen varios tipos de bucles (loops en inglés) que permiten ejecutar un bloque de código repetidamente hasta que se cumpla una condición específica. Cuando sabemos de antemano cuantas veces hay que iterar, utilizaremos "for" y si no sabemos, entonces utilizaremos "while". Al final de este apartado, veremos otra opción más compacta. Atención! Hay que tener cuidado con los bucles infinitos y con no exceder los límites del array.

## For
Los tipos más comunes de bucles con _for_ son:

1. _for_ clásico: Consiste en tres partes: inicialización, condición y actualización (empezando con _i_ igual a _0_, cada iteración suma _1_ mientras sea menor que _10_.

```
for (let i = 0; i < 10; i++) {
    console.log(i);
}
```

Si ponemos mal la condición, tendremos una salida inesperada. En el siguiente ejemplo, hemos puesto la condición mal (menor o igual, en vez de menor) y ocurre lo siguiente: cuando _i=3_, no existe _arr[3]_, recuerda que empieza desde _0_).

```
    var arr = [ 1, 2, 3 ];
    for (var i = 0; i <= arr.length; i++) {
       console.log(arr[i]);
    }

//resultado:
    1
    2
    3
    undefined
```

2. _for ... in_: para iterar sobre un objeto o array:
```
let miArray = ["Maria","Mercedes","Miriam"];
for (let elemento in miArray) {
    console.log(miArray[elemento]);
}
```

Otro ejemplo, iterando en un objeto. Escribiremos en pantalla clave y su valor:

```
const persona = {
  nombre: "Itsaso",
  municipio: "Oñati"
};

for (let propiedad in persona) {
  console.log(`${propiedad}: ${persona[propiedad]}`);
}
```

3. _for ... of_: para iterar sobre arrays o cadenas de texto. Utilizamos el mismo ejemplo del aparado anterior para poder comparar las diferencias:
```
let miArray = ["Maria","Mercedes","Miriam"];
for (let elemento of miArray) {
    console.log(elemento);
}
```

## While
Los tipos más comunes de bucles con _while_ son:

1. _while_ clásico: cuando no se conoce de antemano el número de iteraciones utilizaremos _while_. Continúa ejecutándose el bloque de código mientras la condición especificada sea verdadera. En el siguiente ejemplo, se ejecutará el código hasta que _i_ alcance el valor _10_.

```
let i = 0;
while (i < 10) {
    console.log(i);
    i++;
}
```

2- _do ... while_: en este caso, primero ejecuta el código y luego continúa ejecutándose mientras la condición especificada sea verdadera. Esto quiere decir que por lo menos una vez se ejecutará el bloque de código.
```
let i = 0;
do {
    console.log(i);
    i++;
} while (i < 10);
```

En el siguiente caso, sólo se ejecutaría una vez. Al llegar a _while_, no se cumple la condición y saldrá del bucle:
```
let i = 15;
do {
    console.log(i);
    i++;
} while (i < 10);
```

## forEach

_forEach_ es una manera compacta de iterar en un array. Por ejemplo:

```
const numeros = [1, 2, 3, 4, 5];

numeros.forEach((numero) => {
  console.log(numero);
});
```
Como desventaja, hay que señalar que no se puede incluir instrucciones para detener (_break_ o _continue_) como en los bucles _for_ o _while_.


# Mas información  (accedido en 30/07/2024)

Más explicaciones, ejemplos y errores que se pueden cometer podemos encontrar en estas páginas:

https://www.freecodecamp.org/espanol/news/javascript-bucles-explicados-for-while-loops/

https://lenguajejs.com/fundamentos/bucles-e-iteraciones/que-son/

https://es.javascript.info/while-for#resumen

