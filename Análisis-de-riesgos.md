## Matriz de Riesgos – Proyecto 

| Riesgo | Objetivo afectado | Impacto | Probabilidad | Medidas de mitigación | Estado | Exposición |
|--------|------------------|---------|--------------|------------------------|--------|------------|
| **Retraso en la integración de perfiles de usuario (profesor, alumno, visualizador)** | Entregas parciales y usabilidad | Alto | Alta | Planificar entregas iterativas, asignar responsables por módulo, pruebas continuas | Activo y mitigado | **Alta** |
| **Falta de claridad en los requerimientos del cliente (profesorado o administración PAES)** | Alcance del proyecto | Alto | Media | Reuniones periódicas con cliente, documentación de requerimientos, validación temprana de funcionalidades | Activo y mitigado | **Alta** |
| **Sobrecarga en fechas cercanas a entrega (falta de pruebas suficientes)** | Calidad del sistema | Medio | Alta | Implementar testing unitario desde el inicio, pipeline de integración continua | Activo y no mitigado | **Alta** |
| **Problemas técnicos en el despliegue (hosting o base de datos Django)** | Despliegue en producción | Alto | Media | Probar en entornos locales y staging, mantener backup de base de datos, usar contenedores (Docker) | No activo | **Media** |
| **Dependencia de Firebase u otros servicios externos (autenticación, almacenamiento)** | Seguridad y disponibilidad | Medio | Media | Evaluar alternativas locales, cachear datos críticos, documentar integración | No activo | **Media** |
| **Problemas de seguridad en el acceso a datos sensibles (respuestas de alumnos, notas)** | Confidencialidad de la información | Alto | Baja | Uso de autenticación segura, cifrado en tránsito, revisión de permisos en Django Admin | No activo | **Media** |
