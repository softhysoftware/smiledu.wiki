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
        console.log(fileList);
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