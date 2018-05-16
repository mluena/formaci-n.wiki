Ofrece la posibilidad de almacenar datos de forma local para un dominio en particular. Guarda los datos en formato cadena de caracteres. Estos datos no se pierden aunque actualicemos el navegador.

Nos permite tres acciones: guardar, recuperar y eliminar.

**sintaxis para guardar datos:**

![localStorageSet](https://github.com/mluena/formaci-n/blob/master/localStorageSet.png)

**sintaxis para recuperar datos:**

![localStorageGet](https://github.com/mluena/formaci-n/blob/master/localStorageGet.png)

**sintaxis para eliminar datos:**

![localStorageRemove](https://github.com/mluena/formaci-n/blob/master/localStorageRemove.png)


Como los datos son almacenados en forma de string utilizaremos los métodos JSON.stringfy() y JSON.parse() para cambiar el cambiar el formato según nos convenga y poder operar con ellos.

**Características**

* Es una propiedad de sólo lectura.
* No tiene tiempo de expiración.
