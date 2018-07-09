## Intro

AWS Cloudwatch es un servicio para monitoreo de todo tipo de servicios en la nuve, como servidores, base de datos, funciones lambda, uso de RAM, rebotes de correos, fallos al enviar push y más. Como este servicio de AWS puede detectar cualquier fallo, evento o límite alcazado se puede configurar para avisarte cuando cierto evento ha ocurrido, claro siempre y cuando lo configures.
A continuación tienen una guía para crear alarmas, bajo cierto criterio. Crearemos una métrica (es el criterio o trigger de algún evento, en nuestro caso un error que se imprima en nuestra lógica) y cuando esta métrica se dispare haremos que nos envíe un email (puede ser un SMS, notificación push).

## 1. Crear la métrica

1. Ingresar a Cloudwatch Logs

![](https://github.com/softhysoftware/smiledu/blob/master/img/img1.jpg)

2. Crear Filtro

![](https://github.com/softhysoftware/smiledu/blob/master/img/img2.jpg)

3. Ingresar el patrón para detectar un error en nuestro caso buscamos por las palabras:
  * **Task timed out** Cuando la función sobrepasa el tiempo permitido, esto se configura en el .yml y tiene como máximo tiempo 5 minutos.

  * **error** Cuando se imprima la palabra error, por eso es conveniente dejar solo un console.log() en los catch de sus controladores y que dentro en el mensaje tenga la palabra error.

Texto a ingresar: 

`?"Task timed out" ?"error"`

![](https://github.com/softhysoftware/smiledu/blob/master/img/img3.jpg)

4. Ponerle el nombre a su filtro

`Task-timed-out-error`

* En _Metric namespace_ hacer click en _Select existing namespace_ y seleccionar `Metricas_smiledu`
* En _Metric name_ poner el nombre con la siguiente nomenclatura: Metric_<<tu_funcion>>_errores
  Por ejemplo: `Metric_enviarReporte_errores`
* Finalmente Create Filter

![](https://github.com/softhysoftware/smiledu/blob/master/img/img4.jpg)
![](https://github.com/softhysoftware/smiledu/blob/master/img/img5.jpg)

5. Métrica creada

Verán una pantalla donde saldrán los datos de su métrica. Luego le darán click al link **Create alarm**
![](https://github.com/softhysoftware/smiledu/blob/master/img/img6.jpg)

## 2. Crear la alarma

## 3. Editar la alarma