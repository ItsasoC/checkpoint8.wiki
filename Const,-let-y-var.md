# ¿Cuáles son las diferencias entre const, let y var?

_Const_, _let_ y _var_ son palabras reservadas que se utilizan para definir variables. La diferencia radica en cómo se inicializan y cuándo pueden ser utilizadas.

Veamos las diferencias según el alcance (scope en inglés), mutabilidad y hoisting. Hoisting es el orden que se lee el código. Es un comportamiento en el cual una variable o función puede ser utilizada antes de que aparezca físicamente en el código (en este caso, se dice que son _elevadas_).

## Var

_var_ es la palabra clave más antigua para declarar una variable en JavaScript. Veamos sus caracteristicas:

1. Alcance: Las variables declaradas con _var_ tienen alcance de función o global, dependiendo de dónde se declaren (Si se declara dentro de una función, la variable es local a esa función. Si se declara fuera de cualquier función, es global).

2. Hoisting:  Las declaraciones son elevadas, se permite el acceso antes de la declaración, pero será _undefined_ si se accede antes de la inicialización.

```
console.log(a); // undefined (var es elevado e inicializado con undefined)
var a = 5; // 
```

3. Reasignación: Se pueden reasignar y redefinir dentro del mismo ámbito.

## Let

1. Alcance: Las variables declaradas con _let_ tienen alcance de bloque, lo que significa que solo están disponibles dentro del bloque _{ }_ en el que se declaran.

2. Hoisting: Estas variables no están accesibles en el código hasta que la ejecución alcanza su declaración. Intentar acceder a una variable _let_ antes de su declaración resultará en un _ReferenceError_.

```
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 20;
```

3. Reasignación y redefinición: Las variables _let_ pueden ser reasignadas, pero no redefinidas dentro del mismo bloque.

4. Inicialización: Inicialización: Las variables _let_ no requieren inicialización inmediata.

## Const

1. Alcance: Al igual que _let_, las variables declaradas con _const_ tienen alcance de bloque, lo que significa que solo están disponibles dentro del bloque _{}_ en el que se declaran.

2. Reasignación y mutabilidad: Las variables declaradas con _const_ no pueden ser reasignadas, lo que significa que no puedes cambiar el valor después de su inicialización.

En este ejemplo, nos dará error:

```
const numb = 10;
numb = 15; 
```

Pero cuidado, los objetos sí pueden cambiar:

```
const persona = { 
 nombre: "Itsaso",
 apellido: "Carmona"
};
persona.nombre = "Itziar"; 
console.log(persona.nombre); // Comprobar que se ha cambiado
```

3. Hoisting: Al igual que _let_, estas variables no están accesibles en el código hasta que la ejecución alcanza su declaración. Intentar acceder a una variable _const_ antes de su declaración resultará en un _ReferenceError_.

```
console.log(b); // ReferenceError: Cannot access 'b' before initialization
const b = 20;
```

4. Inicialización: Las variables _const_ deben ser inicializadas en el momento de la declaración.

# Conclusiones

Utilizaremos _const_ para valores que no deberían cambiar, mientras que _let_ es útil cuando se necesita modificar el valor de una variable. Por último, _var_ es menos común debido a sus comportamientos con el hoisting.

# Más información 

Para profundizar en este tema, puedes encontrar más información con buenos ejemplos en las siguientes páginas web (accedidos en 30/07/2024):

https://www.freecodecamp.org/espanol/news/var-let-y-const-cual-es-la-diferencia/

https://es.javascript.info/var

https://medium.com/winkhostinglatam/javascript-cu%C3%A1les-son-las-diferencias-entre-var-let-y-const-711c23408be7

https://www.geeksforgeeks.org/difference-between-var-let-and-const-keywords-in-javascript/



