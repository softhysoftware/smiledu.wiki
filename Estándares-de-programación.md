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

## 2. Lógica (Controladores) - async/await

***

En las funciones que reciben las peticiones (request) y responden (response) al cliente, no se retornarán promises, se agrupará el código en un bloque try y catch y se llamarán a otras funciones que sí retornen promises (otros controladores o models).

Async/await es usado para escribir código asíncrono con la sintaxis o estilo de código síncrono, esto hace que se vea más ordenado y es fácil de entender. Reduce altamente la cantidad de líneas de código y es simple de entender.

![](https://github.com/softhysoftware/smiledu/blob/master/img/img16.jpg)

**1.** En el lado izquierdo tenemos una función que escucha la petición del cliente y le retornará una respuesta.

**2.** Las funciones de la derecha son 3 tipos de funciones que usamos: llamadas a BD, Promises y funciones sin promises.

**3.** Solo se usará try-catch en las funciones (req,res).

**4.** La función `function_BD()` no llama tiene de necesidad de usar await asi que no se le pone async.

**5.** La función `functionLogica()` que retorna un Promise sí necesita async pero no al inicio de la función sino en el bloque del `return Promise`.

**6.** La función `functionLogica_Otro()` es una alternativa a los promises y son válidas, recuerda aquí usar `throw` con status 400 y retornar un objeto como respuesta.

**7.** Si dentro de un if usan `reject()` o throw NO ES NECESARIO USAR UN ELSE ya que la ejecución terminará abruptamente y se irá al catch. En el caso de `reject()` anteponer el `return`.



* **A)** async/await: Toda funcion tiene que tener la palabra async al inicio para poder usar await en el cuerpo de la función. Es una regla!. Solo se pueden invocar funciones con await que retornen promises o tengan async.

* **B)** Manejo de errores: Los reject y los throw son capturados en el catch, esto simplifica el manejo de errores y facilita el debugeo.

* No es necesario usar try catch en las funciones que son invocadas.

Ejemplo:

![](https://github.com/softhysoftware/smiledu/blob/master/img/img15.jpg)

**Tener en cuenta:**
* Las funciones que se invocan deben retornar promises y ya no enviar funciones callback.
* Evitar la anidación de llamadas a Base de datos, deberían hacerse en 1 sola llamada, pero si el caso se da a que se tienen que usar mas de una función es válido (sustentar al equipo).
* Usar las globales para setear los códigos de error HTTP. `globals.HTTP_200; globals.HTTP_500; globals.HTTP_400;`
* En el catch no tiene que usarse el console.log() ni enviar el error 400 ya que es un error no controlado y eso es error 500.
* En el catch llamar a la función global `print_response_error()` Esta función responde con error 500 al cliente e imprime el log.

## 3. Queries a Funciones de BD (Modelos)

***

Al invocar una función de BD, esta debe retornar un objeto en el cual se detalle el status del error (0, 1 o 2), el texto del mensaje de confirmación o si hubo un error y el mensaje detallado del error (muchas veces es el texto que retorna el motor de BD).

* **1. Validar los errores primero**

Siempre primero hay que buscar el error y dentro del IF poner el **RAISE EXCEPTION** para que lo mande al **EXCEPTION** Y poder controlarlo. Como se ve en la imagen se usa un **ERRCODE** y un **MESSAGE**, en **ERRCODE** poner **SMILE** y en **MESSAGE** el mensaje que se le mostrará al usuario. **OJO:** No hardcodear mensajes en el Node ni en el Front.

![](https://github.com/softhysoftware/smiledu/blob/master/img/img13.jpg)

* **2. Manejo de errores**

Toda función debe tener el bloque **EXCEPTION** y manejar dos tipos de errores (Controlador y otros).

* **A)** Tal y como se muestra en la imagen se usa `WHEN SQLSTATE = 'SMILE' THEN` para los errores controlados y este solo retorna el objeto JSON con el status en 1 y el mensaje de error.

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