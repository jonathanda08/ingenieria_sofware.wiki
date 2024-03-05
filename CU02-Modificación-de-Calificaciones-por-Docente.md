|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Modificación de Calificaciones por Docente  |
|Descripción |  El docente puede modificar una calificación cuantas veces quiera, siempre y cuando esté dentro de las fechas del corte.|
|Datos de salida |modificación de nota, nota final  |
|Actor | Usuario docente|
|Base de requerimiento | RQ08 |
|Condiciones previas | existencia de la nota y del estudiante  |
|Postcondiciones | Que se encuentre dentro de las fechas estigmatizadas|
|Bosquejo | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
| 1. El docente selecciona la opción para modificar calificaciones.||
||2. El sistema muestra las calificaciones registradas.|
|3. El docente selecciona una calificación para modificar.||
||4. El sistema verifica si si esta dentro de la fecha programada del corte correspondiente.|
||5. Si han pasado menos de 3 días, el sistema permite al docente modificar la calificación.|
|6. El docente ingresa la nueva calificación y confirma.|
||7. El sistema actualiza la calificación en la base de datos y muestra un mensaje de confirmación al docente.|
