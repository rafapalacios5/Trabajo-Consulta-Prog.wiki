# Trabajo Consulta

## Funciones sin nombre y como se implementan en Scala.
Funciones sin nombre sencillas
- `Suma` es una variable que contiene una función anónima que toma dos argumentos x e y devuelve la suma de ambos.
> val suma = (x: Int, y: Int) => x + y 

Funciones anónimas en listas

- ` x => x * 2 ` es la función que Scala aplica a cada elemento de la lista, para multiplicar cada elemento de una lista por 2
>val lista = List(1, 2, 3, 4)

>val listaDoble = lista.map(x => x * 2)

> Resultado: List(2, 4, 6, 8)

Funciones anónimas con sintaxis abreviada

- `_` representa los parámetros de la función anónima de manera implícita 

> val lista = lista.map(_ * 3)

> Resultado: List(3, 6, 9, 12)

Funciones anónimas como argumentos

- `x => x * x` es una función anónima que calcula el cuadrado de x

Funciones anónimas de orden superior

- `map` 
- `filter`

## Comparación con funciones con nombre que hemos visto. 

### Transformar la siguiente función con nombre a sin nombre
> def f(n: Int) = (1 to n).product 
