### Recomendaciones

Con base en la culminación del ciclo de vida del proyecto **Prothia**, los resultados obtenidos en las validaciones con usuarios reales y la consolidación de la arquitectura de software desplegada en producción, el equipo **SeniorsInProcess** formula las siguientes recomendaciones estratégicas y técnicas orientadas al **Roadmap** de evolución de los productos digitales y a la sostenibilidad del modelo de negocio:

#### 1. Roadmap de Producto y Evolución Funcional

1. **Integración con Hardware IoT de Sensores Biomecánicos Reales:**  
   Se recomienda avanzar en el roadmap técnico desde las pruebas de telemetría controlada hacia la integración directa con Unidades de Medición Inercial (IMU) comerciales y plantillas baropodométricas instrumentadas mediante protocolos de comunicación inalámbrica como Web Bluetooth API o WebSockets de baja latencia hacia el Bounded Context de *Monitoring*. Esto permitirá la captura desatendida y continua de ángulos sagitales, cadencia y simetría durante las actividades cotidianas del paciente.

2. **Desarrollo de Aplicación Móvil Nativa / PWA con Soporte Offline:**  
   Para optimizar la experiencia del segmento de pacientes amputados, se sugiere desarrollar una versión móvil dedicada (PWA o aplicación nativa en Flutter/React Native) que complemente el portal web actual. Dicha aplicación debe incorporar sincronización fuera de línea (*offline-first*) para almacenar registros de marcha en zonas con conectividad intermitente y emitir notificaciones push para recordatorios de ejercicios terapéuticos y alertas de sobrecarga mecánica.

3. **Incorporación de Modelos de Inteligencia Artificial y Analítica Predictiva:**  
   Se recomienda integrar en el Bounded Context de *Analytics* algoritmos de aprendizaje automático (*machine learning*) entrenados con series temporales de marcha. Esto permitirá detectar tempranamente desviaciones posturales compensatorias antes de que generen dolor residual en el muñón, así como predecir la curva de fatiga y desgaste estructural de las prótesis en el módulo de *Workshop*, recomendando intervalos de mantenimiento preventivo dinámicos.

4. **Atención a Mejoras Específicas Detectadas en Validaciones Heurísticas:**  
   Con base en el feedback de los fisioterapeutas y ortoprotesistas entrevistados, se recomienda priorizar en el siguiente release:
   * Funcionalidad de exportación directa de reportes clínicos individuales en formato PDF con firma digital para adjuntar a la historia clínica hospitalaria física.
   * Canales de comunicación enriquecida en el Bounded Context de *Communication*, permitiendo el envío de notas de voz cortas y fotografías de lesiones dérmicas en el muñón directamente al terapeuta tratante.

#### 2. Seguridad, Gobernanza y Cumplimiento Normativo en Salud

5. **Alineamiento con Estándares Internacionales de Privacidad Médica (HIPAA / GDPR):**  
   Al tratarse de una solución que gestiona datos de salud altamente sensibles e historiales biomecánicos, se recomienda implementar cifrado a nivel de campo (*column-level encryption*) en las tablas de pacientes y sesiones de marcha en la base de datos relacional. Asimismo, se debe formalizar una auditoría periódica de cumplimiento basada en HIPAA (Health Insurance Portability and Accountability Act) y normativas locales de protección de datos personales en salud.

6. **Fortalecimiento del Bounded Context IAM y Autenticación Multifactor (MFA):**  
   Se sugiere robustecer el módulo de identidad integrando autenticación de dos factores (2FA / MFA vía TOTP) para los perfiles administrativos y clínicos, así como habilitar mecanismos de federación de identidades (SAML 2.0 / OpenID Connect) que faciliten el inicio de sesión único (Single Sign-On - SSO) en redes de clínicas y hospitales asociados.

#### 3. Escalabilidad Cloud e Infraestructura Tecnológica

7. **Consolidación en el Ecosistema de Amazon Web Services (AWS):**  
   Tras el exitoso despliegue del frontend en **AWS Amplify**, se recomienda migrar progresivamente el backend RESTful en ASP.NET Core desde Render hacia **Amazon ECS (Elastic Container Service)** con AWS Fargate y la base de datos MySQL hacia **Amazon RDS for MySQL** multi-AZ dentro de la misma Virtual Private Cloud (VPC). Esto reducirá la latencia de red entre capas, garantizará respaldos automatizados con tolerancia a desastres y optimizará los costos operativos bajo un modelo de consumo elástico.

8. **Monitoreo Proactivo y Observabilidad de Servicios Cloud:**  
   Implementar herramientas de observabilidad distribuida como Amazon CloudWatch y AWS X-Ray para rastrear los tiempos de respuesta de las APIs, la latencia en la ingesta de telemetría y generar alarmas automáticas ante degradaciones de servicio o picos de tráfico en la Web Application.

#### 4. Estrategia de Pilotaje Clínico y Go-to-Market

9. **Despliegue de Pilotos Clínicos Controlados en Entornos Reales:**  
   Se aconseja ejecutar acuerdos piloto formales con 3 a 5 centros de rehabilitación y talleres ortopédicos durante un periodo de 3 a 6 meses. Este pilotaje permitirá medir en condiciones reales las métricas de éxito del modelo Lean UX: tasa de resolución de alertas críticas en menos de 48 horas, frecuencia de uso semanal por paciente y porcentaje de renovación de licencias anuales por clínica.

10. **Refinamiento de la Estrategia de Monetización y Onboarding Institucional:**  
    Implementar asistentes de incorporación guiada (*onboarding wizards*) en la Web Application para que las clínicas puedan registrar su personal, importar lotes de pacientes y configurar prótesis sin requerir asistencia técnica presencial, facilitando la conversión desde la Landing Page hacia planes de suscripción activos.


### Video About-the-Team

En esta sección se presenta el video **About-the-Team** desarrollado por el equipo **SeniorsInProcess**, el cual sintetiza nuestro proceso de trabajo colaborativo a lo largo de los Sprints para la creación de la plataforma **Prothia**.

Durante el ciclo de vida del proyecto, el equipo aplicó el marco de trabajo ágil Scrum, gestionando la planificación y el seguimiento de tareas mediante tableros en **Trello** y manteniendo una comunicación sincrónica constante a través de **Discord**. Desde las etapas iniciales de investigación (*Needfinding* y *Lean UX*) y el modelado del dominio mediante *EventStorming* en **Miro**, hasta el diseño de interfaces en **Figma**, la definición de la arquitectura distribuida bajo el **Modelo C4** en **Structurizr** y la implementación del código fuente en **GitHub** (aplicando *GitFlow*, *Conventional Commits* y *Semantic Versioning*), cada integrante asumió un liderazgo técnico distribuido. Esta organización permitió construir y desplegar satisfactoriamente nuestra Landing Page, la aplicación web en **Vue 3 / PrimeVue** y los servicios backend RESTful en **ASP.NET Core (C#)**, cumpliendo con los criterios de liderazgo conjunto, inclusión y efectividad establecidos en el **ABET Student Outcome 5**.

El video incluye una retrospectiva general narrada con evidencias de nuestras sesiones reales de coordinación, seguida por los testimonios individuales ante cámara de cada uno de los cuatro integrantes del equipo, quienes detallan sus aportes técnicos, los retos superados y las competencias de ingeniería de software desarrolladas.

#### Pauta de Secuencias de Contenido (Timing)

| Sección del Video | Tiempo de Inicio (hh:mm:ss) | Descripción del Contenido |
|---|---|---|
| 1. Introducción y Problemática | 00:00:00 | Presentación de SeniorsInProcess, misión de Prothia y ciclo Lean UX. |
| 2. Modelado y Arquitectura | 00:01:30 | Resumen de EventStorming, diseño inclusivo, modelo C4 y Clean Architecture. |
| 3. Desarrollo y Sprints | 00:03:00 | Gestión en GitHub, despliegue del Sprint 1, Frontend (Sprint 2) y Backend (Sprint 3). |
| 4. Testimonio: Ana Camila Patricio | 00:05:00 | Requisitos, configuración base Frontend, módulos de prescripción y comunicación. |
| 5. Testimonio: Oscar Checa | 00:06:00 | Entrevistas, módulos de pacientes y monitoreo, aprendizajes en DDD. |
| 6. Testimonio: Leonardo Dextre | 00:07:00 | Documentación, módulos de facturación y taller, integración de arquitectura escalable. |
| 7. Testimonio: Carlos Salcedo | 00:08:00 | Landing Page, portal de pacientes, analítica y gestión de despliegues en la nube. |


#### Evidencia y Enlaces de Publicación

* **Duración total del video:** 8 minutos 
* **Nombre de archivo reglamentario:** `upc-pre-202620-1asi0730-8155-SeniorsInProcess-about-the-team-sprint-3.mp4`
* **Enlace en Microsoft Stream:** https://tinyurl.com/2humrjdd
* **Enlace en YouTube:** https://youtu.be/YzWYOWRyu6U

![Captura del Video About-the-Team](../assets/Evidencia%20About%20the%20team.png)