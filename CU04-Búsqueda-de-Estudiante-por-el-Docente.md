|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre |Búsqueda de Estudiante por el Docente |
|Descripción | El docente puede bucar a un estudiante para visualisar sus notas, por su identificacion, nombre y asignatura |
|Datos de salida |nombre del estudiante, identificacion y califificaciones |
|Actor | Usuario docente |
|Base de requerimiento | RQ02 |
|Condiciones previas | existencia del estudiante |
|Postcondiciones | El docente ha buscado un estudiante utilizando el código, nombre o correo.|
|Bosquejo | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|       | 1. El docente selecciona la opción para buscar un estudiante.|
|       | 2. El sistema muestra un formulario de búsqueda que permite ingresar el código, nombre o correo del estudiante.|
|       | 3. El docente ingresa uno o más de los criterios de búsqueda (código, nombre, correo) y envía el formulario.|
|       | 4. El sistema busca en la base de datos los estudiantes que coinciden con los criterios de búsqueda ingresados.|
|       | 5. El sistema muestra una lista de estudiantes que coinciden con los criterios de búsqueda.|