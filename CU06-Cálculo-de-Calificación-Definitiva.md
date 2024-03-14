|campo | Información|
|:--- |:---   |
|Autor |jonathan  | 
|Nombre | Cálculo de Calificación Definitiva  |
|Descripción |  El sistema debe calcular la definitiva por corte y la definitiva de los 3 cortes  .|
|Datos de salida |nota definitiva por corte y definitiva total de los 3 cortes   |
|Actor | sistema |
|Base de requerimiento | RQ09 |
|Condiciones previas | existencia de las notas del estudiante   |
|Postcondiciones |Que las calificaciones hayan sido ingresadas al sistema |
|Bosquejo | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|       |1. El sistema calcula la calificación definitiva utilizando la fórmula para la definitiva de los tres cotes : corte1 * 0.30 + corte2 * 0.30 + corte3 * 0.40, y por cada corte es la suma de cada nota* la cantidade de porcentaje que el docente haya protuesto dividido en 100 |
||2. El sistema registra la calificación definitiva en la base de datos.|
