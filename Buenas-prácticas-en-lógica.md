# Buenas prácticas en componentes de lógica
Es importante recordar que para el caso de las lógicas éstas son de uso transversal y por lo mismo pueden llegar a ser _**altamente reutilizadas**_, debemos tener presente que un servicio que se construya para una aplicación en particular, puede ser usado en algún momento por cualquier otra totalmente distinta a la nuestra, por lo que hay que tener este punto en consideración cuando el servicio sea pensado y escrito.
Para ello debemos establecer ciertos criterios de lo que se entenderá como una buena práctica.


En base a consultas, inquietudes y problemas por parte del equipo de desarrollo nació la necesidad de revisar algunas situaciones en particular y se detectó algunos "vicios" o comportamientos en el código, si bien la mayoría son en lógicas más bien antiguas, hay que evitar replicar estas costumbres a las nuevas, debido al alto grado de copy/paste que se hace al codificar. En base a esto se enumeran una serie de buenas prácticas que debemos tener presente al momento de hacer nuestros códigos.



#### 1. Comentar la funcionalidad del servicio, solo si este aporta al entendimiento del mismo.
#### 2. Validar parámetros de entrada al servicio.
#### 3. Evitar devolver null como respuesta de un servicio.
#### 4. Evitar retornar mensajes del tipo "No encontrado" al no encontrar datos.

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
                    response.status(200).json(reply.ok(recordset[0][0]));
                } else {
                    response.status(200).json(reply.ok(null)); // --> Evitar hacer esto
                    // response.json(reply.error("Alumno no encontrado.")); // --> Esto tampoco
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

-- Respuesta cuando se llama sin parámetros.
{
    "status": "ERROR",
    "error": {
        "type": "FATAL",
        "level": "MEDIO",
        "message": {}
    }
}

-- Respuesta cuando se llama con parámetros.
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

-- Respuesta cuando se llama con un rut que no existe como alumno.
{
    "status": "OK"
}

-- Respuesta alternativa.
{
    "status": "ERROR",
    "error": {
        "type": "ERROR",
        "level": "MEDIO",
        "message": "Alumno no encontrado."
    }
}

-- Respuesta esperada cuando no se encuentre información.
{
    "status": "OK",
    "data": {} // [] --> En el caso de que el servicio devolviese una lista.
}
```

#### 5. Mapear datos.
#### 6. Aplicar trim a datos de tipo string.
#### 7. Evitar devolver recordsets[0][0].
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
        // ¿Qué atributos devuelve el servicio?
        response.json(reply.ok(recordsets[0][0])); // --> Evitar esto
    })
    .catch(function (err) {
        response.json(reply.fatal(err));
    });
});

con.on('error', function (err) {
    response.json(reply.fatal(err));
});

-- Respuesta del servicio.
{
    "status": "OK",
    "data": {
        "cod_programa": 400503104,
        "carrera": 19088,
        "nomCarrera": "INGENIERÍA EN NEGOCIOS INTERNACIONALES                                                  ",
        "decreto": "Res.Ex.4308 INI               ",
        "cod_asignatura": "FFF2278",
        "cod_tema": "FFF2278",
        "cod_externo": "INI113         ",
        "nom_asignatura": "INFORMÁTICA PARA LOS NEGOCIOS                                                      ",
        "tema": "                                                                                             ",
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


-- Servicio esperado.
var asignatura = {};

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
        if (recordsets[0].length > 0) {
            asignatura = {
                cod_programa: recordsets[0][0]['cod_programa'],
                carrera: recordsets[0][0]['carrera'],
                nomCarrera: recordsets[0][0]['nomCarrera'].trim(),
                decreto: recordsets[0][0]['decreto'].trim(),
                cod_asignatura: recordsets[0][0]['cod_asignatura'].trim(),
                cod_tema: recordsets[0][0]['cod_tema'].trim(),
                cod_externo: recordsets[0][0]['cod_externo'].trim(),
                nom_asignatura: recordsets[0][0]['nom_asignatura'].trim(),
                tema: recordsets[0][0]['tema']!=null ? recordsets[0][0]['tema'].trim() : "",
                seccion: recordsets[0][0]['seccion'],
                per_acade: recordsets[0][0]['per_acade'],
                fecha_ini: recordsets[0][0]['fecha_ini'],
                semestre: recordsets[0][0]['semestre'],
                rut_acade: recordsets[0][0]['rut_acade'],
                paternoAcade: recordsets[0][0]['paternoAcade'].trim(),
                maternoAcade: recordsets[0][0]['maternoAcade'].trim(),
                nombreAcade: recordsets[0][0]['nombreAcade'].trim(),
                cierre: recordsets[0][0]['cierre']
            };
        }

        response.json(reply.ok(asignatura));
    })
    .catch(function (err) {
        response.json(reply.fatal(err));
    });
});
```


#### 8. Evitar devolver 'SIN INFORMACION' o similar cuando un campo no tenga valor.
#### 9. Devolver en formato JSON las fechas que sean DATE en BD, no como texto.

```js
var dateUtils = require('../../base/utils/dateUtils');

...

let con = new sql.Connection(global.config.ds_gestionInvestigacion, function(err) {
  new sql.Request(con)
  .execute('GI_SELECT_CONCURSOS').then(function(recordsets) {
    let concursos = [];

    for (let i=0; i<recordsets[0].length; i++) {
      let reg = recordsets[0][i];

      concursos.push({
        "codigoConcurso": reg['codigoConcurso'],
        "nombreConcurso": reg['nombreConcurso'],
        "descripcion": reg['descripcion']!=null ? reg['descripcion'] : "(Sin descripción)", // --> Evitar
        // No mezclar peras con manzanas
        "fechaInicio": reg['fechaInicio']!=null ? dateUtils.getDateToJSON(reg['fechaInicio']): "-", // --> Evitar
        "fechaTermino": reg['fechaTermino']!=null ? reg['fechaTermino']: "-", // --> Evitar
        "codigoFondo": reg['codigoFondo'],
        "nombreFondo": reg['nombreFondo'],
        "codigoPrograma": reg['codigoPrograma'],
        "nombrePrograma": reg['nombrePrograma'],
        "codigoLinea": reg['codigoLinea'],
        "nombreLinea": reg['nombreLinea'],
        "codigoEstado": reg['codigoEstado']
      });
    }

    response.json(reply.ok(concursos));
  }).catch(function(err) {
    response.json(reply.fatal(err));
  });
});

con.on('error', function(err) {
    response.json(reply.fatal(err));
});


-- Recomendación.
    * Atributos de tipo string.
    "descripcion": reg['descripcion']!=null ? reg['descripcion'] : "(Sin descripción)"
    
    // Primera opción
    "descripcion": reg['descripcion']!=null ? reg['descripcion'].trim() : ""

    //Segunda opción.
    "descripcion": reg['descripcion']!=null ? reg['descripcion'].trim() : null


    * Atributos de tipo date.
    fechaInicio": reg['fechaInicio']!=null ? dateUtils.getDateToJSON(reg['fechaInicio']) : "-"
    fechaTermino": reg['fechaTermino']!=null ? reg['fechaTermino']: "-"
    
    // Primera opción
    "fechaInicio": reg['fechaInicio']!=null ? dateUtils.getDateToJSON(reg['fechaInicio']) : {}
    "fechaTermino": reg['fechaTermino']!=null ? dateUtils.getDateToJSON(reg['fechaTermino']) : {}

    //Segunda opción.
    "fechaInicio": reg['fechaInicio']!=null ? dateUtils.getDateToJSON(reg['fechaInicio']) : null
    "fechaTermino": reg['fechaTermino']!=null ? dateUtils.getDateToJSON(reg['fechaTermino']) : null


    * Atributos de tipo número.
    "numeroConcurso": reg['numeroConcurso']!=null ? reg['numeroConcurso'] : null

```


#### 10. Mantener mismo nombre de servicio entre router y services.
```js
'use strict'

var express = require('express');
var email = require('../services/email.service');

var router = express.Router();

router.post('/sendMail', email.enviaMailContacto); // --> Evitar
router.post('/sendMailVariosContactos', email.enviaMailVariosContactos); // --> Evitar
router.post('/sendMailPostgrado', email.enviaMailPostgrado); // --> Evitar
router.post('/genericSendEmail', email.genericSendEmail);
router.post('/sendMailInformativo', email.sendMailInformativo);
router.post('/sendMailGenerico', email.sendMailGenerico);
router.post('/sendMailAlumnos', email.sendMailAlumnos);


module.exports = router;
``` 