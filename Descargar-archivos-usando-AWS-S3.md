## Backend
**1. Llamar a la función upload de s3.**

Importar el controlador requerido, el salto de folders es dependiendo la jerarquía de sus archivos.
La variable `buffer` la devuelve los métodos que usan cuando crear un archivo.

```javascript
let c_s3 = require('../../aws/s3/c_s3');
c_s3.uploadFile_S3(global.__S3_DOWN_BKT, '', filename, buffer).then(resu => {
    res.send({ ruta : resu.url });
}).catch(err => {
    console.log(err);
    res.status(500).send(err);
});
```

## Frontend

## Local