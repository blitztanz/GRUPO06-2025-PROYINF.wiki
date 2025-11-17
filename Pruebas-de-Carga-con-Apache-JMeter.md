* Diseñamos 3 pruebas basadas en las HU de: asignar ensayo (HU002), obtener porcentaje de respuestas correctas de un alumno (HU009), postear una pregunta (HU001)

* El gráfico de response time de la prueba correspondiente a la HU002 se encuentra en: [loadtests](https://github.com/blitztanz/GRUPO06-2025-PROYINF/tree/main/loadtests)

* Mediante pruebas sucesivas sobre post/api/ensayos/asignar, logramos determinar que a prueba de bombardear el endpoint durante 30 segundos falla (es decir, se demora más de un segundo en completar la request) a los 30 usuarios.

<img width="1078" height="445" alt="image" src="https://github.com/user-attachments/assets/786a3ba8-d926-4a10-8c61-c142393ebd07" />

<img width="1381" height="330" alt="image" src="https://github.com/user-attachments/assets/d7d6823a-a844-4c7c-92ab-a8b9de3bdf0c" />

<img width="1381" height="322" alt="image" src="https://github.com/user-attachments/assets/bf942f65-54a4-46e4-9fbe-84e06049b6e3" />

* Podemos observar que tanto en Summary como en Aggregate reports, el promedio de respuesta promedio era de 96 milisegundos, alcanzando un máximo de 1,8 segundos (falla). El 90% de las peticiones se demoró 108 ms o menos, sin embargo, se puede observar (en el percentil 99) que el 1% de las peticiones tomó más de 683 ms, lo que nos indica que hay "cuellos de botella" que se deben solucionar.
