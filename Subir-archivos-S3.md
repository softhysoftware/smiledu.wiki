Para enviar archivos al servidor es necesario enviar el archivo en un FormData y no es necesario designar los headers ya que se detectan automáticamente.

## Frontend

**1. Pug**
```pug
input(type="file", (change)="fileChange($event)", placeholder="Upload file",
      accept=".pdf,.doc,.docx,.txt")
```