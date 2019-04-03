El objetivo de usar layers es tener las dependencias npm en un solo lugar y que las funciones lambda reutilicen el layer, de esa manera no tener el node_modules repetido y pesado en cada función, lo que hacía a la plataforma muy pesada.

**Como requisito:** Tener serverless 1.34+; para actualizar, desinstalen y vuelvan a instalar el serverless de manera global -g


## 1. Serverless.yml

* **1.1 Excluir el node_modules**

Agregar lo siguiente en la raiz:
Con esto ya al hacer deploy ya no se subirán todos los node_modules pero si los mantendremos en nuestras locales para que todo sigan funcionando.

```yaml
package:
  exclude:
    - 'node_modules/**'
```
![](https://github.com/softhysoftware/smiledu/blob/master/img/img19.JPG)

* **1.2 Funciones routes**
Esta es la estructura que deben tener las funciones que son llamadas por api gateway.

```yaml
  getBasicValues:
    handler: index_${self:custom.customDomain.basePath}.handler
    events:
      - http:
          path: /api/general/getBasicValues/
          method: get
          cors : true
    layers:
      - ${cf:layers-dev.DependenciasLayerxport}
```

* **1.3 Funciones independientes (que no se invocan por api gateway sino por crons o invokeLambda)**
Estas funciones no tienen disponibles las variables de SSM, es por ello que en la sección 2 haremos un workaround, pero los layers si se necesitan tener linkeados.

```yaml
sendEmail:
    handler: index.sendEmail
    timeout: 30
    layers:
      - ${cf:layers-dev.DependenciasLayerxport}
```

## 2. index.js

* **2.1 ConnectBD()**

Si tuvieran la funcion `connectBD()` en sus index.js, modificarlo con lo siguiente:

Estas funciones no pueden acceder a las variables SSM tan facilmente, es por ello que hacemos este workaround para traer los datos y usamos `global.getParam`.

```javascript
function connectBD(__dominio, __functionName) {
    return new Promise( async (resolve, reject) => {
        if (isOffline) {
            let bd = require('./database.json');
            process.env.USUARIO_BD = bd.user;
            process.env.HOST_BD    = bd.host;
            process.env.PORT_BD    = bd.port;
            process.env.BD_PASS    = bd.pass;
        } else {
            await global.initDatabaseCredentials();
        }
        if (!global.pgpromise) {
            global.pgpromise = require("pg-promise")({
                noWarnings: false
            });
        }
        if (__dominio != global.__DB_TEST) {
            global.__STAGE = global.__STAGE_PROD;
        }
        global.__MARCA_LOG__ = `(${__dominio}) (${global.__STAGE}) (${__functionName})`;
        let __conexion = `postgres://${process.env.USUARIO_BD}:${process.env.BD_PASS}@${process.env.HOST_BD}:${process.env.PORT_BD}/${__dominio}`; 
        if (global.dbp) {
            let connString = global.dbp.$pool.options.connectionString;
            if (!connString.includes(__dominio) || global.dbp.$pool.ending) {
                global.dbp = global.pgpromise(__conexion);
            }
        } else {
            global.dbp = global.pgpromise(__conexion);
        }
        return resolve(true);
    });
}
```

* **2.2 ConnectBD() y await**

Si invocan a la función `connectBD()` ahora ponerle el await adelante:

```javascript
await connectBD(dominio, context.functionName);
```

* **2.3 Borrar variables**

Si al final de sus index.js tienen el siguiente bloque debe reemplazarse:

```javascript
if (!isOffline && request.socket.remoteAddress) {//en REMOTA y API Gateway
    process.env.USUARIO_BD = event.stageVariables.USUARIO_BD;
    process.env.BD_PASS = event.stageVariables.BD_PASS;
    process.env.HOST_BD = event.stageVariables.HOST_BD;
    process.env.PORT_BD = event.stageVariables.PORT_BD;
}
```
por
```javascript
if (!isOffline && request.socket.remoteAddress) {//en REMOTA y API Gateway
    await global.initDatabaseCredentials();
}
```
* **2.4 Inicializador de variables **
```javascript
global.initDatabaseCredentials = () => {
    return new Promise((resolve, reject) => {
        let AWS = require('aws-sdk');
        let ssm = new AWS.SSM();
        let params = {
            Names: [
              'USUARIO_BD',
              'BD_PASS',
              'HOST_BD',
              'PORT_BD'
            ]
        };
        ssm.getParameters(params, function(err, data) {
            if (err) return reject(err);
            else {
                let params = data.Parameters;
                for(let i of params) {
                    if(i.Name == 'BD_PASS') {
                        process.env.BD_PASS = i.Value;continue;
                    }
                    if(i.Name == 'HOST_BD') {
                        process.env.HOST_BD = i.Value;continue;
                    }
                    if(i.Name == 'PORT_BD') {
                        process.env.PORT_BD = i.Value;continue;
                    }
                    if(i.Name == 'USUARIO_BD') {
                        process.env.USUARIO_BD = i.Value;continue;
                    }
                }
                return resolve(true);
            }
        });
    });
}
```

## 3. AWS console

* **3.1 IAM**

Agregar el siguiente permiso (policy) **AmazonSSMFullAccess** a su microservicio

![](https://github.com/softhysoftware/smiledu/blob/master/img/img20.JPG)

* **3.2 API Gateway**

Borrar los stage variables

![](https://github.com/softhysoftware/smiledu/blob/master/img/img21.JPG)

## 4. Deploy

Al deployar verán que el tamaño del zip pesa 1.25Mbs aproximadamente.

## 5. Recomendaciones

- Si se agrega una nueva dependencia (npm) se tendrá que agregar al proyecto Dependencias que subiré a codecommit y luego desplegar el microservicio donde se use esa nueva dependencia, los demás micros o funciones que no la utilicen no será necesario redeployar.

- No acostumbrarse a manipular código en caliente, ayuda para emergencias y tests rápidos, pero no olvidar siempre actualizar sus locales y subirlas al git.

- Leer más sobre layers y SSM.

   https://medium.com/nordcloud-engineering/ssm-parameter-store-for-keeping-secrets-in-a-structured-way-53a25d48166a
   https://www.youtube.com/watch?v=aKD9Vftr6i4
   https://www.youtube.com/watch?v=QHbrEP1oN_I&t=316s
   https://serverless.com/blog/publish-aws-lambda-layers-serverless-framework/