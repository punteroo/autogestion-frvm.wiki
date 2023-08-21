Para consumir el paquete, se debe estar utilizando en un ambiente de **Node** en servidor. Se puede instalar utilizando `npm` o `yarn` en tu proyecto de preferencia:
```bash
# npm
$ npm i --save autogestion-frvm

# yarn
$ yarn add autogestion-frvm
```

## Inicio de Sesión / Autenticación
El paquete exporta el mismo cliente que wrappea todas las funciones del autogestión. Pero para poder consumirlo, tenés que autenticarte con tu usuario y contraseña de autogestión. Un ejemplo de autenticación e inicialización del cliente sería:
```js
// Usando Javascript
const { Autogestion } = require('autogestion-frvm');

const { AUTOGESTION_USER, AUTOGESTION_PASSWORD } = process.env;
const cliente = new Autogestion(AUTOGESTION_USER, AUTOGESTION_PASSWORD);

cliente.authenticate().then((student) => {
     console.log(`Iniciada la sesión como ${student.nick}.`);
});
```
```ts
// Usando Typescript
import { Autogestion, Student } from 'autogestion-frvm';

const { AUTOGESTION_USER, AUTOGESTION_PASSWORD } = process.env;
const cliente = new Autogestion(AUTOGESTION_USER, AUTOGESTION_PASSWORD);

cliente.authenticate().then((student: Student) => {
     console.log(`Iniciada la sesión como ${student.nick}.`);
});
```

Si estás pensando consumir este cliente en otros ambientes, tenés a disposición el cambio manual de usuario y contraseña de la misma instancia para re-autenticar tu cliente con lo que quieras.