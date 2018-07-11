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

## 2. Lógica (Controladores)

***

En las funciones que reciben las peticiones (request) y responden (response) al cliente, no se retornarán promises, se agrupará el código en un bloque try y catch y se llamarán a otras funciones que sí retornen promises (otros controladores o models).

![](https://github.com/softhysoftware/smiledu/blob/master/img/img12.jpg)

* **A. (ROJO)** Las funciones que se invocan deben retornar promises y ya no enviar funciones callback.
* **B. (ROJO)** Tratar de evitar la anidación de llamadas a Base de datos, deberían hacerse en 1 sola llamada, pero si el caso se da a que se tienen que usar mas de una función es válido.
* **C. (ROJO)** Usar las globales para setear los códigos de error HTTP. `globals.HTTP_200; globals.HTTP_500; globals.HTTP_400;`
* **D. (ROJO)** En el catch no tiene que usarse el console.log() ni enviar el error 400 ya que es un error no controlado y eso es error 500.

* **E. (VERDE)** Las conexiones a BD tienen que finalizarse antes de responder al cliente tanto en el then como en el catch final.
* **F. (VERDE)** En los catch de los promises se detecta si el status existe en el objeto err quiere decir que es un error controlado y se responde al cliente con ese status y si no existe se lanza la excepción al catch principal.
* **G. (VERDE)** En el catch principal llamar a la función global `print_response_error()` Esta función responde con error 500 al cliente e imprime el log.
