Para este hito se implementaron mejoras en las HUs basadas en la inspección de software hecha por **SonarQube** y el _feedback_ obtenido en hitos anteriores. Las mejoras y cambios realizados están divididas en 2 secciones, la corrección de problemas de arquitectura en el software y la resolución de _quality issues_ de bajo nivel identificados por SonarQube.

## Mejoras de Arquitectura y Seguridad

Para abordar las debilidades presentadas durante el hito 3 y 4, se implementaron cambios estructurales clave que mejoran la escalabilidad y seguridad del software:

* **La implementación de paginación:** Se modificaron los _endpoints_ para aceptar y devolver datos paginados. Esto soluciona un _concern_ de Rendimientos para evitar que se envié miles de datos en una sola llamada.

* **Autorización Robusta:** Se implementó una autorización por roles en el _backend_. Ahora el sistema aparte de validar la autenticación también valida la autorización, lo que permite que otros roles no puedan acceder a donde no deben.

* **Refactorización de la BD:** Se mejoró la BD para permitir una estructura más flexible y extensible. Esto mejora la Modificabilidad y Escalabilidad del sistema.

## Mejoras de Calidad de Código

El análisis de **SonarQube** reveló múltiples _quality issues_, encontrando 0 issues en Security, 22 issues en Reliability y 55 issues en Maintainability. Además, se encontró un 0.0% de Duplications y 3 Security Hotspots. De estos issues elegimos 2, uno de Reliability y otro de Maintainability. Estos fueron corregidos en todo el código para mejorar la robustez, mantenibilidad y seguridad del software.

* **Reliability:** Se remplazaron todas las llamadas `isNaN()` por el método estático `Number.isNaN()`. Esto evita bugs de coerción de tipos. Además, se corrigieron validaciones de tipo, reemplazando `new Error()` por `new TypeError()` cuando la validación de un tipo de dato fallaba.

* **Maintainability:** Se remplazaron las llamadas a `parseInt()` por `Number.parseInt(..., 10)`, así eliminando _code smells_. Además, se eliminaron variables y asignaciones no utilizadas. Finalmente se validaron `props` de los componentes de **React** usando la biblioteca `PropTypes` para prevenir bugs por tipos de datos incorrectos.

* **React:** Se solucionó un _issue_ en `UserContext.jsx`, esto evita que `useUser()` se rendericen otra vez innecesariamente en cada render de `UserProvider`. Además, se corrigió el uso de índices de array como `key` en los `.map()` remplazándolos por id únicos o listas estáticas y silenciado los falsos positivos de **SonarQube**.

* **Security Hotspots:** Se aseguraron las cookies de sesión de **Express** para que se active solo en producción, previniendo así el envío de la cookie sobre HTTP en desarrollo forzando el en producción. Además, se deshabilitó el _header_ `X-Powered-By` en **Express** para no revelar la tecnología del _backend_. Finalmente, se analizaron el resto de _Hotspots_ y se marcaron como "Falso Positivo".

* **Accesibilidad:** Se corrigieron todos los formularios para asociar semánticamente los `<label>` con sus controles usando atributos de `htmlfor` e `id`. Además, se corrigieron indicadores de carga, remplazando los `<p role=...>` por la etiqueta semántica `<output>`.

## Conclusión

En conclusión, todas estas correcciones fueron incorporadas al código principal en **GitHub**, donde al subir los cambios se realizó una nueva inspección en SonarQube.

Los resultados de esta nueva inspección muestran una reducción drástica de los _bugs_ y _code smells_, llegando a 0 (2 casos de `won't fix` y varios "Falsos Positivos") en todos los puntos y _Security Hotspots_. Todos estos documentos se encuentran documentados y versionados en la carpeta [inspections](https://github.com/blitztanz/GRUPO06-2025-PROYINF/tree/main/inspections) del repositorio, cumpliendo así con el hito 5.