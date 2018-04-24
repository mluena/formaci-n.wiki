# Functions and closures

**Funciones puras** - no contienen variables libres (todas están ligadas a la función, bien definidas en su scope, bien pasadas por argumento).

**Closures** - contienen al menos una variable libre.

La función pura, hace referencia a  sus argumentos y las variables que declara dentro. Una función pura puede contener una closure pero no al revés.
El scope es el alcance de una variable, puede ser de dos tipos, global y local. A una variable cuyo scope es global se puede acceder desde cualquier parte del código, una local solo desde la función que la contiene. 
Las variables son visibles de dentro hacia afuera , pero no de fuera hacia dentro. Viven dentro de su ámbito.

Con ECMAScript se incorporaron nuevas formas de definir variables con un scope diferente usando la palabra let en vez de var.

Este nuevo scope se conoce como scope de bloque. A diferencia del scope tradicional por función este scope está limitado al bloque de código donde fue definida la variable.

Un bloque de código es el que se encuentra entre llaves o curly braces ({ y }), esto además de incluír las funciones incluye ciclos y condiciones, esto quiere decir que una variable definida con let puede solo existir en el scope de un ciclo o una condición por ejemplo:
Ejemplo:

for (let i = 0; i < 10; i++) {
  console.log(i);
}
console.log(i); // error

Buenas prácticas
 
Es mejor evitar el uso de variables globales.
Las closures se utilizan principalmente cuando necesitamos privacidad, siempre que puedas, evita el uso de closures. La razón por la que es mejor tener más funciones puras es porque estas están autocontenidas, no tienen ninguna dependencia y es más fácil reutilizarlas. En cuanto a mantenimiento de código es mucho más cómodo.

Código ejemplo

    var libre = 0;
    function pura(a, b){
        var c = 1;
        return a + b + c;
    }
    function closure(){
        var c = 2;
        libre = libre + c;
    }
    function noEsClosure(){
        var libre = 1;
        return libre;
    }
    function noEsClosurePorSuArgumento(libre){
        libre = libre + 1;
        return libre;
    }

