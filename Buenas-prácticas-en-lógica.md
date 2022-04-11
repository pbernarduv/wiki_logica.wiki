# Reutilización de componentes de lógica
Hay que recordar que en el caso de las lógicas estas pueden llegar a ser altamente reutilizadas, por lo que debemos tener presente que un servicio que se construya puede ser usado en algún momento por otra aplicación totalmente distinta a la nuestra, por lo que es importante que el servicio sea pensado y escrito tomando este punto en consideración.
Para ello debemos establecer ciertos criterios de lo que se entenderá como una buena práctica.


Problemas detectados, la mayoría son lógicas antiguas, pero hay que evitar replicarlas en las nuevas.


### 1. No se dispone de comentarios de que hace cada servicio, lo que muchas veces dificulta saber si el servicio que encontramos nos sirve.
### 2. Falta de validación de parámetros.
### 3. No devolver null como respuesta a un servicio.

```js
function getAlumno(request, response) {
    try {
        var rut = JSON.parse(request.body.arg).rut;
        var con = new sql.Connection(global.config.ds_pregrado, function (err) {
            var stmt = new sql.Request(con);
            stmt.input('RUT_ALUMNO', sql.Int, rut);
            stmt.execute('PG_DATOS_ALUMNO').then(function (recordset) {
                if (recordset[0].length != 0) {
                    for (var i = 0; i < recordset[0].length; i++) {
                        recordset[0][i]["PATERNO"] = recordset[0][i]["PATERNO"].trim();
                        recordset[0][i]["MATERNO"] = recordset[0][i]["MATERNO"].trim();
                        recordset[0][i]["NOMBRES"] = recordset[0][i]["NOMBRES"].trim();
                        recordset[0][i]["ESTADOCIVIL"] = recordset[0][i]["ESTADOCIVIL"].trim();
                        recordset[0][i]["CORREO_UV"] = recordset[0][i]["CORREO_UV"].trim();
                        recordset[0][i]["CORREO"] = recordset[0][i]["CORREO"].trim();
                    }
                    response.status(200).json(reply.ok(recordset[0][0])); // --> No mapea todos lo campos
                } else {
                    response.status(200).json(reply.ok(null)); // --> Evitar hacer esto
                }
            }).catch(function (err) {
                response.status(200).json(reply.fatal(err));
            });
        });
        con.on('error', function (err) {
            response.status(200).json(reply.fatal(err));
        });
    } catch (e) {
        response.status(200).json(reply.fatal(e));
    }
}

--Respuesta cuando se llama sin parámetros
{
    "status": "ERROR",
    "error": {
        "type": "FATAL",
        "level": "MEDIO",
        "message": {}
    }
}

--Repuesta cuando se llama con parámetros
{
    "status": "OK",
    "data": {
        "RUT_ALUMNO": 18066080,
        "DV": "1",
        "PATERNO": "BARAHONA",
        "MATERNO": "MIRANDA",
        "NOMBRES": "KARLA NICOLE",
        "ESTADOCIVIL": "NO INGRESADO",
        "SEXO": "FEMENINO",
        "FECHANAC": 19920826,
        "CORREO_UV": "KARLA.BARAHONA@ALUMNOS.UV.CL",
        "CORREO": "karla.barahona.miranda@gmail.com",
        "AÑOINGRESO": "2022",
        "FONOALUMNO": "0",
        "CELULARALUMNO": "942035574"
    }
}

--Respuesta cuando se llama con un alumno que no existe.
{
    "status": "OK"
}
```

### 4. Falta de mapeo de datos.
### 5. No se aplica trim a datos de tipo cadena.
### 6. Evitar devolver recordset[0][0]
```js
var con = new sql.Connection(global.config.ds_pregrado, function (err) {
    new sql.Request(con)
    .input('cod_programa', sql.Int, args.cod_programa)
    .input('cod_asignatura', sql.VarChar, args.cod_asignatura)
    .input('cod_tema', sql.VarChar, args.cod_tema)
    .input('seccion', sql.Int, args.seccion)
    .input('rut_acade', sql.Int, args.rut_academico)
    .input('periodo', sql.Int, args.periodo)
    .input('semestre', sql.Int, args.semestre)
    .execute('TR_ASIG_ACADEMICO').then(function (recordsets) {
        response.json(reply.ok(recordsets[0][0]));
    })
    .catch(function (err) {
        response.json(reply.fatal(err));
    });
});

con.on('error', function (err) {
    response.json(reply.fatal(err));
});

--Respuesta del servicio
{
    "status": "OK",
    "data": {
        "cod_programa": 400503104,
        "carrera": 19088,
        "nomCarrera": "INGENIERÍA EN NEGOCIOS INTERNACIONALES                                                                                        ",
        "decreto": "Res.Ex.4308 INI               ",
        "cod_asignatura": "FFF2278",
        "cod_tema": "FFF2278",
        "cod_externo": "INI113         ",
        "nom_asignatura": "INFORMÁTICA PARA LOS NEGOCIOS                                                                                             ",
        "tema": "                                                                                                                                    ",
        "seccion": 3,
        "per_acade": 2022,
        "fecha_ini": 20220307,
        "semestre": 1,
        "rut_acade": 14409041,
        "paternoAcade": "RAMOS               ",
        "maternoAcade": "MAGNA               ",
        "nombreAcade": "ANDRES                        ",
        "cierre": 0
    }
}
```

### 7. No retornar mensajes de tipo "No encontrado" al no encontrar datos.
### 8. Las fechas que sean DATE o DATETIME en BD devolver en formato JSON, no como texto.
### 9. Evitar devolver 'SIN INFORMACION' o similar cuando un campo no se encuentre valor.



### 10. No mezclar peras con manzanas.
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
