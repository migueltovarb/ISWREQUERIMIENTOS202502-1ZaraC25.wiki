
# External Interface Requirements
## User Interfaces
La interfaz de usuario será desarrollada bajo principios de diseño minimalista, accesible y adaptativo.
Se utilizarán colores institucionales y componentes visuales consistentes en todos los módulos.
Cada rol (Voluntario, Organización, Administrador) tendrá un panel diferenciado con acceso a sus funcionalidades específicas.
Se incluirán formularios validados, mensajes contextuales y confirmaciones antes de operaciones críticas.

![IMG_2585](https://github.com/user-attachments/assets/6b0a16bb-2fbf-4744-a4ce-1c6bd6b437d5)

## Hardware Interfaces (no aplica)
El sistema no requerirá hardware específico más allá de un dispositivo con conexión a Internet.
## Software Interfaces
SendGrid API para correo y notificaciones.
## Communications Interfaces
Comunicación mediante protocolo HTTPS bajo cifrado SSL/TLS 1.3.
Conectividad con servidores SMTP para notificaciones.
Conexión segura a servicios cloud mediante claves API encriptadas.
# System Features
## Diagrama de casos de uso
<img width="1524" height="924" alt="image" src="https://github.com/user-attachments/assets/9f778d42-b4e3-4917-aee7-db8018be10f2" />

## Diagrama de clases
<img width="1940" height="3992" alt="image" src="https://github.com/user-attachments/assets/fa54771c-2900-4f7a-ab96-20f3990767f9" />

## Diagrama de secuencia

### Primer diagrama
Voluntario → Sistema: Iniciar sesión

Sistema → BD: Validar credenciales

BD → Sistema: Credenciales válidas

Sistema → Voluntario: Acceso permitido


### Segundo diagrama
Voluntario → Sistema: Solicitar inscripción (Proyecto X)

Sistema → Organización: Notificar solicitud

Organización → Sistema: Aprobar/Rechazar inscripción

Sistema → BD: Actualizar estado

Sistema → Voluntario: Enviar correo de confirmación

## Diagrama de actividades
**Proceso:** Registro de horas y emisión de certificados.
<img width="2328" height="2568" alt="image" src="https://github.com/user-attachments/assets/c72f69eb-6cdc-4635-94ab-7a8f95215c2d" />

## Diagrama de despliegue
<img width="1076" height="2324" alt="image" src="https://github.com/user-attachments/assets/4cf8484c-0d96-438a-ae55-c213a4e38730" />

## Diagrama de flujo de datos
<img width="3608" height="728" alt="image" src="https://github.com/user-attachments/assets/c2c2c45a-16e3-493c-81a8-c907951253b0" />

## Diagrama de componentes
<img width="1536" height="1024" alt="ChatGPT Image 14 nov 2025, 16_58_28" src="https://github.com/user-attachments/assets/2b7cc78b-4f57-4ebc-8878-054e1c61fcb2" />

# Other Nonfunctional Requirements
## Performance Requirements
Los siguientes requerimientos de desempeño buscan asegurar una operación eficiente del sistema:
### Tiempo de respuesta:
El sistema deberá cargar cada pantalla en un máximo de 2 segundos bajo condiciones normales.
Las búsquedas y filtros deberán ejecutarse en menos de 3 segundos.
### Capacidad concurrente:
El sistema debe soportar de 500 a 600 usuarios concurrentes en su primera versión.
Debe ser escalable para soportar aumentos de hasta 50% anual.
### Procesamiento de solicitudes:
Las inscripciones, actualizaciones de perfil y registros de asistencia deben procesarse en tiempo real.
La generación de reportes grandes (PDF/Excel) no debe superar los 10 segundos.
### Disponibilidad:
La plataforma deberá tener una disponibilidad mínima del 99% anual, excluyendo mantenimiento programado.
### Notificaciones:
Las notificaciones por correo deben enviarse en un máximo de 30 segundos después del evento que las detona.

## Safety Requirements
Estos requerimientos buscan proteger la integridad de los datos y evitar pérdidas de información:
### Respaldo automático de base de datos:
Debe realizarse un backup diario automático, con retención mínima de 30 días.
### Restauración:
La plataforma debe permitir restaurar una copia de seguridad en un máximo de 2 horas ante fallos críticos.
### Aislamiento de fallos:
El sistema deberá operar en contenedores o entornos virtualizados que eviten propagación de errores entre módulos.
### Monitoreo:
El sistema debe contar con monitoreo continuo de errores críticos, caídas y tiempo de respuesta.
### Prevención de pérdidas de datos:
Las operaciones críticas (como eliminar proyectos o usuarios) deben requerir doble confirmación.

## Security Requirements
Los siguientes requerimientos garantizan la protección de la información sensible de voluntarios, organizaciones y administradores:
### Cifrado de datos:
Todas las contraseñas se cifrarán usando PBKDF2 o Argon2.
El tráfico entre cliente y servidor deberá estar protegido mediante HTTPS con TLS.
### Autenticación y autorización:
Se implementará un sistema de roles: Voluntario, Organización y Administrador.
Acceso restringido según permisos configurados.
### Protección ante ataques:
Prevención de ataques XSS, CSRF, SQL Injection y fuerza bruta.
Límites de intentos de inicio de sesión.
### Gestión de sesiones:
Las sesiones expiran automáticamente después de 15 minutos de inactividad.
Las cookies serán seguras, cifradas y con flag HttpOnly.
### Auditoría:
El sistema debe registrar cada cambio relevante:
Modificación de proyectos
Registro de asistencia
Aprobaciones
Cambios de rol
Los logs deben almacenarse durante al menos 12 meses.

## Software Quality Attributes
### Usability
Interfaz intuitiva y responsiva.
Lenguaje claro y accesible.
Formularios con validaciones y mensajes explicativos.
### Maintainability
Código modular basado en buenas prácticas del framework Django.
Separación de capas: presentación, lógica y datos.
Documentación técnica actualizada.
### Scalability
Capacidad de crecimiento incremental sin afectar el rendimiento.
Infraestructura en la nube con escalado automático.
### Reliability
Disponibilidad de 99% anual.
Mecanismos de fallback ante fallos del servicio de correo.
### Portability
Compatible con múltiples navegadores y sistemas operativos.
Basado en estándares web (HTML5, CSS3, JS, REST).
### Accessibility
Cumplimiento de normas WCAG 2.1 nivel AA:
Contrastes adecuados
Navegación por teclado
Lectores de pantalla compatibles

## Business Rules
Reglas corporativas y operativas que rigen el funcionamiento del sistema:
### Validación del correo del voluntario:
Un voluntario no puede participar sin haber confirmado su correo electrónico.
### Verificación de organizaciones:
Las organizaciones deben ser aprobadas por un administrador antes de publicar proyectos.
### Aprobación de inscripciones:
Ningún voluntario queda inscrito automáticamente:
Su estado inicial siempre será Pendiente de Aprobación.
### Cupos limitados:
Un proyecto no puede aceptar más voluntarios que los cupos configurados.
### Registro de asistencia:
Solo el organizador o administrador puede registrar asistencia.
Los voluntarios no pueden autocompletar asistencia.
### Horas de servicio:
Solo se acreditan horas aprobadas y verificadas por la organización.
### Generación de certificados:
Los certificados solo pueden emitirse cuando el voluntario:
Tiene asistencia registrada
Cumple con las horas mínimas del proyecto
### Edición de proyectos:
Los proyectos no pueden modificarse una vez finalizados.
### Roles fijos:
Los usuarios no pueden cambiar su rol sin aprobación del administrador.
### Inactividad:
Cuentas inactivas por más de 12 meses serán archivadas y deberán reactivarse por correo.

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