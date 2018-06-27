## Instalación
**1. Instalar serverless.**

    `npm install serverless`

Esto les crear unos archivos sls, sls.cmd, serverless, serverless.cmd en esta ruta C:\Users\diego\AppData\Roaming\npm

**2. Instalar serverless-http**

    `npm install --save express serverless-http`

**3. Instalar serverless-offline**

    `npm install --save-dev serverless-offline`

## FrontEnd
**1. Service.ts**
   * Importar la clase Globals
         `import {Globals} from './globals';`
   * Instanciar la clase Globals
         `private globals: Globals`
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
**1. Index.js**

   * En servidor/ **cambiar** el archivo _**index.js**_ por _**oldindex.js**_
   * Cambiar _**newindex.js por index.js**_
   * En servidor/middlewares/ cambiar _**authenticated.js**_ por _**oldauthenticated.js**_
   * Cambiar _**newauthenticated.js**_ por _**authenticated.js**_

**2. Serverless.yml**

   En este archivo van a poner todos las funciones que serán consumidas desde el front, si tienen una función que se usa dentro del back, no es necesario ponerla en el .yml

   El formato es el siguiente:

```
miFuncionBackEnd:
  handler: index.handler
  events:
    - http: 'GET /ruta/en/express/miFuncionBackEnd/'
```
**Recordar:** Todas las funciones de todos los módulos se pondrán en serverless.yml, solo con fines para poder correrlo en local. Para que las funciones sean deployadas en **Amazon Web Services (AWS)** se deberán crear microservicios, es decir un index.js acompañador de su serverless.yml, ambos archivos pueden llegar a contener hasta 35 funciones y deberán ser ubicados en la raíz.

**3. index_modulo-micro.yml**
   Para crear un microservicio tienen que crear un archivo index.js y un serverless.yml como todos los microservicios estarán presentes en una misma carpeta (servidor/) tendremos un problema con los nombres de archivo, para esto los index.js llevarán la siguiente nomenclatura.

```
index_**modulo**-**submodulo**+**correlativo**.js //Ejemplo: index_rrhh-colab1.js
```

***

_Para probar que este funcionando todo ok, correr serverless offline con el siguiente comando:_ 

`sls offline start`

Deberían ver el siguiente mensaje en la consola: Serverless: 

`Offline listening on http://localhost:3000`