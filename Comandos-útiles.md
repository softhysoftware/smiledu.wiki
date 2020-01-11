
## Comandos Linux
* Crear un usuario: `sudo adduser nombre-usuario`
* Versión del kernel: `uname -a` ó `uname -mrs`
* Monitoreo de sistema : `top`
* Borrar archivo (aplicar sudo al inicio si es necesario): `rm -f rutadelarchivo`
* Borrar carpeta (aplicar sudo al inicio si es necesario): `rm -r rutadelacarpeta`
* Crear una carpeta: `mkdir nombredelacarpeta`
* Listar elementos de un directorio: `ls`
* Listar elementos con sus permisos: `ls -lah`
* Mostrar en que carpeta estas: `pwd`
* Ir a la carpeta raiz: `cd /`
* Obtener el PID según el puerto: `sudo netstat -lpn |grep :numero_puerto`
* Matar un proceso según su PID: `kill numero_pid`
* Conocer la ruta de un objeto: `whereis nombre_objeto`
* Buscar un archivo: `find . -type d | grep DIRNAME`
* Zipear archivos: `zip -r compressed_filename.zip foldername` * si quieres todos los archivos
* https://askubuntu.com/questions/660846/how-to-zip-and-unzip-a-directory-and-its-files-in-linux

## GIT :
### Configuración
* Versionar un nuevo proyecto : `git init`
* Asignar nombre: `git config --global user.name "nombre"`
* Mostrar nombe asignado `git config --global user.name`
* Asignar correo `git config --global user.email "example@email.com"`
* Configurar colores para errores `git config --global color.ui true`
* Ver todas nuestras configuraciones `git config --global --list`

### Working
* Poner en state : `git add text.php(nombre archivo) ó -A (todos los archivos que tienen cambios)`
* Commit `git commit -m "Escribe un mensaje obliglatorio"`
* Para ver los commit realizados: `git log`
* Cuando se cambia un mensaje y se hace un commit forzado: `git push origin master(branch) -f`
* Limpiar ventana `clear`

### Branch
* Crear branch : `git branch test(nombre del  branch)`
* Eliminar branch : `git branch -D Text`
* Movernos a un branch: `git checkout test`

### Remote
* conectar nuestro repositorio local al remoto: `git remote add origin (url repositirio)`
* remover el repositorio remoto: `git remote remove origin`
* Ver status del remote : `git remote -v`
* subir los archivos repo remoto `git push origin master(branch)`
* Para absorber una rama de otra Merge: `git merge test(branch)`
* Listar branch actuales de remote: `git ls-remote --heads origin`

### Base de datos

    Agregar Postgres/bin a las variables de entorno

* Conectarse por CLI:

   Para salir poner `\q`

```
PGPASSWORD=postgres psql -h localhost -p 5432 -U usuario_de_bd mibasededatos
```

* Restaurar una backup a una BD

```
pg_restore -h localhost -p 5432 -d base_de_datos --no-owner -U usuario_de_bd ./mibackup.backup
```

* Sacar un backup de BD

```
pg_dump -F c -b -v --dbname=postgres://usuario_de_bd:password_bd@localhost:5432/mibasededatos > mibackup.backup
```