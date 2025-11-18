* Diseñamos 3 pruebas basadas en las HU de: asignar ensayo (HU002), obtener porcentaje de respuestas correctas de un alumno (HU009) y postear una pregunta (HU001)

* El gráfico de response time de la prueba correspondiente a la HU002 se encuentra en: [loadtests](https://github.com/blitztanz/GRUPO06-2025-PROYINF/tree/main/loadtests)


* Mediante pruebas sucesivas sobre el endpoint post/api/ensayos/asignar, logramos determinar que bombardear el endpoint durante 30 segundos falla (o sea supera el tiempo de respuesta máximo establecido: 1 segundo) desde los 80 usuarios en adelante. En los 50 y 75 el comportamiento es completamente normal, no se pasa del segundo de ejecución y los puntos del gráfico son estables (siguen una tendencia, con máximos que no pasan el límite de 1 segundo). Desde los 80 usuarios empiezan los problemas (que en general son sólo de tiempo, pues el visualize tree report siempre sale bien).

* En el gráfico de loadtests se puede observar que se superó una sola vez el límite de tiempo de respuesta, alrededor del segundo 20 aproximadamente.

* Podemos observar, tanto en Summary como en Aggregate reports, que el tiempo de respuesta promedio es de 171 milisegundos, alcanzando un máximo de 1,6 segundos (que es cuando falla). El 90% de las peticiones se demoró 262 ms o menos, sin embargo, se puede observar (en el percentil 99) que el 1% de las peticiones tomó más de 831 ms, lo que nos indica que hay "cuellos de botella" que se deben solucionar.

Aggregate:
<img width="1072" height="303" alt="image" src="https://github.com/user-attachments/assets/17dba458-f9bb-4acf-8fae-cdb2e5b09b6e" />

Summary 80:

<img width="1069" height="281" alt="image" src="https://github.com/user-attachments/assets/0729c38c-bdac-44cc-a62e-493c2fb7eb3a" />

# Conclusiones:

* Creemos que no se alcanzan los resultados esperados debido a la naturaleza del endpoint (que es asignarle un ensayo a un alumno, lo que implica SELECTs para verificar que exista el alumno, que exista el ensayo, y después modificar/insertar las filas ensayoID, alumnoID y fechaLimite). Las escrituras concurrentes bajo alta carga generan esperas al guardarse los datos (commit), lo que podría generar cuellos de botella como los que evidencian nuestras pruebas.