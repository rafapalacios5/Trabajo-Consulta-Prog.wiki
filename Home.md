# Trabajo Consulta

## Funciones sin nombre y como se implementan en Scala.
**Funciones sin nombre sencillas**
- `Suma` es una variable que contiene una función anónima que toma dos argumentos x e y devuelve la suma de ambos.
> val suma = (x: Int, y: Int) => x + y 

***

**Funciones anónimas en listas**

- ` x => x * 2 ` es la función que Scala aplica a cada elemento de la lista, para multiplicar cada elemento de una lista por 2
>val lista = List(1, 2, 3, 4)

>val listaDoble = lista.map(x => x * 2)

> Resultado: List(2, 4, 6, 8)

***

**Funciones anónimas con sintaxis abreviada**

- `_` representa los parámetros de la función anónima de manera implícita 

> val lista = lista.map(_ * 3)

> Resultado: List(3, 6, 9, 12)

***

**Funciones anónimas como argumentos**

- `x => x * x` es una función anónima que calcula el cuadrado de x

> val cuadrados: (Int, Int => Int) => Int = (x, f) => f(x) 

> val resultado = aplicarOperacion(5, x => x * x) 

> Resultado: 25

***

**Funciones anónimas de orden superior**

- `map` toma cada elemento de una lista, aplica una función sobre él y devuelve una nueva lista con los resultados.

> val lista = List(1, 2, 3, 4) 

> val numDobles = numeros.map(x => x * 2) 

> Resultado: List(2, 4, 6, 8)

- `filter` evalúa cada elemento de una lista y devuelve una nueva lista que solo contiene aquellos elementos que cumplen con una condición.

> val lista1 = List(5, 12, 3, 13)

> val result = lista1.filter(_ < 10) 

> Resultado: List(5,3)

- `flatMap` devuelve una lista de listas, concatena las listas en una sola.

> val palabras = List("Hola", "Scala") 

> val letras = palabras.flatMap(palabra=> palabra.toList) println(letras) 

> Resultado: List(h, o, l, a, s, c, a, l, a)

- `reduce` aplica una operación a los elementos de una lista y los reduce a un solo valor.

> val numeros = List(1, 2, 3, 4) 

> val suma = numeros.reduce((x, y) => x + y) 

> Resultado: 10

- `fold` aplica una operación a los elementos de una lista y los reduce a un solo valor, pero permite especificar un valor inicial.

> val numeros = List(1, 2, 3, 4) 

> val suma = numeros.fold(10)((x, y) => x + y) 

> Resultado: 20


## Comparación con funciones con nombre que hemos visto. 
- `sum`

Con nombre: Declaramos la función “sum” usando “def” para sumar dos números enteros, se puede reutilizar “sum ” en varias partes del codigo
> def sum(a: Int, b: Int): Int = a + b 

> val resultado = sum(3, 5) 

> Resultado: 8

Sin Nombre: La versión anónima no tiene nombre y se suele definir directamente en la expresión donde se necesita.
> val sum = (a: Int, b: Int) => a + b

> val resultado = sum(3, 5)

> Resultado: 8

***

- `product`

Con nombre: Definimos la función “product” usando “def”, cuando queremos reutilizarlo en varias partes del código.

> def product(a: Int, b: Int): Int = a * b

> val resultado = product(4, 6)

> Resultado: 24


Sin Nombre: La versión anónima no tiene nombre y se suele definir cuando se necesita.

> val product = (a: Int, b: Int) => a * b

> val resultado = product(4, 6)

> Resultado: 24

### Transformar la siguiente función con nombre a sin nombre
* def f(n: Int) = (1 to n).product 

val f = (n: Int) => (1 to n).product

## Referencias 
- Funciones Anónimas. (n.d.). Campusempresa.com. Retrieved October 30, 2024, from https://campusempresa.com/mod/scala/02-05-anonymous-functions

- nidhi1352singh Seguir Mejorar. (2019, 25 de julio). Scala List filter() método con ejemplo. GeeksforGeeks. https://www.geeksforgeeks.org/scala-list-filter-method-with-example/

- Sharma, S. (2020, 11 de julio). Scala flatMap. EDUCBA. https://www.educba.com/scala-flatmap/


