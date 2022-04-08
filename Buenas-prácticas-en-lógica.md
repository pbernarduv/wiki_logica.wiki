# Reutilización de componentes de lógica
Hay que recordar que en el caso de las lógicas estas pueden llegar a ser altamente reutilizadas, por lo que debemos tener presente que un servicio que se construya puede ser usado en algún momento por otra aplicación totalmente distinta a la nuestra, por lo que es importante que el servicio sea pensado y escrito tomando este punto en consideración.
Para ello debemos establecer ciertos criterios de lo que se entenderá como una buena práctica.


Problemas detectados, la mayoría son lógicas antiguas, pero hay que evitar replicarlas en las nuevas.


No se dispone de comentarios de que hace cada servicio, lo que muchas veces dificulta saber si el servicio que encontramos nos sirve.
Falta de validación de parámetros.
Falta de mapeo de datos.
Aplicar trim a datos de tipo cadena.
No devolver null como respuesta a un servicio.
No retornar mensajes de tipo "No encontrado" al no encontrar datos.
Las fechas que sean DATE o DATETIME en BD devolver en formato JSON, no como texto.
Evitar devolver 'SIN INFORMACION' o similar cuando un campo no se encuentre valor.
Evitar devolver recordset[0][0]
No mezclar peras con manzanas.


```js
var con = new sql.Connection(global.config.ds_pregrado, function (err) {
    new sql.Request(con)
    .input('RUT_ALUMNO', sql.Int, parseInt(args.rut_Alumno))
    .execute('PA_CARRERAS_ALUMNO').then(function (recordsets) {
        var carreras = [];

        if (recordsets[0].length > 0) {
            for (var i = 0; i < recordsets[0].length; i++) {
                var reg = recordsets[0][i];

                var rrss = {
                    "cod_program": reg['COD_PROGRAMA'],
                    "facultad": reg['FACULTAD'].trim(),
                    "campus": reg['CAMPUS'].trim(),
                    "rut_alumno": reg['RUT_ALUMNO'],
                    "nombre": reg['NOMBRE'].trim(),
                    "grado_academico": reg['GRADO_ACADEMICO'],
                    "num_decreto": reg['NUM_DECRETO'].trim(),
                    "fecha_ingreso": reg['FECHA_INGRESO'],
                    "fecha_mat": reg['FECHA_MAT']
                };

                carreras.push(rrss);
            }

            response.json(reply.ok(carreras));
        } else {
            response.json(reply.ok()); // --> No debe estar esto
        }
    })
    .catch(function (err) {
        response.json(reply.fatal(err));
    });
});
```

Salida correcta del servicio

```js
...
        var carreras = [];

        if (recordsets[0].length > 0) {
            for (var i = 0; i < recordsets[0].length; i++) {
                var reg = recordsets[0][i];

                var rrss = {
                    "cod_program": reg['COD_PROGRAMA'],
                    "facultad": reg['FACULTAD'].trim(),
                    "campus": reg['CAMPUS'].trim(),
                    "rut_alumno": reg['RUT_ALUMNO'],
                    "nombre": reg['NOMBRE'].trim(),
                    "grado_academico": reg['GRADO_ACADEMICO'],
                    "num_decreto": reg['NUM_DECRETO'].trim(),
                    "fecha_ingreso": reg['FECHA_INGRESO'],
                    "fecha_mat": reg['FECHA_MAT']
                };

                carreras.push(rrss);
            }
        }

        response.json(reply.ok(carreras));
...
```
