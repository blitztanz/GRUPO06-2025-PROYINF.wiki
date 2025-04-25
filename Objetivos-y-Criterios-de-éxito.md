## Objetivos:

1. **Desarrollar una plataforma interactiva para realizar ensayos cronometrados de la PAES**

    * Crear una plataforma en línea que permita a los alumnos realizar ensayos cronometrados que simulen las condiciones de la PAES, incluyendo el cálculo automático de puntajes y un sistema de gestión de tareas.

2. **Implementar un sistema de gestión de usuarios seguro y accesible**

   * Establecer un sistema de autenticación con API de Google para un acceso rápido y seguro, diferenciando claramente los roles de alumnos, profesores y visualizadores de reportes.

3. **Optimizar la carga y clasificación de contenido educativo**
 
   * Permitir la carga eficiente de preguntas en formatos texto o imagen, con una organización clara mediante etiquetas que clasifiquen por asignatura, dificultad y área de conocimiento.

4. **Integrar APIs externas de la institución**

   * Integrar con APIs institucionales para obtener datos de nivel, curso y establecimiento, y facilitar la extracción de resultados de manera automatizada y eficiente.


## Criterios de éxito:

1. **Criterios Técnicos**  
   - El login con Google funciona de manera óptima, sin fallos de acceso.
   - El cálculo de puntajes PAES es exacto, siguiendo el modelo DEMRE.
   - La plataforma registra de manera precisa la actividad de los usuarios, almacenando logs de logins y respuestas.

2. **Criterios de Datos**  
   - Los reportes para docentes muestran los resultados de los estudiantes por curso, con filtros avanzados para facilitar la visualización y análisis de datos.
   - Se registra correctamente la información de las instituciones educacionales y los usuarios, asegurando datos completos y actualizados.

3. **Criterios de Integración de APIs**  
   - Las APIs de Google y de la institución están integradas de forma funcional y estable, sin interrupciones en su operación.
   - La extracción de datos a través de las APIs se realiza de manera automática y precisa, permitiendo la actualización constante de los resultados.
