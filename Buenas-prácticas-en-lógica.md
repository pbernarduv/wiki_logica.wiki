Hay que recordar que en el caso de las lógicas


Problemas detectados, la mayoría son lógicas antiguas, pero hay que evitar replicarlas en las nuevas

Falta de mapeo de datos.
Aplicar trim a datos de tipo cadena.
No devolver null como respuesta a un servicio.
No retornar mensajes de tipo "No encontrado" al no encontrar datos.
Las fechas que sean DATE o DATETIME en BD devolver en formato JSON, no como texto.
Evitar devolver 'SIN INFORMACION' o similar cuando un campo no se encuentre valor.
Evitar devolver recordset[0][0]