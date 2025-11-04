## Evaluación de Código y Arquitectura

Los resultados de las pruebas del **Hito 3** fueron esenciales para validar los _concerns_ de arquitectura. Se hicieron dos pruebas de api REST:

   1. **Verificación del ID de usuario**: Esta prueba fue esencial para validar los _concerns_ de Rendimiento y Seguridad, si bien la prueba fue exitosa, había un error a nivel de arquitectura, donde se verificaba correctamente la autenticación, pero la API no validaba el rol, entonces podía fácilmente acceder a links pasando la prueba. Por otro lado, también demostró el problema de paginación existente en el sistema al ingresar al probar APIs durante las pruebas.

   2. **Verificación de la creación de ensayos**: Esta prueba fue esencial para validar el _concern_ de Modificabilidad, donde la prueba pasó y fue positiva, sin embargo, la experiencia al diseñar los ensayos reveló una debilidad en la arquitectura. La solicitud estaba en un formato simple y poco extensible.

## Modificaciones Realizadas

Para abordar los fallos encontrados durante estas pruebas se realizaron las siguientes modificaciones:

   1. **Implementación de paginación**: Se modificaron las rutas GET que devuelven listas para aceptar parámetros de consulta que permitan una lógica de páginas, con LIMIT y OFFSET para devolver solo los resultados necesarios.

   2. **Refactorización de BD**: Se refactorizó el modelo de la BD y la API _POST /api/ensayos_, ahora permite entrelazar entre tablas _Ensayos -> Preguntas -> Asignación_.

   3. **Se implementó autorización robusta**: Se agregó un verificador a cada ruta API, protegiéndolas. Ahora, si un rol no autorizado intenta acceder a una ruta de otro rol, recibirá un error _403 Forbidden_.

## Rationale

Estas modificaciones fueron cruciales para alinear el código con el análisis respectivo y de arquitectura, la paginación se implementó para abordar proactivamente el _concern_ de **Rendimiento**, asegurando por el momento que sea viable bajo una alta carga. Para la segunda modificación, se realizó una refactorización del modelo de BD, una respuesta directa al _concern_ de **Modificabilidad**, dado que se mostró que no cumplía con este. Finalmente, la verificación de roles más robusta nos dió el último paso por el momento para asegurar el _concern_ de **Seguridad**.

En conclusión, el trabajo realizado en este hito nos permitió iterar y refinar algunas HUs desarrolladas en anteriores Hitos. Incorporando el _feedback_ anterior y el análisis de arquitectura y código, se logró un sistema más robusto para que ahora sea **¡escalable, modificable y seguro!**