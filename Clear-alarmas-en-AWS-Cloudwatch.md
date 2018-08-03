## Intro

AWS Cloudwatch es un servicio para monitoreo de todo tipo de servicios en la nube, como servidores, base de datos, funciones lambda, uso de RAM, rebotes de correos, fallos al enviar push y más. Como este servicio de AWS puede detectar cualquier fallo, evento o límite alcazado se puede configurar para avisarte cuando cierto evento ha ocurrido, claro siempre y cuando lo configures.
A continuación tienen una guía para crear alarmas, bajo cierto criterio. Crearemos una métrica (es el criterio o trigger de algún evento, en nuestro caso un error que se imprima en nuestra lógica) y cuando esta métrica se dispare haremos que nos envíe un email (puede ser un SMS, notificación push).

## 1. Crear la métrica

1. Ingresar a Cloudwatch Logs

![](https://github.com/softhysoftware/smiledu/blob/master/img/img1.jpg)


***

2. Crear Filtro

![](https://github.com/softhysoftware/smiledu/blob/master/img/img2.jpg)


***

3. Ingresar el patrón para detectar un error en nuestro caso buscamos por las palabras:
  * **Task timed out** Cuando la función sobrepasa el tiempo permitido, esto se configura en el .yml y tiene como máximo tiempo 5 minutos.

  * **error** Cuando se imprima la palabra error, por eso es conveniente dejar solo un console.log() en los catch de sus controladores y que dentro en el mensaje tenga la palabra error.

Texto a ingresar: 

`?"Task timed out" ?"error"`

![](https://github.com/softhysoftware/smiledu/blob/master/img/img3.jpg)


***

4. Ponerle el nombre a su filtro

`Task-timed-out-error`

* En _Metric namespace_ poner `Metricas_smiledu`
* En _Metric name_ poner el nombre con la siguiente nomenclatura: Metric_<<tu_funcion>>_errores
  Por ejemplo: `Metric_enviarReporte_errores`
* Finalmente Create Filter

![](https://github.com/softhysoftware/smiledu/blob/master/img/img4.jpg)
![](https://github.com/softhysoftware/smiledu/blob/master/img/img5.jpg)


***

5. Métrica creada

Verán una pantalla donde saldrán los datos de su métrica. Luego le darán click al link **Create alarm**
![](https://github.com/softhysoftware/smiledu/blob/master/img/img6.jpg)


***

## 2. Crear la alarma

1. Para crear la alarma llenar el formulario guiándose de la siguiente imagen.

    * **A**) Valor: 1 / Indica que si ocurre de 1 a más errores se ejecutará la alarma.
    * **B**) Valor: good (not breach...) / Indica que si no hay errores la alarma estará en estado OK (good)
    * **C**) Valor: 1 minute / Es el periodo en que la alarma busca por errores (cada minuto)
    * **D**) Valor: Sample count / Cada evento de errore cuenta como 1, se puede usar otros valores si se quieren usar agrupamientos
    * **E**) Valor: Errores_smiledu / Es un grupo creado con nuestros correos
    * **F**) Valor: los correos / Son los correos donde llegará la notificación, puede editarse esta lista.

**TIP:** En la descripción de la alarma pongan la ruta en cloudwatch de su log para poder encontrarlo más rápido.

Finalmente _Save Changes_
![](https://github.com/softhysoftware/smiledu/blob/master/img/img7.jpg)


***

2. Su alarma ha sido creada y deberían ver que el contador de OK sube.
![](https://github.com/softhysoftware/smiledu/blob/master/img/img8.jpg)


***

## 3. Editar la alarma

1. En cloudwatch ir a alarmas y aparecerá una tabla con todas las alarmas creadas.
![](https://github.com/softhysoftware/smiledu/blob/master/img/img9.jpg)


***

2. Pueden editar la alarma, lo más común es la lista de correos destinatarios.
![](https://github.com/softhysoftware/smiledu/blob/master/img/img10.jpg)