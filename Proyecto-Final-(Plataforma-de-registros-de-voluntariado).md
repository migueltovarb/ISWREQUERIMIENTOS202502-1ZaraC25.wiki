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
