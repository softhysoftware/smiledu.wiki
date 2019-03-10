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

Cuando convocamos a **navigator.geolocation** automaticamente invocara a una ventana para confirmar la autorizacion para obtener la posicion.




## Links utiles 

- [getCurrentPosition - developer.mozilla](https://developer.mozilla.org/es/docs/Web/API/Geolocation/getCurrentPosition)
- [html5_geolocation - w3schools](https://www.w3schools.com/html/html5_geolocation.asp)
- [geolocation-api - alligator(Principal fuente)](https://alligator.io/js/geolocation-api/)