Para enviar archivos al servidor es necesario enviar el archivo en un FormData y no es necesario designar los headers ya que se detectan automáticamente.

## Frontend

**1. Pug**

En este ejemplo, el archivo se sube en el evento onChange, es necesario pasarle el objeto evento para poder capturar el archivo en el ts y poder mandarlo al backend.

```pug
input(type="file", (change)="fileChange($event)", placeholder="Upload file",
      accept=".pdf,.doc,.docx,.txt")
```

**2. TS**

```javascript
    fileChange(event) {
        let fileList: FileList = event.target.files;
        if(fileList.length > 0) {
            let file: File = fileList[0];
            let formData:FormData = new FormData();
            formData.append('uploadFile', file, file.name);
            this._appService.uploadFile(formData).subscribe(
                result => {
                    console.log(result);
                }, 
                error => {
                    console.log(error);
                }
            );
        }
    }

```

**3. Service**

No es necesario enviar los headers, para este caso se creó un vacío, pueden probar si es que no es necesario enviarlo vacío, ahorraría código, queda en Uds en comprobar eso.

```javascript

buildServiceNoHeader() {
    let headers = new HttpHeaders({ });
    return { headers : headers };
}

uploadFile(obj) : Observable<any> {
    this.header = this._headersService.buildServiceNoHeader();
    return this._http.post(this.globals.__URL_BACKEND__ + '/api/registro/uploadFile', obj, this.header);
}
```

## Backend

**1. Instalar multiparty**
Instalar el module `npm install multiparty` 

**2. Recibir el archivo y mandarlo a S3**

```javascript
function uploadFile(req, res) {
    let multiparty = require('multiparty');
    let fs = require('fs');
    let form = new multiparty.Form();
    form.parse(req, function(err, fields, files) {
        console.log(files);//Archivos que envio el front
        let AWS = require('aws-sdk');
        let s3  = null;
        if(!process.env.IS_OFFLINE) {
            s3 = new AWS.S3({
                region: 'us-east-1'
            });
        } else {
            s3 = new AWS.S3({
                s3ForcePathStyle: true,
                endpoint: new AWS.Endpoint(global.__S3_PATH),
            });
        }
        let keys = Object.keys(files);
        let c_s3 = require('../../aws/s3/c_s3');
        return Promise.all(keys.map(function (row) {//Para subir 1 o + archivos
            row = files[row][0];
            //row.originalFilename es el nombre original, uds pueden chancar esta variable si quieren un nombre personalizado
            c_s3.uploadFile_S3(global.__DATABASE__, 'uploads/', row.originalFilename, fs.createReadStream(row.path), row.headers['content-type'], s3);
        })).then(result => {
            res.status(200).send('Se subieron los archivos');
        }).catch(err => {
            res.status(500).send(err);
        });
    });
}
```