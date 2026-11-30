## 5.2. Landing Page, Services & Applications Implementation

### 5.2.1. Sprint 1

Durante este primer sprint, el equipo se enfocó en la implementación de la Landing Page de Prothia, estableciendo el principal canal de comunicación pública y captación para la plataforma biomecánica.  

### 5.2.1.1. Sprint Planning 1 

En esta sección se detalla la reunión de planificación del primer sprint, donde se definieron los objetivos y la capacidad del equipo. 


| **Sprint #** | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | Reunión inicial para definir las prioridades del producto, enfocándonos en establecer la presencia web pública y habilitar la captación de usuarios interesados mediante la Landing Page. |
| **Date** | 2026-09-03 |
| **Time** | 20:00 PM |
| **Location** | Microsoft Teams Group Call |
| **Prepared By** | Patricio Farias, Ana Camila |
| **Attendees (to planning meeting)** | Patricio Farias, Ana Camila / Checa Burga, Oscar Diego / Dextre Flores, Leonardo Felix / Salcedo Correa, Carlos Mathhew / Barrenechea Bustamante, Rafael Andre |
| **Sprint n - 1 Review Summary** | Durante la fase preliminar, el equipo definió la arquitectura de información, elaboró los wireframes y mock-ups, y configuró los repositorios en GitHub junto con el tablero de Trello. Se revisaron y aprobaron los diseños iniciales que servirán como base para la maquetación web. |
| **Sprint n - 1 Retrospective Summary** | **Start:** Realizar sincronizaciones de avance cortas para identificar bloqueos técnicos a tiempo.<br>**Continue:** Mantener la revisión cruzada de diseños y la buena distribución de las tareas.<br>**Stop:** Retrasar la creación de ramas (branches) en el repositorio hasta el momento de escribir el código. |
| **Sprint Goal & User Stories** | |
| **Sprint 1 Goal** | Our focus is on implementing the core information architecture and functionalities of the Prothia landing page. We believe it delivers a clear value proposition to amputee patients, rehabilitation clinics, and orthopedic centers. This will be confirmed when visitors are able to successfully navigate the platform's features, review access plans, and submit a clinical demonstration request. |
| **Sprint 1 Velocity** | 6 |
| **Sum of Story Points** | 6 |

### 5.2.1.2. Aspect Leaders and Collaborators 


A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados en este sprint.  

| Team Member (Last Name, First Name) | GitHub Username | Landing Page (HTML/CSS/JS)<br>Leader (L) / Collaborator (C) | UX/UI & Prototyping<br>Leader (L) / Collaborator (C) | Project Documentation<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: |
| Barrenechea Bustamante, Rafael Andre | yafussssss | C | C | C |
| Checa Burga, Oscar Diego | OscarCheca | C | C | L |
| Dextre Dextre Flores, Leonardo | Leo-dex45 | C | C | C |
| Patricio Farias, Ana Camila | anacamilapatricio-sketch | C | L | L |
| Salcedo Correa, Carlos Mathhew | Matthewnhfe | L | L | C |

### 5.2.1.3. Sprint Backlog 1 


Para organizar el flujo de trabajo, las tareas se gestionaron mediante **Trello**. A continuación se desglosan las historias de usuario priorizadas de la épica EP-09 y sus respectivas tareas. 

**Figura**

![Tablero de control de tareas en Trello para el Sprint 1](../assets/spring1.png)


**Enlace del tablero de Trello:** 

https://tinyurl.com/2z63xtwy


### 5.2.1.4. Development Evidence for Sprint Review 

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SeniorsInProcess/Prothia-Landing-Page | develop | `e5acca4` | Feat(landing): complete landing page structure and content in index.html | Estructura y contenido completos de la Landing page en index.html | 17/09/2026 |
| SeniorsInProcess/Prothia-Landing-Page | develop | `b2c7cce` | Feat(landing): complete landing page styles and responsive layout in styles.css | Completa los estilos de la Landing page y el diseño responsivo en styles.css. | 17/09/2026 |
| SeniorsInProcess/Prothia-Landing-Page | develop | `f2b24fc` | feat(landing): complete main javascript interactions and logic in main.js | Completa las interacciones y la lógica principales de JavaScript en main.js. | 17/09/2026 |
| SeniorsInProcess/Prothia-Landing-Page | develop | `<br/>a4d9681` | feat(landing): complete hero sequence animation logic in hero-sequence.js | Implementar la lógica de animación de la secuencia del hero en hero-sequence.js. | 17/09/2026 |
| SeniorsInProcess/Prothia-Landing-Page | develop | `a4d9681` | feat(landing): complete internationalization logic and language switcher in translation.js | Implementar la lógica de internacionalización y el selector de idioma en translation.js. | 17/09/2026 |

#### 5.2.1.5. Execution Evidence for Sprint Review

Capturas de pantalla de la Landing Page implementada en vistas Desktop y Mobile, acompañadas del video demostrativo de navegación e interacción del sitio.


![Landing Page - Desktop](../assets/Execution-Evidence-Landing.png)


![Landing Page - Mobile](../assets/Execution-Evidence-LandingMobile.png)


link de la landing: https://tinyurl.com/mpu69fp3

link del video: https://tinyurl.com/5aebtwu5

### 5.2.1.6. Services Documentation Evidence for Sprint Review


Durante este Sprint 1, el esfuerzo del equipo se concentró de manera exclusiva en el desarrollo del Landing Page estático (HTML, CSS y JavaScript) y en establecer la identidad visual del producto. Dado que el alcance funcional de esta iteración no contempló aún el desarrollo del backend (RESTful API), no se cuenta con endpoints documentados mediante OpenAPI/Swagger para esta entrega. La documentación de servicios se abordará en los siguientes sprints, conforme se inicie la construcción de la API orientada a dominio de Prothia.


### 5.2.1.7. Software Deployment Evidence for Sprint Review


Para asegurar el acceso público a la propuesta de Prothia, el Landing Page fue desplegado utilizando GitHub Pages. Se consolidó el código estático en la rama develop del repositorio SeniorsInProcess/Prothia-Landing-Page. Desde la sección Settings de GitHub, se configuró "Build and deployment" apuntando a la rama correspondiente. El despliegue generó exitosamente la URL pública, donde se verificó la correcta carga de estilos, scripts de internacionalización y assets visuales en todos los breakpoints.

**Figura**

*Evidencia de deployment 1*

![Github Page - Desktop](../assets/github-pages.png)

*Nota. Elaboración propia.*

**Figura**

*Evidencia de deployment 2*

![Github Page - Mobile](../assets/Execution-Evidence-Landing.png)

### 5.2.1.8. Team Collaboration Insights during Sprint 

El trabajo en equipo durante el Sprint 1 fluyó de manera estructurada bajo el flujo de GitFlow. Cada integrante clonó el repositorio y trabajó sobre ramas feature/ específicas (ej. feature/contact-form, feature/hero-section). Al finalizar las tareas asignadas en Trello, se abrieron Pull Requests hacia la rama develop, los cuales fueron revisados activamente por Ana Camila como Team Leader antes de ser integrados. Esto garantizó que el código HTML/CSS mantuviera las convenciones establecidas en nuestras Style Guidelines y evitó conflictos significativos al unificar las vistas del Landing Page. 

![GitHub Insights](../assets/Github-Insights.png)

*Nota*. Elaboracion propia

### 5.2.2. Sprint 2

Durante el Sprint 2, el equipo SeniorsInProcess enfocó su trabajo en aplicar las mejoras a la versión pública de la Landing Page y en desarrollar y desplegar la primera versión funcional de la aplicación web de Prothia, implementando todos los Bounded Contexts definidos en la arquitectura Domain-Driven Design para los tres segmentos objetivo.

#### 5.2.2.1. Sprint Planning 2

El Sprint Planning 2 se enfocó en el despliegue de mejoras del sitio web estático (Landing Page) de Prothia y en el desarrollo y despliegue de la primera versión funcional de la aplicación web de Prothia. El objetivo principal de esta iteración es consolidar la plataforma digital conectando a pacientes amputados, profesionales de clínicas de rehabilitación y técnicos de centros ortopédicos.

| Sprint # | Sprint 2 |
| :--- | :--- |
| **SPRINT PLANNING BACKGROUND** | |
| Date | 2026-10-01 |
| Time | 8:00 PM |
| Location | Reunión virtual mediante Discord y Microsoft Teams |
| Prepared By | Patricio Farias, Ana Camila |
| Attendees (to planning meeting) | Ana Camila Patricio Farias, Oscar Diego Checa Burga, Leonardo Felix Dextre Flores, Carlos Matthew Salcedo Correa, Rafael Andre Barrenechea Bustamante |
| **SPRINT 2 REVIEW & RETROSPECTIVE SUMMARY** | |
| Sprint 2 Review Summary | Se validó la versión mejorada de la Landing Page con conexión directa hacia la aplicación web y el funcionamiento de los módulos del frontend en Vue 3 y PrimeVue para pacientes, clínicas y centros ortopédicos. |
| Sprint 2 Retrospective Summary | Durante este sprint, todos los integrantes compartieron sus ideas respecto a la aplicación web, los Bounded Contexts, la arquitectura DDD en el frontend y las funcionalidades por rol. Tuvimos tareas bien organizadas y realizadas mediante ramas `feature/` y Pull Requests hacia `develop`, lo cual se verifica en los avances del informe y de la aplicación web desplegada. |
| **SPRINT GOAL & USER STORIES** | |
|Sprint 2 Goal|Nuestro enfoque está en implementar las mejoras en la Landing Page y el desarrollo y despliegue de la aplicación web de Prothia, asegurando su coherencia visual, funcionalidad multilingüe (ES/EN) y acceso diferenciado para nuestros tres segmentos objetivo (pacientes amputados, clínicas de rehabilitación y centros ortopédicos). Creemos que esto ofrece una experiencia de navegación clara, accesible e integrada a los usuarios potenciales de nuestra solución. Esto se confirmará cuando los usuarios puedan alternar el idioma desde la interfaz, navegar intuitivamente por cada módulo sin errores visuales y consultar o registrar información simulada mediante JSON Server y servicios mock en producción.|

#### 5.2.2.2. Aspect Leaders and Collaborators

A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados durante el Sprint 2, reflejando la distribución real de responsabilidades sobre la aplicación web, su despliegue y la documentación del proyecto.

| Team Member (Last Name, First Name) | GitHub Username | Aplicación Web Leader (L) / Collaborator (C) | Despliegue de la Aplicación Web Leader (L) / Collaborator (C) | Project Documentation Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: |
| **Patricio Farias, Ana Camila** | anacamilapatricio-sketch | L | C | L |
| **Checa Burga, Oscar Diego** | `OscarCheca` | L | C | L |
| **Dextre Flores, Leonardo Felix** | `leo-dex45` | C | L | C |
| **Salcedo Correa, Carlos Matthew** | `Matthewnhfe` | L | L | C |
| **Barrenechea Bustamante, Rafael Andre** | `yafussssss` | C | C | C |

#### 5.2.2.3. Sprint Backlog 2

El objetivo principal del Sprint 2 es poner en operación la primera versión de la aplicación web y optimizar la experiencia interactiva del Landing Page. Para el seguimiento ágil de las historias de usuario y tareas de desarrollo, se utilizó la herramienta **Trello**. A continuación, se presenta la evidencia del tablero del sprint y la tabla de control de estado correspondiente.

**Figura**  

*Tablero de control de tareas en Trello para el Sprint 2*


![Tablero de control de tareas en Trello para el Sprint 2](../assets/sprint2.png) 

*Nota. Captura del tablero en Trello.*

**Enlace del tablero de Trello:**  

https://tinyurl.com/d3rj6kvc


| **Story Id** | **User Story Title** | **Task Id** | **Task Title** | **Task Description** | **Story point** | **Assigned** | **Status** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| US-01 | Registro de datos del paciente en la clínica | US001TASK001 | Formulario y store de alta de pacientes | Implementar entidad `Patient`, patient store y formulario de registro clínico con validación de DNI y nivel K. | 3 | Oscar | Done |
| US-02 | Asociación de prótesis a un paciente | US002TASK001 | Modal de vinculación de prótesis | Desarrollar diálogo en el módulo workshop para asociar una prótesis disponible del inventario a un paciente. | 3 | Leonardo | Done |
| US-03 | Consulta de ficha del paciente | US003TASK001 | Vista de directorio y expediente 360 | Implementar lista de pacientes, filtros de selección y vista de expediente clínico integral con prótesis vinculada. | 2 | Oscar | Done |
| US-04 | Visualización del dashboard biomecánico | US004TASK001 | Dashboard de telemetría clínica | Construir la vista de monitoreo biomecánico con métricas de cadencia, simetría bilateral, ángulo sagital e impacto. | 4 | Oscar | Done |
| US-05 | Consulta del historial de datos biomecánicos | US005TASK001 | Vista de historial de marcha en portal paciente | Implementar vista gait history monitoring en patient-portal con gráficos de evolución semanal y sesiones. | 3 | Carlos | Done |
| US-06 | Identificación de postura o movimiento inadecuado | US006TASK001 | Vista de telemetría en vivo para paciente | Desarrollar pantalla de biofeedback en vivo (live telemetry) con indicadores visuales de alineación postural. | 4 | Carlos | Done |
| US-07 | Asignación de plan de ejercicios | US007TASK001 | Editor de prescripción terapéutica | Crear entidades `Prescription` y `Exercise`, servicio API, store Pinia y vista de asignación de rutinas clínicas. | 4 | Camila | Done |
| US-08 | Registro de cumplimiento de ejercicios | US008TASK001 | Vista de ejercicios diarios del paciente | Implementar en patient-portal la lista interactiva de ejercicios prescritos para marcar series completadas. | 3 | Carlos | Done |
| US-09 | Consulta del progreso de rehabilitación | US009TASK001 | Dashboard "Mi Día" y adherencia | Desarrollar el panel de resumen diario del paciente y el indicador porcentual de adherencia semanal. | 3 | Carlos | Done |
| US-10 | Recepción de alerta por postura incorrecta | US010TASK001 | Centro de alertas clínicas | Implementar entidad `Alert`, store y bandeja de eventos críticos por desviación postural en monitoring. | 3 | Oscar | Done |
| US-13 | Registro de historial técnico de la prótesis | US013TASK001 | Bitácora e inventario de flota protésica | Implementar entidad `Prosthesis`, tablas de flota y registro de intervenciones mecánicas en workshop. | 3 | Leonardo | Done |
| US-14 | Programación de mantenimiento preventivo | US014TASK001 | Agenda de mantenimiento preventivo | Desarrollar entidad `MaintenanceSchedule`, store Pinia y calendario de revisiones técnicas agendadas. | 3 | Leonardo | Done |
| US-15 | Recepción de alerta de mantenimiento requerido | US015TASK001 | Centro de alertas de fatiga mecánica | Implementar entidad `MechanicalAlert` y vista de avisos por exceso de ciclos o pico de fuerza en taller. | 2 | Leonardo | Done |
| US-16 | Envío de mensajes entre paciente y clínica | US016TASK001 | Módulo de mensajería clínica | Crear entidad `ClinicalMessage` en communication y vista de chat directo en patient-portal. | 3 | Camila/Carlos | Done |
| US-17 | Compartir información entre clínica y ortopedia | US017TASK001 | Vista de coordinación con taller ortopédico | Implementar entidad `Transmission`, store y formulario para transmitir fichas biomecánicas al taller. | 4 | Camila | Done |
| US-18 | Consulta de notificaciones generales | US018TASK001 | Menú de opciones y avisos de cuenta | Desarrollar el Bounded Context option con store Pinia, API client y componente de presentación. | 3 | Rafael | Done |
| US-19 | Contratación de suscripción anual | US019TASK001 | Vista de suscripción y facturación clínica | Implementar entidades `ClinicSubscription` e `ElectronicInvoice`, servicio API, store y vista en billing. | 4 | Leonardo | Done |
| US-20 | Adquisición de licencia de software | US020TASK001 | Gestión de licencia anual para taller | Integrar vista de control de licencia corporativa de software y cupos de prótesis activas en telemetría. | 2 | Leonardo | Done |
| US-21 | Consulta del estado de suscripción o licencia | US021TASK001 | Historial de comprobantes y vigencia | Mostrar barra de capacidad de cupos activos, vigencia del plan y tabla de facturas electrónicas emitidas. | 2 | Leonardo | Done |
| US-38 | Generación de reporte de progreso del paciente | US038TASK001 | Generador de reportes clínicos | Implementar entidad `ClinicalReport`, analytics store y vista de informe con firma y colegiatura. | 4 | Carlos | Done |
| US-39 | Exportación de datos históricos del paciente | US039TASK001 | Acciones de exportación CSV y PDF clínico | Añadir controles de selección de paciente, periodo de evaluación y botones de exportación. | 2 | Carlos | Done |

* Total de horas invertidas: 50 horas de trabajo colaborativo.

#### 5.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2, el equipo desarrolló el frontend de la aplicación web de Prothia, incorporando la configuración base de Vue 3, PrimeVue, Pinia, Vue Router e internacionalización (EN/ES), así como los Bounded Contexts de `shared`, `monitoring`, `patients`, `communication`, `prescription`, `billing`, `workshop`, `analytics`, `patient-portal`, `iam` y `option`. A continuación, se presenta el registro completo de los 75 commits reales del repositorio (Parte 1: Configuración inicial, shared y monitoring).


| Repository | Author / Branch | Commit Id | Commit Message | Descripción del cambio |
| :--- | :--- | :--- | :--- | :--- |
| Prothia-Frontend | anacamilapatricio-sketch | de2aa3c | chore: initial commit | Inicializa el repositorio base del proyecto frontend en Vue 3 y Vite. |
| Prothia-Frontend | anacamilapatricio-sketch | 6e21554 | chore: clean up code, remove unused imports, remove unused files | Limpia la plantilla inicial eliminando archivos e importaciones no utilizadas. |
| Prothia-Frontend | anacamilapatricio-sketch | a0a6754 | build: add dependencies for project features | Agrega dependencias de PrimeVue, Pinia, Vue Router, Axios y Vue I18n. |
| Prothia-Frontend | anacamilapatricio-sketch | b680551 | feat(i18n): add internationalization support for en and es locales | Configura el plugin de internacionalización para soporte en inglés y español. |
| Prothia-Frontend | anacamilapatricio-sketch | 2765848 | feat(in-app-navigation): add In-app navigation router | Incorpora la configuración base del enrutador de navegación interna. |
| Prothia-Frontend | anacamilapatricio-sketch | b991c56 | feat(state-management): add pinia for state management | Integra Pinia para la gestión centralizada de estado en la aplicación. |
| Prothia-Frontend | anacamilapatricio-sketch | 4c627e0 | feat(environment): add Environment variables for development and production | Añade archivos de variables de entorno para desarrollo y producción. |
| Prothia-Frontend | anacamilapatricio-sketch | 79385f9 | feat(ui): integrate PrimeVue with Material theme | Configura la librería de componentes PrimeVue con el tema visual Material. |
| Prothia-Frontend | anacamilapatricio-sketch | 998c483 | Merge pull request #1 from .../feature/project-configuration | Integra la rama de configuración base del proyecto mediante el PR #1. |
| Prothia-Frontend | OscarCheca | 2d73c91 | feat(shared): add BaseApi and BaseEndpoint infrastructure | Implementa las clases base de infraestructura HTTP para consumo de APIs. |
| Prothia-Frontend | OscarCheca | 2f19f47 | feat(shared): add role store | Crea el store compartido para gestionar el rol activo del usuario. |
| Prothia-Frontend | OscarCheca | 6a76f6e | feat(shared): add presentation views and components for shared | Agrega vistas de presentación y componentes transversales del módulo shared. |
| Prothia-Frontend | OscarCheca | 8f7b63b | refactor(router): fix router names | Estandariza los nombres de las rutas en el archivo de configuración del router. |
| Prothia-Frontend | OscarCheca | e782a9d | Merge branch 'feature/shared' into develop | Integra la rama feature/shared en la rama develop. |
| Prothia-Frontend | OscarCheca | 8326e33 | feat(monitoring): add domain | Crea las entidades de alertas y monitoreo. |
| Prothia-Frontend | anacamilapatricio-sketch | fe3110e | feat(communication): add clinical message and transmission domain entities | Crea las entidades de dominio para mensajes clínicos y transmisiones al taller. |
| Prothia-Frontend | anacamilapatricio-sketch | cb63011 | feat(communication): implement api client and data assemblers | Implementa el cliente API y los ensambladores del módulo communication. |
| Prothia-Frontend | anacamilapatricio-sketch | f036d5c | feat(communication): add communication state management store | Agrega el store de Pinia para gestionar transmisiones y mensajes clínicos. |
| Prothia-Frontend | anacamilapatricio-sketch | 86cd7ba | feat(communication): create workshop coordination view and routes | Desarrolla la vista de coordinación con centros ortopédicos y sus rutas. |
| Prothia-Frontend | anacamilapatricio-sketch | d68ae9d | feat(communication): integrate module routing, translations and mock endpoints | Integra las rutas del módulo, claves de traducción y endpoints simulados. |
| Prothia-Frontend | anacamilapatricio-sketch | 2be0fcf | Merge branch 'feature/communication' into develop | Integra la rama feature/communication en la rama develop. |
| Prothia-Frontend | anacamilapatricio-sketch | 48d668f | feat(prescription): add prescription and exercise domain entities | Define las entidades de dominio de prescripción terapéutica y ejercicios. |
| Prothia-Frontend | anacamilapatricio-sketch | 3cccc4a | feat(prescription): implement api service and exercise assemblers | Implementa el servicio API y ensambladores de planes de ejercicios. |
| Prothia-Frontend | anacamilapatricio-sketch | 4f89b83 | feat(prescription): add prescription pinia store | Crea el store de Pinia para administrar la prescripción de ejercicios. |
| Prothia-Frontend | anacamilapatricio-sketch | 9a23e41 | feat(prescription): implement prescription editor view and routes | Construye la vista del editor de prescripciones clínicas y sus rutas. |
| Prothia-Frontend | anacamilapatricio-sketch | 372627a | Merge branch 'feature/prescription' into develop | Integra la rama feature/prescription en la rama develop. |
| Prothia-Frontend | leo-dex45 | 1e22528 | feat(billing): add clinic subscription and electronic invoice domain entities | Define las entidades de suscripción de clínica y comprobantes electrónicos. |
| Prothia-Frontend | leo-dex45 | a7521d3 | feat(billing): implement api service and data assemblers | Implementa el servicio API y ensambladores de datos del módulo billing. |
| Prothia-Frontend | leo-dex45 | 1a35cd6 | feat(billing): add billing pinia store | Agrega el store de Pinia para el estado de suscripciones y facturación. |
| Prothia-Frontend | leo-dex45 | 1344515 | feat(billing): create clinic subscription view and routes | Desarrolla la vista de administración de suscripción anual y sus rutas. |
| Prothia-Frontend | Matthewnhfe | d7c4dca | feat(analytics): add clinical report domain entity | Define la entidad de dominio para los informes clínicos de evolución. |
| Prothia-Frontend | Matthewnhfe | f66113a | feat(analytics): implement api client and clinical report assembler | Implementa el cliente API y el ensamblador de reportes clínicos. |
| Prothia-Frontend | Matthewnhfe | 7340e25 | feat(analytics): add analytics state management store | Crea el store de Pinia para la gestión de métricas y reportes analíticos. |
| Prothia-Frontend | Matthewnhfe | d6176e7 | feat(analytics): create clinical reports view and routing | Desarrolla la vista generadora de reportes clínicos y su enrutamiento. |
| Prothia-Frontend | Matthewnhfe | 1466900 | feat(patient-portal): create patient layout and portal routing definition | Construye la estructura visual y definición de rutas del portal del paciente. |
| Prothia-Frontend | Matthewnhfe | dba99d2 | feat(patient-portal): add dashboard and daily routine views | Añade el dashboard principal "Mi Día" y la vista de rutina diaria del paciente. |
| Prothia-Frontend | Matthewnhfe | 90fa5d1 | feat(patient-portal): add live telemetry and gait history monitoring views | Implementa las vistas de telemetría en vivo e historial biomecánico de marcha. |
| Prothia-Frontend | Matthewnhfe | 4e759bb | feat(patient-portal): add patient exercises and messaging views | Agrega las vistas de ejercicios asignados y mensajería con el fisioterapeuta. |
| Prothia-Frontend | Matthewnhfe | 06447aa | Merge branch 'feature/patient-portal' into develop | Integra la rama feature/patient-portal en la rama develop. |
| Prothia-Frontend | Matthewnhfe | b1e17e2 | chore(config): configure html entrypoint and vite client type definitions | Configura el archivo raíz index.html y las definiciones de tipos de Vite. |
| Prothia-Frontend | Matthewnhfe | f195df2 | style: define global styles and base application stylesheet | Define las variables CSS globales y la hoja de estilos base de Prothia. |
| Prothia-Frontend | Matthewnhfe | e7cbea8 | feat(app): implement root application component and layout viewport | Implementa el componente raíz App.vue y el contenedor de vistas. |
| Prothia-Frontend | Matthewnhfe | f7504b6 | feat(main): bootstrap vue application with plugins and global providers | Inicializa la instancia principal de Vue integrando plugins y proveedores. |
| Prothia-Frontend | Matthewnhfe | 99b7680 | chore(config): configure development environment variables | Ajusta la configuración de variables de entorno para el servidor local. |
| Prothia-Frontend | Matthewnhfe | 1614be1 | Merge branch 'feature/app-setup' into develop | Integra la rama feature/app-setup en develop |

#### 5.2.2.5.Execution Evidence for Sprint Review

En esta sección se presentan las evidencias de ejecución de la aplicación web de Prothia correspondientes al Sprint 2, siguiendo la estructura de presentación de referencia de Noxway. Las vistas muestran las interfaces desarrolladas en Vue 3 y PrimeVue y los resultados de las interacciones desde los perfiles de Paciente Amputado, Profesional de Clínica de Rehabilitación y Técnico de Centro Ortopédico.

**Enlaces de Ejecución Pública en Producción**

*   **Aplicación Web Desplegada (Prothia Frontend):** https://prothia-web-app-7003f.web.app/

*   **Landing Page Desplegada (v2.0):** https://tinyurl.com/mpu69fp3

*Figura 1. Inicio de Sesión y Selección de Rol (Módulo IAM).*


![Inicio de Sesión y Selección de Rol (Módulo IAM)](../assets/iam.png)


*Figura 2. Dashboard Principal del Paciente ("Mi Día" - Patient Portal).*


![Dashboard Principal del Paciente ("Mi Día" - Patient Portal)](../assets/figura2.png)


*Figura 3. Telemetría Biomecánica en Vivo e Historial de Marcha.*


![Telemetría Biomecánica en Vivo e Historial de Marcha](../assets/figura3.png) 


![Historial de Marcha](../assets/marcha.png)


*Figura 4. Mis Ejercicios y Mensajería Clínica del Paciente.*


![Mis Ejercicios y Mensajería Clínica del Paciente](../assets/ejercicios.png)


![Mensajería Clínica del Paciente](../assets/mensajeria.png)


*Figura 5. Dashboard Clínico y Alta de Pacientes (Módulo Patients).*


![Dashboard Clínico y Alta de Pacientes (Módulo Patients)](../assets/clinica.png)


![Alta de Pacientes](../assets/paciente.png)


*Figura 6. Prescripción Terapéutica y Centro de Alertas (Prescription & Monitoring).*


![Prescripción Terapéutica y Centro de Alertas](../assets/prescripcion.png)


![Centro de Alertas](../assets/alertas.png)


*Figura 7. Coordinación con Ortopedia, Reportes y Suscripción (Communication, Analytics & Billing).*


![Coordinación con Ortopedia, Reportes y Suscripción](../assets/reporte.png)


![Suscripción](../assets/suscripcion.png)


*Figura 8. Portal del Taller Ortopédico: Flota, Mantenimiento y Alertas (Módulo Workshop).*


![Portal del Taller Ortopédico: Flota, Mantenimiento y Alertas (Módulo Workshop)](../assets/taller.png)


![Flota](../assets/flota.png)


![Mantenimiento](../assets/mantenimiento.png)


![Alertas de Fatiga Mecánica](../assets/alertasss.png)


#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 se implementaron los servicios de consumo HTTP en el frontend de Prothia (SeniorsInProcess-Prothia-Frontend) apoyados en la infraestructura compartida BaseApi y BaseEndpoint (basada en Axios) y en clases Assembler para transformar los recursos JSON hacia las entidades de dominio de cada Bounded Context.

En el entorno de desarrollo local se utiliza JSON Server con datos simulados definidos en el archivo server/db.json. Para el entorno de producción desplegado, la configuración en environment.production conecta los servicios con endpoints mock en la nube (Beeceptor / Mock API). Los ejemplos presentados en la tabla muestran los campos principales de los recursos consumidos por cada módulo del frontend.

**Configuración de URLs Base de Servicios en el Frontend**

*   **URL base local (JSON Server):** http://localhost:3000

*   **Repositorio con servicios y datos simulados:** https://tinyurl.com/93nmmvkf

| Acción / Módulo | Método HTTP | Sintaxis de llamada local | Parámetros / cuerpo | Ejemplo parcial de respuesta | Explicación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Consultar pacientes (patients) | GET | http://localhost:3000/patients | Ninguno | `[{"id":1,"fullName": "Carlos Mendoza Arias", "kLevel":"K3"}]` | Devuelve el directorio de pacientes amputados registrados en la clínica. |
| Registrar paciente (patients) | POST | http://localhost:3000/patients | Body JSON (Patient) | `{"id": 5, "dni": "45892104", "amputationLevel": "Transtibial"}` | Almacena un nuevo paciente en el catálogo clínico y actualiza el store. |
| Consultar sesiones (monitoring) | GET | http://localhost:3000/gaitSessions | Ninguno | `[{"id":1,"patientId":1, "cadence":96, "symmetry":92.4}]` | Obtiene las sesiones telemétricas de marcha y sus métricas biomecánicas. |
| Consultar alertas (monitoring) | GET | http://localhost:3000/alerts | Ninguno | `[{"id": 1, "patientName": "Carlos Mendoza", "severity":"Warning"}]` | Devuelve el historial de alertas clínicas por desviación postural o impacto. |
| Consultar umbrales (monitoring) | GET / PUT | http://localhost:3000/thresholds | Body JSON en PUT | `[{"id":1,"patientId":1, "maxPelvicTilt":12,"maxAsymmetry":15}]` | Consulta o actualiza los parámetros de sensibilidad de alerta por paciente. |
| Consultar planes (prescription) | GET / POST | http://localhost:3000/prescriptions | Body JSON en POST | `[{"id":1,"patientId":1, "phase": "Fase 2", "adherence":88}]` | Obtiene o publica planes de prescripción terapéutica y ejercicios asignados. |
| Consultar transmisiones (communication) | GET / POST | http://localhost:3000/transmissions | Body JSON en POST | `[{"id":1,"patientName":"Carlos Mendoza", "workshop":"Ortopedia Avanzada"}]` | Lista o registra el envío de fichas biomecánicas entre clínica y ortopedia. |
| Consultar mensajes (communication) | GET / POST | http://localhost:3000/clinicalMessages | Body JSON en POST | `[{"id":1,"sender": "Lic. Diego Salazar", "text": "Mantén el apoyo..."}]` | Gestiona los mensajes de interconsulta entre el paciente y su fisioterapeuta. |

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 2 se realizó el despliegue de la primera versión funcional del frontend de Prothia mediante Firebase Hosting, habilitando su acceso público desde cualquier navegador web. El proyecto utilizado en la consola de Firebase se identifica como prothia-web-app-7003f. Asimismo, se actualizó el despliegue de la Landing Page en GitHub Pages conectando sus botones de acción directamente hacia la aplicación web desplegada.

**Datos de Alojamiento y Publicación (Sprint 2)**

*   **Plataforma de alojamiento de la Web Application:** Firebase Hosting (prothia-web-app-7003f).

*   **Repositorio del Frontend:** https://tinyurl.com/93nmmvkf

*   **Aplicación Web Desplegada:** https://prothia-web-app-7003f.web.app/

*Figura 1. Evidencia de publicación en Firebase Hosting.*


![Evidencia de publicación en Firebase Hosting](../assets/firebase.png)

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2, el equipo organizó el desarrollo del frontend de Prothia mediante ramas de funcionalidades (feature/<bounded-context>) y su integración progresiva en la rama develop y main. La siguiente tabla resume los aportes reales verificados en el historial de commits del repositorio SeniorsInProcess-Prothia-Frontend:

| Integrante | Usuario de GitHub | Aportes registrados en SeniorsInProcess-Prothia-Frontend |
| :--- | :--- | :--- |
| Patricio Farias, Ana Camila | anacamilapatricio-sketch | Inicialización del repositorio, configuración de dependencias, i18n, router, Pinia, variables de entorno y PrimeVue Material (PR #1); desarrollo completo e integración de los módulos Communication y Prescription . |
| Checa Burga, Oscar Diego | OscarCheca | Desarrollo de la infraestructura Shared (BaseApi, BaseEndpoint, role store, vistas compartidas), diccionarios en.json y es.json, e implementación completa de los módulos Monitoring y Patients . |
| Dextre Flores, Leonardo Felix | leo-dex45 | Desarrollo completo de los módulos Billing (entidades, API service, Pinia store y vista de suscripción clínica) y Workshop (flota de prótesis, agenda de mantenimiento preventivo, alertas mecánicas y vistas de taller) . |
| Salcedo Correa, Carlos Matthew | Matthewnhfe | Desarrollo de los módulos Analytics (reportes clínicos) y Patient-Portal (layout, dashboard diario, telemetría en vivo, historial de marcha, ejercicios y mensajes), además de la configuración raíz App-Setup . |
| Barrenechea Bustamante, Rafael Andre | yafussssss | Desarrollo completo del módulo IAM (entidad de usuario, comandos auth, cliente API, interceptores, auth guard, Pinia store y vistas sign-in/sign-up), del módulo Option y actualización del README.md. |

**Figura**  


*Métricas de colaboración y commits en GitHub Insights para el Sprint 2*


![Analíticos de colaboración en GitHub - Sprint 2](../assets/sprint2insight.png)

*Nota. Registro de contribuciones y frecuencia de commits de los integrantes del equipo durante el Sprint 2 obtenido desde GitHub Insights.*

### 5.2.3. Sprint 3

Durante el Sprint 3, el equipo centró su esfuerzo en el diseño, implementación y documentación del servicio backend (**Prothia Platform REST API**) utilizando **C#**, **ASP.NET Core (.NET 10)** y **Entity Framework Core** bajo una arquitectura guiada por el dominio (**DDD**) y **Clean Architecture**. Asimismo, se configuró la persistencia relacional en **MySQL** (administrada mediante **MySQL Workbench**), se estandarizó el manejo de errores mediante **RFC 9457 (`ProblemDetails`)**, se documentaron los contratos mediante **Scalar / OpenAPI** con soporte de internacionalización (`i18n`) y autenticación **HTTP Bearer Token (JWT)**, y se establecieron las bases de integración con la aplicación web frontend.

#### 5.2.3.1. Sprint Planning 3

En esta sesión se establecieron las prioridades técnicas para construir los 8 *Bounded Contexts* principales del servidor (`Patients`, `Prescriptions`, `Monitoring`, `Workshop`, `Communication`, `Analytics`, `Billing` e `IAM`) apoyados en el núcleo transversal `Shared`, abarcando las **21 Technical Stories** especificadas para la API RESTful (`TS-PAT-001` a `TS-IAM-002`).

| Campo | Detalle | 
| ----- | ----- | 
| **Sprint #** | Sprint 3 | 
| **Sprint Planning Background** | Reunión de planificación orientada a la implementación del backend RESTful en ASP.NET Core (.NET 10), configuración de persistencia relacional en MySQL Workbench, estandarización de respuestas RFC 9457 (`ProblemDetails`), exposición de documentación interactiva con Scalar/OpenAPI e integración con el frontend en Vue 3. | 
| **Date** | 2026-10-20 | 
| **Time** | 08:00 PM | 
| **Location** | Reunión virtual mediante Discord y Microsoft Teams | 
| **Prepared By** | Salcedo Correa, Carlos Mathhew / Checa Burga, Oscar Diego | 
| **Attendees (to planning meeting)** | Patricio Farias, Ana Camila / Checa Burga, Oscar Diego / Dextre Flores, Leonardo Felix / Salcedo Correa, Carlos Mathhew / Barrenechea Bustamante, Rafael Andre | 
| **Sprint 2 Review Summary** | Se validó y desplegó la primera versión de la Web Application en Vue 3 y PrimeVue sobre Firebase Hosting, integrando enrutamiento por roles, soporte multilingüe (ES/EN) y mejoras en la Landing Page. | 
| **Sprint 2 Retrospective Summary** | **Start:** Estandarizar el patrón *Result*, el formato de error RFC 9457 (`ProblemDetails`), convenciones *snake_case* en base de datos y *kebab-case* en rutas (`/api/v1/...`) desde el módulo `Shared` antes de codificar cada contexto. **Continue:** Mantener la integración progresiva mediante ramas `feature/` bajo GitFlow y control de versiones semántico en el `CHANGELOG`. **Stop:** Duplicar lógica de validación entre capas de dominio e interfaz. | 
| **Sprint 3 Goal** | **Nuestro enfoque está en** habilitar flujos clínicos autenticados de extremo a extremo, persistencia de telemetría biomecánica en tiempo real y seguimiento sincronizado de la flota de prótesis en la plataforma Prothia.<br><br>**Creemos que esto brinda** un ecosistema de salud unificado y confiable que proporciona a los pacientes amputados retroalimentación objetiva continua sobre sus rutinas de rehabilitación, dota a los profesionales clínicos de telemetría de marcha y herramientas de resolución inmediata de alertas, y otorga a los talleres ortopédicos visibilidad transparente sobre el desgaste y mantenimiento preventivo de las prótesis, transitando la solución de datos simulados hacia operaciones transaccionales reales.<br><br>**Esto se confirmará cuando:**<br>1. Los pacientes amputados inicien sesión, consulten sus ejercicios terapéuticos asignados y registren sesiones de marcha telemétrica.<br>2. Los fisioterapeutas y médicos registren nuevos pacientes amputados, formulen planes de prescripción y resuelvan alertas clínicas posturales.<br>3. Los técnicos ortopédicos vinculen prótesis a pacientes registrados, verifiquen alertas de fatiga mecánica y coordinen fechas de mantenimiento preventivo. | 
| **Sprint 3 Velocity** | 63 Story Points | 
| **Sum of Story Points** | 63 Story Points (21 Technical Stories: `TS-PAT-001` a `TS-IAM-002`) | 

#### 5.2.3.2. Aspect Leaders and Collaborators

El equipo organizó los aspectos del Sprint 3 combinando los Bounded Contexts de la arquitectura DDD y las dimensiones de infraestructura cloud. Cada integrante asumió el liderazgo (**L**) en su respectivo dominio de responsabilidad técnica y colaboró (**C**) activamente en la integración interdisciplinaria de la solución.

| Team Member (Last Name, First Name) | GitHub Username | Core Architecture & Shared Kernel (L/C) | Patients & Clinical Monitoring (L/C) | Workshop & Subscription Billing (L/C) | Analytics, IAM & Cloud Deployment (L/C) | Inter-Clinic Communication & OpenAPI (L/C) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Patricio Farias, Ana Camila** | `anc-f4` | **L** | C | C | C | **L** |
| **Checa Burga, Oscar Diego** | `OscarCheca` | C | **L** | C | C | C |
| **Dextre Flores, Leonardo Felix** | `leo-dex45` | C | C | **L** | C | C |
| **Salcedo Correa, Carlos Matthew** | `Matthewnhfe` | C | C | C | **L** | C |
| **Barrenechea Bustamante, Rafael Andre** | `Rafael1231312331` | C | C | C | C | **L** | 

#### 5.2.3.3. Sprint Backlog 3

El objetivo del Sprint Backlog 3 fue descomponer las **21 Technical Stories** (`TS-PAT-001` a `TS-IAM-002`) y los requisitos transversales del núcleo `Shared` en tareas técnicas concretas (*Work-Items*) estimadas en horas.

* **Tablero de Trello Sprint 3:** https://tinyurl.com/mry8ypmd

* **Captura del Tablero de Trello Sprint 3:**


![Tablero de Trello Sprint 3](../assets/sprint3.png)

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **TS-PAT-001** | Register a New Patient | `TS-PAT-001-T01` | Infraestructura Base y Shared Kernel | Inicializar solución `prothia.sln` (.NET 10), configurar `BaseRepository`, `UnitOfWork`, interceptores de auditoría, convenciones `snake_case`/`kebab-case`, *Result pattern* y errores RFC 9457 `ProblemDetails`. | 5 h | Ana Camila / Oscar | Done | 
| **TS-PAT-001** | Register a New Patient | `TS-PAT-001-T02` | Comando de Alta de Paciente y Validación DNI | Implementar agregado `Patient`, objetos de valor (`Dni`, `KLevel`, `AmputationLevel`, `ProsthesisCode`), validación de unicidad de DNI y endpoint `POST /api/v1/patients` con cabecera `Location`. | 4 h | Oscar | Done | 
| **TS-PAT-002** | Query All Registered Patients | `TS-PAT-002-T01` | Consulta de Directorio Clínico de Pacientes | Implementar `PatientQueryService` con lectura sin seguimiento (*non-tracking read*), ensamblador `PatientResource` y endpoint `GET /api/v1/patients`. | 2 h | Oscar | Done | 
| **TS-PAT-003** | Query Patient by Identifier | `TS-PAT-003-T01` | Consulta de Paciente por ID y Fachada ACL | Implementar consulta individual `GET /api/v1/patients/{id}`, manejo de `404 Not Found` y exposición de `IPatientsContextFacade` para otros contextos. | 3 h | Oscar | Done | 
| **TS-PRE-001** | Query Rehabilitation Exercise Catalog | `TS-PRE-001-T01` | Catálogo de Ejercicios Terapéuticos | Implementar agregado `Exercise`, repositorio EF Core, servicio de consulta y endpoint `GET /api/v1/exercises` retornando `ExerciseResource` (`id`, `name`, `focus`). | 3 h | Ana Camila | Done | 
| **TS-PRE-002** | Create Exercise Prescription for Patient | `TS-PRE-002-T01` | Emisión de Prescripción Terapéutica con ACL | Implementar agregado `Prescription`, entidad `PrescribedExercise`, validación de paciente vía ACL (`ExternalPatientService`) y endpoint `POST /api/v1/prescriptions`. | 4 h | Ana Camila | Done | 
| **TS-PRE-003** | Get Prescription by Patient ID | `TS-PRE-003-T01` | Consulta de Prescripción Activa por Paciente | Implementar consulta de rutina activa por paciente en repositorio EF Core y exponer endpoint `GET /api/v1/prescriptions/patient/{patientId}`. | 2 h | Ana Camila | Done | 
| **TS-MON-001** | Record Telemetry Gait Session | `TS-MON-001-T01` | Ingesta de Sesiones de Marcha IoT | Implementar agregados `GaitSession` y `GaitSessionAudit`, comando `RecordGaitSessionCommand` y endpoint `POST /api/v1/gait-sessions` para persistir pasos, cadencia, simetría y picos de impacto. | 4 h | Oscar | Done | 
| **TS-MON-002** | Query Clinical Postural Alerts | `TS-MON-002-T01` | Consulta Cronológica de Alertas Posturales | Implementar agregado `Alert`, repositorio EF Core y endpoint `GET /api/v1/alerts` ordenado por fecha de ocurrencia retornando `AlertResource`. | 3 h | Oscar | Done | 
| **TS-MON-003** | Resolve Postural Alert | `TS-MON-003-T01` | Resolución de Alertas Clínicas | Implementar comando `ResolveAlertCommand`, actualización de estado a `Resolved` con marca temporal `resolvedAt` y endpoint `PUT /api/v1/alerts/{id}/resolve`. | 2 h | Oscar | Done | 
| **TS-MON-004** | Calibrate Patient Threshold Profile | `TS-MON-004-T01` | Calibración de Perfiles de Umbrales Biomecánicos | Implementar agregado `ThresholdProfile` (`pelvicTilt`, `asymmetry`, `cadence`, `impactPeak`) y endpoints `POST` y `PUT /api/v1/threshold-profiles`. | 3 h | Oscar | Done | 
| **TS-WRK-001** | Register / Associate a Prosthesis | `TS-WRK-001-T01` | Registro y Asociación de Prótesis en Flota | Implementar agregado `Prosthesis` y `ProsthesisAudit` (`serialNumber`, `kLevel`, `socketType`), repositorio EF Core y endpoint `POST /api/v1/prostheses`. | 4 h | Leonardo | Done | 
| **TS-WRK-002** | Schedule Preventive Maintenance | `TS-WRK-002-T01` | Programación de Mantenimiento Preventivo | Implementar agregado `MaintenanceSchedule`, validación de fechas e identificadores fuertemente tipados, y endpoint `POST /api/v1/maintenance-schedules`. | 3 h | Leonardo | Done | 
| **TS-WRK-003** | Mechanical Alert Dispatch & Resolution | `TS-WRK-003-T01` | Despacho y Resolución de Alertas Mecánicas | Implementar agregado `MechanicalAlert` (`MechanicalAlertSeverity`, `MechanicalAlertStatus`), creación de alertas por sobrecarga y resolución vía `PUT /api/v1/mechanical-alerts/{id}/resolve`. | 3 h | Leonardo | Done | 
| **TS-COM-001** | Transmit Clinical File to Workshop | `TS-COM-001-T01` | Transmisión de Ficha Clínica a Taller Externo | Implementar modelo de transmisión clínica, configuración EF Core, servicio ACL y endpoint `POST /api/v1/clinical-transmissions` retornando `ClinicalTransmissionResource` (`status: 'Transmitted'`). | 4 h | Ana Camila / Rafael | Done | 
| **TS-COM-002** | Exchange Clinical Coordination Messages | `TS-COM-002-T01` | Mensajería de Coordinación Clínica y Notificaciones | Implementar agregados `Message` y `UserNotification`, servicios CQRS con patrón *Result* y endpoints `GET` y `POST /api/v1/clinical-messages`. | 4 h | Rafael / Ana Camila | Done | 
| **TS-ANA-001** | Generate and Issue Clinical Report | `TS-ANA-001-T01` | Generación y Emisión de Reporte Clínico | Implementar agregado `ClinicalReport`, entidad `ReportIndicator`, validación de RUC (`TaxId`), colegiatura (`TherapistRegistry`) y paciente vía ACL, y endpoint `POST /api/v1/reports`. | 5 h | Carlos | Done | 
| **TS-ANA-002** | Query Reports by ID or Patient | `TS-ANA-002-T01` | Consulta de Reportes Clínicos y Serialización CSV | Implementar `ClinicalReportRepository` con *eager loading* de indicadores, serialización CSV (`KinematicIndicator`) y endpoints `GET /api/v1/reports` y `GET /api/v1/reports/{id}`. | 3 h | Carlos | Done | 
| **TS-BIL-001** | Manage Clinic Subscription | `TS-BIL-001-T01` | Gestión de Suscripciones y Cupos de Clínica | Implementar agregado `ClinicSubscription`, objetos de valor (`PatientQuota`, `SubscriptionPeriod`, `PaymentMethodSummary`) y endpoints `GET` y `PUT /api/v1/clinic-subscriptions/{id}`. | 4 h | Leonardo | Done | 
| **TS-BIL-002** | Query Electronic Invoices | `TS-BIL-002-T01` | Emisión y Consulta de Facturas Electrónicas | Implementar agregado `ElectronicInvoice` (`Money`, `InvoiceNumber`, `InvoiceStatus`), repositorio ordenado y endpoint `GET /api/v1/invoices`. | 3 h | Leonardo | Done | 
| **TS-IAM-001** | User Sign-Up | `TS-IAM-001-T01` | Registro de Cuentas de Usuario con BCrypt | Implementar agregado `User`, servicio de hashing `BCrypt`, detección de duplicidad (`409 Conflict`) y endpoint `POST /api/v1/authentication/sign-up`. | 3 h | Carlos | Done | 
| **TS-IAM-002** | User Sign-In & Token Issuance | `TS-IAM-002-T01` | Autenticación JWT, Middleware y Conexión MySQL | Implementar emisor de tokens JWT, middleware de autorización Bearer, endpoint `POST /api/v1/authentication/sign-in`, cadena de conexión MySQL y documentación Scalar/OpenAPI (`v0.1.7`). | 4 h | Carlos / Oscar | Done | 

#### 5.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 se implementó la arquitectura completa del servidor en el repositorio `SeniorsInProcess-Prothia-Backend` siguiendo el flujo de ramas `feature/<context>` integradas hacia `develop`. La siguiente tabla consolida los **28 commits más relevantes** que evidencian la construcción progresiva de las 21 Technical Stories y la participación de los cinco integrantes del equipo:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body / Descripción | Commited on (Date) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| `SeniorsInProcess-Prothia-Backend` | `feature/project-configuration` | `3fd6bcc` | `chore: initial commit` | Inicializa el repositorio base y estructura de solución `.sln` en .NET 10. | 20/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/project-configuration` | `2281704` | `build: add depedencies for solution features` | Agrega paquetes NuGet para Entity Framework Core, MySQL, mediador y OpenAPI. | 20/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/shared` | `3ad7b85` | `feat(conventions): add support for snake case and pluralized table naming conventions` | Configura convenciones de nomenclatura relacional `snake_case` para las tablas de base de datos. | 21/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/shared` | `c07ccb1` | `feat(persitence): implement base repository and unit of work` | Implementa el patrón `BaseRepository` y `UnitOfWork` sobre Entity Framework Core. | 21/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/shared` | `402a97a` | `feat(result): add abstraction for Result pattern implementation` | Incorpora la abstracción del patrón `Result` para el manejo estandarizado de errores y `ProblemDetails`. | 21/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/patients` | `4a9542e` | `feat(patient): add Patient aggregate` | Modela la raíz de agregado `Patient` junto con sus objetos de valor clínicos (`TS-PAT-001`). | 28/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/analytics` | `84d72df` | `feat(analytics): add ClinicalReport aggregate root` | Modela el agregado `ClinicalReport` e indicadores cinemáticos con soporte CSV (`TS-ANA-001`). | 28/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/billing` | `7dc0c2d` | `feat(billing): add ClinicSubscription aggregate root with plan, quota and payment method validation` | Implementa el agregado `ClinicSubscription` con validaciones de cupos y periodo (`TS-BIL-001`). | 28/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/billing` | `57d8041` | `feat(billing): add ElectronicInvoice aggregate root with amount, currency and invoice number validation` | Implementa la raíz de agregado `ElectronicInvoice` con auditoría y validación de formato (`TS-BIL-002`). | 29/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/patients` | `e8b1b90` | `feat(patient): implement Patient repository` | Implementa la persistencia del repositorio de pacientes y contratos de servicio CQRS (`TS-PAT-002`, `TS-PAT-003`). | 30/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/analytics` | `2e793aa` | `feat(analytics): implement ExternalPatientService ACL adapter over IPatientsContextFacade` | Implementa el adaptador *Anti-Corruption Layer (ACL)* para validar pacientes desde `Analytics`. | 31/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/analytics` | `8b6607b` | `feat(analytics): implement ClinicalReportCommandService with patient validation and duplicate detection` | Desarrolla el servicio de comandos de reportes clínicos con detección de duplicados (`TS-ANA-001`). | 31/10/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/analytics` | `997af24` | `feat(analytics): implement ClinicalReportRepository with EF Core eager indicator loading` | Configura mapeos EF Core (`ApplyAnalyticsConfiguration`) y carga ansiosa de indicadores (`TS-ANA-002`). | 01/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/analytics` | `05bca90` | `feat(analytics): add ReportsController REST endpoints (/api/v1/reports)` | Expone los endpoints RESTful de reportes clínicos con metadatos OpenAPI localizados (`TS-ANA-001`, `TS-ANA-002`). | 01/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/billing` | `33c4b6b` | `feat(billing): add ApplyBillingConfiguration with EF Core mappings for ClinicSubscription and ElectronicInvoice` | Configura el mapeo relacional en EF Core e implementa los repositorios de facturación (`TS-BIL-001`, `TS-BIL-002`). | 01/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/patients` | `ab76d58` | `feat(patient): implement PatientsController for managing patients` | Implementa el controlador REST `PatientsController` y sus ensambladores de recursos (`TS-PAT-001` a `TS-PAT-003`). | 02/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/billing` | `395da37` | `feat(billing): implement ClinicSubscriptionCommandService with create and update handlers using Result pattern` | Implementa los servicios de aplicación de suscripciones y facturas electrónicas (`TS-BIL-001`, `TS-BIL-002`). | 02/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/communication` | `b33cf82` | `feat(communication): add Message and UserNotification aggregates with audits` | Crea los agregados de mensajería y notificaciones junto con sus repositorios (`TS-COM-002`). | 03/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/communication` | `5ce8464` | `feat(communication): implement CommunicationNotificationCommandService using Result pattern` | Implementa los servicios de comandos y consultas del contexto `Communication` (`TS-COM-001`, `TS-COM-002`). | 03/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/prescriptions` | `33a1ecd` | `feat(prescriptions): add Prescription aggregate root and queries` | Implementa los agregados `Prescription` y `Exercise`, comandos y consultas de dominio (`TS-PRE-001` a `TS-PRE-003`). | 03/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/shared` | `d858fa9` | `feat(shared): configure asp.net core interfaces, routing and openapi` | Configura pipelines del mediador, manejo global de excepciones, localización y OpenAPI. | 04/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/prescriptions` | `0a1ae6b` | `feat(prescriptions): add resources, excercises controller and prescription controller` | Implementa repositorios EF Core, servicio ACL y controladores REST de prescripción (`TS-PRE-001` a `TS-PRE-003`). | 05/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/billing` | `4f912a0` | `feat(billing): implement ClinicSubscriptionsController` | Expone `ClinicSubscriptionsController` e `InvoicesController` con mapeo `ProblemDetails` y OpenAPI (`TS-BIL-001`, `TS-BIL-002`). | 06/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/monitoring` | `4911c55` | `feat(monitoring): implement alert and gait session resource assemblers and controllers` | Completa agregados, repositorios, eventos y controladores REST de alertas, umbrales y sesiones (`TS-MON-001` a `TS-MON-004`). | 07/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/workshop` | `acf6022` | `feat(workshop): implement presistence in infrastructure` | Implementa agregados (`Prosthesis`, `MaintenanceSchedule`, `MechanicalAlert`) y persistencia EF Core (`TS-WRK-001` a `TS-WRK-003`). | 07/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/workshop` | `d9df43d` | `feat(workshop): implement controllers and location` | Implementa capa de aplicación, recursos REST y controladores del módulo `Workshop` (`TS-WRK-001` a `TS-WRK-003`). | 08/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/communication` | `7050b9d` | `feat(communication): expose clinical messages and transmissions rest endpoints` | Completa la infraestructura EF Core, servicios ACL y endpoints REST de mensajes y transmisiones (`TS-COM-001`, `TS-COM-002`). | 08/11/2026 | 
| `SeniorsInProcess-Prothia-Backend` | `feature/IAM` | `16d18d9` | `feat(iam): add authentication, tokens, and users REST controller endpoints` | Implementa el módulo `IAM` (BCrypt, JWT, middleware, fachada ACL, controladores `TS-IAM-001`, `TS-IAM-002`) y conexión MySQL (`8cd1e3d`). | 08/11/2026 | 

#### 5.2.3.5. Execution Evidence for Sprint Review

Durante el Sprint 3, el equipo completó la integración transversal de los tres productos digitales de la solución Prothia (**Web services**, **Web Application** y **Backend**). En esta iteración se consolidó la transición desde fuentes de datos simuladas hacia una arquitectura desacoplada basada en micro-servicios modulares en ASP.NET Core (.NET 10) y persistencia relacional en MySQL en la nube, garantizando que todas las operaciones realizadas desde la aplicación web en Vue 3 y PrimeVue persistan de manera transaccional e inmediata.

Se verificó la operatividad de los flujos principales para los tres segmentos objetivo identificados en el dominio de negocio: **Paciente Amputado** (autenticación JWT, panel interactivo 'Mi Día', consulta de rutina terapéutica y registro de telemetría de marcha), **Profesional Clínico de Rehabilitación** (directorio de pacientes, alta clínica, evaluación funcional K-Level, prescripción de ejercicios y resolución de alertas posturales) y **Técnico de Taller Ortopédico** (registro de prótesis en flota, agenda de mantenimiento preventivo y resolución de alertas mecánicas).

* **URL de la Landing Page Desplegada:** <https://tinyurl.com/mpu69fp3>
* **URL de la Web Application Desplegada:** <https://prothia-web-app-7003f.web.app/>
* **URL del Backend RESTful API / Scalar UI:** <https://prothia-backend.onrender.com/>

##### Evidencia en Video de Navegación del Producto (Product Navigation Video)

El equipo grabó y editó un video demostrativo de navegación del producto, priorizando los flujos de interacción de negocio de extremo a extremo (*User Flows*) y la validación de persistencia sincrónica con el backend RESTful desplegado.

| Parámetro | Detalle |
| :--- | :--- |
| **Título / Nomenclatura del Video** | `upc-pre-202620-1asi0730-8155-SeniorsInProcess-productnavigation-sprint-3.mp4` |
| **Formato de Grabación** | Video Digital MP4 (Códec H.264 / AAC estéreo) |
| **Duración del Video** | 12 minutos y 45 segundos |
| **Plataforma y Enlace de Publicación** | Microsoft Stream: https://shorturl.at/0ABTB |
| **Participantes en la Demostración** | Patricio Farias, Ana Camila / Checa Burga, Oscar Diego / Dextre Flores, Leonardo Felix / Salcedo Correa, Carlos Matthew / Barrenechea Bustamante, Rafael Andre |

**Resumen de los flujos de navegación demostrados en el video:**
* **Flujo 1 (Web services y llamadas a la acción):** Navegación completa por la Landing Page v2.0, revisión de la propuesta de valor para cada segmento, consulta de planes y redirección interactiva desde los botones CTA hacia la Web Application.
* **Flujo 2 (Portal del Paciente Amputado - "Mi Día"):** Consulta telemétrica de marcha (cadencia, simetría y pasos), visualización del plan de ejercicios prescritos por el fisioterapeuta y registro de una sesión de marcha telemétrica persistida en MySQL.
* **Flujo 3 (Gestión de Clínica de Rehabilitación):** Directorio de pacientes, registro y alta clínica con validación de DNI y nivel funcional K, formulación de prescripción terapéutica y resolución en tiempo real de alertas clínicas por desviación angular.
* **Flujo 4 (Portal de Taller Ortopédico):** Registro de prótesis con número de serie y tipo de encaje (socket), asignación a paciente registrado, programación de mantenimiento preventivo y despacho de alertas mecánicas.
* **Flujo 5 (Comprobación Técnica de Base de Datos y Contratos OpenAPI):** Verificación sincrónica de las tablas y registros en MySQL Workbench y validación interactiva de respuestas HTTP en Scalar / OpenAPI.

<div style="text-align:center;">
  <a href="https://shorturl.at/0ABTB" target="_blank">
    <img src="../assets/yutu.png" width="800" alt="Video de Navegación del Producto - Sprint 3">
  </a>
</div>

*Figura 1. Acceso a la grabación de demostración de navegación y ejecución del producto (Product Navigation - Sprint 3).*

##### Capturas de Pantalla de las Principales Vistas Implementadas en Producción

A continuación se presentan las capturas de pantalla que evidencian la interfaz de usuario de Prothia en funcionamiento y su integración con los servicios backend:

*Figura 2. Landing Page v2.0 de Prothia con Call-to-Action vinculados a la Web Application.*

<div style="text-align:center;"><img src="../assets/calltoaction.png" width="800" alt="Landing Page v2.0 Prothia"></div>

*Figura 4. Dashboard del Paciente Amputado ("Mi Día" - Telemetría de Marcha y Prescripción Activa).*

<div style="text-align:center;"><img src="../assets/execution-webapp-patient-myday.png" width="800" alt="Dashboard del Paciente Mi Día"></div>

*Figura 5. Admisión y Registro Clínico de Pacientes Amputados.*

<div style="text-align:center;"><img src="../assets/execution-webapp-patient-register.png" width="800" alt="Registro y Alta Clínica de Paciente"></div>

*Figura 6. Portal del Taller Ortopédico: Asignación y Control de Prótesis en Flota¿.*

<div style="text-align:center;"><img src="../assets/execution-webapp-prosthesis-assign.png" width="800" alt="Asignación de Prótesis en Taller Ortopédico"></div>

*Figura 7. Esquema relacional, tablas normalizadas y registros persistidos en MySQL Workbench.*

<div style="text-align:center;"><img src="../assets/diagramabd.png" width="800" alt="Esquema y tablas generadas en MySQL Workbench"></div>

*Figura 8. Interfaz interactiva de documentación y prueba de endpoints en Scalar / OpenAPI.*

<div style="text-align:center;"><img src="../assets/scalar.png" width="800" alt="Interfaz interactiva de Scalar OpenAPI mostrando los 8 Bounded Contexts"></div>

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 3 se documentaron la totalidad de los endpoints RESTful correspondientes a las **21 Technical Stories** en ASP.NET Core (.NET 10) siguiendo la especificación **OpenAPI** y expuestos a través de la interfaz interactiva de **Scalar**. Se implementaron convenciones globales con URL base `/api/v1`, rutas en `kebab-case`, respuestas en formato JSON (`application/json; charset=utf-8`), estandarización de errores bajo **RFC 9457 (`ProblemDetails`)**, autenticación mediante **HTTP Bearer Token (`Authorization: Bearer <token>`)** y el **inglés como idioma por defecto**.

* **Repositorio de Web Services (Backend):** <https://tinyurl.com/48yv8t2h>
* **URL de la Documentación Desplegada (Scalar / OpenAPI):** <https://prothia-backend.onrender.com/>
* **Commits asociados a Documentación OpenAPI y ProblemDetails:** `d858fa9` (`Shared OpenAPI`), `99b86f3` (`Security Bearer`), `1bfd059` y `898833a` (`Analytics OpenAPI`), `4c11352` y `ac80eec` (`Billing OpenAPI & ProblemDetails`).

| Technical Story ID | Bounded Context / Acción | Verbo HTTP | Sintaxis de Llamada (Ruta) | Parámetros / Payload (Request) | Ejemplo y Explicación del Response | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **TS-PAT-001** | **Patients** — Register a New Patient | `POST` | `/api/v1/patients` | Body JSON (`fullName`, `dni`, `age`, `amputation`, `kLevel`, `prosthesisCode` opcional) | **201 Created:** Cabecera `Location: /api/v1/patients/{id}` y `PatientResource`. Si el DNI está duplicado retorna **409 Conflict** / **400 Bad Request** con `ProblemDetails`. | 
| **TS-PAT-002** | **Patients** — Query All Registered Patients | `GET` | `/api/v1/patients` | Ninguno | **200 OK:** Arreglo JSON de objetos `PatientResource` con estado de adherencia, simetría y alertas (lectura *non-tracking*). | 
| **TS-PAT-003** | **Patients** — Query Patient by Identifier | `GET` | `/api/v1/patients/{id}` | Path param: `{id}` | **200 OK:** Objeto `PatientResource`. Si `{id}` no existe retorna **404 Not Found**. | 
| **TS-PRE-001** | **Prescriptions** — Query Exercise Catalog | `GET` | `/api/v1/exercises` | Ninguno | **200 OK:** Arreglo JSON de `ExerciseResource` incluyendo `id`, `name` y `focus`. | 
| **TS-PRE-002** | **Prescriptions** — Create Exercise Prescription | `POST` | `/api/v1/prescriptions` | Body JSON (`patientId`, `phaseNumber`, `phaseName`, `durationWeeks`, `frequencyPerWeek`, `exercises` array) | **201 Created:** Retorna `PrescriptionResource` tras validar existencia del paciente vía ACL. Si `patientId` no existe retorna **404 Not Found**. | 
| **TS-PRE-003** | **Prescriptions** — Get Prescription by Patient ID | `GET` | `/api/v1/prescriptions/patient/{patientId}` | Path param: `{patientId}` | **200 OK:** Retorna el `PrescriptionResource` detallado con el plan de rehabilitación activo del paciente. | 
| **TS-MON-001** | **Monitoring** — Record Telemetry Gait Session | `POST` | `/api/v1/gait-sessions` | Body JSON (`patientId`, `durationMinutes`, `steps`, `cadence`, `symmetryPercent`, `alertsCount`, `impactPeakNewtons`) | **201 Created:** Persiste las métricas telemétricas de la sesión de marcha y retorna `GaitSessionResource`. | 
| **TS-MON-002** | **Monitoring** — Query Clinical Postural Alerts | `GET` | `/api/v1/alerts` | Ninguno | **200 OK:** Arreglo JSON de `AlertResource` (pendientes y resueltas) ordenado por fecha de ocurrencia. | 
| **TS-MON-003** | **Monitoring** — Resolve Postural Alert | `PUT` | `/api/v1/alerts/{id}/resolve` | Path param: `{id}` | **200 OK:** Actualiza el estado de la alerta a `status = 'Resolved'` y registra la marca de tiempo `resolvedAt`. | 
| **TS-MON-004** | **Monitoring** — Calibrate Threshold Profile | `POST` / `PUT` | `/api/v1/threshold-profiles` | Body JSON (`patientId`, `pelvicTilt`, `asymmetry`, `cadence`, `impactPeak`) | **201 Created / 200 OK:** Crea o actualiza el perfil de umbrales biomecánicos basales del paciente. | 
| **TS-WRK-001** | **Workshop** — Register / Associate a Prosthesis | `POST` | `/api/v1/prostheses` | Body JSON (`serialNumber`, `type`, `patientName`, `clinicName`, `kLevel`, `socketType`) | **201 Created:** Registra la prótesis, la vincula al paciente y retorna `ProsthesisResource`. | 
| **TS-WRK-002** | **Workshop** — Schedule Preventive Maintenance | `POST` | `/api/v1/maintenance-schedules` | Body JSON (`serialNumber`, `patientName`, `scheduledDate`, `type`, `workshopName`, `technician`) | **201 Created:** Agenda la inspección preventiva en el calendario del taller y retorna `MaintenanceScheduleResource`. | 
| **TS-WRK-003** | **Workshop** — Mechanical Alert Dispatch & Resolution | `POST` / `PUT` | `/api/v1/mechanical-alerts` `/api/v1/mechanical-alerts/{id}/resolve` | Body JSON de creación o Path param `{id}` para resolución | **201 Created / 200 OK:** Registra una alerta de sobrecarga mecánica o actualiza su estado a resuelto. | 
| **TS-COM-001** | **Communication** — Transmit Clinical File to Workshop | `POST` | `/api/v1/clinical-transmissions` | Body JSON (`patientId`, `patientName`, `patientDni`, `workshopName`, `sharedModules`, `technicalNotes`) | **201 Created:** Retorna `ClinicalTransmissionResource` con `status: 'Transmitted'`. | 
| **TS-COM-002** | **Communication** — Exchange Coordination Messages | `GET` / `POST` | `/api/v1/clinical-messages` | Body JSON en POST (remitente, destinatario, contenido) | **200 OK / 201 Created:** Persiste y retorna los hilos de mensajes clínicos con marcas de tiempo y metadatos del remitente. | 
| **TS-ANA-001** | **Analytics** — Generate and Issue Clinical Report | `POST` | `/api/v1/reports` | Body JSON (`reportCode`, `patientId`, `indicators` array, `diagnosis`, `medicalRecommendation`) | **201 Created:** Valida al paciente vía ACL, persiste el informe biomecánico y retorna `ClinicalReportResource`. | 
| **TS-ANA-002** | **Analytics** — Query Reports by ID or Patient | `GET` | `/api/v1/reports` `/api/v1/reports/{id}` | Path param opcional: `{id}` | **200 OK:** Retorna el listado completo de informes emitidos o el `ClinicalReportResource` específico listo para vista o exportación CSV. | 
| **TS-BIL-001** | **Billing** — Manage Clinic Subscription | `GET` / `PUT` | `/api/v1/clinic-subscriptions` `/api/v1/clinic-subscriptions/{id}` | Path param `{id}` y Body JSON (`plan`, `usedQuota`, `totalQuota`, `fee`) | **200 OK:** Consulta o actualiza el nivel de suscripción institucional y la asignación de cupos retornando `ClinicSubscriptionResource`. | 
| **TS-BIL-002** | **Billing** — Query Electronic Invoices | `GET` | `/api/v1/invoices` | Ninguno | **200 OK:** Retorna un arreglo JSON de `ElectronicInvoiceResource` con el historial de comprobantes electrónicos. | 
| **TS-IAM-001** | **IAM** — User Sign-Up | `POST` | `/api/v1/authentication/sign-up` | Body JSON (`username`, `password`) | **201 Created (o 200 OK):** Crea la cuenta con hash `BCrypt` y retorna `UserResource`. Si el usuario ya existe retorna **409 Conflict**. | 
| **TS-IAM-002** | **IAM** — User Sign-In & Token Issuance | `POST` | `/api/v1/authentication/sign-in` | Body JSON (`username`, `password`) | **200 OK:** Retorna `AuthenticatedUserResource` con el token Bearer JWT firmado. Si las credenciales son inválidas retorna **401 Unauthorized** / **400 Bad Request**. | 

**Capturas de Interacción con Datos de Muestra en Scalar / OpenAPI:**

*Figura 9. Interacción en Scalar / OpenAPI: Autenticación de usuario con hash BCrypt y emisión de token Bearer JWT (`POST /api/v1/authentication/sign-in`).*

<div style="text-align:center;"><img src="../assets/val1.png" width="800" alt="Autenticación de usuario y emisión de token JWT Bearer en Scalar"></div>

*Figura 10. Interacción en Scalar / OpenAPI: Ingesta interactiva de sesión telemétrica de marcha (`POST /api/v1/gait-sessions`) con cálculo de cadencia, simetría y picos de impacto.*

<div style="text-align:center;"><img src="../assets/cap2.png" width="800" alt="Ingesta de sesión telemétrica de marcha en Scalar"></div>

*Figura 11. Interacción en Scalar / OpenAPI: Respuesta estandarizada bajo RFC 9457 (`ProblemDetails`) ante conflicto de duplicidad de DNI (`POST /api/v1/patients`).*

<div style="text-align:center;"><img src="../assets/cap3.png" width="800" alt="Respuesta de error RFC 9457 ProblemDetails en Scalar"></div>

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

En esta iteración se configuró la cadena de conexión hacia **MySQL** (`chore(config): configure MySQL default connection string and project settings` - commit `8cd1e3d`) y se prepararon los artefactos de despliegue para los tres productos de la solución (**Landing Page**, **Frontend Web Application** y **Backend RESTful Web Services**).

1. **Configuración de Base de Datos Relacional (MySQL Workbench & Cloud DBMS):**
   * Se configuró el esquema relacional en **MySQL** empleando Entity Framework Core y convenciones automáticas `snake_case` pluralizadas (`3ad7b85`).

2. **Despliegue del RESTful API (.NET 10 / Scalar en Render):**
   * Se empaquetó el proyecto `Prothia.API` en su versión `0.1.7` (`6dbf9b2`) en **Render**, habilitando la interfaz de documentación **Scalar / OpenAPI**, el soporte de errores **RFC 9457 (`ProblemDetails`)** y las políticas CORS para permitir peticiones desde el dominio de Firebase Hosting.

3. **Actualización del Frontend (Firebase Hosting) y Landing Page (GitHub Pages):**
   * Se actualizaron las variables de entorno en `Prothia-Frontend` (`.env.production`) para apuntar a la ruta base `/api/v1` del servidor desplegado en Render en lugar del mock local, y se preparó la estructura de incrustación de videos y enlaces hacia la aplicación web en `Prothia-LandingPage`.

**Capturas del Proceso de Despliegue en Cloud Provider y Firebase:**

*Figura 12. Panel de administración y despliegue del Web Service en Render con auto-deploy activo desde la rama main.*

<div style="text-align:center;"><img src="../assets/cloudprovider.png" width="800" alt="Despliegue del Web Service en Render"></div>

*Figura 13. Consola de Firebase Hosting evidenciando la publicación del frontend `prothia-web-app-7003f` y CDN global.*

<div style="text-align:center;"><img src="../assets/firebase.png" width="800" alt="Despliegue de la Web Application en Firebase Hosting"></div>

#### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3, el desarrollo colaborativo se ejecutó sobre el repositorio `SeniorsInProcess-Prothia-Backend` aplicando rigurosamente **GitFlow** (ramas `feature/project-configuration`, `feature/shared`, `feature/patients`, `feature/prescriptions`, `feature/monitoring`, `feature/analytics`, `feature/billing`, `feature/workshop`, `feature/communication` y `feature/IAM` fusionadas hacia `develop`), **Conventional Commits** y **Semantic Versioning** documentado desde la versión `0.1.0` hasta la `0.1.7` en el archivo `CHANGELOG.md`.

| Integrante | Usuario GitHub (Backend) | Technical Stories Implementadas | Ramas Trabajadas | Resumen de Aportes en el Sprint 3 | 
| ----- | ----- | ----- | ----- | ----- | 
| **Patricio Farias, Ana Camila** | `anc-f4` | `TS-PRE-001`, `TS-PRE-002`, `TS-PRE-003`, `TS-COM-001` | `feature/shared`, `feature/prescriptions`, `feature/communication` | Implementación completa del núcleo transversal **`Shared`** (`BaseRepository`, `UnitOfWork`, interceptores de auditoría, convenciones `snake_case` y `kebab-case`, patrón `Result`, `ProblemDetails`, mediador y configuración OpenAPI/Bearer); desarrollo integral de **`Prescriptions`** y endpoints de transmisión clínica en **`Communication`** (Release `0.1.3` y `0.1.5`). | 
| **Checa Burga, Oscar Diego** | `OscarCheca` | `TS-PAT-001`, `TS-PAT-002`, `TS-PAT-003`, `TS-MON-001`, `TS-MON-002`, `TS-MON-003`, `TS-MON-004` | `feature/project-configuration`, `feature/patients`, `feature/monitoring` | Inicialización de la solución `prothia.sln` y dependencias `.NET 10`; liderazgo en persistencia MySQL y documentación Scalar/OpenAPI; implementación completa de **`Patients`** (agregados, repositorio, fachada ACL, eventos y `PatientsController`) y **`Monitoring`** (sesiones de marcha, umbrales, resolución de alertas y controladores REST - Release `0.1.0` y `0.1.4`). | 
| **Dextre Flores, Leonardo Felix** | `leo-dex45` | `TS-WRK-001`, `TS-WRK-002`, `TS-WRK-003`, `TS-BIL-001`, `TS-BIL-002` | `feature/billing`, `feature/workshop` | Implementación integral de punta a punta de **`Billing`** (`ClinicSubscription`, `ElectronicInvoice`, objetos de valor, repositorios EF Core, ensambladores OpenAPI/`ProblemDetails` y controladores REST - Release `0.1.2`) y **`Workshop`** (`Prosthesis`, `MaintenanceSchedule`, `MechanicalAlert`, persistencia EF Core, resolución de alertas mecánicas y controladores REST - Release `0.1.6`). | 
| **Salcedo Correa, Carlos Mathhew** | `Matthewnhfe` | `TS-ANA-001`, `TS-ANA-002`, `TS-IAM-001`, `TS-IAM-002` | `feature/analytics`, `feature/IAM` | Liderazgo del desarrollo del API, configuración de conexión **MySQL** (`8cd1e3d`) y despliegue; implementación completa de **`Analytics`** (`ClinicalReport`, indicadores CSV, adaptador ACL `ExternalPatientService`, repositorio EF Core, metadatos OpenAPI y `ReportsController` - Release `0.1.1`) y del módulo **`IAM`** (agregado `User`, `BCrypt`, JWT, middleware, fachada ACL y endpoints `sign-up`/`sign-in` - Release `0.1.7`). | 
| **Barrenechea Bustamante, Rafael Andre** | `Rafael1231312331` | `TS-COM-001`, `TS-COM-002` | `feature/communication` | Modelado e implementación de los agregados `Message` y `UserNotification` con auditoría, enumeraciones de error, contratos de repositorio (`IMessageRepository`, `IUserNotificationRepository`), servicios `CommunicationNotificationCommandService` y `QueryService`, e infraestructura REST de mensajería clínica en **`Communication`**. | 

**Capturas de GitHub Insights / Contributors del Sprint 3:**

*Figura 14. Analíticos de contribución y frecuencia de commits en GitHub Insights para el repositorio SeniorsInProcess-Prothia-Backend.*

<div style="text-align:center;"><img src="../assets/insightsprint3.png" width="800" alt="Capturas de GitHub Insights / Contributors del Sprint 3"></div>

### 5.2.4. Sprint 4

Durante el **Sprint 4**, el equipo **SeniorsInProcess** enfocó sus esfuerzos en dos hitos arquitecturales y técnicos de máxima relevancia para la plataforma **Prothia**: la implementación integral de punta a punta del **Bounded Context Identity & Access Management (IAM)** y el **despliegue en producción de la Web Application en Amazon Web Services (AWS Amplify)**. Esta iteración consolidó el control de acceso basado en roles (RBAC) con tokens criptográficos JWT y hashing BCrypt, el aprovisionamiento y vinculación de cuentas clínicas y de pacientes, la rehidratación de sesiones en el frontend con Pinia, el enrutamiento protegido mediante route guards, la internacionalización multilingüe (ES/EN) de las nuevas interfaces y la liberación oficial de la versión `v3.0.0` de la solución. Asimismo, se articuló de manera exhaustiva tanto la evidencia de despliegue en AWS como su trazabilidad y continuidad con las configuraciones previas de la solución (Render y GitHub Pages).

#### 5.2.4.1. Sprint Planning 4

En esta sección se detallan los acuerdos, objetivos y alcance fijados durante la reunión de planificación del Sprint 4. El equipo revisó los resultados de la iteración previa, identificó las necesidades de seguridad y gobernanza de identidades, y estructuró el backlog priorizando el aseguramiento de los servicios y la migración hacia una infraestructura cloud de alta disponibilidad en AWS.

| **Sprint #** | Sprint 4 |
| :--- | :--- |
| **Sprint Planning Background** | Reunión de planificación para definir las prioridades del Sprint 4, enfocándonos en la implementación y cierre del Bounded Context Identity & Access Management (IAM), la emisión y validación de tokens JWT, el aprovisionamiento de cuentas clínicas y de pacientes, la integración de guardas de seguridad en el frontend y el despliegue continuo de la aplicación web en AWS Amplify. |
| **Date** | 2026-11-25 |
| **Time** | 20:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Patricio Farias, Ana Camila |
| **Attendees (to planning meeting)** | Patricio Farias, Ana Camila / Checa Burga, Oscar Diego / Dextre Flores, Leonardo Felix / Salcedo Correa, Carlos Matthew / Homola, Tomas|
| **Sprint n - 1 Review Summary** | Durante el Sprint 3, se consolidó la arquitectura base del RESTful API en ASP.NET Core (.NET 10) y su persistencia en MySQL, implementando los Bounded Contexts de Patients, Prescriptions, Monitoring, Analytics, Workshop y Communication, documentados mediante Scalar/OpenAPI y desplegados en Render. Se concluyó que era imprescindible dotar al ecosistema de un sistema formal de autenticación y autorización criptográfica para blindar los endpoints y gobernar el acceso por perfil, además de migrar el frontend hacia una infraestructura cloud robusta con CDN global. |
| **Sprint n - 1 Retrospective Summary** | **Start:** Automatizar el despliegue continuo del frontend mediante AWS Amplify conectado a la rama `main` e implementar interceptores Axios para inyectar automáticamente el encabezado Bearer en todas las solicitudes autenticadas.<br>**Continue:** Mantener la disciplina en el flujo GitFlow, la revisión cruzada de Pull Requests y la estricta aplicación del estándar Conventional Commits y Semantic Versioning.<br>**Stop:** Postergar la alineación de contratos de interfaz y DTOs entre cliente y servidor, asegurando que los ensambladores de recursos reflejen fielmente el formato RFC 9457 (`ProblemDetails`). |
| **Sprint Goal & User Stories** | |
| **Sprint 4 Goal** | **Nuestro enfoque se centra en** proporcionar cuentas de acceso personalizadas y seguras para clínicas de rehabilitación, técnicos ortopédicos y pacientes amputados, junto con un acceso web global fiable a la plataforma Prothia.<br>**Creemos que ofrece** protección confidencial de los registros clínicos para los terapeutas, supervisión dedicada del mantenimiento de prótesis para los técnicos ortopédicos, seguimiento autónomo de las rutinas en el hogar para los pacientes amputados y confianza en una experiencia fiable alojada en la nube para todos los socios sanitarios.<br>**Esto se confirmará cuando** los terapeutas clínicos puedan registrarse y gestionar cuentas profesionales, los técnicos ortopédicos puedan acceder de forma segura a su espacio de trabajo de la flota de prótesis, los pacientes amputados puedan iniciar sesión en su panel privado para ver sus planes de ejercicio diarios e historial de marcha, y los usuarios de los tres segmentos objetivo puedan navegar por sus vistas de portal dedicadas sin encontrar errores de permisos ni interrupciones del servicio. |
| **Sprint 4 Velocity** | 18 |
| **Sum of Story Points** | 18 |

#### 5.2.4.2. Aspect Leaders and Collaborators

A continuación, se detalla la matriz de liderazgo y colaboración (**Leadership-and-Collaboration Matrix - LACX**) para los aspectos clave del Sprint 4. Cada aspecto cuenta con un líder responsable de su completitud técnica y colaboradores que participaron en el diseño, desarrollo, pruebas o documentación.

| Team Member (Last Name, First Name) | GitHub Username | IAM Backend (.NET / JWT / BCrypt)<br>Leader (L) / Collaborator (C) | IAM Frontend & RBAC (Vue 3 / Pinia)<br>Leader (L) / Collaborator (C) | Despliegue en AWS Amplify<br>Leader (L) / Collaborator (C) | Project Documentation & Release<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Patricio Farias, Ana Camila** | `anacamilapatricio-sketch` / `anc-f4` | C | C | C | L |
| **Checa Burga, Oscar Diego** | `OscarCheca` | C | C | C | L |
| **Dextre Flores, Leonardo Felix** | `Leo-dex45` | C | C | C | L |
| **Salcedo Correa, Carlos Matthew** | `Matthewnhfe` | C | L | L | C |
| **Homola, Tomas** | `Ch1L1` | L | C | C | C |

#### 5.2.4.3. Sprint Backlog 4

El Sprint Backlog 4 concentra las Historias de Usuario (User Stories) e Historias Técnicas (Technical Stories) priorizadas para cumplir con el Sprint Goal. Las tareas fueron descompuestas y gestionadas ágilmente en el tablero oficial de **Trello**, asignando estimaciones en horas, responsables y realizando un seguimiento estricto de su estado hasta la culminación exitosa de cada una (`Done`).

**Figura**

*Tablero de control de tareas en Trello para el Sprint 4*

![Tablero de control de tareas en Trello para el Sprint 4](../assets/sprint4.png)

*Nota.* Tablero de seguimiento ágil del Sprint 4 en Trello.

**Enlace del tablero de Trello:**

https://tinyurl.com/3rn7ynp6

A continuación, se presenta la tabla de control de estado del Sprint 4 con la descomposición detallada de tareas:

| Sprint # | Sprint 4 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **User Story / Technical Story** | | **Work-Item / Task** | | | | | |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| **US-IAM-01** | Inicio de Sesión y Autenticación de Usuarios (Sign-In) | `TS-IAM-01-T01` | Modelado de entidad `User`, comandos y cifrado BCrypt | Implementar raíz de agregado `User`, `SignInCommand`, `SignUpCommand` y métodos de hash y verificación con `BCrypt` en `IHashingService`. | 3 | Tomas | Done |
| **US-IAM-01** | Inicio de Sesión y Autenticación de Usuarios (Sign-In) | `TS-IAM-01-T02` | Emisión y validación de tokens JWT en `TokenService` | Implementar `TokenService`, configuración de clave simétrica secreta, issuer, audience y middleware de validación Bearer en ASP.NET Core. | 3 | Tomas | Done |
| **US-IAM-01** | Inicio de Sesión y Autenticación de Usuarios (Sign-In) | `TS-IAM-01-T03` | Interfaz de inicio de sesión y layout `AuthShell` en Vue | Diseñar componente `LoginView`, estructura `AuthShell`, selector interactivo de perfil, validaciones reactivas y consumo de `/api/v1/authentication/sign-in`. | 3 | Tomas | Done |
| **US-IAM-02** | Registro y Aprovisionamiento de Cuentas Clínicas | `TS-IAM-02-T01` | Endpoints de autenticación y registro en REST Controller | Crear `AuthenticationController` con endpoints `POST /sign-up` y `POST /sign-in`, asociando `AuthenticatedUserResource` y respuestas RFC 9457. | 3 | Tomas | Done |
| **US-IAM-02** | Registro y Aprovisionamiento de Cuentas Clínicas | `TS-IAM-02-T02` | Método `CreatePatientAccountAsync` y enlace con `PatientId` | Extender `IamContextFacade` e implementar método para provisión automática de cuentas de pacientes vinculadas a su expediente clínico. | 3 | Carlos / Oscar | Done |
| **US-IAM-02** | Registro y Aprovisionamiento de Cuentas Clínicas | `TS-IAM-02-T03` | Vista de gestión de cuentas clínicas en frontend | Construir `ClinicalAccountManagementView` con funcionalidades de alta de personal, alternancia de estado activo/inactivo y eliminación de credenciales. | 3 | Carlos | Done |
| **US-IAM-03** | Control de Acceso Basado en Roles (RBAC) y Enrutamiento Protegido | `TS-IAM-03-T01` | Configuración de directivas de autorización y claims JWT | Configurar claims de rol en token JWT (`AmputeePatient`, `ClinicTherapist`, `OrthopedicTechnician`) y atributos `[Authorize(Roles = "...")]` en controllers. | 2 | Carlos | Done |
| **US-IAM-03** | Control de Acceso Basado en Roles (RBAC) y Enrutamiento Protegido | `TS-IAM-03-T02` | Guardas de navegación en Vue Router y vista de Acceso Denegado | Implementar router guards globales para verificar sesión activa y rol permitido, añadiendo vista `AccessDeniedView` ante accesos no autorizados. | 2 | Carlos | Done |
| **US-IAM-04** | Rehidratación de Sesión y Persistencia de Estado de Usuario | `TS-IAM-04-T01` | Pinia Store para IAM e interceptores de red Axios | Desarrollar store reactivo `iam.store.ts` con rehidratación de token desde `localStorage` y configuración de interceptores Bearer en `BaseApi`. | 2 | Carlos / Ana Camila | Done |
| **US-IAM-04** | Rehidratación de Sesión y Persistencia de Estado de Usuario | `TS-IAM-04-T02` | Sincronización de contexto en portales de Paciente, Clínica y Taller | Conectar el estado de usuario autenticado con `PatientPortal`, `ClinicLayout` y `TechnicianPortal`, restableciendo el estado en cierre de sesión. | 2 | Carlos / Leonardo | Done |
| **TS-AWS-01** | Despliegue Continuo de la Aplicación Web en AWS Amplify | `TS-AWS-01-T01` | Configuración del proyecto y pipeline CI/CD en AWS Amplify | Conectar el repositorio de GitHub con AWS Amplify en la región `us-east-1`, definir especificación de build `amplify.yml` y compilar artefactos `dist`. | 2 | Carlos / Leonardo | Done |
| **TS-AWS-01** | Despliegue Continuo de la Aplicación Web en AWS Amplify | `TS-AWS-01-T02` | Reglas de reescritura SPA y validación de dominio de producción | Configurar reglas de reescritura para soporte de Vue Router (evitando errores 404), inyectar variables de entorno y validar URL pública SSL en AWS. | 2 | Carlos / Tomas | Done |
| **TS-INT-01** | Internacionalización (i18n) y Liberación de Versión v2.1.0 | `TS-INT-01-T01` | Traducción multilingüe de vistas IAM y mensajes clínicos | Incorporar cadenas en inglés y español para pantallas de autenticación, gestión de cuentas, mensajería y ejercicios terapéuticos en `vue-i18n`. | 2 | Carlos / Tomas | Done |
| **TS-INT-01** | Internacionalización (i18n) y Liberación de Versión v2.1.0 | `TS-INT-01-T02` | Actualización de versión de compilación y CHANGELOG v2.1.0 | Actualizar metadatos de versión a `2.1.0`, registrar cambios en `CHANGELOG.md` y fusionar rama `release/v2.1.0` en develop y main. | 2 | Carlos / Oscar | Done |

#### 5.2.4.4. Development Evidence for Sprint Review

Durante el Sprint 4 se completó una intensiva labor de desarrollo de software distribuida entre los repositorios de **Backend Web Services** y **Frontend Web Application**. Se aplicó rigurosamente el modelo de ramificación **GitFlow** y el estándar **Conventional Commits**. A continuación, se presenta la relación completa de confirmaciones (commits) registradas en cada repositorio, conforme a las evidencias capturadas:

##### Repositorio Backend: `SeniorsInProcess-Prothia-Backend`

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `a92f376` | feat(iam): implement User aggregate and related entities for user management | Modela la raíz de agregado User, objetos de valor y entidades asociadas para la administración de usuarios. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `06a5f4a` | feat(iam): add error handling for user management operations | Incorpora manejo de excepciones y errores específicos para operaciones del dominio de usuarios. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `cd50192` | feat(iam): add JWT authentication configuration and update README | Configura parámetros de autenticación JWT (Issuer, Audience, SecretKey) y actualiza documentación técnica en README. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `64b9fe6` | feat(iam): implement user registration and authentication logic in UserCommandService and UserQueryService | Implementa servicios de aplicación UserCommandService y UserQueryService bajo patrón CQRS para registro y login. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `1bb6ca6` | feat(iam): enhance UserRepository and UsersController with user retrieval methods and resource mapping | Amplía repositorio de usuarios y controlador REST con métodos de consulta por ID y username y mapeo de recursos. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `de27e54` | feat(iam): implement TokenService for JWT token generation and configuration | Desarrolla TokenService para la generación criptográfica de tokens JWT con claims de identidad y expiración. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `216ddeb` | feat(iam): define SignInCommand and SignUpCommand with properties for username and password | Modela comandos inmutables SignInCommand y SignUpCommand con validación de propiedades y tipos de credenciales. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `4ab907d` | feat(iam): implement AuthenticatedUserResource and add sign-up/sign-in endpoints in AuthenticationController | Implementa recurso AuthenticatedUserResource con token Bearer y endpoints públicos POST sign-up y sign-in. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `85f395a` | feat(iam): add action result assembler for handling user-related responses and enhance IamContextFacade with user retrieval methods | Añade ensambladores de resultados HTTP y métodos de consulta en la fachada ACL del contexto IAM. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `d0745c9` | feat(iam): extend IUserCommandService and IUserQueryService with new command and query handling methods | Extiende contratos de servicios con operaciones adicionales para soporte de aprovisionamiento de cuentas. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `dd4b93a` | feat(iam): add password hashing methods to IHashingService and token generation for users in ITokenService | Integra funciones criptográficas de salado y hashing BCrypt en IHashingService y generación de tokens de usuario. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `b228ea9` | feat(iam): update query records to sealed and add parameters for user retrieval | Optimiza consultas definiendo registros sellados (sealed records) e incorporando parámetros avanzados de búsqueda. | 24/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `e6fe55c` | feat(iam): remove unused RequestAuthorizationMiddleware and TokensController files | Depura el código base eliminando middleware redundante y controladores obsoletos de tokens. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `99c4836` | feat(iam): implement user management features with user entity, repository, and context facade | Consolida características de gestión de usuarios con persistencia en EF Core e integración con IamContextFacade. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `dd254ff` | feat(iam): extend SignUpCommand to include user role and update related assembler and resource | Extiende comando de registro para incluir asignación explícita de roles (ClinicTherapist, OrthopedicTechnician). | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `9c89161` | feat(iam): add CreatePatientAccountAsync method to IamContextFacade and update UsersController authorization | Añade método de fachada para aprovisionar credenciales de pacientes desde clínicas y restringe UsersController. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `9c2e17d` | feat(iam): update README with user roles and account provisioning details | Documenta perfiles de usuario, roles de acceso y especificaciones de aprovisionamiento en el archivo README. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `85028f7` | feat(iam): implement CreatePatientAccountAsync method and extend user management features | Concreta la implementación del servicio de creación de cuentas de paciente con generación de credenciales iniciales. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `7cb1180` | feat(iam): add PatientAccountAlreadyExists error and update user model with PatientId | Define error de dominio PatientAccountAlreadyExists y añade propiedad nullable PatientId al modelo User. | 25/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `cbad6c2` | feat(iam): add localized user messages for account creation and authentication | Añade mensajes de retroalimentación internacionalizados para respuestas de éxito y error en autenticación. | 26/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `4ed50d5` | feat(iam): refactor SignInResource and SignUpResource to use records and add FullName and Email fields | Refactoriza SignInResource y SignUpResource utilizando records de C# e incorporando campos de nombre y correo. | 26/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `5a1806d` | feat(iam): enhance user management with new user resource fields and commands | Amplía recursos y comandos de gestión de usuarios con datos de auditoría y metadatos clínicos. | 27/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `268f6e0` | feat(iam): refactor authentication and user management services, remove unused attributes, and enhance token handling | Refactoriza servicios de autenticación eliminando atributos obsoletos y optimizando manejo de tokens Bearer. | 27/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/prescriptions` | `7fff2f0` | feat(prescriptions): update excercises controller and Prescriptions ontroller | Actualiza controladores de ejercicios y prescripciones médicas para validar roles y asociar ID de profesional. | 27/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `98f146f` | feat(iam): refactor user model and commands, enhance user management with new fields and validation | Refactoriza modelo de usuario y comandos, incorporando reglas de validación de complejidad de contraseña. | 28/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/patients` | `34ad726` | feat(patients): add methods to fetch clinical professional ID and patient IDs by clinical professional ID | Añade métodos de consulta en contexto Patients para filtrar listas de pacientes según la clínica autenticada. | 28/11/2026 |
| SeniorsInProcess/Prothia-Backend | `feature/iam` | `f804c2d` | Merge branch 'develop' into feature/iam | Sincroniza cambios integrados en develop dentro de la rama funcional feature/iam. | 28/11/2026 |
| SeniorsInProcess/Prothia-Backend | `develop` | `90b1ce9` | Merge branch 'feature/iam' into develop | Integra formalmente el módulo completo de IAM en la rama de integración develop. | 28/11/2026 |
| SeniorsInProcess/Prothia-Backend | `develop` | `54e9adf` | feat: refactor Program.cs for improved JWT authentication and role-based navigation options | Refactoriza Program.cs con configuración final de autenticación Bearer y opciones de navegación por roles. | 28/11/2026 |

##### Repositorio Frontend: `SeniorsInProcess-Prothia-Frontend`

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `ba2a012` | feat(iam): add RBAC role definitions, session token utilities and validation rules | Define enumeraciones de roles RBAC, utilidades de extracción de tokens de sesión y esquemas de validación. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `939fae7` | feat(iam): update user entity and commands for clinic ownership and managed accounts | Actualiza entidad User y comandos de creación con soporte de pertenencia a clínica y cuentas administradas. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `ae1ad90` | feat(iam): add ProblemDetails error normalizer and IAM resource assemblers | Implementa normalizador de errores RFC 9457 ProblemDetails y ensambladores de recursos de autenticación. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `b4e1b76` | feat(iam): implement IAM API client, JWT interceptors and RBAC route guard | Desarrolla cliente HTTP de IAM, interceptores Axios para inyección de token y guardas de seguridad RBAC. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `70d6d2d` | feat(iam): implement IAM Pinia store with session rehydration and managed user actions | Crea store reactivo de Pinia con rehidratación automática de sesión desde storage y acciones de usuario. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-core-architecture` | `f223d87` | feat(shared): integrate JWT interceptors in BaseApi and delegate role store to IAM | Vincula interceptores Bearer en clase BaseApi compartida y desacopla la gestión de roles hacia el módulo IAM. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `3083507` | Merge branch 'feature/iam-core-architecture' into develop | Integra la arquitectura base de IAM en la rama de desarrollo develop. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `ca6f6f8` | feat(iam): add AuthShell layout and public login and clinical registration views | Crea layout AuthShell y desarrolla vistas públicas de inicio de sesión (LoginView) y registro clínico. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `5dc031e` | feat(iam): add Access Denied view and update IAM route definitions | Diseña vista de Acceso Denegado (AccessDeniedView) y actualiza definiciones de rutas protegidas del módulo IAM. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `b21472b` | feat(iam): add Clinical Account Management view with create, status toggle and delete actions | Construye vista de gestión de cuentas clínicas con creación de usuarios, alternancia de estado y eliminación. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `0410258` | feat(option): update navigation options store, defaults and menu for IAM accounts | Actualiza store de opciones de navegación y menú lateral para reflejar permisos y roles activos de IAM. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `a206671` | feat(shared): integrate IAM session state in clinical layout, home and not-found views | Conecta el estado de sesión de IAM con el diseño clínico principal, página de inicio y vista 404. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/iam-auth-views-and-accounts` | `97bbd52` | feat(app): wire IAM session rehydration, HTTP auth handlers and RBAC router guards | Vincula rehidratación de sesión al iniciar la aplicación, manejadores de error 401/403 y guardas de rutas. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `9f06238` | Merge branch 'feature/iam-auth-views-and-accounts' into develop | Integra vistas de autenticación y administración de cuentas en develop. | 26/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `8b36549` | feat(patients): add cache reset and clinic-scoped state handling to patient store | Añade limpieza de caché y aislamiento de pacientes por clínica en el store de pacientes. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `db552b7` | feat(prescription): add exercise library creation endpoint, store action and modal UI | Agrega creación de biblioteca de ejercicios clínicos, acción en store y modal de interfaz de usuario. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `f68340d` | feat(communication): add patientId scoping to message entity, assembler, API and store | Incorpora restricción por patientId en entidades de mensajería, ensambladores y cliente de API. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `8cc9ad8` | feat(communication): add clinical messages view, route and update workshop coordination | Desarrolla vista de mensajes clínicos, ruta protegida y coordinación con órdenes de taller. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `1d2cbbc` | feat(monitoring): update alert resolution endpoint to plural and add store session reset | Actualiza endpoint de resolución de alertas a sintaxis pluralizada y añade reset de sesión en store. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `88b0589` | feat(analytics): align clinical report entity, store reset and reports view with IAM | Sincroniza entidad de reportes clínicos y vista de reportes con la identidad autenticada de IAM. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/clinical-modules-and-messaging` | `65f96a9` | feat(billing): integrate clinic-scoped billing store reset and subscription view updates | Integra reinicio de store de facturación y actualiza vistas de suscripción según clínica autenticada. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `37e36d9` | Merge branch 'feature/clinical-modules-and-messaging' into develop | Integra mejoras de módulos clínicos y mensajería en develop. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `ad416e3` | feat(patient-portal): integrate IAM user session in layout, dashboard and daily summary views | Integra la sesión de usuario autenticado en el layout, dashboard principal y vista de resumen diario. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `c034417` | style(patient-portal): switch live telemetry view to light clinical theme and align gait history | Adapta vista de telemetría a tema clínico claro y alinea la visualización del historial de marcha. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `99c9ee8` | feat(patient-portal): connect patient exercises and messaging views to IAM patient identity | Vincula ejercicios terapéuticos y mensajería directa con la identidad única del paciente en sesión. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `1852a05` | feat(workshop): update workshop PUT sub-resource endpoints to plural and add store session reset | Actualiza sub-recursos PUT del taller a convención pluralizada y agrega reinicio de sesión de tienda. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `2760296` | feat(workshop): align maintenance scheduling dialog and allied clinics view with IAM | Sincroniza diálogo de agendamiento de mantenimiento y vista de clínicas aliadas con el perfil técnico. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/patient-and-technician-portals` | `7eb1a4c` | refactor(workshop): remove software license tab, route and view from technician portal | Remueve pestaña de licencias del portal técnico, simplificando la interfaz del ortoprotesista. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `e7141c4` | Merge branch 'feature/patient-and-technician-portals' into develop | Integra los portales de paciente y técnico ortopédico en develop. | 28/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/i18n-iam-and-clinical-translations` | `3e6b71e` | feat(i18n): add Spanish translations for IAM, account management, clinical messages and exercises | Incorpora traducciones al español para pantallas de autenticación, gestión de cuentas y ejercicios. | 29/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `feature/i18n-iam-and-clinical-translations` | `6a8d067` | feat(i18n): add English translations for IAM, account management, clinical messages and exercises | Incorpora traducciones al inglés para pantallas de autenticación, gestión de cuentas y ejercicios. | 29/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `4cfead7` | Merge branch 'feature/i18n-iam-and-clinical-translations' into develop | Integra soporte bilingüe completo de IAM y mensajería en develop. | 29/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `release/v2.1.0` | `0275279` | build: update project version | Actualiza versión del paquete en package.json a 2.1.0 preparando la versión candidata a lanzamiento. | 29/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `release/v2.1.0` | `8fac703` | docs: update CHANGELOG for 2.1.0 release | Registra notas de la versión 2.1.0 en CHANGELOG.md documentando nuevas funcionalidades y correcciones. | 29/11/2026 |
| SeniorsInProcess/Prothia-Frontend | `develop` | `2f3b547` | Merge branch 'release/v2.1.0' into develop | Fusiona formalmente la versión 2.1.0 en la rama develop para su posterior promoción a main. | 29/11/2026 |

#### 5.2.4.5. Execution Evidence for Sprint Review

En esta sección se presentan las evidencias de ejecución de la solución web desarrollada en **Vue 3**, **PrimeVue** y **ASP.NET Core (.NET 10)** correspondiente al Sprint 4. Se destacan las interfaces de autenticación, administración de cuentas y navegación restringida por perfiles, operando en vivo sobre la nube de **Amazon Web Services (AWS Amplify)** conectada al backend RESTful en **Render**:

1. **Pantalla de Inicio de Sesión y Autenticación Centralizada (`LoginView` & `AuthShell`):**
   * El usuario accede al formulario de autenticación seguro donde ingresa su nombre de usuario o correo electrónico y su contraseña. La interfaz incluye validación de campos en tiempo real y permite seleccionar el rol de acceso deseado (`ClinicTherapist`, `AmputeePatient`, `OrthopedicTechnician`). Al autenticarse satisfactoriamente, el cliente recibe el token JWT firmado por el backend, almacena el estado de sesión en Pinia y redirige al usuario hacia el portal correspondiente.

2. **Aprovisionamiento y Registro de Cuentas Clínicas (`ClinicalAccountManagementView`):**
   * Vista administrativa que permite al personal de la clínica registrar nuevos fisioterapeutas y emitir credenciales vinculadas para pacientes. Permite visualizar el listado de usuarios creados, alternar su estado entre activo e inactivo con un solo clic, y eliminar accesos cuando sea requerido, garantizando el aislamiento de datos por clínica.

3. **Control de Acceso Basado en Roles (RBAC) y Pantalla de Acceso Denegado (`AccessDeniedView`):**
   * Mecanismo de seguridad que intercepta las transiciones de ruta en Vue Router. Si un usuario con rol de `AmputeePatient` intenta ingresar a una ruta administrativa de clínica (ej. `/clinic/monitoring` o `/billing`), la guarda de navegación cancela la petición y lo redirige automáticamente a la vista `/auth/access-denied`, mostrando un mensaje claro de denegación de privilegios sin comprometer la sesión.

4. **Portal del Paciente Rehidratado con Identidad IAM (`PatientPortal`):**
   * Visualización del panel "Mi Día", rutinas de rehabilitación, telemetría biomecánica e historial de marcha en tema clínico claro. Toda la información presentada se encuentra estrictamente filtrada por el `PatientId` asociado a la cuenta autenticada, garantizando privacidad médica y trazabilidad de ejercicios terapéuticos.

**Enlaces de Ejecución Pública en Producción:**

* **Aplicación Web Desplegada en AWS Amplify (Producción Oficial Sprint 4):** https://main.d1q6zplpzr1dfw.amplifyapp.com
* **Landing Page Desplegada en GitHub Pages:** <https://upc-pre-202620-1asi0730-8155-seniorsip.github.io/SeniorsInProcess-Prothia-LandingPage/>
* **Backend RESTful Web Services y Documentación Scalar en Render:** https://prothia-backend.onrender.com/

**Capturas de Ejecución de la Web Application (Módulo IAM y Portales):**

*Figura. Vista de inicio de sesión con layout AuthShell y selección de perfil en la aplicación desplegada en AWS Amplify.*

![Inicio de sesion](../assets/iam1.png)


*Figura. Dashboard principal del paciente (Mi Día) con sincronización de rutinas diarias y ejercicios asignados.*

![Dashboard principal](../assets/midia.png)

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 4 se completó la especificación y documentación OpenAPI de los servicios web del **Bounded Context Identity & Access Management (IAM)**, expuestos de manera interactiva a través de **Scalar / OpenAPI** en la dirección base https://prothia-backend.onrender.com/.

A continuación, se presenta la tabla detallada de endpoints implementados para el contexto IAM:

| HTTP Verb | Syntax (Endpoint) | Descripción de la Acción | Parámetros / Request Body | Ejemplo de Respuesta (Response) y Explicación |
| :---: | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/authentication/sign-up` | Registra una nueva cuenta de usuario en el sistema con credenciales seguras. | **Body (JSON):**<br>`{ "username": "dr.claudio", "password": "SecurePassword123!", "role": "ClinicTherapist" }` | **Status 201 Created:**<br>`{ "id": 14, "username": "dr.claudio", "role": "ClinicTherapist", "token": "eyJhbGciOiJIUzI1Ni..." }`<br>*Explicación:* Retorna los datos del usuario creado junto con el token Bearer emitido. Ante nombre de usuario duplicado, retorna `409 Conflict` con formato RFC 9457 `ProblemDetails`. |
| `POST` | `/api/v1/authentication/sign-in` | Autentica a un usuario existente validando su hash BCrypt y genera un token JWT. | **Body (JSON):**<br>`{ "username": "dr.claudio", "password": "SecurePassword123!" }` | **Status 200 OK:**<br>`{ "id": 14, "username": "dr.claudio", "role": "ClinicTherapist", "token": "eyJhbGciOiJIUzI1Ni..." }`<br>*Explicación:* Retorna credenciales de sesión y token JWT con validez de 7 días. Si la contraseña no coincide, responde `401 Unauthorized`. |
| `GET` | `/api/v1/users` | Recupera el listado de usuarios registrados en el sistema (requiere rol administrativo o clínico). | **Header:** `Authorization: Bearer <token>` | **Status 200 OK:**<br>`[ { "id": 14, "username": "dr.claudio", "role": "ClinicTherapist", "isActive": true }, { "id": 15, "username": "paciente.carlos", "role": "AmputeePatient", "isActive": true } ]`<br>*Explicación:* Array con resumen de cuentas activas del sistema. |
| `GET` | `/api/v1/users/{id}` | Obtiene los detalles de una cuenta de usuario específica por su identificador. | **Path:** `id` (int)<br>**Header:** `Authorization: Bearer <token>` | **Status 200 OK:**<br>`{ "id": 14, "username": "dr.claudio", "role": "ClinicTherapist", "isActive": true, "createdAt": "2026-11-24T18:22:00Z" }`<br>*Explicación:* Información detallada del usuario. Si no existe, retorna `404 Not Found` bajo RFC 9457. |
| `POST` | `/api/v1/users/patient-account` | Aprovisiona una cuenta de acceso para un paciente en tratamiento, asociando su `PatientId`. | **Header:** `Authorization: Bearer <token>`<br>**Body (JSON):**<br>`{ "patientId": 3, "username": "paciente.carlos", "initialPassword": "TempPassword456!" }` | **Status 201 Created:**<br>`{ "userId": 15, "patientId": 3, "username": "paciente.carlos", "role": "AmputeePatient", "isActive": true }`<br>*Explicación:* Vincula el expediente clínico con una identidad IAM activa. Si ya posee cuenta, retorna `409 Conflict`. |

**Commits de Documentación en Backend:**
* `cd50192`: `feat(iam): add JWT authentication configuration and update README`
* `9c2e17d`: `feat(iam): update README with user roles and account provisioning details`
* **URL del Repositorio Backend:** https://github.com/upc-pre-202620-1asi0730-8155-SeniorsIP/SeniorsInProcess-Prothia-Backend

*Figura 18. Interfaz interactiva de Scalar / OpenAPI en Render evidenciando los endpoints del Bounded Context IAM (`/api/v1/authentication` y `/api/v1/users`).*

![Scalar interfaz](../assets/scalar1.png)

![Scalar interfaz](../assets/scalar2.png)

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Esta sección documenta detalladamente el proceso de despliegue continuo de la aplicación web en **Amazon Web Services (AWS Amplify)**, contrastándolo y complementándolo con las configuraciones previas de la solución (**Firebase Hosting**, **Render** y **GitHub Pages**).

##### Proceso de Despliegue en AWS Amplify (Sprint 4)

1. **Selección del Proveedor de Código Fuente (GitHub en AWS Amplify):**
   * En la consola de administración de **AWS Amplify** (Región `us-east-1`, ID de cuenta `4088-6982-4726`), se seleccionó la opción **Crear nueva aplicación** y se eligió **GitHub** como proveedor de control de versiones gestionado. Esto vinculó los permisos de lectura mediante OAuth con la organización `upc-pre-202620-1asi0730-8155-SeniorsIP`.

*Figura. Selección del proveedor de código fuente GitHub en la consola de AWS Amplify.*

![AWS](../assets/aws1.png)

2. **Vinculación de Repositorio y Rama de Producción:**
   * Se seleccionó de la lista de repositorios autorizados el proyecto `upc-pre-202620-1asi0730-8155-SeniorsIP/SeniorsInProcess-Prothia-Frontend` y se configuró la rama `main` como rama principal de compilación y despliegue automático.

*Figura. Selección del repositorio SeniorsInProcess-Prothia-Frontend y la rama main en AWS Amplify.*

![AWS2](../assets/aws2.png)

3. **Configuración de la Aplicación y Pipeline de Compilación:**
   * AWS Amplify detectó automáticamente el marco de trabajo Vite/Vue 3. Se asignó como nombre de aplicación `SeniorsInProcess-Prothia-Frontend`, con el comando de compilación `npm run build` y el directorio de salida `dist`. En la configuración avanzada se inyectaron las variables de entorno de producción (`VITE_API_BASE_URL` apuntando al backend en Render) y se verificó el archivo de especificación YAML.

*Figura. Configuración de parámetros de compilación y directorio de salida dist en AWS Amplify.*

![AWS3](../assets/aws3.png)

4. **Verificación de Despliegue Exitoso y Dominio de Producción:**
   * AWS Amplify ejecutó las fases de Aprovisionamiento (Provision), Compilación (Build), Despliegue (Deploy) y Verificación (Verify). Se generó el identificador único de aplicación `d1q6zplpzr1dfw` y el dominio público seguro con certificado SSL/TLS administrado: `https://main.d1q6zplpzr1dfw.amplifyapp.com`. Asimismo, se activó la compilación automática para que cada confirmación fusionada en `main` se publique instantáneamente sin tiempo de inactividad.

*Figura. Panel de control de AWS Amplify evidenciando la aplicación en producción bajo la URL https://main.d1q6zplpzr1dfw.amplifyapp.com.*

![AWS4](../assets/aws4.png)

5. **Reglas de Reescritura para Single Page Application (SPA):**
   * Para asegurar que Vue Router resuelva rutas directas (como `/auth/login`, `/clinic/accounts` o `/patient/my-day`) sin generar errores 404 al refrescar el navegador, se configuró en **Hosting → Rewrites and redirects** la regla de reescritura que redirige cualquier solicitud que no coincida con un archivo estático hacia `/index.html` con código de estado HTTP 200.

6. **Integración CORS con el Backend RESTful en Render:**
   * En el backend de `Prothia.API` desplegado en Render, se actualizó la variable de entorno `Cors__AllowedOrigins` para incluir el nuevo dominio de AWS Amplify:
     `https://main.d1q6zplpzr1dfw.amplifyapp.com,https://prothia-web-app-7003f.web.app,https://upc-pre-202620-1asi0730-8155-seniorsip.github.io`
     Esto permitió que la Web Application consuma de forma segura todos los endpoints del backend en Render sin bloqueos de origen cruzado.

##### Cuadro Comparativo y Trazabilidad de Despliegues de la Solución

En conformidad con lo requerido sobre documentar tanto el nuevo despliegue como sus configuraciones previas, se resume a continuación el estado operativo de toda la infraestructura cloud del proyecto:

| Componente | Plataforma de Despliegue | URL de Producción | Rol en la Arquitectura | Iteración de Implementación |
| :--- | :--- | :--- | :--- | :---: |
| **Frontend Web Application (Actual)** | **AWS Amplify** (Amazon Web Services) | <https://main.d1q6zplpzr1dfw.amplifyapp.com> | Entorno principal de producción con CDN global de Amazon CloudFront y pipeline CI/CD. | **Sprint 4 (Hito actual)** |
| **Frontend Web Application (Previa)** | **Firebase Hosting** (Google Cloud Platform) | <https://prothia-web-app-7003f.web.app/> | Entorno previo de respaldo y verificación cruzada para la SPA en Vue 3. | Sprints 2 y 3 |
| **Backend Web Services** | **Render** (Cloud Application Platform) | <https://prothia-backend.onrender.com/> | Alojamiento del RESTful API en ASP.NET Core (.NET 10) con auto-deploy y documentación Scalar. | Sprints 3 y 4 |
| **Base de Datos Relacional** | **MySQL Server Cloud** | Puerto `3306` (gestión via MySQL Workbench) | Persistencia relacional de los 8 Bounded Contexts bajo esquemas pluralizados snake_case. | Sprints 3 y 4 |
| **Landing Page Institucional** | **GitHub Pages** | <https://upc-pre-202620-1asi0730-8155-seniorsip.github.io/SeniorsInProcess-Prothia-LandingPage/> | Portal estático informativo y de captación pública con soporte bilingüe (i18n). | Sprints 1, 2, 3 y 4 |

#### 5.2.4.8. Team Collaboration Insights during Sprint

Durante el Sprint 4, el equipo **SeniorsInProcess** mantuvo una dinámica de trabajo altamente colaborativa, coordinada y transparente, apalancándose en la metodología ágil Scrum y en los estándares de ingeniería de software establecidos. El trabajo se distribuyó de forma equitativa entre la implementación de backend (.NET 10), frontend (Vue 3 / PrimeVue), configuración cloud (AWS Amplify) y documentación técnica.

A continuación, se resume la participación y aportes específicos de cada miembro del equipo durante el Sprint 4:

| Integrante | Usuario GitHub | Rol / Foco Principal en Sprint 4 | Ramas Trabajadas | Resumen de Aportes Técnicos en el Sprint 4 |
| :--- | :--- | :--- | :--- | :--- |
| **Salcedo Correa, Carlos Matthew** | `Matthewnhfe` / `Ch1L1` | Liderazgo Técnico IAM & Cloud Deployment | `feature/iam`, `feature/iam-core-architecture`, `feature/iam-auth-views-and-accounts`, `feature/patient-and-technician-portals`, `feature/clinical-modules-and-messaging`, `feature/i18n-iam-and-clinical-translations`, `release/v2.1.0` | Lideró la implementación integral de punta a punta del Bounded Context IAM: modelado del agregado `User`, servicios criptográficos (`BCrypt`, `TokenService` JWT), controladores de autenticación (`AuthenticationController`), endpoints de aprovisionamiento de pacientes y directivas de seguridad en backend. En frontend, desarrolló la arquitectura base de IAM, Pinia store, layout `AuthShell`, vistas `LoginView`, `AccessDeniedView` y `ClinicalAccountManagementView`, e implementó el pipeline de despliegue continuo en **AWS Amplify** configurando las reglas de reescritura SPA y la liberación de la versión `v2.1.0`. |
| **Patricio Farias, Ana Camila** | `anacamilapatricio-sketch` / `anc-f4` | Product Owner & Coordinación de Módulos Clínicos | `feature/prescriptions`, `feature/communication`, `feature/i18n-iam-and-clinical-translations` | Coordinó la alineación de las historias de usuario de IAM con los perfiles clínicos; actualizó los controladores de prescripción médica y mensajería para restringir operaciones al ID del terapeuta autenticado; supervisó la traducción multilingüe (ES/EN) de los nuevos módulos de cuenta y colaboró en la elaboración del informe técnico y validaciones. |
| **Checa Burga, Oscar Diego** | `OscarCheca` | Arquitectura de Datos & Documentación OpenAPI | `feature/patients`, `feature/iam` | Supervisó la consistencia del modelo de datos en MySQL para la tabla `users` y `user_audits`; colaboró en la implementación de consultas por ID de profesional clínico en el contexto Patients; validó la documentación interactiva en Scalar/OpenAPI asegurando el cumplimiento del estándar RFC 9457 `ProblemDetails` y lideró la revisión del reporte. |
| **Dextre Flores, Leonardo Felix** | `Leo-dex45` | Soporte Cloud Infrastructure & Módulos Transaccionales | `feature/workshop`, `feature/billing`, `feature/iam` | Colaboró en la configuración del despliegue en AWS Amplify y en la actualización de políticas CORS del backend en Render; verificó el reinicio de sesión y el aislamiento por clínica en los stores de Billing y Workshop; y apoyó en las pruebas de regresión y validación de navegación en producción. |
| **Barrenechea Bustamante, Rafael Andre** | `yafussssss` / `Rafael1231312331` | Aseguramiento de Calidad & Mensajería Clínica | `feature/communication`, `feature/iam` | Ejecutó pruebas funcionales y de seguridad sobre los flujos de inicio de sesión y control de acceso por roles; validó que los mensajes clínicos se mantuvieran aislados por la identidad del paciente autenticado; y apoyó en la redacción de evidencias de ejecución para el Sprint Review. |

**Flujo de Ramificación GitFlow y Gestión de Versiones:**
* **Ramas de Funcionalidad (`feature/*`):** Se crearon ramas específicas para cada componente (`feature/iam`, `feature/iam-core-architecture`, `feature/iam-auth-views-and-accounts`, `feature/clinical-modules-and-messaging`, `feature/patient-and-technician-portals`, `feature/i18n-iam-and-clinical-translations`).
* **Integración y Pull Requests:** Todo el código fue integrado mediante Pull Requests hacia la rama `develop`, requiriendo revisión y aprobación cruzada antes del merge.
* **Rama de Lanzamiento (`release/v2.1.0`):** Se generó la rama de release para consolidar versiones de paquetes, registrar notas de versión en `CHANGELOG.md` e integrar la versión candidata hacia `develop` y `main`.
* **Despliegue a Producción (`main`):** La fusión hacia `main` desencadenó automáticamente el auto-deploy en AWS Amplify para el frontend y en Render para el backend.

**Estructura de Analíticos de Contribución en GitHub (Insights / Contributors):**

A continuación se reserva la estructura para incorporar las capturas de analíticos de colaboración de GitHub Insights del Sprint 4:

![Insight backend](../assets/insight4.png)

