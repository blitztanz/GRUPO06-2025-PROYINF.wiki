## Objetivos

1. **Ensayos**

    * Garantizar el cálculo automático de puntajes con un margen de error nulo y lograr que el 95% de los alumnos complete ensayos cronometrados sin errores de sistema ni interrupciones.

2. **Gestión de usuarios**

   * Conseguir un acceso exitoso con API de Google en al menos el 98% de los intentos de login y asegurar la autenticación de usuarios el 90% de las veces, diferenciando correctamente alumnos, profesores y visualizadores.

3. **Carga y clasificación de contenido**
 
   * Permitir la subida de archivos de preguntas (texto o imágenes) sin fallos en el 98% de los casos y reducir el tiempo de carga de preguntas a menos de 5 segundos y asegurar que el 90% se clasifique correctamente por asignatura, dificultad y área.

4. **APIs institución**

   * Permitir la extracción de resultados de alumnos descargable con éxito del 96% y lograr la sincronización automática de datos institucionales (nivel, curso, establecimiento).


## Criterios de éxito

1. **Criterios Técnicos**  
   - El login con Google debe funcionar correctamente al menos el 98% de los intentos.
   - El cálculo de puntajes PAES es 100% exacto según el modelo DEMRE.
   - La plataforma registra de manera completa la actividad de los usuarios (logins, respuestas enviadas, ensayos respondidos, fechas de ensayos).

2. **Criterios de Datos**  
   - Los reportes para docentes muestran los resultados de los estudiantes, con filtros de fecha, asignatura y nivel.
   - La información de los colegios y los usuarios se mantiene actualizada en el 90% de los registros.

3. **Criterios de Integración de APIs**  
   - Las APIs de Google y de la institución deben mantenerse operativas constantemente y responder en menos de 5 segundos (en al menos el 95% de los casos).
   - La extracción de datos de resultados debe ser sin errores en al menos el 95% de los casos.
