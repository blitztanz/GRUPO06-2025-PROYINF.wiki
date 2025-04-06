## Objetivos:

Desarrollar una plataforma interactiva para ensayos PAES con:

1. Funcionalidades Principales:

    * Crear una plataforma interactiva donde los alumnos puedan realizar ensayos cronometrados.
    * Calcular automáticamente el puntaje PAES basado en respuestas correctas/incorrectas.
    * Simular condiciones reales de la PAES (contador de tiempo y cantidad de preguntas).
    * Mostrar a los alumnos ensayos pendientes asignados por el profesor.

2. Gestión de Usuarios:

    * Login con API de Google para acceso rápido y seguro.
    * Perfiles diferenciados entre alumnos, profesores y visualizador de reportes.

3. Contenido:

    * Permitir carga de preguntas en formato texto o imagen.
    * Clasificación de preguntas por etiquetas (asignatura, dificultad y área de conocimiento).

4. Integración de APIs externas:

    * Utilizar APIs de la institución para obtener datos de nivel, curso y establecimiento.
    * Permitir extracción de resultados vía API.


## Criterios de éxito:

Los criterios de éxito serían:

1. Criterios Técnicos:

    * Login con Google implementado y funcional en un 100%.
    * Cálculo de puntajes exacto al modelo DEMRE de la PAES.
    * Registro de actividad con logs de logins y respuestas almacenadas.

2. Criterios de Datos:

    * Reportes para docentes con visualización de resultados de cada alumno y curso con filtros.
    * Registro de cada institución educacional y datos completos de usuarios.

3. Criterio de APIs:

    * APIs integradas funcionales y estables (Google y API de colegios).
    * Extracción de datos funcional y operativa con API.
