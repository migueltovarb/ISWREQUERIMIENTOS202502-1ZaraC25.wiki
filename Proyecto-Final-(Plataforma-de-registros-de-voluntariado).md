
# Other Requirements
Este capítulo describe información complementaria necesaria para la comprensión y futura evolución del sistema. Incluye glosario, modelos de análisis y elementos pendientes por definir, los cuales pueden ser completados en fases posteriores del proyecto.

## Appendix A: Glossary
SRV: Sistema Web de Registro de Voluntariado.

Voluntario: Usuario que participa en proyectos.

Organización: Entidad que crea y gestiona proyectos.

Administrador: Usuario con privilegios totales.

Proyecto de Voluntariado: Actividad creada por una organización.

Inscripción: Solicitud enviada por un voluntario para participar.

Certificado Digital: PDF que acredita horas de servicio.

Asistencia: Registro digital de participación.

Formulario Responsivo: Formulario adaptable a cualquier dispositivo.

PostgreSQL: Motor de base de datos.

SendGrid: Servicio de envío de correos.

Backup: Copia de seguridad.

WCAG 2.1: Estándar de accesibilidad web.

API: Interfaz de programación.

HTTPS: Protocolo seguro cifrado.

Nube (Cloud): Infraestructura hospedada en AWS/Azure.

## Appendix B: Analysis Models
## Modelos incluidos:
* Modelo general de casos de uso.
* Modelo de clases (estructuración del dominio).
* Modelo de actividad del proceso de inscripción.
* Modelo de secuencia del proceso de generación de certificados.
* Modelo conceptual de entidades principales (Usuario, Proyecto, Inscripción, etc.).
* Diagramas UML asociados a:
Registro de usuario, 
Inscripción en proyectos, 
Generación de reportes, 
Control de asistencia.
* Representaciones del flujo de datos entre módulos:
Módulo de Usuarios, 
Módulo de Proyectos, 
Módulo de Asistencia, 
Módulo de Certificados.

## Appendix C: To Be Determined (TBD)
* TBD-01: Definir horas mínimas necesarias para emitir certificados.
* TBD-02: Establecer la política de retención y eliminación de datos.
* TBD-03: Decidir si habrá integración futura con WhatsApp o Telegram.
* TBD-04: Confirmar límites para cargas masivas de voluntarios/proyectos.
* TBD-05: Validar si se agregarán campos adicionales al perfil del voluntario.
* TBD-06: Determinar si los certificados incluirán firma digital avanzada.
* TBD-07: Definir profundidad del sistema de auditoría (logs).
* TBD-08: Establecer el método de recuperación de cuentas.
* TBD-09: Validar si las organizaciones podrán personalizar su dashboard.
* TBD-10: Definir si habrá límite de proyectos activos por organización.