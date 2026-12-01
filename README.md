<div align="center">
  <img src="logo_upc.PNG" alt="Logo UPC" width="180">
  <p>Universidad Peruana de Ciencias Aplicadas</p>
  <p>Carrera de Ingeniería de Software</p>
  <br>
  <p><strong>1ASI0730</strong></p>
  <p><strong>Aplicaciones Web</strong></p>
  <p>NRC</p>
  <p><strong>16129</strong></p>
  <p><strong>Informe del Trabajo Final</strong></p>
  <p>Docente</p>
  <p><strong>Sánchez Seña, Alberto Wilmer</strong></p>
  <br>
  <p>Equipo</p>
  <p><strong>FuelPoint</strong></p>
  <p>Proyecto</p>
  <p><strong>FullTank</strong></p>
  <br>
  <p><strong>Integrantes</strong></p>

  | Código | Apellidos y Nombres |
  |---|---|
  | U20231A257 | Corvacho Damian, Brayan Alexis |
  | U202319057 | Huingo Tello, Frank Anthony |
  | U20231B842 | Mantilla Maldonado, Enrique Manuel |

  <br>
  <p><strong>Período 202620</strong></p>
  <p><strong>Noviembre 2026</strong></p>
</div>

---

## Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
|---|---|---|---|
| **0.1.0** | 2026-08-28 | Equipo FuelPoint | Versión inicial del informe para el hito AV1. Se estructuró la carátula, perfil de la startup (FuelPoint), perfiles de integrantes, antecedentes con 5W2H, supuestos de Lean UX, especificación de requisitos iniciales y la documentación del Sprint 1 para la Landing Page. |
| **0.2.0** | 2026-09-12 | Equipo FuelPoint | Incorporación del Capítulo II: registro de entrevistas grabadas con clientes y proveedores de combustible, análisis estadístico de hallazgos, User Personas en UXPressia, User Task Matrix, User Journey Mapping As-Is y sesión de Big Picture EventStorming. |
| **0.3.0** | 2026-09-26 | Equipo FuelPoint | Incorporación del Capítulo III: especificación formal de Historias de Usuario con criterios de aceptación en formato Gherkin (Given-When-Then), Technical Stories de API RESTful, diagrama de Impact Mapping y Product Backlog priorizado por valor de negocio con estimación en Story Points. |
| **0.4.0** | 2026-10-02 | Equipo FuelPoint | Incorporación del Capítulo IV: definición de Style Guidelines, Information Architecture (SEO tags), Wireframes y Mockups en Figma (Desktop y Mobile), User Flows, arquitectura DDD con C4 Model (Context, Container y Componentes), diagramas de clases UML y diseño de base de datos relacional. |
| **1.0.0** | 2026-10-08 | Equipo FuelPoint | **Versión consolidada para la entrega del Trabajo Parcial (TB1 — Stage Review):** Incorporación de la sección 5.2.2 con la documentación del Sprint 2 para la primera versión de la Web Application (Vue 3 / PrimeVue), evidencias de desarrollo en GitFlow, ejecución de vistas, despliegue en producción, actualización de Student Outcome y conclusiones. |
| **1.0.1** | 2026-10-09 | Equipo FuelPoint | Integración completa de los 10 Pull Requests del frontend en develop y main; configuración del pipeline CI/CD en GitHub Actions con 90/90 pruebas unitarias con Vitest y despliegue automático a producción en Firebase Hosting. |
| **1.1.0** | 2026-11-11 | Equipo FuelPoint | **Versión inicial para la entrega AV2:** incorporación de la sección 5.2.3 con la documentación del Sprint 3 (Web Services RESTful en ASP.NET Core .NET 10, Entity Framework Core y configuración de despliegue en Render); actualización de 5.1 con el repositorio del backend; guías de Validation Interviews (5.3); estructura para su registro y evaluación heurística; secciones de videos About-the-Product y About-the-Team (5.4 y 5.5); actualización de Student Outcome, conclusiones y anexos; corrección de la atribución de cuentas en 5.2.2.8. |
| **1.2.0** | 2026-11-15 | Equipo FuelPoint | **Consolidación de evidencias AV2:** migración y despliegue en producción de la API RESTful con PostgreSQL 18 en Render (`daee12a`), 89/89 pruebas automatizadas xUnit aprobadas, integración en producción con Firebase Hosting conectada a la API real (`503ecd5`), publicación e incrustación de los videos *About-the-Product* (`20372c4`) y *About-the-Team*, publicación de la exposición AV2, evidencias visuales de los Sprints 1–3, registro de entrevistas de validación y evaluación heurística del segmento solicitante, actualización de ABET SO5 y depuración general de marcadores y notas residuales. |
| **1.2.1** | 2026-11-29 | Equipo FuelPoint | **Corrección documental y enlaces visibles:** incorporación de URLs completas visibles junto a todos los enlaces externos del informe en Markdown para garantizar su acceso y copiado desde la versión PDF, corrección ortográfica y tipográfica en el Capítulo IV, alineación del estado de despliegue del Sprint 3 en 5.2.3.7 y ampliación del protocolo por *User Goals* y escala de severidad `0–4` en 5.3. |
| **1.3.0** | 2026-11-30 | Equipo FuelPoint | **Reorganización Sprint 3 y Sprint 4:** delimitación del Sprint 3 exclusivamente al núcleo operativo de negocio (19 historias técnicas, 46 SP en 8 Bounded Contexts) y creación de la sección 5.2.4 (Sprint 4) con IAM (8 historias técnicas, 18 SP), fachadas Anti-Corruption Layer (ACL), Eventos de Dominio (`Cortex.Mediator` / `IEventBus`) y reubicación de evidencias y tableros Trello. |
| **2.0.0** | 2026-11-30 | Equipo FuelPoint | **Versión consolidada para la entrega del Trabajo Final (TB2):** actualización de carátula y nómina al equipo activo (3 integrantes), separación de `Student Outcome` (ABET SO5) entre AV2 (Sprint 3) y TB2 (Sprint 4), integración completa de evidencias del Sprint 4 (tablero Trello en `Done`, Swagger IAM, ejecución en vivo JWT `200`, `89/89` pruebas en `dotnet test` y panel en Render), actualización de todos los Sprints al 100 % `Done`, incorporación de la entrevista de validación con proveedor (`P-E1`), ampliación de la evaluación heurística en `5.3.3` y cierre de Conclusiones. |

---

## Project Report Collaboration Insights

- **URL del repositorio para el reporte del proyecto:** [https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document)
- **URL del repositorio para la Landing Page:** [https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Landing_Page](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Landing_Page)
- **URL del repositorio para la Web Application (Frontend Vue 3):** [https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Frontend](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Frontend)
- **URL del repositorio para la Web Platform (Backend ASP.NET Core):** [https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Backend](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Backend)

El informe de proyecto de FullTank se gestiona de manera colaborativa bajo el formato Markdown en GitHub, aplicando el flujo de trabajo **GitFlow**, **Conventional Commits** y **Semantic Versioning 2.0.0**, con trazabilidad mediante ramas de características (`feat/chapter*`) e integración continua hacia `develop` y `main`.

---

### AV1 (Sprint 1 - Conceptualización, Landing Page y Documentación Inicial)

Para el desarrollo del informe y los artefactos correspondientes a la entrega AV1, la implementación se distribuyó de la siguiente manera entre los integrantes del equipo:

<div align="center">

| Integrante | Tareas Asignadas |
| :--- | :--- |
| Corvacho Damian, Brayan Alexis | Configuración inicial del repositorio documental `Fuel_Point_Document`, desarrollo del Capítulo I (perfil de la startup FuelPoint, antecedentes 5W2H y Lean UX Process) y coordinación de la entrega. |
| Huingo Tello, Frank Anthony | Desarrollo del Capítulo II (diseño y registro de entrevistas a compradores y proveedores, análisis de hallazgos y User Personas), diseño de interfaz de la Landing Page y despliegue del Sprint 1. |
| Mantilla Maldonado, Enrique Manuel | Desarrollo del Capítulo III en formato Markdown (Epics, User Stories con criterios Gherkin, Impact Mapping y Product Backlog inicial en Trello). |

</div>

El trabajo se desarrolló mediante commits continuos en el repositorio de la organización, asegurando trazabilidad y colaboración activa del equipo.

*Report Insights AV1*
<div align="center">
  <img src="assets-chapter-5/insights.png" alt="Report Insights AV1" width="850"/>
</div>

---

### TB1 (Sprint 2 - Frontend Web Application, Arquitectura DDD y Diseño de Software)

Para el informe y la entrega parcial TB1, se distribuyeron las secciones correspondientes a arquitectura DDD, modelado de datos e implementación de la aplicación web en Vue 3 y PrimeVue:

<div align="center">

| Integrante | Tareas Asignadas |
| :--- | :--- |
| Corvacho Damian, Brayan Alexis | Liderazgo técnico de la base común del Frontend (`feat/shared`), módulo IAM, consolidación de la terminología y esquema de datos de `Equipment` en el Capítulo IV y coordinación de Pull Requests hacia `main`. |
| Huingo Tello, Frank Anthony | Documentación del diseño UI y wireframes del Capítulo IV, esquema de datos de `Inventory`, desarrollo e integración de los módulos `Fulfillment` y `Notification` y actualización de Student Outcome TB1. |
| Mantilla Maldonado, Enrique Manuel | Refinamiento del Product Backlog y Technical Stories en el Capítulo III, e implementación y pruebas unitarias de los módulos `Catalog` y `Ordering` en la Web Application. |

</div>

El progreso del Sprint 2 se integró mediante ramas temáticas en `Full_Tank_Frontend` hasta su despliegue automático en Firebase Hosting.

*Report Insights TB1*
<div align="center">
  <img src="assets/chapter-5/insights-2.png" alt="Report Insights TB1" width="850"/>
</div>

---

### AV2 (Sprint 3 - Backend RESTful, Base de Datos PostgreSQL y Validación Inicial)

Para el avance AV2 correspondiente al Sprint 3, la elaboración técnica y documental se enfocó en los Web Services RESTful en ASP.NET Core (.NET 10), la persistencia relacional y las guías de validación con usuarios:

<div align="center">

| Integrante | Tareas Asignadas |
| :--- | :--- |
| Corvacho Damian, Brayan Alexis | Base compartida del backend (`Full_Tank_Backend`), configuración de hosting y producción en Render, migración a PostgreSQL 18 e integración de los Bounded Contexts operativos en `main` (`daee12a`). |
| Huingo Tello, Frank Anthony | Desarrollo de los Web Services de `Equipment`, `Fulfillment` y `Notification`, contenedorización Docker, diseño de guías de Validation Interviews (5.3.1), entrevistas a compradores y videos multimedia. |
| Mantilla Maldonado, Enrique Manuel | Desarrollo de los Web Services de `Catalog`, `Inventory` y `Ordering`, configuración inicial del esquema Entity Framework Core / PostgreSQL y Blueprint inicial en Render. |

</div>

La colaboración de esta etapa consolidó los ocho Bounded Contexts del núcleo operativo en el backend y su conexión con el frontend productivo.

*Report Insights AV2*
<div align="center">
  <img src="assets/chapter-5/insights-3.png" alt="Report Insights AV2" width="850"/>
</div>

---

### TB2 (Sprint 4 - Seguridad IAM, Fachadas ACL, Eventos de Dominio y Cierre Final)

Para la consolidación del Trabajo Final (TB2), la distribución de responsabilidades cubrió la capa transversal de seguridad y desacoplamiento del backend, la validación con proveedores y el cierre integral del reporte:

<div align="center">

| Integrante | Tareas Asignadas |
| :--- | :--- |
| Corvacho Damian, Brayan Alexis | Consolidación del Bounded Context `IAM` (BCrypt, JWT y registro corporativo con `registrationToken`), desarrollo de fachadas ACL, pruebas de aislamiento (`403 Forbidden`), verificación en Render y consolidación del `README.md` y ABET SO5. |
| Huingo Tello, Frank Anthony | Integración de Eventos de Dominio (`Cortex.Mediator` e `IEventBus`), verificación de `89/89` pruebas automatizadas xUnit, actualización de tableros Trello, evaluación heurística ampliada (`5.3.3`), Keynote TB2 y cierre documental. |
| Mantilla Maldonado, Enrique Manuel | Co-desarrollo de fachadas ACL y manejadores de Eventos de Dominio (`OrderWorkflowEventHandler` y `PaymentCompletedEventHandler`), pruebas transaccionales y ejecución de la validación presencial con el segmento proveedor (`P-E1` en `5.3.2`). |

</div>

El cierre del Sprint 4 consolidó la trazabilidad completa de requerimientos, arquitectura, pruebas automatizadas, despliegue productivo y validación en campo.

*Report Insights TB2 (Sprint 4 — Backend)*
<div align="center">
  <img src="assets/chapter-5/insights-4.png" alt="Report Insights TB2" width="850"/>
</div>

---

### Evidencias de Colaboración del Repositorio del Informe (`Fuel_Point_Document`)

La participación en la rama principal del repositorio documental se audita directamente en las métricas oficiales de GitHub al cierre del Trabajo Final (TB2):

- **Pulso Semanal (`Insights -> Pulse`):** [GitHub Pulse - Fuel_Point_Document](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/pulse) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/pulse *(23 al 30 de noviembre de 2026: 24 commits en `main` y 30 commits en todas las ramas, con 24 archivos modificados).*

<div align="center">
  <img src="assets/doc-pulse.png" alt="Pulso semanal del repositorio Fuel_Point_Document entre el 23 y el 30 de noviembre de 2026." width="850"/>
  <p><em>Pulso semanal de cierre del repositorio <code>Fuel_Point_Document</code> (23–30 de noviembre de 2026).</em></p>
</div>

- **Gráfico de Contribuciones (`Insights -> Contributors`):** [GitHub Contributors Graph - Fuel_Point_Document](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/graphs/contributors) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/graphs/contributors

<div align="center">
  <img src="assets/doc-contributors.jpg" alt="Gráfico de contribuciones por colaborador en la rama main de Fuel_Point_Document." width="850"/>
  <p><em>Contribuciones acumuladas en <code>main</code> del repositorio <code>Fuel_Point_Document</code>.</em></p>
</div>

- **Historial de Ramas y Pull Requests (`Network Graph`):** [GitHub Network Graph - Fuel_Point_Document](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/network) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document/network

<div align="center">
  <img src="assets/doc-network.png" alt="Grafo de ramas y merges de Fuel_Point_Document mostrando feat/chapter5, develop y main." width="850"/>
  <p><em>Grafo de red mostrando la integración de <code>feat/chapter5</code> y <code>develop</code> en <code>main</code>.</em></p>
</div>

---

## Contenido

- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](docs/chapter1.md#capítulo-i-introducción)
  - [1.1 Startup Profile](docs/chapter1.md#11-startup-profile)
    - [1.1.1 Descripción de la Startup](docs/chapter1.md#111-descripción-de-la-startup)
    - [1.1.2 Perfiles de integrantes del equipo](docs/chapter1.md#112-perfiles-de-integrantes-del-equipo)
  - [1.2 Solution Profile](docs/chapter1.md#12-solution-profile)
    - [1.2.1 Antecedentes y problemática](docs/chapter1.md#121-antecedentes-y-problemática)
    - [1.2.2 Lean UX Process](docs/chapter1.md#122-lean-ux-process)
      - [1.2.2.1 Lean UX Problem Statements](docs/chapter1.md#1221-lean-ux-problem-statements)
      - [1.2.2.2 Lean UX Assumptions](docs/chapter1.md#1222-lean-ux-assumptions)
      - [1.2.2.3 Lean UX Hypothesis Statements](docs/chapter1.md#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4 Lean UX Canvas](docs/chapter1.md#1224-lean-ux-canvas)
  - [1.3 Segmentos objetivo](docs/chapter1.md#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](docs/chapter2.md#capítulo-ii-requirements-elicitation--analysis)
  - [2.1 Competidores](docs/chapter2.md#21-competidores)
    - [2.1.1 Análisis competitivo](docs/chapter2.md#211-análisis-competitivo)
    - [2.1.2 Estrategias y tácticas frente a competidores](docs/chapter2.md#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2 Entrevistas](docs/chapter2.md#22-entrevistas)
    - [2.2.1 Diseño de entrevistas](docs/chapter2.md#221-diseño-de-entrevistas)
    - [2.2.2 Registro de entrevistas](docs/chapter2.md#222-registro-de-entrevistas)
    - [2.2.3 Análisis de entrevistas](docs/chapter2.md#223-análisis-de-entrevistas)
  - [2.3 Needfinding](docs/chapter2.md#23-needfinding)
    - [2.3.1 User Personas](docs/chapter2.md#231-user-personas)
    - [2.3.2 User Task Matrix](docs/chapter2.md#232-user-task-matrix)
    - [2.3.3 User Journey Mapping](docs/chapter2.md#233-user-journey-mapping)
    - [2.3.4 Empathy Mapping](docs/chapter2.md#234-empathy-mapping)
  - [2.4 Big Picture Event Storming](docs/chapter2.md#24-big-picture-event-storming)
  - [2.5 Ubiquitous Language](docs/chapter2.md#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](docs/chapter3.md#capítulo-iii-requirements-specification)
  - [3.1 User Stories](docs/chapter3.md#31-user-stories)
    - [3.1.1 Historias funcionales](docs/chapter3.md#311-historias-funcionales)
    - [3.1.2 Historias técnicas](docs/chapter3.md#312-historias-técnicas)
  - [3.2 Impact Mapping](docs/chapter3.md#32-impact-mapping)
  - [3.3 Product Backlog](docs/chapter3.md#33-product-backlog)
- [Capítulo IV: Product Design](docs/chapter4.md#capítulo-iv-product-design)
  - [4.1 Style Guidelines](docs/chapter4.md#41-style-guidelines)
    - [4.1.1 General Style Guidelines](docs/chapter4.md#411-general-style-guidelines)
    - [4.1.2 Web Style Guidelines](docs/chapter4.md#412-web-style-guidelines)
  - [4.2 Information Architecture](docs/chapter4.md#42-information-architecture)
    - [4.2.1 Organization Systems](docs/chapter4.md#421-organization-systems)
    - [4.2.2 Labeling Systems](docs/chapter4.md#422-labeling-systems)
    - [4.2.3 SEO Tags and Meta Tags](docs/chapter4.md#423-seo-tags-and-meta-tags)
    - [4.2.4 Searching Systems](docs/chapter4.md#424-searching-systems)
    - [4.2.5 Navigation Systems](docs/chapter4.md#425-navigation-systems)
  - [4.3 Landing Page UI Design](docs/chapter4.md#43-landing-page-ui-design)
    - [4.3.1 Landing Page Wireframe](docs/chapter4.md#431-landing-page-wireframe)
    - [4.3.2 Landing Page Mock-up](docs/chapter4.md#432-landing-page-mock-up)
  - [4.4 Web Applications UX/UI Design](docs/chapter4.md#44-web-applications-uxui-design)
    - [4.4.1 Web Applications Wireframes](docs/chapter4.md#441-web-applications-wireframes)
    - [4.4.2 Web Applications Wireflow Diagrams](docs/chapter4.md#442-web-applications-wireflow-diagrams)
    - [4.4.3 Web Applications Mock-ups](docs/chapter4.md#443-web-applications-mock-ups)
    - [4.4.4 Web Applications User Flow Diagrams](docs/chapter4.md#444-web-applications-user-flow-diagrams)
  - [4.5 Web Applications Prototyping](docs/chapter4.md#45-web-applications-prototyping)
  - [4.6 Domain-Driven Software Architecture](docs/chapter4.md#46-domain-driven-software-architecture)
    - [4.6.1 Design-Level Event Storming](docs/chapter4.md#461-design-level-event-storming)
    - [4.6.2 Software Architecture Context Diagram](docs/chapter4.md#462-software-architecture-context-diagram)
    - [4.6.3 Software Architecture Container Diagrams](docs/chapter4.md#463-software-architecture-container-diagrams)
    - [4.6.4 Software Architecture Components Diagrams](docs/chapter4.md#464-software-architecture-components-diagrams)
  - [4.7 Software Object-Oriented Design](docs/chapter4.md#47-software-object-oriented-design)
    - [4.7.1 Class Diagrams](docs/chapter4.md#471-class-diagrams)
  - [4.8 Database Design](docs/chapter4.md#48-database-design)
    - [4.8.1 Database Diagrams](docs/chapter4.md#481-database-diagrams)
- [Capítulo V: Product Implementation, Validation & Deployment](docs/chapter5.md#capítulo-v-product-implementation-validation--deployment)
  - [5.1 Software Configuration Management](docs/chapter5.md#51-software-configuration-management)
    - [5.1.1 Software Development Environment Configuration](docs/chapter5.md#511-software-development-environment-configuration)
    - [5.1.2 Source Code Management](docs/chapter5.md#512-source-code-management)
    - [5.1.3 Source Code Style Guide & Conventions](docs/chapter5.md#513-source-code-style-guide--conventions)
    - [5.1.4 Software Deployment Configuration](docs/chapter5.md#514-software-deployment-configuration)
  - [5.2 Landing Page, Services & Applications Implementation](docs/chapter5.md#52-landing-page-services--applications-implementation)
    - [5.2.1 Sprint 1](docs/chapter5.md#521-sprint-1)
      - [5.2.1.1 Sprint Planning 1](docs/chapter5.md#5211-sprint-planning-1)
      - [5.2.1.2 Aspect Leaders and Collaborators](docs/chapter5.md#5212-aspect-leaders-and-collaborators)
      - [5.2.1.3 Sprint Backlog 1](docs/chapter5.md#5213-sprint-backlog-1)
      - [5.2.1.4 Development Evidence for Sprint Review](docs/chapter5.md#5214-development-evidence-for-sprint-review)
      - [5.2.1.5 Execution Evidence for Sprint Review](docs/chapter5.md#5215-execution-evidence-for-sprint-review)
      - [5.2.1.6 Services Documentation Evidence for Sprint Review](docs/chapter5.md#5216-services-documentation-evidence-for-sprint-review)
      - [5.2.1.7 Software Deployment Evidence for Sprint Review](docs/chapter5.md#5217-software-deployment-evidence-for-sprint-review)
      - [5.2.1.8 Team Collaboration Insights during Sprint](docs/chapter5.md#5218-team-collaboration-insights-during-sprint)
    - [5.2.2 Sprint 2](docs/chapter5.md#522-sprint-2)
      - [5.2.2.1 Sprint Planning 2](docs/chapter5.md#5221-sprint-planning-2)
      - [5.2.2.2 Aspect Leaders and Collaborators](docs/chapter5.md#5222-aspect-leaders-and-collaborators)
      - [5.2.2.3 Sprint Backlog 2](docs/chapter5.md#5223-sprint-backlog-2)
      - [5.2.2.4 Development Evidence for Sprint Review](docs/chapter5.md#5224-development-evidence-for-sprint-review)
      - [5.2.2.5 Execution Evidence for Sprint Review](docs/chapter5.md#5225-execution-evidence-for-sprint-review)
      - [5.2.2.6 Services Documentation Evidence for Sprint Review](docs/chapter5.md#5226-services-documentation-evidence-for-sprint-review)
      - [5.2.2.7 Software Deployment Evidence for Sprint Review](docs/chapter5.md#5227-software-deployment-evidence-for-sprint-review)
      - [5.2.2.8 Team Collaboration Insights during Sprint](docs/chapter5.md#5228-team-collaboration-insights-during-sprint)
    - [5.2.3 Sprint 3](docs/chapter5.md#523-sprint-3)
      - [5.2.3.1 Sprint Planning 3](docs/chapter5.md#5231-sprint-planning-3)
      - [5.2.3.2 Aspect Leaders and Collaborators](docs/chapter5.md#5232-aspect-leaders-and-collaborators)
      - [5.2.3.3 Sprint Backlog 3](docs/chapter5.md#5233-sprint-backlog-3)
      - [5.2.3.4 Development Evidence for Sprint Review](docs/chapter5.md#5234-development-evidence-for-sprint-review)
      - [5.2.3.5 Execution Evidence for Sprint Review](docs/chapter5.md#5235-execution-evidence-for-sprint-review)
      - [5.2.3.6 Services Documentation Evidence for Sprint Review](docs/chapter5.md#5236-services-documentation-evidence-for-sprint-review)
      - [5.2.3.7 Software Deployment Evidence for Sprint Review](docs/chapter5.md#5237-software-deployment-evidence-for-sprint-review)
      - [5.2.3.8 Team Collaboration Insights during Sprint](docs/chapter5.md#5238-team-collaboration-insights-during-sprint)
    - [5.2.4 Sprint 4](docs/chapter5.md#524-sprint-4)
      - [5.2.4.1 Sprint Planning 4](docs/chapter5.md#5241-sprint-planning-4)
      - [5.2.4.2 Aspect Leaders and Collaborators](docs/chapter5.md#5242-aspect-leaders-and-collaborators)
      - [5.2.4.3 Sprint Backlog 4](docs/chapter5.md#5243-sprint-backlog-4)
      - [5.2.4.4 Development Evidence for Sprint Review](docs/chapter5.md#5244-development-evidence-for-sprint-review)
      - [5.2.4.5 Execution Evidence for Sprint Review](docs/chapter5.md#5245-execution-evidence-for-sprint-review)
      - [5.2.4.6 Services Documentation Evidence for Sprint Review](docs/chapter5.md#5246-services-documentation-evidence-for-sprint-review)
      - [5.2.4.7 Software Deployment Evidence for Sprint Review](docs/chapter5.md#5247-software-deployment-evidence-for-sprint-review)
      - [5.2.4.8 Team Collaboration Insights during Sprint](docs/chapter5.md#5248-team-collaboration-insights-during-sprint)
  - [5.3 Validation Interviews](docs/chapter5.md#53-validation-interviews)
    - [5.3.1 Diseño de Entrevistas](docs/chapter5.md#531-diseño-de-entrevistas)
    - [5.3.2 Registro de Entrevistas](docs/chapter5.md#532-registro-de-entrevistas)
    - [5.3.3 Evaluaciones según heurísticas](docs/chapter5.md#533-evaluaciones-según-heurísticas)
  - [5.4 Video About-the-Product](docs/chapter5.md#54-video-about-the-product)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
  - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

---

## Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 5**  
**Criterio:** La capacidad de funcionar efectivamente en un equipo cuyos miembros juntos proporcionan liderazgo, crean un entorno de colaboración e inclusivo, establecen objetivos, planifican tareas y cumplen objetivos.

El siguiente cuadro recoge las acciones declaradas por los integrantes y sus conclusiones para ABET SO5. En **TB1 (Sprint 2)** se integraron los diez Pull Requests (#2 al #11) del frontend con 90/90 pruebas unitarias en Vitest y despliegue continuo en Firebase Hosting. En **AV2 (Sprint 3)** se consolidaron en `Full_Tank_Backend` los Web Services del núcleo operativo en PostgreSQL 18 sobre Render (98 commits en `main` hasta `daee12a`, consulta del 12/11/2026). Finalmente, en **TB2 / Trabajo Final (Sprint 4)** se documentaron e integraron la capa transversal IAM, las 7 fachadas ACL, los Eventos de Dominio con `Cortex.Mediator`, la suite completa de 89/89 pruebas xUnit y la ampliación de validación y evaluación heurística.

| Criterio específico | Acciones realizadas | Conclusiones |
|---|---|---|
| **Trabaja en equipo para proporcionar liderazgo en forma conjunta.** | **Corvacho Damian, Brayan Alexis**<br>• **AV1:** Lideró la formulación del Solution Profile, antecedentes (5W2H) y la estrategia de Lean UX. Coordinó la configuración inicial de los repositorios en la organización de GitHub.<br>• **TB1:** Lideró la arquitectura técnica del frontend (`feat/shared`), estandarizando la modularización por Bounded Contexts en Vue 3 y consolidando la integración del módulo de autenticación y gestión de sesiones (`feat/iam`, PR #3 integrado en `develop` y `main`).<br>• **AV2:** Lideró la base compartida del backend, migró el esquema y despliegue productivo a PostgreSQL 18 en Render e integró los Web Services del núcleo operativo en `main` (release `daee12a`). [Video de Sustentación Individual ABET SO5](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a257_upc_edu_pe/IQBpJTQmQ-GCSLqgcJMMXiKDAdbkbObBQoDbAiynOSheS8E?e=mgfoOP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) — https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a257_upc_edu_pe/IQBpJTQmQ-GCSLqgcJMMXiKDAdbkbObBQoDbAiynOSheS8E?e=mgfoOP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D.<br>• **TB2:** Lideró la consolidación del Bounded Context IAM (BCrypt, JWT y registro vinculado a empresa mediante `registrationToken`) y las fachadas ACL en el Sprint 4, junto con la reorganización documental de Sprint 4 y evidencias Swagger en producción.<br><br>**Huingo Tello, Frank Anthony**<br>• **AV1:** Lideró el diseño de entrevistas cualitativas para empresas solicitantes y proveedoras, y gestionó la consolidación de grabaciones de video en Microsoft Stream.<br>• **TB1:** Asumió el liderazgo del Bounded Context de Fulfillment y Logística (`feat/fulfillment`, PR #4) y del módulo de Notificaciones (`feat/notification`, PR #5), definiendo la estructura de despacho de combustible.<br>• **AV2:** Lideró los Web Services de Equipment, Fulfillment y Notification, y diseñó las guías de entrevistas de validación para ambos segmentos (5.3.1).<br>• **TB2:** Lideró la integración documental del Sprint 4 y Eventos de Dominio (`Cortex.Mediator` / `IEventBus`), amplió la evaluación heurística incorporando hallazgos del segmento proveedor (5.3.3) y consolidó el seguimiento en Trello y GitFlow hacia el cierre del Trabajo Final.<br><br>**Mantilla Maldonado, Enrique Manuel**<br>• **AV1:** Lideró el levantamiento y refinamiento de Historias de Usuario con sintaxis Gherkin y la priorización del Product Backlog en Trello según valor de negocio.<br>• **TB1:** Lideró la implementación de los módulos de Catálogo (`feat/catalog`, PR #8) y Gestión de Órdenes (`feat/ordering`, PR #9), coordinando el flujo de estados transaccionales.<br>• **AV2:** Lideró los Web Services de Catalog, Inventory y Ordering (aprobación, despacho, recepción y cancelación), la persistencia inicial con Entity Framework Core y la configuración base del Blueprint de Render.<br>• **TB2:** Co-lideró las fachadas ACL y manejadores de Eventos de Dominio del Sprint 4 junto al equipo activo y ejecutó la primera entrevista de validación en producción con empresas proveedoras (5.3.2). | **Conclusiones AV1:**<br>El equipo demostró un liderazgo compartido y horizontal al distribuir la responsabilidad de los diversos frentes del proyecto (investigación de usuarios, diseño UX/UI, modelado arquitectónico y desarrollo web). Esta estructura permitió que las decisiones técnicas se tomaran por consenso fundamentado, logrando culminar con éxito la primera versión funcional y desplegada de la Landing Page.<br><br>**Conclusiones TB1:**<br>Para la entrega del Trabajo Parcial, el liderazgo se consolidó a través del modelo de *Aspect Leaders* por Bounded Context. Cada integrante asumió la titularidad técnica sobre su módulo asignado en la Web Application, defendiendo sus pull requests, aplicando revisiones de código estrictas y coordinando las dependencias intermodulares sin depender de una única figura centralizada.<br><br>**Conclusiones AV2:**<br>En el Sprint 3 se mantuvo el liderazgo por Bounded Context para los ocho dominios del núcleo operativo de negocio en la API RESTful, trasladando los contratos de la Web Application al backend sobre PostgreSQL 18 en Render e integrándolos con Firebase Hosting.<br><br>**Conclusiones TB2:**<br>Para el Trabajo Final (Sprint 4), el equipo activo asumió de forma conjunta la seguridad multiempresa (IAM con JWT/BCrypt), el desacoplamiento por fachadas ACL, la orquestación por Eventos de Dominio (`Cortex.Mediator`) y la validación con ambos segmentos junto con la evaluación heurística actualizada. |
| **Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos.** | **Corvacho Damian, Brayan Alexis**<br>• **AV1:** Estableció las convenciones de GitFlow y Conventional Commits, y facilitó las reuniones de retrospectiva en Google Meet.<br>• **TB1:** Diseñó el plan de integración por ramas para evitar colisiones de código, implementó 41 pruebas unitarias en `iam.store.spec.js` y mantuvo el build continuo de la aplicación.<br>• **AV2:** Validó el health check de PostgreSQL 18, ejecutó el despliegue productivo de la API en Render y mantuvo la integración continua con Firebase Hosting.<br>• **TB2:** Escribió y verificó las pruebas de registro IAM, aislamiento multiempresa (`403 Forbidden`) y configuración insegura en producción, y verificó los contratos JWT en Swagger UI.<br><br>**Huingo Tello, Frank Anthony**<br>• **AV1:** Colaboró en la maquetación HTML/CSS de la sección Testimonios de la Landing Page y documentó los resúmenes de entrevistas de Needfinding.<br>• **TB1:** Implementó las vistas de asignación de choferes y cisternas, ejecutó pruebas de interfaz de usuario y colaboró en el cumplimiento de las tarjetas del Sprint Backlog 2.<br>• **AV2:** Escribió las pruebas de reglas de dominio y conversión de unidades y publicó la API en una imagen Docker .NET.<br>• **TB2:** Escribió las pruebas de orquestación con ACL/`IEventBus`, reorganizó los tableros de Trello de Sprints 3 y 4, ejecutó la verificación completa de 89/89 pruebas xUnit y depuró la redacción académica del informe final.<br><br>**Mantilla Maldonado, Enrique Manuel**<br>• **AV1:** Implementó las secciones Home y How It Works de la Landing Page, asegurando la consistencia semántica del contenido.<br>• **TB1:** Desarrolló las vistas de creación de solicitudes y detalle de órdenes, colaborando en la sincronización de estados con el resto del equipo en los daily meetings.<br>• **AV2:** Escribió las pruebas del flujo de aprobación, despacho y recepción, y versionó el esquema relacional inicial con migraciones de Entity Framework Core.<br>• **TB2:** Colaboró en la validación de orquestación con eventos de dominio y registró el primer hallazgo de validación presencial con el segmento proveedor para alimentar la mejora continua en TB2. | **Conclusiones AV1:**<br>Se fomentó un ambiente de trabajo transparente e inclusivo mediante canales sincrónicos (Google Meet) y asincrónicos (WhatsApp, Trello), donde todos los integrantes aportaron activamente en la definición de metas. Se cumplió el 100% de los compromisos adquiridos en el Sprint 1 dentro de los plazos establecidos.<br><br>**Conclusiones TB1:**<br>El entorno colaborativo maduró significativamente durante el Sprint 2 mediante la integración gradual de 9 Bounded Contexts sobre una base común limpia. La adopción de Pull Requests formales con revisión por pares aseguró que ningún integrante publicara código sin validación cruzada. El cumplimiento riguroso del Sprint Backlog 2 permitió desplegar la primera versión de la Web Application con altos estándares de calidad.<br><br>**Conclusiones AV2:**<br>El Sprint 3 cubrió las 19 historias técnicas del núcleo operativo de negocio (46 SP en los ocho Bounded Contexts del dominio), operando públicamente en Render con PostgreSQL 18 y conectado en vivo con Firebase Hosting.<br><br>**Conclusiones TB2:**<br>El Sprint 4 completó al 100 % las 8 historias técnicas de IAM (18 SP) y los 4 soportes de arquitectura (ACL, Eventos de Dominio y Seguridad), alcanzando 89/89 pruebas automatizadas aprobadas (`dotnet test`), tableros Trello cerrados en «Hecho» y trazabilidad completa rumbo al Trabajo Final. |

---

## Conclusiones

### Conclusiones y recomendaciones

1. **Validación del Modelo de Negocio y Lean UX:** La investigación cualitativa con empresas solicitantes y proveedoras de combustible confirmó que la fragmentación en la gestión de pedidos (llamadas telefónicas, WhatsApp y hojas de cálculo desconectadas) es la principal causa de desorganización y retrasos en las entregas. La plataforma FullTank demuestra ser una solución viable y pertinente para centralizar las operaciones, brindando trazabilidad en tiempo real a ambos segmentos.
2. **Efectividad de la Arquitectura DDD y Modularidad Frontend:** La descomposición del sistema en 9 Bounded Contexts independientes (IAM, Catalog, Equipment, Inventory, Ordering, Payment, Fulfillment, Notification y Reporting) permitió una distribución eficiente del trabajo durante el Sprint 2. Cada módulo en Vue 3 encapsula su dominio, lógica de aplicación e infraestructura. La aplicación publicada permite operar a ambos segmentos; la totalidad de los 10 Pull Requests se encuentran integrados satisfactoriamente en el repositorio oficial.
3. **Calidad de Software y Buenas Prácticas de Ingeniería:** La aplicación web integrada superó exitosamente 90/90 pruebas automatizadas con Vitest en catorce archivos de especificación (100% de aprobación). Se configuró un pipeline de CI/CD automatizado en GitHub Actions que ejecuta las pruebas, genera la compilación de producción optimizada y despliega continuamente en Firebase Hosting ante cada push a las ramas `develop` y `main`, publicado oficialmente bajo el tag de release `v1.0.0`.
4. **Web Services, Seguridad IAM, ACL y Eventos en Producción (AV2 y TB2):** Los nueve Bounded Contexts cuentan con Web Services RESTful en ASP.NET Core (.NET 10) y persistencia relacional con Entity Framework Core sobre PostgreSQL 18 gestionado en Render, documentados en OpenAPI 3.0 / Swagger UI y respaldados por **89/89** pruebas automatizadas xUnit aprobadas en backend (`dotnet test`) y **90/90** pruebas Vitest en frontend. Sobre el núcleo operativo del Sprint 3 (AV2), el Sprint 4 (TB2) consolidó la autenticación segura mediante JWT y BCrypt, registro vinculado a empresa (`registrationToken`), aislamiento multiempresa (`403 Forbidden`), siete fachadas Anti-Corruption Layer (`*ContextFacade`) y cinco Eventos de Dominio despachados vía `Cortex.Mediator` e `IEventBus`, manteniendo la solución operativa en Render (`https://fulltank-av2-api-hqhk.onrender.com`, health check `HTTP 200 Healthy`) integrada de extremo a extremo con Firebase Hosting (`https://full-tank-964e2.web.app/`).
5. **Conclusión del Ciclo de Vida (AV1–TB2) y Recomendaciones de Evolución:**
   - **Cierre integral del ciclo de vida:** El proyecto completó sus cuatro iteraciones al 100 % en estado `Done` (`Sprint 1`: Landing Page en GitHub Pages; `Sprint 2`: SPA modular en Vue 3 y Firebase Hosting; `Sprint 3`: API RESTful del núcleo operativo en PostgreSQL 18; `Sprint 4`: IAM, fachadas ACL y Eventos de Dominio). En validación con usuarios reales (`5.3.2`) se registraron cuatro sesiones entre ambos segmentos (tres compradores con `8.17/10` y un proveedor en `P-E1` con `8.0/10`, promedio global de **`8.13/10`**), consolidando la evaluación heurística de 9 problemas priorizados (`5.3.3`) junto con los videos *About-the-Product* ([5.4](docs/chapter5.md#54-video-about-the-product)) y *About-the-Team* ([Video About-the-Team](#video-about-the-team)).
   - **Recomendaciones de evolución post-proyecto:** Incorporar una línea de tiempo auditable con ETA y rastreo GPS de cisternas, habilitar la exportación contable en PDF (una hoja) y Excel/CSV para reportes y comprobantes, completar el 100 % de los diccionarios i18n en vistas de comprador y proveedor, incorporar filtros explícitos con bitácora de auditoría en las órdenes del proveedor y ampliar la muestra de validación en campo con distribuidoras mayoristas.

### Video About-the-Team

El video *About-the-Team* presenta a los integrantes de FuelPoint, su rol en el proyecto, los logros alcanzados y el proceso colaborativo seguido durante los sprints mediante escenas de trabajo real y testimonios individuales, publicado en YouTube e incrustado en la Landing Page:

| Campo | Detalle |
|---|---|
| **Nombre del archivo** | `upc-pre-202620-1asi0730-16129-fuelpoint-about-the-team.mp4` |
| **Duración** | `08:00` |
| **Enlace de publicación** | [YouTube (Público / Incrustado)](https://youtu.be/CChnA1qMiRI) — https://youtu.be/CChnA1qMiRI |
| **Ubicación en la Landing Page** | [FullTank Landing Page (`#equipo`)](https://1asi0730-2620-16129-g1-fuelpoint.github.io/Full_Tank_Landing_Page/#equipo) — https://1asi0730-2620-16129-g1-fuelpoint.github.io/Full_Tank_Landing_Page/#equipo |

| Secuencia | Contenido |
|---|---|
| Introducción y retrospectiva colaborativa del equipo | Resumen del proceso de desarrollo e integración continua |
| Testimonios individuales de integrantes | Descripción de actividades, logros y competencias alcanzadas |

---

## Bibliografía

- Conventional Commits. (2020). *Conventional Commits 1.0.0: A specification for adding human and machine readable meaning to commit messages*. https://www.conventionalcommits.org/
- Driessen, V. (2010). *A successful Git branching model*. nvie.com. https://nvie.com/posts/a-successful-git-branching-model/
- Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley Professional.
- Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing Great Products with Agile Teams* (3rd ed.). O'Reilly Media.
- Instituto Nacional de Estadística e Informática. (2025). *Demografía Empresarial en el Perú: III trimestre de 2025*. https://www.inei.gob.pe/media/MenuRecursivo/boletines/boletin_demografia_iiit25.pdf
- Microsoft. (2024). *ASP.NET Core Documentation: Build modern, fast, and scalable web apps and APIs*. https://learn.microsoft.com/en-us/aspnet/core/
- Microsoft. (2025). *Entity Framework Core documentation*. https://learn.microsoft.com/en-us/ef/core/
- Nielsen, J. (1994). *10 Usability Heuristics for User Interface Design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
- Render. (2026). *Blueprint YAML Reference*. https://render.com/docs/blueprint-spec
- Organismo Supervisor de la Inversión en Energía y Minería. (2024). *Resolución de Consejo Directivo N.° 150-2024-OS/CD: Reglamento del Registro de Hidrocarburos*. https://www.osinergmin.gob.pe/seccion/centro_documental/hidrocarburos/RegistroHidrocarburo/Registro-Hidrocarburos/Osinergmin-150-2024-OS-CD-Reglamento.pdf
- Organismo Supervisor de la Inversión en Energía y Minería. (2025). *Demanda nacional de combustibles líquidos por departamento, diciembre de 2025*. https://www.osinergmin.gob.pe/seccion/centro_documental/hidrocarburos/SCOP/SCOP-DOCS/2025/01-Demanda-Nacional-Combustibles-Liquidos-Diciembre-2025.pdf
- PrimeTek Informatics. (2024). *PrimeVue: The Next-Gen UI Component Suite for Vue.js*. https://primevue.org/
- Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide: The Definitive Guide to Scrum: The Rules of the Game*. Scrum.org. https://scrumguides.org/
- Semantic Versioning. (2020). *Semantic Versioning 2.0.0*. https://semver.org/
- Vue.js Team. (2024). *Vue.js: The Progressive JavaScript Framework*. https://vuejs.org/
- World Wide Web Consortium (W3C). (2023). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/TR/WCAG21/

---

## Anexos

### Anexo A - Videos de Exposiciones

| Entrega | Título del Video | Plataforma | Enlace de Visualización | Duración |
|---|---|---|---|:---:|
| **AV1** | Exposición de Avance 1 — Presentación de Proyecto y Landing Page | YouTube | [Ver Video en YouTube](https://youtu.be/slU0pE19KAY) — https://youtu.be/slU0pE19KAY | 21:27 |
| **TB1** | Exposición de Trabajo Parcial — Sustentación ABET SO5 y Frontend Web Application | Microsoft Stream | [Ver exposición TB1 en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a257_upc_edu_pe/IQBOLr6orh8kSYVocJuNA4awAZE_KVDNpkV2wqSCSsXiDLU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=7koIIx) — https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231a257_upc_edu_pe/IQBOLr6orh8kSYVocJuNA4awAZE_KVDNpkV2wqSCSsXiDLU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=7koIIx | 21:39 |
| **AV2** | Exposición de Avance 2 — Web Services, integración y validación | YouTube | [Ver exposición AV2 en YouTube](https://youtu.be/hCiBUy9RI-Y) — https://youtu.be/hCiBUy9RI-Y | 09:01 |
| **AV2** | About-the-Product (1–3 minutos) | YouTube / Microsoft Stream | [Ver en YouTube](https://www.youtube.com/watch?v=Pu_9CAwoQ9k) — https://www.youtube.com/watch?v=Pu_9CAwoQ9k · [Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202319057_upc_edu_pe/IQCPKLBLwm1dRqTXFocr_NDLAc-UL3_xtE5YgzoztbDQ6V4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dADcmL) — https://upcedupe-my.sharepoint.com/:v:/g/personal/u202319057_upc_edu_pe/IQCPKLBLwm1dRqTXFocr_NDLAc-UL3_xtE5YgzoztbDQ6V4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dADcmL ([5.4](docs/chapter5.md#54-video-about-the-product)) | 02:13 |
| **AV2** | About-the-Team | YouTube | [Ver en YouTube](https://youtu.be/CChnA1qMiRI) — https://youtu.be/CChnA1qMiRI ([Conclusiones](#video-about-the-team)) | 08:00 |
| **TB2** | Exposición de Trabajo Final (TB2) — Seguridad IAM, ACL, Eventos de Dominio y Validación | YouTube | [Ver exposición TB2 en YouTube](https://youtu.be/3ZHlZ--Qb80) — https://youtu.be/3ZHlZ--Qb80 | 05:48 |

### Anexo B - Repositorios Oficiales y Artefactos Digitales

| Artefacto / Producto | Propósito | Enlace Oficial |
|---|---|---|
| **Project Report Repository** | Repositorio de documentación oficial en Markdown | [Fuel_Point_Document en GitHub](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Fuel_Point_Document |
| **Landing Page Repository** | Código fuente de la página de aterrizaje (HTML5/CSS3/JS) | [Full_Tank_Landing_Page en GitHub](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Landing_Page) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Landing_Page |
| **Landing Page Deployed** | Despliegue público en producción de la Landing Page | [FullTank Landing Page en GitHub Pages](https://1asi0730-2620-16129-g1-fuelpoint.github.io/Full_Tank_Landing_Page/) — https://1asi0730-2620-16129-g1-fuelpoint.github.io/Full_Tank_Landing_Page/ |
| **Web Application Repository** | Código fuente del Frontend SPA (Vue 3, Pinia, PrimeVue) | [Full_Tank_Frontend en GitHub](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Frontend) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Frontend |
| **Web Application Deployed** | Frontend publicado en Firebase Hosting conectado a la API real | [FullTank Web App en Producción](https://full-tank-964e2.web.app/) — https://full-tank-964e2.web.app/ |
| **Backend API Repository** | Código fuente de los Web Services RESTful (ASP.NET Core .NET 10, EF Core) | [Full_Tank_Backend en GitHub](https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Backend) — https://github.com/1ASI0730-2620-16129-G1-FuelPoint/Full_Tank_Backend |
| **Backend API Deployed** | Web Services RESTful y documentación OpenAPI desplegados en Render | [FullTank API en Render (Swagger)](https://fulltank-av2-api-hqhk.onrender.com/swagger/index.html) — https://fulltank-av2-api-hqhk.onrender.com/swagger/index.html |
| **Tablero del Proyecto (Trello)** | Tableros Kanban de Product Backlog y Sprints | [Tablero Oficial FullTank en Trello](https://trello.com/b/6h5mZ8L6) — https://trello.com/b/6h5mZ8L6 |
| **Tablero del Sprint 3 (Trello)** | Tablero Kanban oficial del Sprint 3 (Web Services del núcleo operativo) | [Sprint 3 en Trello](https://trello.com/b/CBQSmZA1/sprint-3) — https://trello.com/b/CBQSmZA1/sprint-3 |
| **Tablero del Sprint 4 (Trello)** | Tablero Kanban oficial del Sprint 4 (IAM, ACL y Eventos de Dominio) | [Sprint 4 en Trello](https://trello.com/b/Y0aPdhdW/sprint-4) — https://trello.com/b/Y0aPdhdW/sprint-4 |
| **Diseño y Prototipo (Figma)** | Wireframes, Mockups y Prototipo Navegable | [FullTank en Figma](https://www.figma.com/design/ZMHB35H60u2eUhctevkVKc/Fullank-Completo?node-id=0-1) — https://www.figma.com/design/ZMHB35H60u2eUhctevkVKc/Fullank-Completo?node-id=0-1 |
| **Sesión DDD EventStorming (Miro)** | Lienzo de modelado de Bounded Contexts y eventos | [EventStorming FullTank en Miro](https://miro.com/app/board/uXjVGgOzeI4=/) — https://miro.com/app/board/uXjVGgOzeI4=/ |
