Patrón de diseño que nos ayuda a conseguir código reusable y modular. Su estructura consiste en una función que actúa de contenedor para un determinado contexto de ejecución. Todo lo que ocurre en su interior pertenece a su propio contexto y no interfiere con lo que puede haber fuera (concepto de encapsulación tradicional).

Dentro de nuestro patrón tenemos propiedades y métodos (variables y funciones declaradas dentro del mismo). Las propiedades solo son válidas dentro de su contexto. En cuanto a los métodos, podemos establecer cuáles son públicos y cuáles son privados. Para convertir un método privado en público simplemente devolveremos esa función a través de return, así pasará a un contexto global. Nuestra función devuelve un objeto que representa la interfaz publica para un determinado bloque de código. El contenido del return es lo que nos permite jugar con la privacidad de los métodos de nuestro patrón.
El patrón módulo emula el concepto de clases, de tal manera que podemos incluir tanto los métodos públicos como los privados y las variables dentro de un solo objeto protegiendo así las partes de nuestro código que queramos de un entorno global. Nosotros decidimos que parte exponer, y sólo hacemos pública esa parte.
Con esto evitamos tener en nuestro código variables y funciones sueltas que confunden y ensucian el mismo, dan lugar a errores y hacen difícil su mantenimiento. Además se reduce la probabilidad de que los nombres de nuestras funciones entren en conflicto con otras funciones definidas en scripts adicionales.

Ejemplo:

![código ejemplo patrón modulo](https://github.com/mluena/formaci-n/blob/master/patr%C3%B3nmodulo.png)

En el ejemplo anterior devolveríamos un objeto que hace público nuestro método convertNumbers

**Resumen de ventajas**
* Permite mantener el contexto global limpio de variables y funciones.  
* Permite reutilizar nuestro código. 
* Permite acercar al entorno Javascript el concepto de clase.
* Código limpio , separado y organizado.
* Soportan datos privados.
* Código Escalable.