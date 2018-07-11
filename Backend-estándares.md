## 1. Queries (Modelos)

***

Todas las funciones que invocan a un objeto de la BD, tiene que retornar un promise, ya que se usa la libretia **pgpromise**. A continuación se muestra qué cosas no hacer (en rojo) y las cosas que sí deben hacer (verde).

![](https://github.com/softhysoftware/smiledu/blob/master/img/img11.jpg)

* **1. (ROJO)** Poner su string con comillas inversas y si quieren referenciar variables usar ${miVariable}, no romper la cadena y concatenar con **+**. Ojo: Si van a pasar parámetros usar `dbp.any(sql, [parametro1, parametro2])`

* **2. (ROJO)** Poner su CASE WHEN en una sola línea siempre y cuando sea corto.
* **3. (ROJO)** En el caso que el CASE WHEN sea amplio, ponerlo en múltiples líneas y poner el END exactamente en la misma línea vertical que el CASE.
* **4. (ROJO)** No poner el `.then()` en otra línea y no invocar un callback. No enviar callbacks!
* **5. (ROJO)** No poner el `.catch()` en otra línea y no usar `console.log()`

* **6. (VERDE)** La función debe retornar un promise.
* **7. (VERDE)** Si el query trajo los datos usar `resolve()`
* **8. (VERDE)** Si hubo algún error retornar `reject({ msj : global.MSJ_ERROR, err : err })` Un mensaje genérico msj y el detalle del error, esto se imprimirá en el `console.log` que habrá en el Controlador.

## 1. Lógica (Controladores)

***

En las funciones que reciben las peticiones (request) y responden (response) al cliente, no se retornarán promises, se agrupará el código en un bloque try y catch y se llamarán a otras funciones que sí retornen promises (otros controladores o models).

![](https://github.com/softhysoftware/smiledu/blob/master/img/img12.jpg)

* **A. (ROJO)** Las funciones 