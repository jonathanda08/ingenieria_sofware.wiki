|campo | Información|
|:--- |:---   |
|Autor | Jonathan | 
|Nombre |  Visualizar Estudiantes Aprobados y No Aprobados |
|Descripción | Debe permitir al docente visualizar el número total de estudiantes que aprobaron y los que no aprobaron la asignatura  |
|Datos de salida | nota definitiva por cada corte de cada estudiante y si aprobo o no aprobo |
|Actor | Usuario |
|Base de requerimiento | RQ11|
|Precondiciones | Debe existir al menos una asignatura con estudiantes y calificaciones registradas.|
|Postcondiciones | El docente ha visualizado el número total de estudiantes que aprobaron y los que no aprobaron la asignatura |
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| actor | sistema |
|:---   |:---     |
|El docente selecciona la opción para visualizar el número total de estudiantes que aprobaron y los que no aprobaron la asignatura.||
||El sistema recopila y calcula el número total de estudiantes que aprobaron y los que no aprobaron la asignatura.|
||El sistema muestra al docente el número total de estudiantes que aprobaron y los que no aprobaron la asignatura.|
Excepciones
-----------------------------------------------------------------------------------------------------------------------------------------
|Excepciones| |
|:---|:---|
||Si el sistema no puede recopilar los datos de los estudiantes, se muestra un mensaje de error y se solicita al docente que intente nuevamente.|