#Un poco de historia...
Hasta octubre del 2021, las máquinas de lógica de producción contaban con la versión 6.10.3 de Node Js, lo que implicaba que nuestros códigos no permitían el uso de las mejoras que existen en la actualidad pues no eran soportadas, dentro de las mejoras disponibles en la actualidad está el uso de `async y await` evitando el uso de `callbacks`, esto en ocasiones se convierte en un problema para la visualización y mantención del código, tal como se muestra en la imagen posterior.

![Callbacks](https://github.com/pbernarduv/wiki_logica/blob/master/foto01.png)

Actualmente todas las máquinas de lógica de producción cuentan con la versión 14.17.0 de [Node JS](https://nodejs.org/es/), lo que nos permite usar en nuestros códigos `async y await`.

# Componentes de Lógica
Los `backend lógicas` son los únicos componente autorizados para conectarse a las bases de datos del motor `SQL Server`. Para ello, se debe declarar en el archivo _package.json_ de cada uno de ellos la librería [mssql](https://github.com/tediousjs/node-mssql) en la sección "dependencies".

En la actualidad existen dos versiones en uso de esta librería en nuestras componentes de lógica, las cuales son:

```js
// package.json
...
"dependencies": {
    ...
    "mssql": "^3.3.0",
    ...
},
...
```

Que corresponde a las lógicas construidas con el templateLogica cuando se utilizaba las versiones 6.10.x o 10.15.x de [Node JS](https://nodejs.org/es/).

y la segunda

```js
// package.json
...
"dependencies": {
    ...
    "mssql": "^7.1.3",
    ...
},
...
```
Que corresponde a la última actualización del templateLogica v2.2.3 basado en [Node JS](https://nodejs.org/es/) v 14.17.0.


# Llamadas a procedimientos almacenados: mssql v3.3.0
## Sin parámetros
```js
'use strict'

var sql = require('mssql');
var reply = require('../../base/utils/reply');

let buscarPersonas = async (request, response) => {
    try {
        // Conectarse a la base de datos Pregrado.
        let con = await sql.connect(global.config.ds_pregrado);

        // Ejecutar el procedimiento almacenado BASE_SELECT_PERSONAS.
        let result = await con.request().execute('BASE_SELECT_PERSONAS');

        let listPersonas = [];

        // Recorrer el resultado y dar formato a la salida.
        // Los datos se leen desde result[0]
        for (let i=0; i<result[0].length; i++) {
            listPersonas.push({
                rut: result[0][i]['rut'],
                nombres: result[0][i]['nombres'].trim(),
                paterno: result[0][i]['paterno'].trim(),
                materno: result[0][i]['materno'].trim()
            });
        }
        
        response.json(reply.ok(listPersonas));
    } catch(e) {
        response.json(reply.fatal(e));
    }
};
```
## Con parámetros
```js
'use strict'

var sql = require('mssql');
var reply = require('../../base/utils/reply');

let agregarPersona = async (request, response) => {
    try {
        let args = JSON.parse(request.body.arg === undefined ? "{}" : request.body.arg);
        // Aquí deben ir las valicaciones de los parámetros de entrada al servicio.

        // Conectarse a la base de datos Pregrado.
        let con = await sql.connect(global.config.ds_pregrado);

        // Ejecutar el procedimiento almacenado BASE_INSERT_PERSONA con los parámetros requeridos.
        let result = await con.request()
                            .input('RUT', sql.Int, parseInt(args.rut))
                            .input('PATERNO', sql.VarChar, args.paterno)
                            .input('MATERNO', sql.VarChar, args.materno)
                            .input('NOMBRES', sql.VarChar, args.nombres)
                            .execute('BASE_INSERT_PERSONA');

        response.json(reply.ok());
    } catch(e) {
        response.json(reply.fatal(e));
    }
};
```

# Llamadas a procedimientos almacenados: mssql v7.1.3
## Sin parámetros
```js
'use strict'

var sql = require('mssql');
var reply = require('../../base/utils/reply');

let buscarPersonas = async (request, response) => {
    try {
        // Conectarse a la base de datos Pregrado.
        let con = await sql.connect(global.config.ds_pregrado);

        // Ejecutar el procedimiento almacenado BASE_SELECT_PERSONAS.
        let result = await con.request().execute('BASE_SELECT_PERSONAS');

        let listPersonas = [];

        // Recorrer el resultado y dar formato a la salida.
        // Los datos se leen desde result.recordset
        for (let unaPersona of result.recordset) {
            listPersonas.push({
                rut: unaPersona.rut,
                nombres: unaPersona.nombres.trim(),
                paterno: unaPersona.paterno.trim(),
                materno: unaPersona.materno.trim()
            });
        }
        
        response.json(reply.ok(listPersonas));
    } catch(e) {
        response.json(reply.fatal(e));
    }
};
```

## Con parámetros
```js
'use strict'

var sql = require('mssql');
var reply = require('../../base/utils/reply');

let agregarPersona = async (request, response) => {
    try {
        let args = JSON.parse(request.body.arg === undefined ? "{}" : request.body.arg);
        // Aquí deben ir las valicaciones de los parámetros de entrada al servicio.
        
        // Conectarse a la base de datos Pregrado.
        let con = await sql.connect(global.config.ds_pregrado);

        // Ejecutar el procedimiento almacenado BASE_INSERT_PERSONA con los parámetros requeridos.
        let result = await con.request()
                            .input('RUT', sql.Int, parseInt(args.rut))
                            .input('PATERNO', sql.VarChar, args.paterno)
                            .input('MATERNO', sql.VarChar, args.materno)
                            .input('NOMBRES', sql.VarChar, args.nombres)
                            .execute('BASE_INSERT_PERSONA');

        // Repuesta del servicio donde se puede indicar la cantidad de filas afectadas por el SP (opcional).
        response.json(reply.ok({'insertado': (result.rowsAffected[0] > 0)}));
    } catch(e) {
        response.json(reply.fatal(e));
    }
};
```







--------.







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
