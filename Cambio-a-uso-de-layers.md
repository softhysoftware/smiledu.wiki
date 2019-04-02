## 1. Serverless.yml


* **1.1 Settings y environment**

Agregar lo siguiente dentro del objeto custom:

```yaml
settings:
    USUARIO_BD: ${ssm:USUARIO_BD}
    BD_PASS   : ${ssm:BD_PASS}
    HOST_BD   : ${ssm:HOST_BD}
    PORT_BD   : ${ssm:PORT_BD}
```
Agregar lo siguiente dentro de provider:
```yaml
environment: ${self:custom.settings}
```

* **1.2 Excluir el node_modules**

Agregar lo siguiente en la raiz:

```yaml
package:
  exclude:
    - 'node_modules/**'
```

* **1.3 Funciones routes**

```yaml
  getBasicValues:
    handler: index.handler
    events:
      - http:
          path: /api/general/getBasicValues/
          method: get
          cors : true
    layers:
      - ${cf:layers-dev.DependenciasLayerxport}
```

* **1.4 Funciones independientes**

```yaml
sendEmail:
    handler: index.sendEmail
    timeout: 30
    layers:
      - ${cf:layers-dev.DependenciasLayerxport}
```

## 2. index.js

* **2.1 ConnectBD()**

* **2.2 ConnectBD() y await**

* **2.3 Borrar variables**

## 3. AWS console

* **3.1 IAM**

* **3.2 API Gateway**
