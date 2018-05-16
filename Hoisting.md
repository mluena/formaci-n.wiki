	Consiste en mover todas las declaraciones del código al principio del scope. Lo realiza internamente el intérprete de JavaScript para optimizar la ejecución del código. 
Eleva la declaración de variables y funciones pero no su asignación. Esto nos permite realizar una llamada a una función antes de su declaración, el intérprete pondrá la declaración al principio. 

Podemos tener problemas de hoisting por ejemplo cuando hacemos una llamada a una función la cual está asignada a una variable. El intérprete moverá la declaración de la variable al principio, antes de la llamada a la función, pero no moverá la asignación por lo que tendremos un error de ejecución.

Ejemplo:

![problemas hoisting](https://github.com/mluena/formaci-n/blob/master/hoisting.png)

Resultado por consola:

![ejemplo hoisting por consola](https://github.com/mluena/formaci-n/blob/master/hoisting2.png)