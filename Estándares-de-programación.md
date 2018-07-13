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

* **E. (VERDE)** Promise chaining o encadenamiento de promises es usado para darle un order a peticiones asíncronas, en este ejemplo se pasan datos de promise a promise como se muestra en la imagen.
* **F. (VERDE)** En el último then() se sabe que todo ocurrió correctamente y es entonces cuando se le responde al usuario con código HTTP 200 (usar global).
* **G. (VERDE)** En el catch llamar a la función global `print_response_error()` Esta función responde con error 500 al cliente e imprime el log.
* **H. (VERDE)** Usar un try / catch si es que se tiene código fuera de los promises, en este caso buscar el error con un if y lanzar el error de la siguiente manera:

 `throw { msj : 'Tu mensaje de error' }`

**Nota:** Pueden omitir el try catch si no tuvieran código fuera de los promises.

## 3. Queries a Funciones de BD (Modelos)

***

Al invocar una función de BD, esta debe retornar un objeto en el cual se detalle el status del error (0, 1 o 2), el texto del mensaje de confirmación o si hubo un error y el mensaje detallado del error (muchas veces es el texto que retorna el motor de BD).

* **1. Validar los errores primero**

Siempre primero hay que buscar el error y dentro del IF poner el **RAISE EXCEPTION** para que lo mande al **EXCEPTION** Y poder controlarlo. Como se ve en la imagen se usa un **ERRCODE** y un **MESSAGE**, en **ERRCODE** poner **SMILEDU** y en **MESSAGE** el mensaje que se le mostrará al usuario. **OJO:** No hardcodear mensajes en el Node ni en el Front.

![](https://github.com/softhysoftware/smiledu/blob/master/img/img13.jpg)

* **2. Manejo de errores**

Toda función debe tener el bloque **EXCEPTION** y manejar dos tipos de errores (Controlador y otros).

* **A)** Tal y como se muestra en la imagen se usa `WHEN SQLSTATE = 'SMILEDU' THEN` para los errores controlados y este solo retorna el objeto JSON con el status en 1 y el mensaje de error.

* **B)** Para los errores no controlados se usa el bloque OTHERS y este envía un objeto extra **stack_error**, esta variable contiene detalles sobre el error ocurrido. Este mensaje no se muestra al usuario pero sirve para que el Node pueda imprimirlo y así nos llegué como notificación.

En todas las funciones declarar la siguiente constante. Es usado para los errores no controlados (OTHERS) y poder mostrarle al usuario. **Ojo:** No mostrarle más detalles al usuario, solo este mensaje.

```sql
ERROR_GENERICO  CONSTANT CHARACTER VARYING := 'Hubo un error';
```

![](https://github.com/softhysoftware/smiledu/blob/master/img/img14.jpg)

Para recibir estos valores se debe hacer de la siguiente manera:

Captura el mensaje

`msj : res.msj`

Captura el código del error

`err : res.status`

Captura el mensaje de error detallado, en el caso que exista.

`stack_error : (res.stack_error ? res.stack_error : null)`


```javascript
dbp.one(sql, params).then(res => {
    return resolve({ msj : res.msj, err : res.status, stack_error : (res.stack_error ? res.stack_error : null) });
}).catch(err => {
    return reject({ msj : global.MSJ_ERROR, err : err});
});
```