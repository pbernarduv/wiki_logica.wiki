# Un poco de historia...
Hasta octubre de 2021, las máquinas de lógica de producción contaban con la versión 6.10.3 de [Node JS](https://nodejs.org/es/), lo que implicaba que nuestros códigos no permitían el uso de las mejoras que existen en la actualidad pues no eran soportadas, dentro de las mejoras disponibles en la actualidad está el uso de `async y await` evitando el uso de `callbacks`, esto en ocasiones se convierte en un problema para la visualización y mantención del código, tal como se muestra en la imagen posterior.

<img src="https://lh3.googleusercontent.com/z2leth4Twnfv-BsbJaMzVoX7gqYytaBl6wR97Vo1VUSA-Dhvy1MzFOTdTcEJfeUD0CUxIB2g7TB_4jTdvw=w600-h450-rw">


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

Debido a la diferencia en las versiones de la librería existen dos formas de `leer` los resultados desde la base de datos, los cuales se explican a continuación para cada versión de [mssql](https://github.com/tediousjs/node-mssql)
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
