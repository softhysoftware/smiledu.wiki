# Como usar la API de Geolocalizacion

## Lo primero que debemos hacer es saber si el navegador en el que estamos soporta esta api

Con las siguientes lineas de codigo:

```js
if (navigator.geolocation) {
  // yep, we can proceed!
} else {
  // no can do
}
```

Cuando convocamos a **navigator.geolocation** automaticamente invocara a una ventana para confirmar la autorizacion para obtener la posicion. De la siguiente manera:

![permiso para obtener posicion](https://github.com/softhysoftware/smiledu/blob/master/img/img17.jpg "permiso para obtener posicion")

## Una vez conseguido el permiso, como obtendremos la posicion?

Usando las siguientes lineas de codigo:

```js
if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition((position) => {
        console.log('el objeto posicion de obtenemos es este', position);
    }, (error) => {
        if(error.code == 1) console.log('Se denego el permiso')
    });
}
```

Segun la [documentacion](https://developer.mozilla.org/es/docs/Web/API/Geolocation/getCurrentPosition) el objeto **navigator.geolocation.getCurrentPosition** requiere de un callback para retornar un objeto [Position](https://developer.mozilla.org/es/docs/Web/API/Position).

La sintaxis seria algo como esto:

```js
navigator.geolocation.getCurrentPosition(success, error, options)
```

Y en caso de que no se otorgue el permiso, entraria en el **error** dentro de los cuales tienen varias excepciones, pero esta vez solo capturamos el error **PERMISSION_DENIED**.


## Ahora, como adaptariamos el uso de esta API para typescript ?

Y ademas controlar la asincronicidad (o tiempo de espera que esta API requiere). En este caso yo hice lo siguiente:

```ts
function __getPosition(): Promise<IMapCoordinates> {
    return new Promise((resolve, reject) => {
        var posicion;
        if (navigator.geolocation) {
            return navigator.geolocation.getCurrentPosition((position) => {
                posicion = position;
                resolve(posicion.coords);
            }, (error) => {
                if(error.code === 1) resolve(null);
            });
        } else {
            // tu navegador no soporta esto
            resolve(null);
        }
    })
}
```

Para empezar usamos promesas para que tenga comportamiento asincrono. Y luego almacenamos el resultado de nuestro **callback** en la variable **posicion** que declaramos previamente. Y la devolvemos con el **resolve**.
Y en caso de que no nos den el permiso resolveremos la promesa como **nula**.


## Cosas a resaltar de esta funcion

1. En typescript podemos usar los objetos del navegador sin ningun problema.
2. Para poder tener un comportamiento asincrono se usaron **Promesas**.
3. Y usamos solo el **resolve** de las promesas para que siempre retorne algo sin la necesidad de agregarle un **try catch** al codigo que invoque las promesas.
4. Se establecio que retorne una promesa de tipo **IMapCoordinates** de la siguiente manera **function __getPosition(): Promise< IMapCoordinates >**.
5. El tipo **IMapCoordinates** que devolvemos es una interface que creamos para establecer que atributos tendra el objeto que retornaremos. Asi que lo mejor seria siempre usarla cuando vayamos a utilizar esta funcion.

## Links utiles 

- [getCurrentPosition - developer.mozilla](https://developer.mozilla.org/es/docs/Web/API/Geolocation/getCurrentPosition)
- [html5_geolocation - w3schools](https://www.w3schools.com/html/html5_geolocation.asp)
- [geolocation-api - alligator(Principal fuente)](https://alligator.io/js/geolocation-api/)