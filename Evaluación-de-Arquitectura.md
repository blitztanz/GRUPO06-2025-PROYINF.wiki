## Concerns Identificados

* **Rendimiento**: El cliente necesita que la aplicación sea rápida y no colapse durante el año académico, sobre todo en las fechas previas a la PAES, donde miles de estudiantes podrían ingresar simultáneamente. Esto afecta las decisiones de arquitectura del proyecto y el manejo de consultas masivas dentro del sistema.

* **Modificabilidad**: Debido a que el formato y los temarios de la PAES cambian anualmente, el sistema debe permitir (sin rehacer la aplicación) agregar nuevos tipos de preguntas o asignaturas que reflejen los cambios realizados. Esto impacta a la arquitectura en la lógica de negocio y en el diseño del modelo de datos.

* **Seguridad**: El cliente requiere que el sistema garantice confidencialidad de los datos, considerando que se maneja información de menores de edad. Por ejemplo, un profesor no debe poder acceder a los alumnos de otros colegios, ni un alumno debería ser capaz de visualizar las notas de sus compañeros. Esto afecta las decisiones sobre autenticación y autorización en la plataforma.

## Explicación e Impacto en Decisiones

* **Rendimiento**: 

* **Modificabilidad**: 

* **Seguridad**: 

## Análisis de Diseño

Acá análisis

## Trade-offs y Riesgos asociados

Acá Tradeoffs y riesgos