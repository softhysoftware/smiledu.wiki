Para guardar las credenciales en el equipo 

`git config --global credential.helper store`

Con esto, en el siguiente acceso que se realice al repositorio remoto, el usuario y contraseña introducidos quedan almacenados en un fichero ~/.git-credentials.

Si nos preocupa que la contraseña quede guardada en el disco duro, podemos utilizar un asistente de credenciales “cache”. En este caso, la contraseña queda guardada en memoria, durante un tiempo limitado que se puede configurar (por defecto, 15 minutos). Por ejemplo, para utilizar este asistente, con una duración de una hora:

`git config --global credential.helper 'cache --timeout=3600'`

--------------------------------------------------------------------------------------------------------------------------

Para trasladarse a otra rama que no ha sido creada en su local 

`git branch -t nombre_rama_local origin/nombre_rama_remota`

--------------------------------------------------------------------------------------------------------------------------

Para ocultar cambios de nuestra rama y pasarnos otra para hacer cambios urgentes, podemos utilizar _git stash_

`git stash save "Mensaje de lo que estamos guardando"`

--------------------------------------------------------------------------------------------------------------------------

 Eliminar una rama local

`git branch -d nombre_rama_local`

 Eliminar una rama remota 

`git push origin --delete nombre_rama_remota`

--------------------------------------------------------------------------------------------------------------------------

Para aplicar commits de una rama en master u otra rama 

`git cherry-pick [id_commit]`

ejemplo 

`git cherry-pick 0244a2f19abf4a38ac77b6c376512c0e0a86d9d4`

Para ver la lista de los commit utilizamos 

`git log --pretty=oneline`

--------------------------------------------------------------------------------------------------------------------------

Para guardar las credenciales
echo "https://${username}:${password_or_access_token}@github.com" > ~/.git-credentials






------------------------------------------------------------------------------------------
### Comandos extras utiles

Para ver el arbol de ramas 

`git log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr)%C(bold blue) <%an> %Creset' --abbrev-commit `

ver todas las ramas entre locales y remotas
`git branch -a `

Traer todas las ramas desde remoto para tener la lista de ramas actualizada
`git fetch origin `

garbage collector es para limpiar los repositorios locales que tenemos instanciados. En caso de que un commit que tengamos haga conflicto que no podamos arreglar de manera normal porque no es un error de diff sino de versiones redundantes
`git gc`

para eliminar una rama de las remotas  <remote_name> vendria a ser origin para la mayoria de los casos
`git push <remote_name> --delete <branch_name> `

para eliminar una rama local
`git branch -d cris_anu_doc`

para eliminar una rama local de manera forzada
`git branch -D cris_anu_doc`

Cuando se hagan subidas a master vamos a empezar a marcar los versionamientos importantes con tags

Para agregar un tag
`git tag -a v1.0.0 (por ejemplo)` 

Para ver los tags disponibles para no repetir la version
`git tag`

Para pushear los tags en remoto
`git push origin --tags`

## Nuevas utilidades 

si quieres borrar muchas ramas puedes usar esto
`git branch -r | grep cesar_* | grep -v cesar_union | sed '/origin/ s/origin\///g' | xargs -I {} git push origin :{}`

lo que hace es lo siguiente:
1. trae todas las ramas en remota
2. filtro todas las coincidencias que tengan "cesar_"
3. quito una rama es especifico porque no quiero borrar todas sus ramas solo las que no usa
4. tengo que quitarle el prefijo 'origin/' porque siempre desde remota me trae esto
5. con xargs hace un pipe de ejecucion para que cada resultado sea analizado asi que solo repetire que la rama que traiga sea pusheada asi git push origin :<rama> porque asi se borran en remota









