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