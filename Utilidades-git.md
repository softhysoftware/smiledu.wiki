Para trasladarse a otra rama que no ha sido creada en su local 

`git branch -t nombre_rama_local origin/nombre_rama_remota`

Para ocultar cambios de nuestra rama y pasarnos otra para hacer cambios urgentes, podemos utilizar _git stash_

`git stash save "Mensaje de lo que estamos guardando"`

 Eliminar una rama local

`git branch -d nombre_rama_local`

 Eliminar una rama remota 

`git push origin --delete nombre_rama_remota`
