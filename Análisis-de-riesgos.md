## Matriz de Riesgos – Proyecto

| Riesgo | Objetivo afectado | Impacto | Probabilidad | Medidas de mitigación | Estado | Exposición |
|--------|------------------|---------|--------------|------------------------|--------|------------|
| **Atraso en la creación de perfiles de usuario (profesor, alumno, visualizador)** | Entregas y facilidad de uso | Alto | Alta | Entregar avances por partes, asignar responsables por sección, hacer pruebas desde temprano | Activo y en control | **Alta** |
| **Confusión en lo que pide el cliente (profesorado o administración PAES)** | Alcance del proyecto | Alto | Media | Reuniones frecuentes con el cliente, dejar todo por escrito, mostrar prototipos tempranos | Activo y en control | **Alta** |
| **Sobrecarga de trabajo cerca de las entregas (pocas pruebas realizadas)** | Calidad del sistema | Medio | Alta | Hacer pruebas unitarias desde el inicio, usar integración continua | Activo y pendiente | **Alta** |
| **Dificultades técnicas al subir el sistema (servidor o base de datos)** | Publicación del proyecto | Alto | Media | Probar en computadores locales y en pruebas previas, guardar respaldos, usar contenedores (ej. Docker) | No activo | **Media** |
| **Dependencia de servicios externos (login, almacenamiento de archivos)** | Seguridad y disponibilidad | Medio | Media | Tener alternativas locales, guardar copias de información importante, documentar cómo se conecta | No activo | **Media** |
| **Riesgos de seguridad con datos sensibles (respuestas de alumnos, notas)** | Confidencialidad de la información | Alto | Baja | Usar inicio de sesión seguro, encriptar datos, revisar permisos de acceso | No activo | **Media** |
