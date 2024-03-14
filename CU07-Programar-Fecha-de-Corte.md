|campo | Información|
|:--- |:---   |
|Autor | Jonathan | 
|Nombre | Programar Fecha de Corte |
|Descripción | el docente debe predeterminar una fechas de corte para subir las notas de cada estudiante|
|Datos de salida | fecha limited de modificacion de notas  |
|Actor | Usuario |
|Base de requerimiento | RQ14| 
|Precondiciones | N/A|
|Postcondiciones | La fecha del corte ha sido programada y guardada en el sistema. |
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| actor | sistema |
|:---   |:---     |
|1. El docente selecciona la opción para programar la fecha de un corte.||
||2. El sistema muestra una interfaz para seleccionar la fecha.|
|3. El docente selecciona la fecha deseada para el corte.||
||4. El sistema valida que la fecha seleccionada no sea anterior a la fecha actual.|
||5.El sistema guarda la fecha seleccionada para el corte.|
||6. El sistema muestra un mensaje de confirmación al docente.|


Excepciones
-----------------------------------------------------------------------------------------------------------------------------------------
|Excepciones||
|:---|:---|
||Si el sistema no puede guardar la fecha del corte, se muestra un mensaje de error y se solicita al docente que intente nuevamente.|