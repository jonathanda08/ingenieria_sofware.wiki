|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Cálculo de Calificación Definitiva  |
|Descripción |  El sistema debe calcular la definitiva por corte y la definitiva de los 3 cortes  .|
|Datos de salida |nota definitiva por corte y definitiva total de los 3 cortes   |
|Actor | sistema |
|Base de requerimiento | RQ08 |
|Condiciones previas | existencia de las notas del estudiante   |
|Postcondiciones |Que las calificaciones hayan sido ingresadas al sistema |
|Bosquejo | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|       |. El sistema calcula la calificación definitiva utilizando la fórmula: corte1 * 0.30 + corte2 * 0.30 + corte3 * 0.40.|
||2. El sistema registra la calificación definitiva en la base de datos.|
