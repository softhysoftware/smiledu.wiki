# Formato estándar de fechas

## ¿Porque deberiamos apegarnos a este estandar?

Porque de esta manera nos aseguramos que no tengamos errores al momento de usar distintos navegadores. Por ej. [invalid date in safari](https://stackoverflow.com/questions/4310953/invalid-date-in-safari)

## Los **strings** soportados por el objeto Date
* MM-dd-yyyy
* yyyy/MM/dd
* MM/dd/yyyy
* MMMM dd, yyyy
* MMM dd, yyyy

## El estandar para crear fecha con strings es:  yyyy/MM/dd

Para cuando queramos crear una fecha con un string. p.ej:

```js
let string_date = '2019/12/04';
let fecha = new Date(string_date);
```
Este formato funcionara tanto en Google como Firefox y Safari.

## Fuentes:

- [invalid-date-in-safari](https://stackoverflow.com/questions/4310953/invalid-date-in-safari)
- [ECMA Oficial Page](http://www.ecma-international.org/publications/standards/Ecma-262.htm)
- [returning NaN or invalid date in Safari](http://biostall.com/javascript-new-date-returning-nan-in-ie-or-invalid-date-in-safari/)

