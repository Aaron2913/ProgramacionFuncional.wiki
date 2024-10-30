##  Funciones Anonimas
***

Una función anónima es una función que no tiene ningún nombre. Estas funciones suelen definirse inline y pueden asignarse a una variable o pasarse como argumento a otra función.

Las funciones anónimas son útiles cuando se necesita una definición rápida de una función y no hay intención de reutilizarla en otra parte del código.

```def f(n:Int) = (1 to n).product```

 Funcion con Nombre

#
```val producto = (n: Int) => (1 to n).product```

Funcion sin nombre
#
## Comparacion
Las funciones anónimas nunca se cargan en la memoria durante la compilación. Las funciones con nombre sí se cargan en la memoria durante la compilación . Al invocar una función anónima, solo puede llamarla después de la línea de declaración. Una función con nombre se puede invocar antes de la declaración.
## Ejemplo de Uso
Funcion con Nombre

```def factorial(n: Int): Int = (1 to n).product```

```println(factorial(5)) // Imprime 120```

Funcion sin Nombre

```val factorial = (n: Int) => (1 to n).product```

```println(factorial(5)) // Imprime 120```

