|campo | Información|
|:--- |:---   |
|Autor | Jonathan | 
|Nombre | Visualizar Estadísticas del Estudiante |
|Descripción | el estudiante podra revisar las estadisticas de cada corte y ver cualte le falta para aporabar la materia  |
|Datos de salida | nota definitiva si es de primer corte y / o segundo corte y cuanto le falta para aprobar con el tercercorte |
|Actor | Usuario |
|Base de requerimiento | RQ13 |
|Precondiciones | El estudiante debe estar autenticado en el sistema, y El estudiante debe tener actividades y calificaciones registradas.|
|Postcondiciones | El estudiante ha visualizado sus estadísticas. |
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| actor | sistema |
|:---   |:---     |
|1. El estudiante selecciona la opción para visualizar sus estadísticas.||
||2. El sistema recopila las estadísticas del estudiante, incluyendo actividades realizadas, calificaciones obtenidas, y progreso general.|
||3. El sistema muestra las estadísticas del estudiante en un formato fácil de entender (por ejemplo, gráficos, tablas).|

Excepciones
-----------------------------------------------------------------------------------------------------------------------------------------
|Excepciones||
|:---|:---|
||Si el sistema no puede recopilar las estadísticas del estudiante, se muestra un mensaje de error y se solicita al estudiante que intente nuevamente.|