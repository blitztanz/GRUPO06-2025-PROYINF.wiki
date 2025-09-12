### Story points de nuevas HU (de 007 a 011) usando Planning Poker en una escala del 1-10:

* **HU 007 (8 puntos):**
Mediante el método de planning poker, llegamos a la conclusión de que esta historia de usuario tenía una dificultad de 8, ya que tenemos que crear una sección que tenga la lista del curso, habilitar la carga de datos desde BDD externas y luego hacer el tema de la sincronización con Classroom, por lo que decidimos que es bien difícil y requiere de harto tiempo.

* **HU 008 (2 puntos):**
Llegamos a la conclusión de que esta historia tenía una dificultad de 2, ya que es bastante sencillo hacer el gráfico con lo que ya tenemos implementado en relación a los ensayos y etiquetas de preguntas; tenemos todos los datos necesarios, sólo nos falta hacer el código para recopilarlos y clasificarlos en un gráfico.

* **HU 009 (4 puntos):**
Llegamos a la conclusión de que esta historia tenía una dificultad de 4, ya que igual es medio complejo, ya que tenemos que crear una nueva página (la del botón de "ver preguntas"), revisar la BDD de las preguntas, hacer lo del porcentaje y crear una nueva página que tenga a todos los alumnos que respondieron correctamente.

* **HU 010 (3 puntos):**
Llegamos a la conclusión de que esta historia tenía una dificultad de 3, ya que es no es tan complicada. De nuevo, tenemos todos los datos, y la dificultad está en organizarlos de tal manera que los gráficos se entiendan.

* **HU 011 (5 puntos):**
Llegamos a la conclusión de que esta historia tenía una dificultad de 5, ya que es medio trabajoso, pues tenemos que implementar nuevos filtros, nuevas páginas ("práctica", práctica por asignatura), implementar lo de responder las preguntas, etc.

### Historia de usuario más relevante:

* Creemos que la historia de usuario más relevante es la HU 009, pues es la que mejor ilustra el sentido de la página (que los alumnos se puedan preparar para la PAES, y gran parte de eso depende de si el docente puede corregir las debilidades de sus alumnos) y además de ella dependen las otras historias de usuario, como la 008 y la 010, pues sin los datos del porcentaje de preguntas correctas no podemos hacer los gráficos históricos.

### Pasos para llevar a cabo la HU 009:

* **Creación** de la página asociada al botón "ver preguntas", que contenga todas las preguntas del ensayo.
* **Conexión** de la BDD de las preguntas con la de los alumnos que respondieron las preguntas del ensayo.
* **Cálculo** del porcentaje de respuestas correctas e incorrectas, basado en el punto anterior.
* **Mostrar** el porcentaje en cada pregunta del ensayo.
* **Crear** la página (a la que se redirige al pinchar cada uno de los porcentajes) que muestre qué alumnos respondieron correcta o incorrectamente.