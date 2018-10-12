## Instalar AWS CLI

Para conectarse a los recursos de amazon por línea de comandos se tiene que instalar el AWS CLI, lo pueden descargar desde este [Link (aws cli)](https://aws.amazon.com/es/cli/), en la parte superior derecha estan las opciones para windows, linux o Mac.

## Subir archivos a s3

Abrir la línea de comandos o bash en la ruta `client/dist` luego ejecutar el siguiente comando:

**Prod:** `aws s3 cp . s3://smiledu.temp.prod -- recursive`

**Test:** `aws s3 cp . s3://smiledu.temp.test -- recursive`

Antes borrar todos los archivos: `aws s3 rm --recursive s3://nombreDelBucket`

El puntito indica que subirá todos los archivos del directorio donde se encuentran en el cmd.

## Mover archivos de un bucket a otro

Una vez que haya terminado de subir los archivos se copiará del bucket temp al final, para ello ejecutar el siguiente comando:

**Prod:** `aws s3 sync s3://smiledu.temp.prod s3://prod.smiledu.com`

**Test:** `aws s3 sync s3://smiledu.temp.test s3://smiledunew.smiledu.pe`

Antes borrar todos los archivos: `aws s3 rm --recursive s3://nombreDelBucket`

## Comandos útiles

* Listar archivos de un bucket: `aws s3 ls s3://nombreDelBucket`
* Borrar todos los archivos: `aws s3 rm --recursive s3://nombreDelBucket`

## Links de utilidad

* https://aws.amazon.com/es/cli/
* https://aws.amazon.com/es/premiumsupport/knowledge-center/move-objects-s3-bucket/