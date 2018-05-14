Es una propiedad que te permite almacenar datos en nuestro dominio, los guarda dentro de un objeto en formato cadena de caracteres. Estos datos no se pierden aunque actualicemos el navegador.
Podemos convertir el string almacenado en JSON, envolviendo los datos dentro de **JSON.stringfy()**.
DEl mismo modo
Nos permite tres acciones: guardar, recuperar y eliminar.

**sintaxis para guardar datos:**

![localStorageSet](https://github.com/mluena/formaci-n/blob/master/localStorageSet.png)

**sintaxis para recuperar datos:**

![localStorageGet](https://github.com/mluena/formaci-n/blob/master/localStorageGet.png)

**sintaxis para eliminar datos:**

![localStorageRemove](https://github.com/mluena/formaci-n/blob/master/localStorageRemove.png)


Como los datos son almacenado en forma de string utilizaremos los métodos JSON.stringfy() y JSON.parse() para cambiar el cambiar el formato según nos convenga y poder operar con ellos.

**Características**

* Es una propiedad de sólo lectura.
* No tiene tiempo de expiración.
