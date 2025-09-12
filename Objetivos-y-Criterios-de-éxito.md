## Objetivos

1. **Ensayos**

    * Garantizar el cálculo automático de puntajes con un margen de error nulo y lograr que los alumnos completen ensayos cronometrados sin errores de sistema ni interrupciones.
    * Permitir que los alumnos puedan practicar con las preguntas clasificadas como "libres".

2. **Gestión de usuarios**

   * Asegurar la autenticación de usuarios, diferenciando correctamente alumnos, profesores y visualizadores.

3. **Carga y clasificación de contenido**
 
   * Permitir la subida de archivos de preguntas (texto o imágenes) sin fallos, y asegurar que las preguntas se clasifiquen correctamente por asignatura, dificultad y área.

4. **APIs institución**

   * Permitir la extracción de resultados de alumnos descargable con éxito y lograr la sincronización automática de datos institucionales (nivel, curso, establecimiento).

5. **Gestión de la información**
   * Garantizar que tanto docentes como visualizadores de reportes tengan acceso a los gráficos correspondientes a etiquetas de preguntas y datos históricos.
   * Asegurar la carga de datos abiertos desde el Mineduc.
   * Asegurar la carga de resultados históricos (de ensayos realizados en otras plataformas) de la institución.

6. **Sincronización**
   * Asegurar la sincronización de las listas de cursos con Google Classroom.


## Criterios de éxito

1. **Criterios Técnicos**  
   - El cálculo de puntajes PAES es 100% exacto según el modelo DEMRE.
   - La plataforma registra de manera completa la actividad de los usuarios (logins, respuestas enviadas, ensayos respondidos, fechas de ensayos).

2. **Criterios de Datos**  
   - Los reportes para docentes muestran los resultados de los estudiantes, con filtros de fecha, asignatura y nivel.
   - La información de los colegios y los usuarios se mantiene actualizada en el 90% de los registros.
   - Los gráficos muestran información correcta, sin ningún tipo de error.
   - La sincronización de las listas de curso con Classroom funciona al 100%
   - La carga de datos desde el Mineduc es completamente funcional.
 

3. **Criterios de Integración de APIs**  
   - Las APIs de Google y de la institución deben mantenerse operativas constantemente y responder en menos de 5 segundos (en al menos el 95% de los casos).
   - La extracción de datos de resultados debe ser sin errores en al menos el 95% de los casos.
