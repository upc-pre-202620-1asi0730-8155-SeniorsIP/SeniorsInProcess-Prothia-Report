# Conclusiones y recomendaciones

### Conclusiones

Al término del ciclo de vida del proyecto **Prothia** desarrollado por la startup **SeniorsInProcess**, a lo largo de los 4 Sprints planificados y ejecutados, el equipo presenta las siguientes conclusiones articuladas en torno al contraste entre las hipótesis formuladas en la etapa de Lean UX, los resultados obtenidos en las entrevistas de validación con usuarios reales, las decisiones de arquitectura de software y la infraestructura tecnológica desplegada:

#### 1. Conclusiones respecto a las Hipótesis de Lean UX y Validación con Segmentos Objetivo

1. **Hipótesis H1 (Dashboard Centralizado de Monitoreo para Clínicas):**
   * *Hipótesis planteada:* Se propuso que las clínicas de rehabilitación incorporarían el monitoreo como parte habitual de su tratamiento si los terapeutas contaban con un dashboard centralizado que les permitiera visualizar el progreso de todos los pacientes en un solo lugar y priorizar casos críticos.
   * *Resultado y Conclusión:* **Hipótesis Validada.** Las sesiones de validación clínica con fisioterapeutas (como el Lic. Claudio y la Lic. Ana Mercedes) demostraron que la visualización consolidada y la semaforización de alertas (amarillo/rojo) eliminan la "ceguera clínica" entre consultas presenciales. Los especialistas confirmaron que el panel principal agiliza la toma de decisiones al focalizar la atención en pacientes con desviaciones severas de marcha sin requerir la revisión manual exhaustiva de todo el padrón de pacientes.

2. **Hipótesis H2 (Monitoreo Biomecánico y Datos Objetivos vs. Reporte Subjetivo):**
   * *Hipótesis planteada:* Se asumió que se lograría una alta adopción de la plataforma si los profesionales de rehabilitación disponían de telemetría objetiva sobre el desempeño real del paciente (cadencia, simetría bilateral, ángulo sagital e impacto) en lugar de depender únicamente del relato verbal o de videos informales por servicios de mensajería.
   * *Resultado y Conclusión:* **Hipótesis Validada.** Los profesionales entrevistados destacaron que contar con gráficas temporales de cadencia y rangos de inclinación angular en tiempo real e históricos transforma la consulta médica, permitiendo fundamentar la dosificación y ajuste de los ejercicios terapéuticos sobre métricas cuantitativas reproducibles y no sobre estimaciones subjetivas del paciente.

3. **Hipótesis H3 (Seguimiento de Rehabilitación y Comparación de Periodos):**
   * *Hipótesis planteada:* Se proyectó que una alta retención institucional dependería de la capacidad del sistema para contrastar la evolución clínica del paciente entre diferentes semanas o meses de tratamiento.
   * *Resultado y Conclusión:* **Hipótesis Validada.** La integración de los Bounded Contexts de *Monitoring*, *Patients* y *Analytics* permitió generar reportes longitudinales de progreso. Durante las entrevistas de validación, los terapeutas manifestaron que la comparación visual entre la fase de adaptación protésica temprana y la marcha consolidada proporciona un sustento tangible para emitir altas médicas y justificar la continuidad de la terapia ante entidades de salud.

4. **Hipótesis H4 (Detección Temprana de Anomalías mediante Alertas Automáticas):**
   * *Hipótesis planteada:* Se postuló que se alcanzaría valor clínico medible si al menos el 70% de las alertas automáticas basadas en umbrales configurables eran revisadas oportunamente para prevenir posturas compensatorias viciosas o daños en el muñón.
   * *Resultado y Conclusión:* **Hipótesis Validada.** El mecanismo de detección de sobrecargas y desvíos (por ejemplo, alertas ante inclinaciones sagitales mayores a +14°) demostró ser uno de los módulos de mayor impacto clínico. Los fisioterapeutas señalaron que la posibilidad de calibrar umbrales personalizados según el nivel funcional K del paciente (K0-K4) evita la fatiga residual y previene lesiones osteoarticulares secundarias antes de que se vuelvan irreversibles.

5. **Hipótesis H5 (Vista de Progreso Personal y Motivación del Paciente Amputado):**
   * *Hipótesis planteada:* Se planteó que los pacientes amputados mantendrían un uso sostenido de la plataforma en el hogar si disponían de una vista de progreso personal que les brindara biofeedback comprensible y les permitiera conocer su propio desempeño cotidiano.
   * *Resultado y Conclusión:* **Hipótesis Validada.** La evaluación del portal del paciente (*Patient Portal - "Mi Día"*) con usuarios amputados (como Enrique Díaz) evidenció que el desglose de metas de pasos cumplidas, el check-list de rutinas diarias prescritas y el tema clínico claro aumentan significativamente la adherencia al tratamiento domiciliario, disminuyendo la ansiedad y la sensación de aislamiento entre visitas a la clínica.

6. **Hipótesis H6 (Historial de Uso de la Prótesis y Mantenimiento para Centros Ortopédicos):**
   * *Hipótesis planteada:* Se supuso que los centros ortopédicos contratarían y renovarían licencias de la plataforma si los técnicos ortoprotesistas podían anticipar fallas y ajustes mecánicos a partir del registro real de ciclos de uso y fatiga del dispositivo.
   * *Resultado y Conclusión:* **Hipótesis Validada.** Los ortoprotesistas validaron favorablemente el módulo *Workshop Fleet Dashboard*, indicando que la transición desde un modelo de reparación correctivo y reactivo hacia un mantenimiento preventivo programado reduce roturas críticas de componentes y optimiza la relación contractual y técnica entre el taller y las clínicas aliadas.

7. **Hipótesis H7 (Acceso Diferenciado por Rol y Gobernanza de Identidades - IAM):**
   * *Hipótesis planteada:* Se estableció que la convivencia armónica de los tres actores requeriría un acceso estrictamente diferenciado, mostrando a cada perfil únicamente la información y herramientas pertinentes a su ámbito de competencia.
   * *Resultado y Conclusión:* **Completamente Validada y Consolidada en el Sprint 4.** La implementación integral del Bounded Context *Identity & Access Management (IAM)* con control de acceso basado en roles (RBAC), tokens criptográficos JWT, hashing seguro con BCrypt y guardas de enrutamiento en Vue Router demostró ser el pilar de seguridad indispensable. Esto garantizó que terapeutas, técnicos ortopédicos y pacientes interactúen en espacios de trabajo aislados, protegiendo la confidencialidad de los datos médicos sensibles y eliminando riesgos de fuga de información.

---

#### 2. Conclusiones sobre la Arquitectura de Software y Persistencia

8. **Dominio Guiado por el Negocio (Domain-Driven Design):**  
   La adopción de Domain-Driven Design (DDD) y el modelo C4 de Simon Brown permitió estructurar la solución en 8 Bounded Contexts perfectamente delimitados (*Patients, Prescriptions, Monitoring, Analytics, Workshop, Communication, IAM, Subscriptions & Billing*). Esta descomposición arquitectural desacopló la lógica de negocio de la infraestructura tecnológica, permitiendo que cada módulo evolucione de forma independiente sin introducir dependencias cíclicas ni efectos colaterales.

9. **Patrones Arquitecturales y Robustez en el Backend:**  
   El desarrollo del RESTful API en ASP.NET Core (.NET 10) aplicando Clean Architecture, el patrón Command and Query Responsibility Segregation (CQRS), Entity Framework Core y convenciones `snake_case` sobre MySQL Cloud aseguró alta eficiencia en el procesamiento de datos. Asimismo, la estandarización de respuestas de error bajo la especificación **RFC 9457 (`ProblemDetails`)** y la documentación interactiva en **Scalar / OpenAPI** garantizaron interoperabilidad y predictibilidad en la comunicación con los clientes frontend.

---

#### 3. Conclusiones sobre la Infraestructura Cloud y Estrategia de Despliegue Multi-Plataforma

10. **Despliegue Continuo y Alta Disponibilidad en AWS Amplify:**  
    El despliegue de la Web Application en **Amazon Web Services (AWS Amplify)** durante el Sprint 4 representó una mejora sustancial frente a las configuraciones previas (Firebase Hosting). La integración nativa de AWS Amplify con la red de entrega de contenido (CDN de Amazon CloudFront), el aprovisionamiento automatizado de certificados SSL/TLS y la configuración de reglas de reescritura para Single Page Applications (SPA) resolvieron de forma definitiva los problemas de recarga (404) en rutas profundas de Vue Router, garantizando tiempos de respuesta ultrarrápidos y una disponibilidad global de nivel empresarial.

11. **Ecosistema Distribuido y Trazabilidad Multi-Cloud:**  
    La estrategia de alojar el Frontend en AWS Amplify, el Backend RESTful API en Render, la Base de Datos Relacional en MySQL Server Cloud y la Landing Page institucional en GitHub Pages conforma una arquitectura en la nube resiliente, modular y escalable. La correcta configuración de políticas de Cross-Origin Resource Sharing (CORS) entre los dominios garantizó un canal seguro de consumo de servicios web sin comprometer la seguridad del navegador.

---

#### 4. Conclusiones sobre el Ciclo de Vida del Software y Gestión Colaborativa

12. **Madurez en la Aplicación del Marco Ágil Scrum:**  
    A lo largo de los cuatro Sprints, el equipo SeniorsInProcess logró afinar su cadencia de entrega, pasando desde la construcción estática de la Landing Page (Sprint 1) y el prototipado funcional de la Web Application (Sprint 2), hasta la consolidación del backend RESTful (Sprint 3) y el aseguramiento del sistema con IAM y despliegue en AWS (Sprint 4). Las ceremonias de Sprint Planning, Review y Retrospective permitieron identificar y corregir cuellos de botella oportunamente.

13. **Cumplimiento de Estándares de Ingeniería de Software y ABET Outcome 5:**  
    El uso disciplinado de GitFlow (ramas `feature/`, `release/`, `develop` y `main`), Conventional Commits y Semantic Versioning (culminando en la versión oficial `v3.0.0`) garantizó la trazabilidad total entre los requisitos del cliente y el código fuente en producción. Cada integrante asumió un liderazgo técnico distribuido en sus respectivos bounded contexts, evidenciando el cumplimiento pleno del **ABET Student Outcome 5** al funcionar efectivamente en un entorno colaborativo, inclusivo, estableciendo objetivos claros y alcanzando con éxito las metas planteadas para la solución Prothia.
