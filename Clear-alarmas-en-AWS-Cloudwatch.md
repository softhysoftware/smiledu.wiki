## Intro

AWS Cloudwatch es un servicio para monitoreo de todo tipo de servicios en la nuve, como servidores, base de datos, funciones lambda, uso de RAM, rebotes de correos, fallos al enviar push y más. Como este servicio de AWS puede detectar cualquier fallo, evento o límite alcazado se puede configurar para avisarte cuando cierto evento ha ocurrido, claro siempre y cuando lo configures.
A continuación tienen una guía para crear alarmas, bajo cierto criterio. Crearemos una métrica (es el criterio o trigger de algún evento, en nuestro caso un error que se imprima en nuestra lógica) y cuando esta métrica se dispare haremos que nos envíe un email (puede ser un SMS, notificación push).

## 1. Crear la métrica

1. Ingresar a Cloudwatch Logs

![](https://github.com/softhysoftware/smiledu/blob/master/img/img1.jpg)

## 2. Crear la alarma

## 3. Editar la alarma