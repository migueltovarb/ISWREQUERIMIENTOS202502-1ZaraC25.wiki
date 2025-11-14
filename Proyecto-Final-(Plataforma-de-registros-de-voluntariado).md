# **Introducción**
## **Purpose**
El propósito de este documento es especificar de manera detallada los requerimientos funcionales y no funcionales del Sistema Web de Registro de Voluntariado (SRV).
Este sistema tiene como objetivo automatizar la gestión del voluntariado, centralizando los procesos de registro, inscripción, validación, control de asistencia, generación de reportes y emisión de certificados digitales.
El SRS abarca toda la funcionalidad del producto en su versión inicial (v1.0) y servirá como base para el desarrollo, pruebas, documentación técnica y futura ampliación del sistema.
## **Document Conventions**
Se adoptan las siguientes convenciones:
Negrita: para títulos y elementos principales.
Cursiva: para resaltar términos técnicos o módulos específicos.
Los requerimientos funcionales se identifican con el prefijo RF-XX.
Los requerimientos no funcionales se identifican con el prefijo RNF-XX.
Los diagramas o esquemas se representan mediante notación UML cuando sea aplicable.
Todo requisito descrito es verificable, medible y trazable hacia un caso de uso o funcionalidad.
## **Intended Audience and Reading Suggestions**
**El presente documento está dirigido a los siguientes actores:**
Desarrolladores: para entender el alcance funcional y técnico del sistema.
Analistas y diseñadores de software: para definir la arquitectura, componentes y flujos de interacción.
Gestores de proyecto: para planificar tiempos, costos y entregables del desarrollo.
Organizaciones y administradores del sistema: para conocer las funcionalidades, roles y niveles de acceso.
Equipo de QA (aseguramiento de calidad): para establecer los criterios de aceptación y validación.
**Sugerencia de lectura:**
Se recomienda iniciar con el Capítulo 1 (Introducción) para comprender el alcance general.
Continuar con el Capítulo 2 (Descripción General) para conocer el contexto del sistema.
Finalmente, revisar los Capítulos 3 y 4 para entender los requerimientos técnicos y las funcionalidades detalladas.
## **Product Scope**
El Sistema Web de Registro de Voluntariado (SRV) es una aplicación web responsiva que busca digitalizar y optimizar la gestión del voluntariado en organizaciones sociales, educativas o gubernamentales.
**Objetivos principales:**
Facilitar el registro, validación y gestión de voluntarios.
Permitir a las organizaciones publicar proyectos, gestionar inscripciones y registrar asistencia.
Automatizar la generación de reportes y certificados digitales.
Mejorar la comunicación entre organizaciones y participantes mediante notificaciones automáticas.
**Beneficios esperados:**
Disminución del tiempo y errores asociados al registro manual.
Aumento en la participación ciudadana mediante una plataforma accesible.
Mejora de la trazabilidad de actividades y horas de servicio.
Fortalecimiento de la transparencia institucional en procesos de voluntariado.
El SRV se alinea con los objetivos de transformación digital y responsabilidad social de las entidades participantes, brindando una solución moderna, segura y escalable.
## **References**
**IEEE Std 830-1998 IEEE:** Recommended Practice for Software Requirements Specifications.
**Documentación de Django Framework v4.0:** Referencia técnica del framework utilizado para el desarrollo web.
**PostgreSQL Documentation v14:** Manual técnico del motor de base de datos relacional empleado.
**Plantilla IEEE SRS (Karl Wiegers, 1999):** Base estructural del presente documento.
**Proyecto “Sistema Web de Registro de Voluntariado” (2025):** Documento de análisis y levantamiento de requerimientos funcionales del sistema.
**Guía de diseño de interfaces WCAG 2.1:** Referencia para cumplimiento de accesibilidad web.
SendGrid API Docs (2025): Especificaciones del servicio externo de notificaciones por correo electrónico.
# Overall description
## Product Perspective
<img width="1848" height="888" alt="image" src="https://github.com/user-attachments/assets/9ea4560c-c60f-47eb-be83-11bb3cd27eb0" />

## Product Functions
<img width="1536" height="1024" alt="ChatGPT Image 14 nov 2025, 14_25_14" src="https://github.com/user-attachments/assets/d6966aff-87ae-4872-910a-0e3e57158e35" />

## User Classes and Characteristics
**Voluntario:** Persona que desea inscribirse en proyectos de voluntariado. Crear perfil, actualizar datos, inscribirse a proyectos, consultar historial, descargar certificados.
**Organización:** Entidad encargada de crear y gestionar proyectos. Registrar proyectos, aprobar voluntarios, registrar asistencia, emitir reportes.
**Administrador:** Encargado del control y supervisión general del sistema. Validar organizaciones, gestionar usuarios, mantener el sistema y generar reportes globales.
## Operating Environment
Para que cualquier persona pueda utilizar correctamente el Sistema Web de Registro de Voluntariado (SRV), se deben cumplir los siguientes requisitos mínimos a nivel de equipo, navegador, conectividad y capacidades del usuario. Estos requisitos aplican a voluntarios, organizaciones y administradores.
### Requisitos de Dispositivo
El usuario necesitará uno de los siguientes dispositivos:
Computador de escritorio o portátil con sistema operativo Windows, macOS o Linux.
Tablet (Android o iPadOS).
Smartphone con Android 10+ o iOS 13+.
El sistema está diseñado para funcionar en cualquier pantalla gracias a su diseño responsivo.
### Requisitos de Navegador
El usuario deberá contar con un navegador web actualizado. La plataforma funciona correctamente en:
Google Chrome (recomendado)
Mozilla Firefox
Microsoft Edge
Safari (iPhone/Mac)
Versión mínima soportada: las últimas dos versiones de cada navegador.
**Configuraciones necesarias:**
Tener habilitadas cookies (para sesiones).
Permitir JavaScript (para formularios y componentes interactivos).
No bloquear ventanas emergentes esenciales del sistema.
### Requisitos de Conectividad
Para acceder sin inconvenientes, la persona necesita:
Conexión a Internet mínima de 2 Mbps (banda ancha fija o móvil).
Estabilidad moderada en la red para cargas de formularios y descargas de certificados.
El sistema puede funcionar en redes públicas, pero se recomienda usar redes seguras.
### Requisitos de Correo Electrónico
Para registrarse y recibir notificaciones, el usuario debe tener:
Una cuenta de correo válida (Gmail, Outlook, Yahoo, institucional, etc.).
Acceso a dicho correo para:
Confirmar su registro.
Recibir confirmaciones de inscripción.
Recibir certificados y notificaciones del sistema.
Si no confirma el correo, no podrá usar la plataforma
### Requisitos de Competencias Básicas del Usuario
El usuario debe contar con habilidades digitales básicas como:
Navegar en Internet.
Completar formularios.
Revisar correo electrónico.
Descargar documentos en PDF.
No se requiere formación técnica avanzada.
### Requisitos Especiales para Organizaciones
Además de lo anterior, un representante de una organización necesitará:
Documento o acreditación de la entidad (NIT, certificado de existencia).
Datos básicos de contacto.
Ser capaz de administrar proyectos, cupos y participantes.
Esto es necesario para la verificación inicial de la organización por parte del administrador.
### Requisitos para Administradores
El administrador del sistema deberá tener:
Acceso a la credencial de superusuario entregada por TI.
Conocimientos básicos de gestión digital (no programación).
Manejo correcto de información confidencial.
## Design and Implementation Constraints
El diseño del sistema debe cumplir las siguientes restricciones técnicas y normativas:
**Lenguaje y framework:** desarrollo en Python 3 con Django Framework.
**Base de datos:** PostgreSQL, por su compatibilidad con Django ORM.
**Diseño responsivo:** uso de Bootstrap 5 o Tailwind CSS para garantizar adaptabilidad.
**Normativa de protección de datos:** cumplimiento con la Ley 1581 de 2012 (Colombia) y GDPR (UE) en caso de expansión.
**Autenticación:** cifrado SSL/TLS y almacenamiento seguro de contraseñas (hash + salt).
**Backups automáticos:** copias de seguridad diarias y almacenamiento en servidor remoto.
**Compatibilidad de navegador:** soporte garantizado en versiones actuales y dos previas de cada navegador.
**Accesibilidad:** cumplimiento parcial de las pautas WCAG 2.1 AA.
**Infraestructura cloud:** despliegue en AWS/Azure con redundancia de red y monitoreo de disponibilidad (uptime ≥ 99%).
**Escalabilidad:** la arquitectura debe soportar al menos 1000 usuarios concurrentes.
## User Documentation
El sistema incluirá documentación dirigida a diferentes tipos de usuarios, la cual será entregada junto con el despliegue de la versión estable:
Manual de Usuario Voluntario
Manual de Organización
Manual del Administrador
Manual Técnico
Manual de Seguridad y Privacidad
## Assumptions and Dependencies
**Suposiciones:**
Las organizaciones participantes cuentan con conectividad a Internet y un dispositivo compatible.
Cada organización tiene un representante autorizado con conocimientos básicos de navegación web.
Los voluntarios pueden acceder a la plataforma desde cualquier navegador sin requerir instalación adicional.
Las notificaciones por correo electrónico se enviarán correctamente mediante un servicio de terceros (SendGrid o Gmail API).
La base de datos contará con mantenimiento y monitoreo continuo para evitar pérdida de información.
**Dependencias:**
Dependencia del servicio de correo electrónico para la validación de usuarios y notificaciones.
Dependencia del servicio en la nube (AWS o Azure) para el almacenamiento, backups y disponibilidad.
Dependencia de librerías externas como Django ORM, Tailwind CSS y librerías gráficas (Chart.js o Recharts) para la visualización de datos.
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