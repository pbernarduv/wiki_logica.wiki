# Reutilización de componentes de lógica
Hay que recordar que en el caso de las lógicas estas pueden llegar a hacer altamente reutilizadas, por lo que debemos tener presente que un servicio que se construya puede ser usado en algún momento por otra aplicación totalmente distinta a la nuestra, por lo que es importante que el servicio sea pensado y escrito tomando este punto en consideración.
Para ello debemos establecer ciertos criterios de lo que se entenderá como una buena práctica.


Problemas detectados, la mayoría son lógicas antiguas, pero hay que evitar replicarlas en las nuevas

No se dispone de comentarios de que hace cada servicio, lo que muchas veces dificulta "saber" si el servicio que encontramos nos sirve.
Falta de mapeo de datos.
Aplicar trim a datos de tipo cadena.
No devolver null como respuesta a un servicio.
No retornar mensajes de tipo "No encontrado" al no encontrar datos.
Las fechas que sean DATE o DATETIME en BD devolver en formato JSON, no como texto.
Evitar devolver 'SIN INFORMACION' o similar cuando un campo no se encuentre valor.
Evitar devolver recordset[0][0]