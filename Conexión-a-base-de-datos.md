Los `backend lógicas` son los únicos servicios autorizados para hacer conexión a base de datos a través del motor `SQL`. Para ello, el servicios debe poseer la librería `mssql` declarada "dependencies" de package.json .

En la actualidad hay dos versiones en uso de esta librería los cuales son:

```js
// package.json
...
"dependencies": {
    "mssql": "^3.3.0",
},
...
```

y

```js
// package.json
...
"dependencies": {
    "mssql": "^7.1.3",
},
...
```



Los `backend lógicas` son los únicos servicios autorizados para hacer conexión a base de datos a través del motor `SQL`. Para ello, el servicios debe poseer la librería `mssql` declarada "dependencies" de package.json .

```js
// package.json
...
"dependencies": {
    "mssql": "^3.3.0",
},
...
```

> [https://www.npmjs.com/package/mssql](https://www.npmjs.com/package/mssql)

# Ejemplos

Para los siguientes ejemplos, se utiliza (y se recomienda) ocupar métodos sincrónicos (async/await).

## Procedimientos de almacenado: sin parámetros

```js
"use strict";

var sql = require("mssql");
var reply = require("../../base/utils/reply");

let testService = async (request, response) => {
  try {
     // - Establecer conexión con sql server
     // Los datos de conexion estan almacenados en global.config.ds_<nombreDataStorage>, ej: pregrado
     let con = await sql.connect(global.config.ds_pregrado)

     // - Ejecutar procedimiento
     let datos = await con.request().execute("STORE_PROCEDURE");

     // Salida
     response.json(reply.ok(datos[0]));
  } catch (e) {
    response.json(reply.fatal(e));
  }
};
```

## Procedimientos de almacenado: con parámetros

```js
"use strict";

var sql = require("mssql");
var reply = require("../../base/utils/reply");
var validador = require("../../base/utils/validador");

let testService = async (request, response) => {
  try {
     
     // Capturar parametros desde request
     let args = JSON.parse(
         request.body.arg === undefined ? "{}" : request.body.arg
     );
     // Validación de datos del request
     let msg = validador.validarParametro(args, "numero", "param", true);

    if (msg == "") {
      // - Establecer conexión con sql server
      // Los datos de conexion estan almacenados en global.config.ds_<nombreDataStorage>, ej: pregrado
      let con = await sql.connect(global.config.ds_pregrado)

      // - Ejecutar procedimiento
      let datos = await con
        .request()
        .input("PARAM", sql.Int, args.param)
        .execute("STORE_PROCEDURE");

      // Salida
      response.json(reply.ok(datos[0]));
    } else {
      response.json(reply.error(msg));
    }
  } catch (e) {
    response.json(reply.fatal(e));
  }
};
```

## Querys: sin parámetros

```js
"use strict";

var sql = require("mssql");
var reply = require("../../base/utils/reply");

let testService = async (request, response) => {
  try {
     // - Establecer conexión con sql server
     // Los datos de conexion estan almacenados en global.config.ds_<nombreDataStorage>, ej: pregrado
     let con = await sql.connect(global.config.ds_pregrado)

     // - Ejecutar query
     let datos = await con.request().query(`SELECT * FROM TABLE WHERE PARAM = 1`);

     // Salida
     response.json(reply.ok(datos));
  } catch (e) {
    response.json(reply.fatal(e));
  }
};
```

## Querys: con parámetros

```js
"use strict";

var sql = require("mssql");
var reply = require("../../base/utils/reply");
var validador = require("../../base/utils/validador");

let testService = async (request, response) => {
  try {
     
     // Capturar parametros desde request
     let args = JSON.parse(
         request.body.arg === undefined ? "{}" : request.body.arg
     );
     // Validación de datos del request
     let msg = validador.validarParametro(args, "numero", "param", true);

    if (msg == "") {
      // - Establecer conexión con sql server
      // Los datos de conexion estan almacenados en global.config.ds_<nombreDataStorage>, ej: pregrado
      let con = await sql.connect(global.config.ds_pregrado)

      // - Ejecutar query (método 1)
      let datos = await con
        .request()
        .input('param_var', sql.Int, args.param)
        .query('SELECT * FROM TABLE WHERE PARAM = @param_var')
      
      // - Ejecutar query (método 2)
      let datos = await con
        .request()
        .query(`SELECT * FROM TABLE WHERE PARAM = ${args.param}`)

      // Salida
      response.json(reply.ok(datos[0]));
    } else {
      response.json(reply.error(msg));
    }
  } catch (e) {
    response.json(reply.fatal(e));
  }
};
```
