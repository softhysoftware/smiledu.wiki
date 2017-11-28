
**1. Modals (MOD):**
* **1.1** Los modals de crear/editar que solo se cierren con la (X) y que se limpien los campos.
* **1.2** Cuando los modals tienen iconos en la parte superior derecha el CERRAR va como botón en la parte inferior.
* **1.3** Los modals de confirmación en sus mensajes deben referirse explícitamente a lo que afectan, en negrita y entre comillas simples. **_Ejm_:** ¿Deseas eliminar la actividad **‘Año nuevo 2018’**?
* **1.4** Si hay un modal que es solo eliminar el botón va abajo y de color rojo .
* **1.5** Si el eliminar es una acción alterna, va como ícono en la parte superior. (mdi-delete) ([Ver](https://drive.google.com/file/d/1QqNSJW3x2LF_ETyiFQhdn80fjlFUqB0J/view)).
* **1.6** Los títulos en los modals: Solo el primer caracter es mayúscula. **_Ejm_:** Nueva actividad
* **1.7** Nomenclatura de botones
  * **1.7.1** Cuando es un modal de filtro el botón es ACEPTAR.
  * **1.7.2** Cuando es un modal de edición el botón es GUARDAR.
  * **1.7.3** Cuando es un modal de eliminar el botón es ELIMINAR y de color ROJO.
  * **1.7.4** Cuando es un modal de confirmación el botón lleva el nombre de la acción.
  * **1.7.5** Cuando es un modal de creación el botón es CREAR.
* **1.8** Modal de confirmación
  * **1.8.1** No debe tener X para cerrar el modal.
  * **1.8.2** Los únicos botones que deben tener son **CONFIRMAR** y **CANCELAR**. Ambos mantienen el mismo color del modulo.
  * **1.8.3** La descripción de la acción va en el title con un span y clase ```.mdl-card__title-text```.
  * **1.8.4** Los recuerda van en negrita y con dos puntos.
  * **1.8.5** Los **recuerda** van dentro del supporting-text y con una etiqueta ```p```. Si no tiene un recuerda, dejar 
              el supporting-text vacío.
```html
<div class="modal fade" id="modalEliminarNoticia" tabindex="-1" role="dialog" aria-labelledby="simpleModalLabel" aria-hidden="true">
            <div class="modal-dialog modal-sm">
                <div class="modal-content">                
                    <div class="mdl-card" >
                        <div class="mdl-progress mdl-js-progress mdl-progress__indeterminate loading-indeterminate_modal" style="display: none;"></div>
                        <div class="mdl-card__title">
                            <span class="mdl-card__title-text space-none" id="tituloDelete">&#191;Deseas eliminar la noticia?</span>
                        </div>
                        <div class="mdl-card__supporting-text">                 
                            <p><strong>Recuerda:</strong> Podr&aacute;s restaurar la noticia desde la papelera</p>
                        </div>
                        <div class="mdl-card__actions">
                            <button class="mdl-button mdl-js-button mdl-js-ripple-effect out" data-dismiss="modal">Cancelar</button>
                            <button id="botonAC" class="mdl-button mdl-js-button mdl-js-ripple-effect out" onclick="desabilitarNoticia();">Confirmar</button>
                        </div>
                    </div>
                </div>
            </div>     
        </div>
```
* **1.9** Pace en los modal
  * **1.9.1** Mantener ```Pace.restart();``` y ```Pace.track();``` solo en las funciones de los botones de los modal que 
               hagan transacciones.
  * **1.9.2** Para botones de los modal que hagan transacciones colocar esta linea encima del title.
```
<div class="mdl-progress mdl-js-progress mdl-progress__indeterminate loading-indeterminate_modal" style="display: none;"></div>
```

**2. Fabs (FAB):**
* **2.1** El label del Fab lleva la palabra 'Nuevo' si es para crear un nuevo registro.
* **2.2** Si el Fab es de 1 solo elemento, va en el Fab grande, si hay más de una opción, recién mostrar los miniFabs

**3. Tablas (TAB):**
* **3.1** Para mostrar una tabla con su Empty state y mensaje usar el siguiente sniplet.
```javascript
$('#tbAlerg').bootstrapTable({
    emptyStateMsj : function () {
        return '<p>A\u00fan no han registrado alergias. Registra </p>';
    },
    emptyImage : function () {
	return 'empry_crear';//Es el nombre de la imagen en la carpeta public/general/img/smiledu_faces/
    }
});
```
* **3.2** En el mensaje del empty depende de la acción, esta acción sera el color del módulo: 
  * **3.2.1** Si la ayuda esa para crear:
  ```html
  <p><a data-toggle="modal" data-target="#mdlCrearPrograma" style="color:<?php echo COLOR_BARRA_ANDROID_PLAN_INST;?>;cursor:pointer;">Crea</a> el primer programa.</p>
  ```
  * **3.2.2** Si la ayuda esa para filtrar:
  ```html
  <p>Primero debemos <a data-toggle="modal" data-target="#modalFiltrarCursos" style="color: <?php echo COLOR_BARRA_ANDROID_NOTAS?>; cursor: pointer;">filtrar</a> para</p><p>visualizar los cursos y talleres.</p>  
  ```
**4. Misceláneo (MISC):**

* 4.1 Usar estos caracteres en los .js
```
\u00e1 = á
\u00e9 = é
\u00ed = í
\u00f3 = ó
\u00fa = ú
\u00c1 = Á
\u00c9 = É
\u00cd = Í
\u00d3 = Ó
\u00da = Ú
\u00f1 = ñ
\u00d1 = Ñ
¿ = &#191;
¡ = &#161;
```