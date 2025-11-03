## Concerns Identificados

* **Rendimiento**: El cliente necesita que la aplicación sea rápida y no colapse durante el año académico, sobre todo en las fechas previas a la PAES, donde miles de estudiantes podrían ingresar simultáneamente. Esto afecta las decisiones de arquitectura del proyecto y el manejo de consultas masivas dentro del sistema.

* **Modificabilidad**: Debido a que el formato y los temarios de la PAES cambian anualmente, el sistema debe permitir (sin rehacer la aplicación) agregar nuevos tipos de preguntas o asignaturas que reflejen los cambios realizados. Esto impacta a la arquitectura en la lógica de negocio y en el diseño del modelo de datos.

* **Seguridad**: El cliente requiere que el sistema garantice confidencialidad de los datos, considerando que se maneja información de menores de edad. Por ejemplo, un profesor no debe poder acceder a los alumnos de otros colegios, ni un alumno debería ser capaz de visualizar las notas de sus compañeros. Esto afecta las decisiones sobre autenticación y autorización en la plataforma.

## Explicación e Impacto en Decisiones

* **Rendimiento** (Aún no implementado): Se debe implementar una infraestructura en la nube y con balanceadores que ayuden al escalado del sistema. Además, se necesita paginación en las APIs (para no sobrecargar la página) y un sistema de caché para reducir la carga en la base de datos con consultas frecuentes que pueden ser evitadas.

* **Modificabilidad**: Se optó por una arquitectura desacoplada donde "Ensayos" están separado de "Preguntas". Gracias a esto es posible crear ensayos como contenedores de preguntas, lo que requiere que la base de datos esté normalizada, de manera que permita hacer cambios sin dañar la arquitectura.

* **Seguridad**: Se implementó una arquitectura de Login basada en Roles para cada usuario (Profesor, Alumno, Externo). Esto requiere que el Backend valide el rol del usuario al ingresar en cada solicitud y que cada consulta API a la BD esté filtrada por su contexto de usuario.

## Análisis de Diseño

Nuestro diseño actual aborda parcialmente los requisitos. Se implementó la arquitectura desacoplada para ensayos en la BD y el sistema de login basado en roles, pero aún falta por implementar la infraestructura para mejorar el rendimiento de la aplicación, ya que, el sistema no ocupa paginación, lo que hace que se vean todos los ensayos, aunque haya una cantidad muy alta, además tampoco está implementado el sistema de caché lo que genera mucha carga a la BD.

Los cambios propuestos son:

   1. **Mejorar y refactorizar la BD** y sus modelos para una arquitectura más flexible.
   2. **Implementar paginación** en todas las rutas de API relevantes.
   3. **Implementar sistema de caché** para reducir la carga en la BD.

## Trade-offs y Riesgos asociados

Existe un riesgo asociado al costo operacional, tomando en cuenta la decisión de usar escalado introduce un riesgo de posibles bugs en el sistema o ataques como DDoS, además del costo de mantener un sistema cloud. Finalmente, aparte de este riesgo se presentan los siguientes Trade-offs:

* **Modificabilidad vs. Rendimiento**: La arquitectura flexible en la BD introduce consultas más complejas para cargar un ensayo, lo que genera tiempos de respuesta más largos y existe la posibilidad de que el sistema se vuelva más lento. Se asume este trade-off priorizando la extensibilidad debido a la naturaleza cambiante del sistema y mitigarlo con sistema de caché, paginación e indexación.

* **Seguridad vs. Rendimiento**: La implementación de la validación por roles requiere verificación en la BD para cada solicitud, lo que genera consultas adicionales afectando al rendimiento. En este caso se prioriza la seguridad por sobre el rendimiento, ya que es parte fundamental del sistema.