Amazon ElastiCache para Memcached es un servicio de almacén de clave-valor en memoria compatible con Memcached que se puede utilizar como caché o almacén de datos. Ofrece el rendimiento, la facilidad de uso y la simplicidad de Memcached. ElastiCache para Memcached es escalable, seguro y está completamente administrado, lo que lo transforma en el candidato ideal para casos de uso en los que los datos de acceso frecuente deben permanecer en memoria. Es una excelente opción para casos de uso de la web, aplicaciones móviles, videojuegos, tecnología publicitaria y E-Commerce. [Link](https://aws.amazon.com/es/elasticache/memcached/)

## YAML

Para usar memcached se tiene que configurar en el .yml, se tiene que agregar a qué VPC conectarse, la configuración es sencilla y se detecta automáticamente si es test o prod.

```yml
vpc: ${file(config-${self:provider.stage}.yml):vpc}
```

Finalmente quedaría de la siguiente manera:

```yml
  loginGeneral:
    handler: index_${self:custom.customDomain.basePath}.handler
    events:
      - http:
          path: /api/general/loginGeneral
          method: post
          cors : true
    vpc: ${file(config-${self:provider.stage}.yml):vpc}
```

## IAM (permisos)

Al microservicio se le agrega el siguiente permiso: **AWSLambdaVPCAccessExecutionRole**

## Código

Para usar memcached se ha creado una clase que tiene dos funciones `__set` para grabar un valor y `__get` para obtener el valor guardado usando una clave.
La idea es verificar primero si la clave existe usando `__get`, si no existe se consulta de Base de datos y el valor obtenido se guarda en cache usando `__set` para que en una siguiente acción ya tener el valor y no ir a base de datos de esa manera agilizando el backend.

La función `__get` pide solo un parámetro (clave).

La función `__set` pide tres parámetros
* **clave:** Llave única con la que se guardará un valor, si se usa la misma reemplazará un valor previamente guardado. (Límite 256 caracteres).
* **clave:** Valora guardar (1MB límite)
* **tiempo:** Duración en segundos que se mantiene vivo el valor guardado.

La librería que se usa es [memcached npm](https://www.npmjs.com/package/memcached), pueden agregarse más funciones conforme vayan apareciendo más casos.

**Estándar y nomenclatura**

Las claves tienen que ser únicas ya que si se usa una igual el valor será sobre-escrito, para ello se usará la siguiente nomenclatura.

`colegio.id_usuario.tipo_usuario.clave`

Ejemplo de uso:

```javascript
let permisos = [];
if(!process.env.IS_OFFLINE) {//Solo aplica el uso en remota
    let mem = require('../modulos/utils/utiles/c_memcached');
    let clave = global.__DATABASE__+'.'+id_usuario+'.'+tipo_usuario+'.'+'PERMISOS';
    permisos = await mem.__get(clave); // Se trae de cache
    if(!permisos) {//No es necesario ir a BD si hay valores
        permisos = await traerDatadeBaseDatos();
        await mem.__set(clave, perms, 3600);//3600 segundos es 1 hora (solo un ejemplo)
    }
} else {//En la local ir a BD siempre
    permisos = await traerDatadeBaseDatos();
}
```

## Refrescar datos guardados

Para actualiar los datos registrados en cache es necesario invalidar o borrar los datos, la primera forma es esperar a que transcurra el tiempo de vida que se le dio a la variable. Si se desea refrescar su valor antes de que expire es necesario hacerlo a mano y para esto se tiene que tener que implementar un proceso de eliminación de variables. Por ejemplo: si se guardó en cache el histórico de deudas de un estudiante cuando se haga un pago de las deudas del estudiante asegurarse de limpiar todas las variables que guarden estos datos.

Esto es una tarea compleja ya que se tendrán valores en común para todo un colegio como colegio.color, colegio.logo, etc y valores asignados a un usuario en específico colegio.id_usuario y remover el cache de todos los usuario sería una tarea ardua, es por eso que se tiene que elegir un tiempo de vida razonable y los datos a guardar que no sean volátiles.

## Lo que falta

Si el servidor memcached se satura o no acepta conexiones no debería generar errores y pasar directamente a la base de datos para no perder la funcionalidad.