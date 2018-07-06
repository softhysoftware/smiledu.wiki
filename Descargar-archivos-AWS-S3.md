## Backend
**1. Llamar a la función upload de s3.**

* Importar el controlador requerido, el salto de folders es dependiendo la jerarquía de sus archivos. `require('../../aws/s3/c_s3')`
* La variable `buffer` la devuelve los métodos que usan cuando crean un archivo.
* Si tienen un archivo en disco (/tmp) pueden enviar la ruta del archivo en lugar del buffer.
* `global.__S3_DOWN_BKT` Es una variable global que genera la ruta de s3 dependiendo si es local o remota.
* Se debe generar un nombre que no se repita (es necesario). Para eso sirve la variable rdm.

```javascript
let c_s3 = require('../../aws/s3/c_s3');
let rdm = Math.random().toString(36).substr(2, 14);
var filename = 'descarga_reporte_'+rdm+'.xlsx';
c_s3.uploadFile_S3(global.__S3_DOWN_BKT, '', filename, buffer).then(resu => {
    res.send({ ruta : resu.url });
}).catch(err => {
    console.log(err);
    res.status(500).send(err);
});
```

**2. Variable global**

Agregar la siguiente línea en sus index_microservicio.js

```javascript
global.__S3_PATH = (isOffline) ? global.__S3_LOCAL : global.__S3_REAL;
```

## Frontend
**1. Service**

Los Headers son los normales ('Content-Type': 'Application/json'), ya que se está retornando un JSON y dentro la ruta del archivo en S3.

```javascript
getDataExcel(obj):Observable<any> {
    return this._httpClient.post(this.url_tsr_caja1+'getDataExcel', obj, this.header);
}
```
**2. TS**

```javascript
generarExcel() {
    this._tsrBankSrv.getDataExcel(this.criteria_data).subscribe(
        result => {
            let a = document.createElement('a');
            a.href = result.ruta;
            a.download = result.ruta.split('/').pop();
            a.click();
            this._snackBar.open('Se descargó correctamente', 'cerrar', {
                duration: 2000,
            });
        },
        error => {
            this._snackBar.open('Error al descargar', 'cerrar', {
                duration: 2000,
            });
        }
    )
}
```

## Local

Instalar el simulador de s3 en local para pruebas.

`npm install serverless-s3-local --save-dev`