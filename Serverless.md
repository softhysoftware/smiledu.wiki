## Instalación
**1. Instalar serverless.**

    `npm install serverless`

Esto les crear unos archivos sls, sls.cmd, serverless, serverless.cmd en esta ruta C:\Users\diego\AppData\Roaming\npm

**2. Instalar serverless-http**

    `npm install --save express serverless-http`

**3. Instalar serverless-offline**

    `npm install --save-dev serverless-offline`

_Para probar que este funcionando todo ok, correr serverless offline con el siguiente comando:_ 

`sls offline start`

Deberían ver el siguiente mensaje en la consola: Serverless: Offline listening on http://localhost:3000

## FrontEnd
**1. Service.ts**
   * Importar la clase Globals
         `import {Globals} from './globals';`
   * Instanciar la clase Globals
         `private globals: Globals`
   * Reemplazar `this.url` por `this.globals.__URL_BACKEND__`

## BackEnd
**1. Index.js**
**2. Serverless.yml**
**3. index_modulo-micro.yml**