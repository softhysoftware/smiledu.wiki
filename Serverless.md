## Instalación
**1. Instalar serverless.**

```
npm install -g serverless
```

**Nota:** Si les sale el error sls command not found consideren agregar a sus variables de entorno (Path) la siguiente ruta: `C:\Users\tu_usuario\AppData\Roaming\npm`

Esto les creará los archivos sls, sls.cmd, serverless, serverless.cmd en esta ruta C:\Users\miusuario\AppData\Roaming\npm

**2. Instalar serverless-http**

```
npm install --save express serverless-http
```

**3. Instalar serverless-offline**

```
npm install --save-dev serverless-offline
```

## FrontEnd
**1. Service.ts**
   * Importar la clase Globals `import {Globals} from './globals';`
   * Instanciar la clase Globals `private globals: Globals`
   * Reemplazar `this.url` por `this.globals.__URL_BACKEND__`

**2. Ejemplo de un service.ts**
```javascript
import { Injectable, Inject } from "@angular/core";
import { Observable } from "rxjs";
import { HeadersService } from "./core/headers.service";

import { HttpClient, HttpParams } from "@angular/common/http";
import {Globals} from './globals';

@Injectable()
export class AppService{
    
    public header:any;

    constructor(
        public _headersSrv: HeadersService,
        public _httpClient: HttpClient,
        private globals: Globals
    ) {
        this.header = this._headersSrv.buildService();
    }

    getTreePermissions(person, role, flg_clave, token) : Observable<any> {
        let Params = new HttpParams();
        Params = Params.append('id_persona', person);
        Params = Params.append('id_rol'    , role);
        Params = Params.append('flg_clave' , flg_clave);
        Params = Params.append('token'     , token);
        //Variable pathMap es temporal hasta que se termine de migrar todo a serverless
        let pathMap = (this.globals.__URL_BACKEND__ != this.globals.__LOCAL_BACKEND__ ) ? '/base' : '/base';
        return this._httpClient.get(`${this.globals.__URL_BACKEND__}${pathMap}/api/utils/utiles/getPermisosByUser`, { params: Params });
    }

    validateToken(obj) : Observable<any> {
        //Variable pathMap es temporal hasta que se termine de migrar todo a serverless
        let pathMap = (this.globals.__URL_BACKEND__ != this.globals.__LOCAL_BACKEND__ ) ? '/base' : '/base';
        return this._httpClient.post(this.globals.__URL_BACKEND__+pathMap+'/api/general/validateToken', obj, this.header);
    }
}
```


## BackEnd
**1. Adios app.js, index.js y authenticated.js**

   * En servidor/ **cambiar** el archivo _**index.js**_ por _**oldindex.js**_
   * Cambiar _**newindex.js por index.js**_
   * En servidor/middlewares/ cambiar _**authenticated.js**_ por _**oldauthenticated.js**_
   * Cambiar _**newauthenticated.js**_ por _**authenticated.js**_

**2. Serverless.yml**

   En este archivo van a poner todos las funciones que serán consumidas desde el front, si tienen una función que se usa dentro del back, no es necesario ponerla en el .yml

   El formato es el siguiente:

```yaml
miFuncionBackEnd:
  handler: index.handler
  events:
    - http: 'GET /ruta/en/express/miFuncionBackEnd/'
```
**Recordar:** Todas las funciones de todos los módulos se pondrán en serverless.yml, solo con fines para poder correrlo en local. Para que las funciones sean deployadas en **Amazon Web Services (AWS)** se deberán crear microservicios, es decir un index.js acompañador de su serverless.yml, ambos archivos pueden llegar a contener hasta 35 funciones y deberán ser ubicados en la raíz.

**Nomenclatura del yml:** 

```
serverless_<<modulo>>-<<submodulo>><<correlativo>>.yml
```

En custom.customDomain.basePath pondrán el mismo nombre que su archivo 

`<<modulo>>-<<submodulo>><<correlativo>>`


```yaml
service: smiledu-backend-${self:custom.customDomain.basePath}

provider:
  name: aws
  runtime: nodejs6.10
  stage: test
  region: us-east-1
  environment:
    BASE_PATH: ${self:custom.customDomain.basePath}

plugins:
  - serverless-offline
  - serverless-domain-manager

custom:
  domains:
    prod: api.smiledu.pe
    test: api-test.smiledu.pe
  customDomain:
    domainName: ${self:custom.domains.${self:provider.stage}} # Change this to your domain.
    basePath: 'rrhh-colab2' # This will be prefixed to all routes
    stage: ${self:provider.stage}
    createRoute53Record: true

functions:
# TALENTO HUMANO - COLABORADOR
  getInfoMedica:
    handler: index_${self:custom.customDomain.basePath}.handler
    events:
      - http: 'POST /api/rrhh/colaborador/getInfoMedica/'
```

***

**3. index.js**
   Para crear un microservicio tienen que crear un archivo index.js y un serverless.yml, como todos los microservicios estarán presentes en una misma carpeta (servidor/) tendremos un problema con los nombres de archivo, para esto los index.js tendrán la siguiente nomenclatura.


```
index_<<modulo>>-<<submodulo>><<correlativo>>.js //Ejemplo: index_rrhh-colab1.js
```

Deben tomar como plantilla el index.js y solo poner en `app.use()` solo los routes que quieran referenciar en su serverless.yml

**Ejemplo:**

```javascript
'use strict'

const serverless = require('serverless-http');
require('./config/constants');
require('./middlewares/authenticated');
require('./helpers/validacion_helper');
require('./helpers/util_helper');

global._encryptor = require('simple-encryptor')('secret_server_key');
global.jwt        = require('jwt-simple');

var express    = require('express'),
    app        = express(),
    bodyParser = require('body-parser'),
    cors       = require('cors'),
    path       = require('path');
let isOffline = process.env.IS_OFFLINE;//Para hacer logica si quieren diferencian local de remota

app.use(cors())
   .use(bodyParser.urlencoded({ extended:false }))
   .use(bodyParser.json());

var tesoreria_module = require('./modulos/tesoreria/config/tesoreria_module'),
    bsc_module       = require('./modulos/bsc/config/bsc_module'),
    rrhh_module      = require('./modulos/rrhh/config/rrhh_module'),
    matricula_module = require('./modulos/matricula/config/matricula_module'),
    plan_inst_module = require('./modulos/plan_inst/config/plan_inst_module'),
    r_utils          = require('./routes/r_utils'),
    utils_module     = require('./modulos/utils/config/utils_module');

//Limitar a solo lo que pondran en su serverless.yml
app.use(`/base/api/general`, r_utils)
   .use('/api/tesoreria'   , tesoreria_module)
   .use('/api/bsc'         , bsc_module)
   .use('/rrhh-colab1/api/rrhh', rrhh_module)
   .use('/rrhh-colab2/api/rrhh', rrhh_module)
   .use('/api/matricula' , matricula_module)
   .use('/api/plan_inst' , plan_inst_module)
   .use('/base/api/utils', utils_module);

module.exports.handler = serverless(app, {
    request: function(request, event, context) {
	let origin = request.headers.origin;
        if(!origin) {
            global.__DATABASE__ = global.__DB_LOCAL;
        } else {
            origin = origin.split('.')[0];
            let char = '//';
            let idx  = origin.indexOf(char);
            origin   = origin.substring( (idx + char.length), origin.length);
            console.log('index.js -> originFinal: '+origin);
            if(origin.includes('localhost') || origin.includes('192') ) {
                global.__DATABASE__ = global.__DB_LOCAL;
            } else if(origin.includes('avantgard3') ) {
                global.__DATABASE__ = global.__DB_TEST;
            } else if(origin == 'avantgard2') {//Temporal hasta que no sea hibrido
                global.__DATABASE__ = global.__DB_PROD;
            } else {//Cuando deje de ser hibrido
                global.__DATABASE__ = origin;
            }
        }
        if(!process.env.IS_OFFLINE && request.socket.remoteAddress) {//en REMOTA y API Gateway
          	process.env.USUARIO_BD = event.stageVariables.USUARIO_BD;
          	process.env.BD_PASS    = event.stageVariables.BD_PASS;
          	process.env.HOST_BD    = event.stageVariables.HOST_BD;
          	process.env.PORT_BD    = event.stageVariables.PORT_BD;
        }
    }
})
```

***



Para probar que este funcionando todo ok, correr serverless offline con el siguiente comando:

`sls offline start`

Deberían ver el siguiente mensaje en la consola: Serverless: 

`Offline listening on http://localhost:3000`

## Deploy
1. Poner el archivo credentials en `C:\Users\miusuario\.aws` e ingresar las credenciales de AWS
2. Activar bash como Terminal interno

   * En Visual Code *File > Preferences > Settings*
   * Agregar `"terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe"`

3. Ingresar `./deploy.sh mi_microservicio`

## Cloudwatch Logs
1. Logearse en: https://softhy.signin.aws.amazon.com/console
2. Buscar el servicio Cloudwatch
3. Ubicar Logs en el panel de la izquierda y entrar
4. Filtrar los LogsGroups ingresando el siguiente sufijo en la caja de texto

    `/aws/lambda/smiledu-backend-`