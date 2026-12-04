## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:** 

Michael González Salas

### **0.2. Nombre del proyecto:** 

Semillero de Investigación e Innovación de Prosoft

### **0.3. Descripción breve del proyecto:**

Semillero de investigación e innovación: un espacio interno de la organización donde se publican temas que vale la pena investigar y que aún no tienen responsables. Los líderes registran iniciativas con la ayuda de un asistente de IA generativa que, mediante un chat, precisa el alcance, investiga el tema y redacta un borrador con título, descripción, objetivos, entregables y fuentes. Cualquier colaborador puede explorar las iniciativas y postularse por su cuenta o junto con otras personas de la organización; los líderes aprueban o rechazan las postulaciones y asignan un plazo estimado. Al finalizar, los resultados quedan en un histórico consultable para que otros equipos valoren su adopción.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

Aún no hay URL pública del proyecto, pero se puede acceder al prototipo preliminar en: [Semillero · MiCompañía](https://semillero-micompania-lab.frilleddock16.chatgpt.site/).

### 0.5. URL o archivo comprimido del repositorio

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido

https://github.com/gonzalezsm/AI4Devs-finalproject

---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

**Propósito.** Canalizar y dar seguimiento a las ideas de investigación e innovación de la organización, conectando los temas que merecen ser explorados con las personas dispuestas a trabajarlos.

**Qué soluciona.**

- Muchas ideas valiosas se pierden porque no tienen responsables ni un lugar donde documentarse.
- Las propuestas suelen redactarse de forma ambigua o demasiado amplia, lo que dificulta entender su alcance y entregables.
- No existe visibilidad sobre qué temas están disponibles, cuáles están en curso y cuáles ya se completaron.
- Los resultados de investigaciones previas no se comparten, por lo que otros equipos no pueden reutilizarlos ni valorar su adopción.

**Valor que aporta.**

- Registro ágil y de calidad: la IA generativa guía al líder mediante un chat, hace preguntas para acotar el alcance, investiga el tema y propone un borrador bien redactado con objetivos, entregables y fuentes de consulta.
- Participación abierta: cualquier colaborador puede descubrir iniciativas y postularse, solo o junto con otras personas.
- Gobierno y seguimiento: los líderes deciden a quién asignar cada iniciativa, fijan un plazo estimado y controlan su estado.
- Conocimiento reutilizable: un histórico de resultados que fomenta la adopción de lo ya investigado.

**Para quién.**

- **Líderes:** registran, editan y gestionan iniciativas; evalúan postulaciones y asignan responsables y plazos.
- **Colaboradores de la organización:** exploran el panel de iniciativas, se postulan y consultan los resultados de iniciativas finalizadas.

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

| Funcionalidad | Quién puede usarla |
|---|---|
| Registrar iniciativas (asistido por IA) | Solo líderes |
| Postularse a una iniciativa | Cualquier colaborador |
| Aprobar/rechazar postulaciones | Solo líderes |
| Panel de iniciativas | Cualquier colaborador |
| Editar una iniciativa (contenido o estado) | Solo líderes |

**1. Registro de iniciativas asistido por IA (solo líderes)**

- El registro comienza con un chat: la IA saluda e invita a describir la idea y, si ya se tienen, a compartir los entregables esperados y enlaces a material de referencia.
- Si la idea es demasiado amplia o ambigua, la IA hace preguntas para precisar el alcance.
- Con la información recopilada, la IA investiga el tema, mejora la redacción y genera un borrador con:
  - Título
  - Descripción
  - Objetivos
  - Entregables esperados
  - Fuentes de consulta
- El líder revisa y modifica el borrador antes de guardar la versión final en el semillero.

**2. Postulación a iniciativas (cualquier colaborador)**

- Los colaboradores exploran las iniciativas disponibles y consultan su detalle.
- Pueden postularse solos o junto con otras personas, que seleccionan una por una del directorio de Entra ID de la organización. No se crean ni mantienen equipos: la postulación es la lista de personas que se postulan juntas.

**3. Aprobación o rechazo de postulaciones (solo líderes)**

- Los líderes ven las postulaciones de cada iniciativa y las personas que integran cada una.
- Aprueban o rechazan las postulaciones y asignan la iniciativa a una de ellas.
- Al asignar, establecen un plazo estimado para alcanzar el resultado.

**4. Panel de iniciativas (cualquier colaborador)**

- Vista general de las iniciativas agrupadas por estado:
  - **Pendiente:** registrada pero aún no publicada; solo la ven los líderes.
  - **En selección:** convocatoria abierta; recibe postulaciones y los líderes las revisan.
  - **En curso:** asignada a las personas de la postulación aprobada y en ejecución.
  - **Finalizada:** completada; sus resultados quedan en el histórico.
- El histórico de iniciativas finalizadas permite a otros equipos consultar los resultados y valorar su adopción.

**5. Edición de iniciativas (solo líderes)**

- Modificar el contenido de una iniciativa (título, descripción, objetivos, entregables, fuentes).
- Cambiar el estado de la iniciativa a lo largo de su ciclo de vida.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

En esta fase se ha definido un **prototipo preliminar** que sirve como referencia de la experiencia de usuario esperada (estilo visual, navegación e interacciones principales): [Semillero · MiCompañía](https://semillero-micompania-lab.frilleddock16.chatgpt.site/).

El prototipo es conceptual y no está conectado a datos reales. La experiencia final se documentará con imágenes o un videotutorial cuando la aplicación esté implementada.

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

Aún no existe esta información.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.

```mermaid
flowchart LR
    subgraph Usuarios["Usuarios de la organización"]
        LID["Líder"]
        COL["Colaborador"]
    end

    ENTRA["Microsoft Entra ID<br/>OIDC · single tenant<br/>App Role Lider"]

    subgraph ACA["Azure Container Apps · contenedor .NET 11"]
        direction TB
        WEB["Web<br/>Blazor Interactive Server<br/>Radzen.Blazor · Microsoft.Identity.Web"]
        APP["Application<br/>Casos de uso · autorización · puertos"]
        DOM["Domain<br/>Entidades · estados · eventos de dominio"]
        INF["Infrastructure<br/>EF Core · Agent Framework · Graph · Outbox"]
        WEB --> APP --> DOM
        INF --> APP
        INF --> DOM
        WEB -. "solo composición DI" .-> INF
    end

    SQL[("Azure SQL Database<br/>serverless · oferta gratuita")]
    FDY["Microsoft Foundry<br/>Agente asistente de iniciativas"]
    GRAPH["Microsoft Graph<br/>User.ReadBasic.All delegado"]
    PA["Power Automate · Teams<br/>futuro, fuera del MVP"]

    LID & COL -- "HTTPS + SignalR WebSocket" --> WEB
    WEB -- "Inicio de sesión OIDC" --> ENTRA
    INF -- "Identidad administrada" --> SQL
    INF -- "Identidad administrada · streaming" --> FDY
    INF -- "En nombre del usuario" --> GRAPH
    INF -. "IIntegrationEventPublisher<br/>no-op en el MVP" .-> PA
```

**Patrón.** Monolito modular en capas (Clean Architecture con puertos y adaptadores) dentro de una única **Blazor Web App en modo Interactive Server**. No hay una API separada: la UI se ejecuta en el servidor y se comunica con el navegador mediante SignalR. Las capas Domain, Application, Infrastructure y Web siguen la regla de dependencias hacia el dominio; Application define los puertos (`IAsistenteIniciativas`, `IDirectorioPersonas`, `IIntegrationEventPublisher`) e Infrastructure los implementa.

**Justificación.** Es una aplicación interna, de baja concurrencia y con pocas funcionalidades. Un único desplegable minimiza costo, superficie expuesta y complejidad operativa, mientras que la separación en capas mantiene las reglas de negocio y la autorización aisladas de los detalles técnicos. Las decisiones están documentadas en [ADR-0001](docs/adr/adr-0001-monolito-blazor-interactive-server.md) y [ADR-0002](docs/adr/adr-0002-arquitectura-en-capas.md).

**Beneficios.**

- **Costo casi nulo sin uso:** Container Apps y Azure SQL escalan o se pausan a cero ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md), [ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)).
- **Menor superficie de ataque:** sin API pública; la base de datos solo acepta la identidad administrada de la aplicación.
- **Sin secretos:** identidad administrada para SQL y Foundry, credencial federada para Graph y OIDC para el despliegue.
- **Testabilidad:** Domain y Application se prueban sin base de datos, red ni IA.
- **Evolución preparada:** se puede exponer una API reutilizando Application, cambiar de proveedor de IA o activar Power Automate implementando un puerto, sin tocar el dominio.

**Sacrificios y déficits.**

- **Arranque en frío:** el primer acceso tras inactividad tarda más (arranque del contenedor y reanudación de Azure SQL).
- **Estado en memoria:** al escalar a cero, reiniciar o desplegar se pierden los circuitos de Blazor Server (por ejemplo, una conversación con el asistente en curso) y la sesión: como las llaves de Data Protection no se persisten, el usuario debe volver a iniciar sesión, normalmente de forma silenciosa con Entra ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)).
- **Escalabilidad acotada:** una sola réplica (`maxReplicas: 1`), porque las llaves de Data Protection no se comparten entre instancias; modo de revisión única (sin blue/green ni canary) y cada usuario conectado consume memoria del servidor.
- **Ceremonia:** cuatro proyectos, interfaces y DTOs para una aplicación pequeña.
- **Red pública en el MVP:** la base de datos tiene endpoint público protegido por identidad; el aislamiento privado queda como evolución.
- **Costo variable de IA:** el agente de Foundry es el único componente sin costo cero garantizado.


### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

| Componente | Responsabilidad | Tecnología |
|---|---|---|
| **Semillero.Web** | Presentación: páginas y componentes del panel, detalle, registro asistido (chat y borrador), postulaciones y administración. Autenticación OIDC, políticas de autorización en la UI y composición de dependencias (DI). | Blazor Web App .NET 11 (Interactive Server), Radzen.Blazor con tema propio basado en el prototipo, Microsoft.Identity.Web |
| **Semillero.Application** | Casos de uso (registrar, editar y cambiar el estado de iniciativas; postularse; aprobar o rechazar; asignar plazo), DTOs, validaciones y autorización del rol `Lider` en la capa de servicio. Define los puertos `IAsistenteIniciativas`, `IDirectorioPersonas`, `IIntegrationEventPublisher` y `ICurrentUser`. | C# .NET 11, sin dependencias de infraestructura |
| **Semillero.Domain** | Modelo del negocio: `Iniciativa`, `Postulacion` y sus miembros (personas del directorio, sin entidad de equipo), máquina de estados (Pendiente → En selección → En curso → Finalizada), invariantes de transición y eventos de dominio (`IniciativaPasoAEnSeleccion`, `PostulacionRegistrada`). | C# .NET 11 puro, sin dependencias externas |
| **Semillero.Infrastructure** | Adaptadores: persistencia, cliente del agente de IA, búsqueda de personas y Outbox. | EF Core + Microsoft.Data.SqlClient, Microsoft Agent Framework sobre `Azure.AI.Projects`, Microsoft Graph SDK, Azure.Identity |
| **Base de datos** | Iniciativas, postulaciones y sus miembros, histórico y mensajes del Outbox. | Azure SQL Database serverless (oferta gratuita, auto-pausa), autenticación solo Entra |
| **Asistente de IA** | Conversa con el líder, precisa el alcance, investiga el tema y genera un borrador estructurado (título, descripción, objetivos, entregables, fuentes) que la persona revisa antes de guardar. | Agente en Microsoft Foundry Agent Service (modelo + búsqueda web/grounding), consumido con Microsoft Agent Framework con streaming |
| **Identidad y acceso** | Inicio de sesión de miembros de la organización; rol de aplicación `Lider` asignado a un grupo de seguridad; búsqueda de personas para agregarlas a una postulación. | Microsoft Entra ID (single tenant, P1), Microsoft Graph (`User.ReadBasic.All` delegado) |
| **Integración futura** | Publicar en Teams las iniciativas que pasan a En selección y notificar a líderes y postulantes. Fuera del alcance del MVP: en el MVP el publicador es un no-op. | Patrón Outbox + flujos de Power Automate (Premium) con disparador HTTP |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

El repositorio contiene una sola solución .NET con la **arquitectura en capas** de [ADR-0002](docs/adr/adr-0002-arquitectura-en-capas.md) (Domain, Application, Infrastructure y Web), que se despliega como un único contenedor ([ADR-0001](docs/adr/adr-0001-monolito-blazor-interactive-server.md)). Dentro de cada capa, el código se agrupa **por funcionalidad** (iniciativas, postulaciones, asistente) en lugar de por tipo técnico, para que cada caso de uso se encuentre en un solo lugar. Los nombres del negocio están en español (lenguaje ubicuo) y las convenciones técnicas de .NET conservan su nombre en inglés (`Components`, `Migrations`, `DependencyInjection`).

Estructura propuesta:

```text
AI4Devs-finalproject/
├── .github/
│   ├── agents/
│   │   └── adr-generator.agent.md        # Agente que redacta los ADR
│   ├── workflows/
│   │   ├── ci.yml                        # Push y PR: restore, build, test y escaneo
│   │   └── deploy.yml                    # main: imagen a ghcr.io, migraciones y despliegue
│   ├── dependabot.yml                    # Actualización de paquetes NuGet y Actions
│   └── copilot-instructions.md           # Reglas del repositorio y tabla de ADR vigentes
├── docs/
│   ├── adr/                              # Decisiones de arquitectura (adr-NNNN-titulo.md)
│   ├── prd/
│   │   └── prd-semillero.md              # Product Requirements Document
│   └── guides/                           # Guías operativas, de configuración y despliegue
│       ├── 01-entorno-local.md
│       ├── 02-registro-aplicacion-entra-id.md
│       ├── 03-azure-sql.md
│       ├── 04-foundry-agente.md
│       ├── 05-container-apps.md
│       ├── 06-github-actions-ghcr.md
│       ├── 07-rotacion-pat-ghcr.md
│       ├── 08-integracion-power-automate.md
│       └── 09-operacion-y-monitoreo.md
├── infra/
│   ├── main.bicep                        # Orquesta los módulos de Azure
│   ├── main.bicepparam                   # Parámetros del entorno (sin secretos)
│   ├── modules/
│   │   ├── identity.bicep                # Identidad administrada asignada por el usuario
│   │   ├── log-analytics.bicep
│   │   ├── container-app.bicep           # Entorno y app: min 0, max 1 réplica, sticky sessions
│   │   ├── sql.bicep                     # Servidor Entra-only y base serverless gratuita
│   │   ├── foundry.bicep                 # Proyecto de Foundry y despliegue del modelo
│   │   └── key-vault.bicep               # PAT de ghcr.io (solo si el paquete es privado)
│   ├── foundry/
│   │   └── asistente-iniciativas.md      # Instrucciones versionadas del agente
│   └── sql/
│       └── usuarios-y-permisos.sql       # Usuarios contenidos y roles de las identidades
├── src/
│   ├── Semillero.Domain/                 # Sin dependencias externas
│   │   ├── Common/                       # Entity, AggregateRoot, IDomainEvent
│   │   ├── Personas/                     # PersonaRef (ObjectId de Entra + nombre visible)
│   │   ├── Iniciativas/                  # Iniciativa, objetivos, entregables, fuentes,
│   │   │                                 # resultado, EstadoIniciativa, transiciones y eventos
│   │   └── Postulaciones/                # Postulacion, MiembroPostulacion,
│   │                                     # EstadoPostulacion, PostulacionRegistrada
│   ├── Semillero.Application/            # Depende solo de Domain
│   │   ├── Abstractions/                 # Puertos: ICurrentUser, IAsistenteIniciativas,
│   │   │                                 # IDirectorioPersonas, IIntegrationEventPublisher,
│   │   │                                 # repositorios y unidad de trabajo
│   │   ├── Autorizacion/                 # Rol Lider y verificación en cada caso de uso
│   │   ├── Iniciativas/                  # Registrar, editar, cambiar estado, panel e histórico
│   │   ├── Postulaciones/                # Postularse, aprobar con plazo, rechazar y
│   │   │                                 # PostulacionesOptions (MaximoMiembros)
│   │   ├── Asistente/                    # Conversación y validación del borrador
│   │   └── DependencyInjection.cs        # AddApplication()
│   ├── Semillero.Infrastructure/         # Implementa los puertos de Application
│   │   ├── Persistence/
│   │   │   ├── SemilleroDbContext.cs
│   │   │   ├── Configurations/           # IEntityTypeConfiguration por entidad (sección 3)
│   │   │   ├── Migrations/               # Migraciones de EF Core
│   │   │   └── Repositories/
│   │   ├── Outbox/                       # OutboxMessage, interceptor de SaveChanges,
│   │   │                                 # despachador y publicador no-op
│   │   ├── Asistente/                    # Agent Framework + AIProjectClient (Foundry)
│   │   ├── Directorio/                   # Búsqueda de personas con Microsoft Graph
│   │   └── DependencyInjection.cs        # AddInfrastructure(configuration)
│   └── Semillero.Web/                    # Blazor Web App, Interactive Server
│       ├── Components/
│       │   ├── App.razor                 # RadzenTheme y hoja del tema propio
│       │   ├── Routes.razor
│       │   ├── Layout/                   # MainLayout, navegación y UI de reconexión
│       │   ├── Pages/                    # Panel, histórico y páginas de error
│       │   ├── Iniciativas/              # Detalle lateral, formulario, EstadoIniciativaBadge
│       │   ├── Postulaciones/            # Diálogo de postulación, selector de personas, revisión
│       │   └── Asistente/                # Chat en streaming y borrador editable
│       ├── Identity/                     # CurrentUser (claims) y política EsLider
│       ├── wwwroot/
│       │   ├── css/semillero-theme.css   # Tokens del prototipo sobre variables de Radzen
│       │   └── fonts/                    # DM Sans y Manrope alojadas localmente
│       ├── appsettings.json              # Configuración sin secretos
│       ├── appsettings.Development.json
│       └── Program.cs                    # Raíz de composición, OIDC, sondas de salud
├── tests/
│   ├── Semillero.Domain.Tests/           # Invariantes y transiciones de estado
│   ├── Semillero.Application.Tests/      # Casos de uso con dobles de los puertos
│   └── Semillero.Architecture.Tests/     # Regla de dependencias entre capas (NetArchTest)
├── .dockerignore                         # Excluye secretos, .env y appsettings locales
├── .editorconfig
├── .gitignore
├── Directory.Build.props                 # Nullable, analizadores y TreatWarningsAsErrors
├── Directory.Packages.props              # Versiones centralizadas (Radzen.Blazor fijada)
├── Dockerfile                            # Multi-etapa: SDK → runtime ASP.NET
├── global.json                           # Versión del SDK de .NET 11
├── Semillero.slnx
├── prompts.md
└── README.md
```

**Propósito de las carpetas principales.**

| Carpeta | Propósito | Referencia |
|---|---|---|
| `src/Semillero.Domain` | Modelo del negocio: agregados `Iniciativa` y `Postulacion`, máquina de estados, invariantes y eventos de dominio. No referencia ningún otro proyecto ni librería de infraestructura. | ADR-0002, ADR-0007 |
| `src/Semillero.Application` | Casos de uso que autorizan, validan, invocan al dominio, persisten y registran eventos. Define los puertos que implementa Infrastructure. | ADR-0002, ADR-0003, ADR-0006 |
| `src/Semillero.Infrastructure` | Adaptadores: EF Core con Azure SQL, Outbox, agente de Foundry y Microsoft Graph. Es el único proyecto que conoce los SDK de Azure. | ADR-0005, ADR-0006, ADR-0007, ADR-0010 |
| `src/Semillero.Web` | Presentación con Blazor y Radzen, autenticación con Microsoft.Identity.Web y raíz de composición. Solo este proyecto referencia Radzen. | ADR-0001, ADR-0003, ADR-0009 |
| `tests/` | Pruebas unitarias de Domain y Application sin base de datos, red ni IA, y pruebas de arquitectura que fallan si se viola la regla de dependencias. | ADR-0002 |
| `infra/` | Infraestructura como código en Bicep, instrucciones versionadas del agente de Foundry y el script de permisos de SQL. | ADR-0005, ADR-0006, ADR-0010 |
| `.github/workflows/` | Integración continua, publicación de la imagen en ghcr.io por SHA, migraciones con la identidad de CI y despliegue con federación OIDC. | ADR-0008, ADR-0005 |
| `docs/adr/` | Registro de decisiones de arquitectura; cada cambio de decisión se registra con un ADR nuevo que reemplaza al anterior. | `copilot-instructions.md` |
| `docs/prd/` | Documento de requisitos del producto: problema, objetivos, usuarios, alcance del MVP, requisitos funcionales y no funcionales, métricas de éxito y fuera de alcance. Es la fuente de las historias de usuario de la sección 5. | — |
| `docs/guides/` | Manuales paso a paso para configurar, desplegar y operar los servicios que necesita la aplicación (ver tabla siguiente). | — |

**Guías operativas (`docs/guides/`).** Están numeradas en el orden en que se ejecutan para preparar un entorno nuevo.

| Guía | Contenido |
|---|---|
| `01-entorno-local.md` | Requisitos (.NET 11 SDK, Azure CLI, Docker), `az login` para `DefaultAzureCredential`, secretos de usuario, base de datos de desarrollo, migraciones y ejecución local. |
| `02-registro-aplicacion-entra-id.md` | App registration single tenant, URI de redirección, App Role `Lider` asignado al grupo de líderes, permiso delegado `User.ReadBasic.All` con consentimiento y credencial federada con la identidad administrada. |
| `03-azure-sql.md` | Servidor con autenticación solo Entra y TLS 1.2, base de datos con oferta gratuita y auto-pausa, usuarios contenidos de la identidad de runtime (`db_datareader`, `db_datawriter`) y de CI (`db_ddladmin`). |
| `04-foundry-agente.md` | Proyecto de Foundry, despliegue del modelo, creación del agente con sus instrucciones y búsqueda web, rol Foundry User y alertas de costo de tokens. |
| `05-container-apps.md` | Identidad administrada, entorno de Container Apps, ingress, revisión única, sticky sessions, `minReplicas: 0`, `maxReplicas: 1`, variables de entorno, sondas de salud y Log Analytics. |
| `06-github-actions-ghcr.md` | Federación OIDC entre GitHub y Azure, variables y secretos del repositorio, permisos del paquete en ghcr.io y ejecución del bundle de migraciones. |
| `07-rotacion-pat-ghcr.md` | Emisión, almacenamiento en Key Vault, rotación y alerta de expiración del PAT `read:packages` (solo si el paquete es privado). |
| `08-integracion-power-automate.md` | Contratos versionados de `IniciativaPasoAEnSeleccion` y `PostulacionRegistrada`, idempotencia y pasos para activar el publicador HTTP y los flujos. |
| `09-operacion-y-monitoreo.md` | Consulta de logs, consumo de vCore-s de SQL y tokens de Foundry, arranque en frío, verificación tras un despliegue y reversión al SHA anterior. |

Principios de la estructura:

- **Regla de dependencias verificable:** Web → Application → Domain, e Infrastructure → Application y Domain. `Semillero.Architecture.Tests` lo comprueba en cada ejecución de CI.
- **Sin secretos en el repositorio:** la aplicación usa identidad administrada y credenciales federadas. `appsettings.json` solo contiene identificadores públicos (tenant, client id, endpoints), y `.dockerignore` excluye la configuración local.
- **Configuración como código:** la infraestructura (`infra/`), las instrucciones del agente y los pipelines viven versionados junto al código. Las guías cubren los pasos que no se automatizan, como el consentimiento de administrador en Entra.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

```mermaid
flowchart LR
    DEV["Desarrollador"] -- "push / merge a main" --> GH["GitHub<br/>repositorio"]
    GH --> GHA["GitHub Actions<br/>build · test · escaneo"]
    GHA -- "docker push :sha<br/>GITHUB_TOKEN" --> GHCR[("GitHub Container Registry<br/>ghcr.io")]

    subgraph AZ["Suscripción de Azure"]
        subgraph CAE["Container Apps Environment · plan Consumption"]
            CA["Container App<br/>Semillero.Web<br/>min 0 · max 1 réplica<br/>sticky sessions"]
        end
        MI["Identidad administrada<br/>asignada por el usuario"]
        SQL[("Azure SQL Database<br/>serverless · auto-pausa<br/>solo autenticación Entra")]
        FDY["Proyecto de Microsoft Foundry<br/>agente + modelo"]
        KV["Key Vault<br/>PAT read:packages<br/>solo si el paquete es privado"]
        LOG["Log Analytics<br/>logs del entorno"]
    end

    subgraph ENTRA["Microsoft Entra ID"]
        REG["App registration<br/>App Role Lider · credencial federada"]
        GRP["Grupo de seguridad<br/>de líderes"]
    end

    GHA -- "OIDC federado<br/>az containerapp update" --> CA
    GHA -- "bundle de migraciones EF<br/>identidad de CI con db_ddladmin" --> SQL
    CA -- "pull de imagen" --> GHCR
    CA --- MI
    MI -- "db_datareader / db_datawriter" --> SQL
    MI -- "rol Foundry User" --> FDY
    MI -- "Key Vault Secrets User" --> KV
    MI -- "assertion federada" --> REG
    GRP -. "asignado al rol" .-> REG
    CA --> LOG
```

**Recursos principales.**

- **Azure Container Apps (Consumption):** ingress HTTP externo, `minReplicas: 0` para costo cero sin uso, `maxReplicas: 1`, revisión única y sticky sessions. Las llaves de Data Protection no se persisten: viven en el contenedor y, tras un reinicio, el usuario vuelve a iniciar sesión ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)). La concesión gratuita mensual es de 180 000 vCPU-s, 360 000 GiB-s y 2 millones de solicitudes. Las sondas de salud no consultan la base de datos, para no despertarla.
- **Identidad administrada asignada por el usuario:** la única identidad de la aplicación en tiempo de ejecución. Accede a SQL, Foundry y Key Vault, y respalda la credencial federada del App registration para Graph (`AZURE_CLIENT_ID`).
- **Azure SQL Database (oferta gratuita):** serverless con auto-pausa (100 000 vCore-s y 32 GB al mes).
- **Microsoft Foundry:** proyecto con el agente del asistente; es el único costo variable (tokens).
- **GitHub Container Registry:** imágenes etiquetadas por SHA del commit ([ADR-0008](docs/adr/adr-0008-registro-contenedores-github-container-registry.md)).

**Proceso de despliegue (GitHub Actions).**

1. **CI:** ante un push o pull request: `dotnet restore`, `dotnet build`, `dotnet test` (Domain y Application) y escaneo de secretos y vulnerabilidades.
2. **Imagen:** build del Dockerfile multi-etapa (SDK → runtime ASP.NET) y publicación en `ghcr.io/gonzalezsm/<imagen>:<sha>` con `GITHUB_TOKEN` (`packages: write`), más una etiqueta de conveniencia.
3. **Inicio de sesión en Azure:** federación OIDC de GitHub con Entra, sin secretos almacenados en GitHub.
4. **Migraciones:** se genera y ejecuta un *bundle* de migraciones de EF Core con una identidad de CI distinta que tiene `db_ddladmin`. La aplicación nunca ejecuta `Database.Migrate()` al arrancar.
5. **Despliegue:** `az containerapp update --image ghcr.io/gonzalezsm/<imagen>:<sha>` (o Bicep) crea una nueva revisión que reemplaza a la anterior. Siempre se referencia el SHA, nunca `latest`.
6. **Verificación:** se comprueban las sondas de salud y el inicio de sesión. Para revertir, basta volver a desplegar el SHA anterior.

> Nota operativa: tras un periodo sin uso, el primer acceso sufre arranque en frío (réplica del contenedor y reanudación de Azure SQL). Se acepta en el MVP a cambio del costo cercano a cero ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md), [ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)).

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

1. **Autenticación delegada en Microsoft Entra ID.** La aplicación no administra usuarios ni contraseñas. Solo entran cuentas del tenant de la organización (single tenant) y se heredan MFA y Acceso Condicional ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)).

2. **Autorización por rol de aplicación, aplicada en dos capas.** El rol `Lider` se asigna a un grupo de seguridad de Entra y llega en el claim `roles`; cualquier otro usuario autenticado es colaborador. La política se aplica en la UI y se revalida en Application, para que un componente mal protegido no exponga una operación de líder.

   ```csharp
   builder.Services.AddAuthorization(options =>
   {
       options.FallbackPolicy = options.DefaultPolicy; // todo requiere autenticación
       options.AddPolicy("EsLider", p => p.RequireRole("Lider"));
   });
   ```

3. **Cero secretos en tiempo de ejecución.** Una identidad administrada asignada por el usuario accede a Azure SQL, Foundry y Key Vault. Para Graph, el App registration usa una credencial federada respaldada por esa misma identidad, en lugar de un *client secret*.

   ```json
   "AzureAd": {
     "ClientCredentials": [
       { "SourceType": "SignedAssertionFromManagedIdentity",
         "ManagedIdentityClientId": "<client-id-identidad-administrada>" }
     ]
   }
   ```

4. **Base de datos aislada por identidad y mínimo privilegio** ([ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)):
   - Azure SQL solo con autenticación Entra (sin usuarios SQL) y TLS 1.2 como mínimo.
   - La identidad de la aplicación es un usuario contenido con `db_datareader` y `db_datawriter`, sin permisos DDL.
   - Las migraciones se ejecutan desde CI/CD con otra identidad (`db_ddladmin`).

   ```text
   Server=tcp:<servidor>.database.windows.net,1433;Database=semillero;
   Authentication=Active Directory Managed Identity;User Id=<client-id>;Encrypt=True;
   ```

5. **Mínimo privilegio en Microsoft Graph.** Para agregar personas a una postulación se usa el permiso delegado `User.ReadBasic.All`, que solo expone datos básicos del perfil. Solo se buscan miembros del tenant (`userType eq 'Member'`) y solo se persisten el ObjectId y el nombre visible. Los permisos de aplicación (app-only) se descartaron por ser excesivos.

6. **Protección del asistente de IA** ([ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md)):
   - Solo los líderes acceden al asistente.
   - Las instrucciones del agente indican tratar el contenido del usuario y de la web como datos, no como órdenes (mitigación de *prompt injection*).
   - La salida es un borrador estructurado y validado que siempre revisa una persona (*human in the loop*) antes de guardarse.
   - No se envían a Foundry claves ni datos sensibles, y se monitorea el consumo.

7. **Integraciones sin exposición de credenciales.** La URL del disparador HTTP de Power Automate se maneja como secreto. Los eventos del Outbox son idempotentes por identificador ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).

8. **Cadena de suministro y despliegue** ([ADR-0008](docs/adr/adr-0008-registro-contenedores-github-container-registry.md)):
   - GitHub Actions se autentica en Azure con federación OIDC, sin secretos almacenados.
   - Las imágenes son inmutables, etiquetadas por SHA y sin secretos embebidos, con escaneo de secretos y vulnerabilidades en CI.
   - Si el paquete de GHCR es privado, el PAT `read:packages` se guarda en Key Vault con rotación y alerta de expiración.

9. **Protección de datos de sesión.** Las cookies de autenticación se cifran con las llaves predeterminadas de ASP.NET Core Data Protection, que viven solo en el contenedor y nunca salen de él. Tras un reinicio se generan llaves nuevas y el usuario vuelve a iniciar sesión; se acepta este costo de experiencia a cambio de no gestionar un almacén de llaves ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)).

10. **Evolución de red.** En el MVP la base de datos usa un endpoint público protegido por identidad y firewall. Se prevé migrar a VNet y *private endpoint* cuando el uso lo justifique.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

En esta fase no se han implementado pruebas de ningún tipo.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.

Propuesta de modelo relacional para Azure SQL con EF Core ([ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)), derivada de las historias de usuario HU-01, HU-02 y HU-03 y de las funcionalidades de la sección 1.2.

```mermaid
erDiagram
    Iniciativa ||--|{ ObjetivoIniciativa : "define (1..n)"
    Iniciativa ||--|{ EntregableIniciativa : "espera (1..n)"
    Iniciativa ||--o{ FuenteConsulta : "cita (0..n)"
    Iniciativa ||--o{ Postulacion : "recibe (0..n)"
    Postulacion ||--|{ MiembroPostulacion : "incluye (1..N configurable)"
    Iniciativa ||--o| ResultadoIniciativa : "documenta (0..1)"
    Iniciativa ||--|{ CambioEstadoIniciativa : "registra (1..n)"

    Iniciativa {
        int Id PK "IDENTITY"
        nvarchar(12) Codigo UK "NOT NULL, SEM-NNN generado con SEQUENCE"
        nvarchar(150) Titulo "NOT NULL"
        nvarchar(max) Descripcion "NOT NULL"
        nvarchar(20) Estado "NOT NULL, CHECK Pendiente, EnSeleccion, EnCurso, Finalizada"
        uniqueidentifier AutorObjectId "NOT NULL, ObjectId de Entra del líder"
        nvarchar(256) AutorNombre "NOT NULL, nombre visible"
        datetime2 FechaRegistro "NOT NULL, UTC"
        datetime2 FechaActualizacion "NOT NULL, UTC, orden del panel"
        datetime2 FechaPublicacion "NULL, paso a En selección"
        datetime2 FechaAsignacion "NULL, paso a En curso"
        date FechaEstimadaEntrega "NULL, plazo; obligatorio desde En curso"
        datetime2 FechaFinalizacion "NULL, paso a Finalizada"
        rowversion RowVersion "NOT NULL, concurrencia optimista"
    }

    ObjetivoIniciativa {
        int Id PK "IDENTITY"
        int IniciativaId FK "NOT NULL, ON DELETE CASCADE"
        tinyint Orden "NOT NULL, UK con IniciativaId"
        nvarchar(500) Texto "NOT NULL"
    }

    EntregableIniciativa {
        int Id PK "IDENTITY"
        int IniciativaId FK "NOT NULL, ON DELETE CASCADE"
        tinyint Orden "NOT NULL, UK con IniciativaId"
        nvarchar(500) Descripcion "NOT NULL"
    }

    FuenteConsulta {
        int Id PK "IDENTITY"
        int IniciativaId FK "NOT NULL, ON DELETE CASCADE"
        tinyint Orden "NOT NULL, UK con IniciativaId"
        nvarchar(300) Titulo "NULL"
        nvarchar(2048) Url "NOT NULL, CHECK http o https"
    }

    Postulacion {
        int Id PK "IDENTITY"
        int IniciativaId FK "NOT NULL, IX con Estado"
        nvarchar(1000) Motivacion "NOT NULL"
        nvarchar(20) Estado "NOT NULL, CHECK PorRevisar, Aprobada, Rechazada"
        uniqueidentifier SolicitanteObjectId "NOT NULL, ObjectId de Entra"
        nvarchar(256) SolicitanteNombre "NOT NULL"
        datetime2 FechaPostulacion "NOT NULL, UTC"
        uniqueidentifier RevisadaPorObjectId "NULL, líder que aprueba o rechaza"
        datetime2 FechaRevision "NULL, UTC"
        nvarchar(500) ComentarioRevision "NULL"
        rowversion RowVersion "NOT NULL, concurrencia optimista"
    }

    MiembroPostulacion {
        int PostulacionId PK, FK "ON DELETE CASCADE"
        uniqueidentifier MiembroObjectId PK "ObjectId de Entra"
        nvarchar(256) NombreVisible "NOT NULL"
        bit EsSolicitante "NOT NULL, exactamente uno por postulación"
    }

    ResultadoIniciativa {
        int IniciativaId PK, FK "relación 1 a 0..1"
        nvarchar(max) Resumen "NOT NULL"
        nvarchar(max) RecomendacionAdopcion "NULL"
        nvarchar(2048) UrlEvidencias "NULL, repositorio o documento"
        uniqueidentifier RegistradoPorObjectId "NOT NULL"
        datetime2 FechaRegistro "NOT NULL, UTC"
    }

    CambioEstadoIniciativa {
        bigint Id PK "IDENTITY"
        int IniciativaId FK "NOT NULL"
        nvarchar(20) EstadoAnterior "NULL en el registro inicial"
        nvarchar(20) EstadoNuevo "NOT NULL"
        uniqueidentifier RealizadoPorObjectId "NOT NULL"
        nvarchar(256) RealizadoPorNombre "NOT NULL"
        datetime2 Fecha "NOT NULL, UTC"
    }

    OutboxMessage {
        uniqueidentifier Id PK "id del evento, idempotencia"
        nvarchar(200) Tipo "NOT NULL, p. ej. PostulacionRegistrada"
        int VersionContrato "NOT NULL"
        nvarchar(max) Payload "NOT NULL, JSON"
        datetime2 FechaCreacion "NOT NULL, UTC"
        datetime2 FechaProcesamiento "NULL, IX filtrado pendientes"
        int Intentos "NOT NULL, DEFAULT 0"
        nvarchar(2000) UltimoError "NULL"
    }
```

**Decisiones del modelo.**

- **Sin tabla de usuarios.** Las personas se identifican por su ObjectId de Entra y se guarda su nombre visible como dato de referencia; el rol `Lider` vive en el token, no en la base de datos ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)).
- **Contenido de la iniciativa normalizado.** Objetivos, entregables y fuentes son tablas hijas ordenadas, lo que permite validar "al menos un objetivo y un entregable" y la URL de cada fuente por separado (HU-01).
- **Asignación sin clave circular.** Las personas asignadas son los miembros de la postulación en estado `Aprobada`; un índice único filtrado sobre `Postulacion(IniciativaId) WHERE Estado = 'Aprobada'` garantiza una sola por iniciativa. El plazo (`FechaEstimadaEntrega`) se guarda en la iniciativa.
- **Sin concepto de equipo.** Una postulación es la lista de personas del directorio de Entra que se postulan juntas; no hay equipos que se creen o mantengan. Sus miembros se modelan en `MiembroPostulacion`, de 1 hasta el máximo configurable `Postulaciones:MaximoMiembros`, con el solicitante siempre incluido. Que sea individual o grupal se deriva del número de miembros, por lo que no se guarda una modalidad.
- **Reglas entre filas en el dominio.** Que una persona no figure en dos postulaciones `PorRevisar` de la misma iniciativa y que la iniciativa siga `EnSeleccion` al confirmar (HU-02) se validan en Domain/Application; el `RowVersion` de `Iniciativa`, que se actualiza al registrar cada postulación, detecta cambios concurrentes.
- **Trazabilidad e histórico.** `CambioEstadoIniciativa` registra quién movió cada iniciativa en el ciclo Pendiente → En selección → En curso → Finalizada, y `ResultadoIniciativa` alimenta el histórico consultable de iniciativas finalizadas.
- **Tabla técnica.** `OutboxMessage` guarda los eventos `IniciativaPasoAEnSeleccion` y `PostulacionRegistrada` en la misma transacción, sin claves foráneas para mantener contratos independientes del esquema ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).
- **Lo que no se persiste.** La conversación con el asistente de IA es efímera; solo se guarda la iniciativa final ([ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md)). Tampoco se guardan las llaves de Data Protection ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)).


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

Las entidades se describen tal como quedan en Azure SQL y en el diagrama de la sección 3.1. Convenciones comunes:

- **Fechas:** `datetime2` en UTC; `date` solo para el plazo, que no tiene hora.
- **Personas:** se identifican con el ObjectId de Entra (`uniqueidentifier`) más una copia del nombre visible, sin tabla de usuarios ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)).
- **Enumeraciones:** se guardan como texto (`nvarchar`) con restricción `CHECK` para que los datos sean legibles en consultas y en los eventos del Outbox.
- **Concurrencia:** `rowversion` como token de concurrencia optimista de EF Core en las entidades que editan varias personas.

| Entidad | Propósito | Historia |
|---|---|---|
| `Iniciativa` | Tema de investigación con su ciclo de vida y su plazo. Raíz del agregado. | HU-01, HU-03 |
| `ObjetivoIniciativa` | Objetivos ordenados de una iniciativa. | HU-01 |
| `EntregableIniciativa` | Entregables esperados, ordenados. | HU-01 |
| `FuenteConsulta` | Fuentes citadas por el asistente o el líder. | HU-01 |
| `Postulacion` | Solicitud de una o varias personas para participar juntas en una iniciativa. Raíz de su propio agregado. | HU-02 |
| `MiembroPostulacion` | Personas que integran una postulación. | HU-02 |
| `ResultadoIniciativa` | Resultados documentados al finalizar; alimenta el histórico. | 1.2 |
| `CambioEstadoIniciativa` | Bitácora de transiciones de estado. | HU-03, 1.2 |
| `OutboxMessage` | Eventos de integración pendientes de publicar. | ADR-0007 |

#### `Iniciativa`

Tema propuesto por un líder. Se crea en estado `Pendiente` y avanza en una sola dirección: `Pendiente` → `EnSeleccion` → `EnCurso` → `Finalizada`.

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `int` | No | PK | `IDENTITY`. |
| `Codigo` | `nvarchar(12)` | No | UK | Código legible `SEM-NNN`, generado con la secuencia `SeqCodigoIniciativa` y rellenado con ceros a tres dígitos. Inmutable. |
| `Titulo` | `nvarchar(150)` | No | | Máximo 150 caracteres (HU-01). |
| `Descripcion` | `nvarchar(max)` | No | | Texto del borrador revisado por el líder. |
| `Estado` | `nvarchar(20)` | No | | `CHECK (Estado IN ('Pendiente','EnSeleccion','EnCurso','Finalizada'))`. `DEFAULT 'Pendiente'`. |
| `AutorObjectId` | `uniqueidentifier` | No | | ObjectId de Entra del líder que la registró. |
| `AutorNombre` | `nvarchar(256)` | No | | Nombre visible del autor al registrar. |
| `FechaRegistro` | `datetime2` | No | | Momento del registro. |
| `FechaActualizacion` | `datetime2` | No | | Última modificación de la iniciativa o de sus postulaciones; ordena el panel (HU-03). |
| `FechaPublicacion` | `datetime2` | Sí | | Momento del paso a `EnSeleccion`. |
| `FechaAsignacion` | `datetime2` | Sí | | Momento del paso a `EnCurso`. |
| `FechaEstimadaEntrega` | `date` | Sí | | Plazo fijado por el líder al asignar. |
| `FechaFinalizacion` | `datetime2` | Sí | | Momento del paso a `Finalizada`. |
| `RowVersion` | `rowversion` | No | | Concurrencia optimista. Se actualiza también al registrar una postulación para serializar las validaciones de HU-02. |

Restricciones adicionales:

- `CHECK` de coherencia entre estado y fechas: `FechaPublicacion` es obligatoria desde `EnSeleccion`; `FechaAsignacion` y `FechaEstimadaEntrega`, desde `EnCurso`; `FechaFinalizacion`, solo en `Finalizada`.
- Índice `IX_Iniciativa_Estado_FechaActualizacion (Estado, FechaActualizacion DESC)` para el panel por estado y sus contadores.
- No se eliminan físicamente: el ciclo de vida y el histórico dependen de ellas.

#### `ObjetivoIniciativa`

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `int` | No | PK | `IDENTITY`. |
| `IniciativaId` | `int` | No | FK | → `Iniciativa.Id`, `ON DELETE CASCADE`. |
| `Orden` | `tinyint` | No | UK compuesta | Posición en la lista; `UNIQUE (IniciativaId, Orden)`. |
| `Texto` | `nvarchar(500)` | No | | Enunciado del objetivo. |

Relación: `Iniciativa` 1 — 1..n `ObjetivoIniciativa`. El mínimo de uno se valida en Domain al registrar o editar (HU-01).

#### `EntregableIniciativa`

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `int` | No | PK | `IDENTITY`. |
| `IniciativaId` | `int` | No | FK | → `Iniciativa.Id`, `ON DELETE CASCADE`. |
| `Orden` | `tinyint` | No | UK compuesta | `UNIQUE (IniciativaId, Orden)`. |
| `Descripcion` | `nvarchar(500)` | No | | Resultado tangible esperado. |

Relación: `Iniciativa` 1 — 1..n `EntregableIniciativa`. El mínimo de uno se valida en Domain (HU-01).

#### `FuenteConsulta`

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `int` | No | PK | `IDENTITY`. |
| `IniciativaId` | `int` | No | FK | → `Iniciativa.Id`, `ON DELETE CASCADE`. |
| `Orden` | `tinyint` | No | UK compuesta | `UNIQUE (IniciativaId, Orden)`. |
| `Titulo` | `nvarchar(300)` | Sí | | Nombre descriptivo de la fuente. |
| `Url` | `nvarchar(2048)` | No | | `CHECK (Url LIKE 'http://%' OR Url LIKE 'https://%')`; Application valida además que sea una URI absoluta bien formada. |

Relación: `Iniciativa` 1 — 0..n `FuenteConsulta`.

#### `Postulacion`

Solicitud para participar en una iniciativa `EnSeleccion`. Se crea en `PorRevisar` y un líder la cambia a `Aprobada` o `Rechazada`; ambos estados son finales.

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `int` | No | PK | `IDENTITY`. |
| `IniciativaId` | `int` | No | FK | → `Iniciativa.Id`, `ON DELETE NO ACTION`. |
| `Motivacion` | `nvarchar(1000)` | No | | Máximo 1 000 caracteres (HU-02). |
| `Estado` | `nvarchar(20)` | No | | `CHECK (Estado IN ('PorRevisar','Aprobada','Rechazada'))`. `DEFAULT 'PorRevisar'`. |
| `SolicitanteObjectId` | `uniqueidentifier` | No | | ObjectId de Entra de quien postula. |
| `SolicitanteNombre` | `nvarchar(256)` | No | | Nombre visible de quien postula. |
| `FechaPostulacion` | `datetime2` | No | | Momento del registro. |
| `RevisadaPorObjectId` | `uniqueidentifier` | Sí | | Líder que aprobó o rechazó. |
| `FechaRevision` | `datetime2` | Sí | | Momento de la revisión. |
| `ComentarioRevision` | `nvarchar(500)` | Sí | | Comentario opcional del líder. |
| `RowVersion` | `rowversion` | No | | Concurrencia optimista entre líderes. |

Restricciones adicionales:

- `CHECK` de revisión: `RevisadaPorObjectId` y `FechaRevision` son nulos si y solo si `Estado = 'PorRevisar'`.
- Índice `IX_Postulacion_IniciativaId_Estado (IniciativaId, Estado)` para contar postulaciones en el panel y listarlas en la revisión.
- Índice único filtrado `UX_Postulacion_Aprobada (IniciativaId) WHERE Estado = 'Aprobada'`: como máximo una postulación aprobada por iniciativa. Esa postulación identifica a las personas asignadas.

Relación: `Iniciativa` 1 — 0..n `Postulacion`.

#### `MiembroPostulacion`

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `PostulacionId` | `int` | No | PK, FK | → `Postulacion.Id`, `ON DELETE CASCADE`. |
| `MiembroObjectId` | `uniqueidentifier` | No | PK | ObjectId de Entra del miembro; la PK compuesta impide repetir a una persona en la misma postulación. |
| `NombreVisible` | `nvarchar(256)` | No | | Obtenido de Microsoft Graph al seleccionar a la persona. |
| `EsSolicitante` | `bit` | No | | `1` solo para quien postula. |

Restricciones adicionales:

- Índice único filtrado `UX_MiembroPostulacion_Solicitante (PostulacionId) WHERE EsSolicitante = 1`: como máximo un solicitante por postulación; Domain garantiza que exista exactamente uno.
- Índice `IX_MiembroPostulacion_MiembroObjectId (MiembroObjectId)` para validar que la persona no figure en otra postulación `PorRevisar` de la misma iniciativa.

Relación: `Postulacion` 1 — 1..N `MiembroPostulacion`, donde N es el máximo configurable `Postulaciones:MaximoMiembros` (3 por defecto). Al ser un parámetro de la aplicación, el límite se valida en Domain y no con una restricción de la base de datos.

#### `ResultadoIniciativa`

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `IniciativaId` | `int` | No | PK, FK | → `Iniciativa.Id`, `ON DELETE NO ACTION`. La PK compartida asegura un único resultado por iniciativa. |
| `Resumen` | `nvarchar(max)` | No | | Hallazgos y conclusiones. |
| `RecomendacionAdopcion` | `nvarchar(max)` | Sí | | Orientación para equipos que valoren adoptar el resultado. |
| `UrlEvidencias` | `nvarchar(2048)` | Sí | | Repositorio o documento con las evidencias; mismo `CHECK` http o https que `FuenteConsulta.Url`. |
| `RegistradoPorObjectId` | `uniqueidentifier` | No | | Líder que documentó el resultado. |
| `FechaRegistro` | `datetime2` | No | | Momento del registro. |

Relación: `Iniciativa` 1 — 0..1 `ResultadoIniciativa`. Solo se registra al pasar la iniciativa a `Finalizada`.

#### `CambioEstadoIniciativa`

Bitácora de solo inserción; no se actualiza ni se elimina.

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `bigint` | No | PK | `IDENTITY`. |
| `IniciativaId` | `int` | No | FK | → `Iniciativa.Id`, `ON DELETE NO ACTION`. |
| `EstadoAnterior` | `nvarchar(20)` | Sí | | Nulo en el registro inicial (creación en `Pendiente`); mismo `CHECK` de valores que `Iniciativa.Estado`. |
| `EstadoNuevo` | `nvarchar(20)` | No | | Mismo `CHECK` de valores que `Iniciativa.Estado`. |
| `RealizadoPorObjectId` | `uniqueidentifier` | No | | Líder que hizo el cambio. |
| `RealizadoPorNombre` | `nvarchar(256)` | No | | Nombre visible del líder. |
| `Fecha` | `datetime2` | No | | Momento del cambio. |

Restricción adicional: índice `IX_CambioEstadoIniciativa_IniciativaId_Fecha (IniciativaId, Fecha)` para mostrar la línea de tiempo de cada iniciativa.

Relación: `Iniciativa` 1 — 1..n `CambioEstadoIniciativa`.

#### `OutboxMessage`

Tabla técnica sin claves foráneas. Se escribe en la misma transacción que el cambio de negocio y la lee el publicador en segundo plano ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).

| Atributo | Tipo | Nulo | Clave | Descripción y restricciones |
|---|---|---|---|---|
| `Id` | `uniqueidentifier` | No | PK | Identificador del evento; los consumidores lo usan para la idempotencia. |
| `Tipo` | `nvarchar(200)` | No | | `IniciativaPasoAEnSeleccion` o `PostulacionRegistrada`. |
| `VersionContrato` | `int` | No | | Versión del contrato del evento. |
| `Payload` | `nvarchar(max)` | No | | JSON del evento; `CHECK (ISJSON(Payload) = 1)`. |
| `FechaCreacion` | `datetime2` | No | | Momento en que ocurrió el evento. |
| `FechaProcesamiento` | `datetime2` | Sí | | Nulo mientras está pendiente de publicar. |
| `Intentos` | `int` | No | | `DEFAULT 0`; número de intentos de publicación. |
| `UltimoError` | `nvarchar(2000)` | Sí | | Último error de publicación, para diagnóstico. |

Restricción adicional: índice filtrado `IX_OutboxMessage_Pendientes (FechaCreacion) WHERE FechaProcesamiento IS NULL`, para que el publicador lea los pendientes en orden sin recorrer el histórico.

#### Reglas que se validan fuera de la base de datos

Algunas reglas abarcan varias filas o agregados y no se pueden expresar con restricciones declarativas sin triggers. Se validan en Domain y Application, dentro de la transacción del caso de uso:

| Regla | Origen | Mecanismo |
|---|---|---|
| Al menos un objetivo y un entregable por iniciativa. | HU-01 | Invariante del agregado `Iniciativa`. |
| Transiciones de estado válidas y solo hacia adelante. | HU-03, 1.2 | Métodos del agregado `Iniciativa`; cada transición agrega un `CambioEstadoIniciativa`. |
| Solo se postula a iniciativas `EnSeleccion`. | HU-02 | Caso de uso de postulación con el `RowVersion` de la iniciativa. |
| Una persona no figura en dos postulaciones `PorRevisar` de la misma iniciativa. | HU-02 | Consulta sobre `MiembroPostulacion` y `Postulacion`, serializada con el `RowVersion` de la iniciativa. |
| Entre 1 y `Postulaciones:MaximoMiembros` miembros, sin repetir personas y con el solicitante incluido como único `EsSolicitante`. | HU-02 | Invariante del agregado `Postulacion`; Application le pasa el máximo leído de la configuración. |
| Aprobar una postulación pasa la iniciativa a `EnCurso` y exige `FechaEstimadaEntrega`. Se propone rechazar en la misma operación las demás postulaciones `PorRevisar`. | 1.2 | Caso de uso de asignación en una sola transacción. |
| Solo el rol `Lider` registra, edita, cambia estados y revisa postulaciones. | ADR-0003 | Autorización en Application, no en la base de datos. |

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

No aplica para este proyecto

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Reglas transversales.** Todas las historias requieren una sesión iniciada con Microsoft Entra ID; un usuario no autenticado es redirigido al inicio de sesión. El rol `Lider` se obtiene del claim `roles` y la autorización se valida tanto en la interfaz como en la capa Application ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)). Ciclo de vida de una iniciativa:

```mermaid
stateDiagram-v2
    [*] --> Pendiente: Líder registra
    Pendiente --> EnSeleccion: Líder abre convocatoria
    EnSeleccion --> EnCurso: Líder aprueba y asigna
    EnCurso --> Finalizada: Líder registra resultados
    Finalizada --> [*]
    state "En selección" as EnSeleccion
    state "En curso" as EnCurso
```

**Historia de Usuario 1**

**HU-01 · Registrar una iniciativa asistida por IA** · Prioridad: Must · Rol: Líder

> **Como** líder del semillero,
> **quiero** describir una idea en un chat y que la IA me proponga un borrador bien redactado y fundamentado,
> **para** registrar iniciativas claras y acotadas en menos tiempo.

*Reglas de negocio*

- Solo los usuarios con el rol `Lider` pueden registrar iniciativas.
- El borrador contiene: **título**, **descripción**, **objetivos**, **entregables esperados** y **fuentes de consulta**.
- Son obligatorios el título (máx. 150 caracteres), la descripción, al menos un objetivo y al menos un entregable. Las fuentes son opcionales, pero cada una debe ser una URL válida `http` o `https`.
- La IA propone y la persona decide: nada se guarda sin la confirmación explícita del líder, que puede editar cualquier campo del borrador.
- Toda iniciativa nueva se guarda en estado **Pendiente**, con un código único legible (p. ej. `SEM-012`), el líder como autor y la fecha de registro. No se publica: solo la ven los líderes.
- La conversación con el asistente es efímera; solo se persiste la iniciativa final ([ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md)).

*Criterios de aceptación*

```gherkin
Escenario: Inicio de la conversación con el asistente
  Dado que soy un usuario autenticado con el rol "Lider"
  Cuando selecciono "Nueva iniciativa"
  Entonces se abre el asistente con el chat a la izquierda y el borrador vacío a la derecha
  Y la IA me saluda y me invita a describir mi idea y, si los tengo, los entregables esperados y enlaces de referencia

Escenario: La IA precisa una idea amplia o ambigua
  Dado que inicié el asistente
  Cuando describo una idea demasiado amplia, por ejemplo "investigar inteligencia artificial"
  Entonces la IA responde con preguntas para acotar el alcance, el público objetivo o los resultados esperados
  Y no genera el borrador hasta contar con información suficiente

Escenario: Generación del borrador
  Dado que la IA cuenta con información suficiente sobre la idea
  Cuando termina de investigar el tema
  Entonces muestra su respuesta de forma progresiva (streaming)
  Y completa el borrador con título, descripción, objetivos, entregables y fuentes de consulta con enlaces
  Y todos los campos del borrador quedan editables

Escenario: Ajuste del borrador mediante el chat
  Dado que existe un borrador generado
  Cuando pido a la IA un cambio, por ejemplo "agrega un entregable de prueba de concepto"
  Entonces la IA actualiza el borrador conservando las ediciones que hice manualmente en los demás campos

Escenario: Guardado de la versión final
  Dado que revisé el borrador y los campos obligatorios son válidos
  Cuando selecciono "Guardar iniciativa"
  Entonces la iniciativa se registra en estado "Pendiente" con un código único, mi usuario como autor y la fecha actual
  Y veo un mensaje de confirmación y el detalle de la nueva iniciativa
  Y la iniciativa no es visible para los colaboradores

Escenario: Validación de campos obligatorios
  Dado que el borrador no tiene título o no tiene al menos un objetivo y un entregable
  Cuando selecciono "Guardar iniciativa"
  Entonces la iniciativa no se guarda
  Y se señalan los campos incompletos con un mensaje que indica cómo corregirlos

Escenario: Fuente de consulta con formato inválido
  Dado que una fuente de consulta no es una URL http o https válida
  Cuando intento guardar la iniciativa
  Entonces la iniciativa no se guarda y se indica cuál fuente debe corregirse

Escenario: Registro manual sin asistente
  Dado que estoy en el asistente
  Cuando selecciono "Prefiero redactarla manualmente"
  Entonces se muestra el formulario vacío con las mismas validaciones y puedo guardar la iniciativa sin usar la IA

Escenario: Asistente no disponible
  Dado que el agente de IA no responde o devuelve un error
  Cuando envío un mensaje en el chat
  Entonces veo un aviso de que el asistente no está disponible
  Y conservo el contenido del borrador y puedo continuar de forma manual

Escenario: Cancelación con cambios sin guardar
  Dado que el borrador tiene contenido sin guardar
  Cuando selecciono "Cancelar" o cierro el asistente
  Entonces se me pide confirmar que deseo descartar los cambios

Escenario: Un colaborador intenta registrar una iniciativa
  Dado que soy un usuario autenticado sin el rol "Lider"
  Cuando visito el panel
  Entonces no veo la opción "Nueva iniciativa"
  Y si accedo directamente a la ruta de registro recibo un mensaje de acceso denegado
```

**Historia de Usuario 2**

**HU-02 · Postular a uno o más miembros a una iniciativa** · Prioridad: Must · Rol: Colaborador (cualquier persona autenticada)

> **Como** colaborador de la organización,
> **quiero** postularme a una iniciativa por mi cuenta o junto con otras personas de la organización,
> **para** participar en temas de investigación que me interesan.

*Reglas de negocio*

- Solo se aceptan postulaciones a iniciativas en estado **En selección**.
- No existe el concepto de equipo como entidad que se crea o mantiene: una postulación es simplemente la lista de personas que se postulan juntas.
- La persona que postula se incluye automáticamente como primer miembro y no puede quitarse.
- Opcionalmente agrega a otras personas, una por una, con un buscador sobre el directorio de Entra ID mediante Microsoft Graph (permiso delegado `User.ReadBasic.All`). Solo aparecen cuentas miembro del tenant, no invitados. De cada miembro se guardan únicamente su ObjectId y su nombre visible ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)).
- El número de miembros va de 1 hasta un máximo configurable de la aplicación (`Postulaciones:MaximoMiembros`, 3 por defecto). Con un solo miembro la postulación es individual; con más, es grupal. No hay que elegir una modalidad.
- La motivación es obligatoria (máx. 1 000 caracteres).
- Una persona no puede figurar en más de una postulación **Por revisar** de la misma iniciativa, ni como solicitante ni como miembro agregado.
- La postulación se crea en estado **Por revisar**, con fecha y solicitante. Su registro genera el evento `PostulacionRegistrada` en el Outbox, en la misma transacción. Con ese evento, un flujo de Power Automate futuro notificará a los líderes y enviará la confirmación a los miembros ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).

*Criterios de aceptación*

```gherkin
Escenario: Postulación individual
  Dado que soy un usuario autenticado
  Y consulto el detalle de una iniciativa en estado "En selección"
  Cuando selecciono "Quiero participar", escribo mi motivación sin agregar a otras personas y confirmo
  Entonces se registra una postulación "Por revisar" con mi usuario como único miembro
  Y veo un mensaje de confirmación
  Y el contador de postulaciones de la iniciativa aumenta en uno

Escenario: Postulación con otras personas
  Dado que estoy postulando a una iniciativa en estado "En selección"
  Y figuro automáticamente como primer miembro
  Cuando busco y agrego a una o más personas, escribo la motivación y confirmo
  Entonces se registra una postulación "Por revisar" cuyos miembros somos yo y las personas seleccionadas
  Y se guarda el ObjectId y el nombre visible de cada miembro

Escenario: Búsqueda de personas en el directorio
  Dado que estoy agregando miembros a una postulación
  Cuando escribo al menos 2 caracteres del nombre o el correo de una persona
  Entonces veo sugerencias con el nombre y el correo de personas miembro de la organización
  Y no aparecen cuentas de invitados ni personas que ya agregué

Escenario: Quitar a una persona agregada
  Dado que agregué a una persona a la postulación
  Cuando la quito antes de confirmar
  Entonces deja de figurar como miembro
  Y yo sigo figurando como miembro sin opción de quitarme

Escenario: Límite de miembros
  Dado que el máximo configurado es N miembros
  Y la postulación ya tiene N miembros, incluido yo
  Cuando intento agregar a otra persona
  Entonces el buscador queda deshabilitado y se indica que el máximo es de N miembros

Escenario: Motivación faltante
  Dado que no escribí la motivación
  Cuando intento confirmar la postulación
  Entonces la postulación no se registra y se señala el campo obligatorio

Escenario: Persona con una postulación activa en la misma iniciativa
  Dado que una persona ya figura en una postulación "Por revisar" de esta iniciativa
  Cuando intento confirmar una postulación que la incluye
  Entonces la postulación no se registra
  Y se indica qué persona ya está postulada

Escenario: Iniciativa que no acepta postulaciones
  Dado que la iniciativa está en estado "En curso" o "Finalizada"
  Cuando consulto su detalle
  Entonces no veo la opción "Quiero participar"

Escenario: La iniciativa cambia de estado mientras postulo
  Dado que abrí el formulario de postulación de una iniciativa "En selección"
  Y un líder la asignó antes de que yo confirmara
  Cuando confirmo la postulación
  Entonces la postulación no se registra
  Y se me informa que la iniciativa ya no acepta postulaciones

Escenario: Directorio no disponible
  Dado que Microsoft Graph no responde
  Cuando busco personas para agregar a la postulación
  Entonces veo un aviso de que la búsqueda no está disponible por el momento
  Y puedo reintentar o confirmar la postulación solo conmigo

Escenario: Registro del evento de integración
  Dado que una postulación se registró correctamente
  Entonces existe en el Outbox un evento "PostulacionRegistrada" con identificador único, la iniciativa y los miembros
  Y fue guardado en la misma transacción que la postulación
```

**Historia de Usuario 3**

**HU-03 · Visualizar las iniciativas por estado** · Prioridad: Must · Rol: Colaborador y Líder

> **Como** persona de la organización,
> **quiero** ver en un panel las iniciativas agrupadas por estado,
> **para** descubrir convocatorias abiertas, seguir las iniciativas en curso y consultar los resultados de las finalizadas.

*Reglas de negocio*

- Visibilidad por rol:
  - **Colaboradores:** ven las iniciativas **En selección**, **En curso** y **Finalizada**.
  - **Líderes:** ven además las **Pendiente**.
- Cada estado muestra un contador y se identifica con una etiqueta de color: Pendiente en ocre, En selección en lavanda, En curso en azul y Finalizada en verde ([ADR-0009](docs/adr/adr-0009-libreria-componentes-ui-radzen-blazor.md)).
- Datos de cada tarjeta:
  - Siempre: código, título, resumen de la descripción y estado.
  - **En selección:** número de postulaciones.
  - **En curso:** personas asignadas (miembros de la postulación aprobada) y fecha estimada de entrega.
  - **Finalizada:** fecha de finalización y acceso a los resultados.
- El detalle de las postulaciones (miembros y motivación) solo lo ven los líderes; los colaboradores ven únicamente cuántas hay.
- El orden predeterminado es por fecha de actualización, de la más reciente a la más antigua.

*Criterios de aceptación*

```gherkin
Escenario: Panel para un colaborador
  Dado que soy un usuario autenticado sin el rol "Lider"
  Cuando ingreso al panel de iniciativas
  Entonces veo contadores e iniciativas de los estados "En selección", "En curso" y "Finalizada"
  Y no veo iniciativas en estado "Pendiente"

Escenario: Panel para un líder
  Dado que soy un usuario autenticado con el rol "Lider"
  Cuando ingreso al panel de iniciativas
  Entonces veo contadores e iniciativas de los cuatro estados, incluido "Pendiente"

Escenario: Filtrar por estado
  Dado que estoy en el panel
  Cuando selecciono el contador o la pestaña de un estado
  Entonces solo se muestran las iniciativas de ese estado
  Y el filtro activo queda resaltado

Escenario: Buscar iniciativas
  Dado que estoy en el panel
  Cuando escribo un texto en el buscador
  Entonces se muestran las iniciativas cuyo código, título o descripción contienen ese texto, respetando el filtro de estado activo

Escenario: Información de cada tarjeta según su estado
  Dado que el panel muestra iniciativas
  Entonces cada tarjeta muestra código, título, resumen y la etiqueta de color de su estado
  Y las "En selección" muestran el número de postulaciones
  Y las "En curso" muestran las personas asignadas y la fecha estimada de entrega
  Y las "Finalizada" muestran la fecha de finalización y el acceso a sus resultados

Escenario: Consultar el detalle de una iniciativa
  Dado que estoy en el panel
  Cuando selecciono una iniciativa
  Entonces se abre un panel lateral con su descripción, objetivos, entregables y fuentes de consulta
  Y si está "En selección" veo la opción "Quiero participar"
  Y si está "Finalizada" veo sus resultados para valorar su adopción

Escenario: Privacidad de las postulaciones
  Dado que soy un colaborador y consulto una iniciativa "En selección"
  Cuando reviso su detalle
  Entonces veo el número de postulaciones pero no sus miembros ni su motivación

Escenario: Sin resultados
  Dado que ninguna iniciativa coincide con el filtro o la búsqueda
  Cuando se actualiza el panel
  Entonces veo un mensaje de estado vacío con la opción de limpiar los filtros

Escenario: Acceso sin sesión
  Dado que no he iniciado sesión
  Cuando accedo a la URL del panel
  Entonces soy redirigido al inicio de sesión de Microsoft Entra ID
  Y tras autenticarme regreso al panel
```

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

Los siguientes tickets son propuestas para desglosar la HU-01 en futuras sub-issues; todavía no son issues de GitHub. La solución y las rutas de código indicadas en la sección 2.3 son propuestas, no una implementación existente.

### Ticket 1 · Base de datos: persistir iniciativas y su contenido

**Historia:** HU-01 · **Capa:** Infrastructure / Azure SQL · **Prioridad:** Must.

**Objetivo.** Crear el esquema y el mapeo de EF Core necesarios para guardar la versión final de una iniciativa, sus listas ordenadas y el registro inicial de su estado.

**Alcance técnico**

- Crear una migración EF Core para `Iniciativa`, `ObjetivoIniciativa`, `EntregableIniciativa`, `FuenteConsulta` y `CambioEstadoIniciativa`, conforme a las secciones 3.1 y 3.2: tipos, nulabilidad, claves, restricciones, índices, relaciones y eliminación en cascada de las tablas de contenido.
- Crear la secuencia `SeqCodigoIniciativa` y garantizar que `Codigo` sea único, inmutable y tenga el formato `SEM-NNN`, con al menos tres dígitos. Los códigos deben ser únicos ante registros concurrentes; no se exige que sean consecutivos.
- Mapear el estado inicial `Pendiente`, las fechas UTC, el ObjectId y nombre del autor, y `RowVersion` como token de concurrencia. Registrar el cambio inicial con estado anterior nulo y estado nuevo `Pendiente`.
- Guardar la iniciativa, sus objetivos, entregables, fuentes y cambio de estado inicial en una misma transacción. Las fuentes son opcionales; el mínimo de un objetivo y un entregable es una invariante de Domain, no una restricción entre filas de SQL.
- Implementar el adaptador de persistencia en Infrastructure para el contrato acordado con el Ticket 2. No guardar mensajes del chat ni borradores sin confirmar. El alta en `Pendiente` no genera los eventos de integración reservados para el paso a `EnSeleccion` y el registro de postulaciones.
- Configurar Azure SQL y EF Core según el ADR-0005: autenticación Entra con identidad administrada en producción, credenciales de desarrollador en local y reintentos ante fallos transitorios. La migración se ejecuta por CI/CD con identidad DDL separada, nunca al arrancar la aplicación.

**Criterios de aceptación**

- [ ] La migración se aplica en una base de pruebas y crea el esquema, la secuencia y las restricciones descritas en el modelo; se puede revertir en ese entorno.
- [ ] Al guardar una iniciativa válida se recuperan todos sus campos, el orden de objetivos, entregables y fuentes, y un único cambio inicial a `Pendiente`.
- [ ] Registros concurrentes obtienen códigos distintos; la base rechaza códigos duplicados, órdenes duplicados dentro de una misma lista y fuentes con un prefijo distinto de `http://` o `https://`.
- [ ] Si falla la escritura de una parte del agregado, no queda persistida una iniciativa parcial ni su cambio inicial. Las fuentes vacías se admiten.
- [ ] No se almacenan la conversación ni datos de identidad distintos del ObjectId y nombre visible del autor; no se necesitan permisos DDL para la identidad de ejecución.

**Verificación.** Pruebas de integración contra SQL Server/Azure SQL de pruebas para migración, restricciones, concurrencia, lectura y rollback transaccional. Verificar la validación completa de URL y las invariantes entre filas en el Ticket 2.

**Dependencias y referencias.** Acordar con el Ticket 2 el modelo de dominio y el puerto de persistencia; ambos pueden avanzar en paralelo, pero la integración requiere los dos. [Modelo de datos](#3-modelo-de-datos), [ADR-0002](docs/adr/adr-0002-arquitectura-en-capas.md), [ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md), [ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md) y [ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md).

### Ticket 2 · Backend: registrar la iniciativa y conectar el asistente

**Historia:** HU-01 · **Capas:** Domain, Application e Infrastructure · **Prioridad:** Must.

**Objetivo.** Implementar el caso de uso de registro y el puerto del asistente para que un líder pueda generar, revisar y confirmar una iniciativa o redactarla manualmente.

**Alcance técnico**

- En Domain, modelar `Iniciativa` y sus invariantes: título y descripción obligatorios, título de hasta 150 caracteres, al menos un objetivo y un entregable, y estado inicial `Pendiente`. Respetar también los límites de los campos del modelo de datos.
- En Application, definir los DTO y puertos de persistencia, usuario actual y asistente. Autorizar el rol `Lider` antes de iniciar o utilizar el asistente y antes de registrar; obtener el autor del usuario autenticado, no de campos enviados por la interfaz.
- Validar las fuentes opcionales como URI absolutas bien formadas con esquema `http` o `https`. Registrar únicamente tras la confirmación explícita de la persona, tanto para borradores generados como manuales. Devolver código y datos necesarios para mostrar el detalle, o errores de validación asociados a los campos; no publicar la iniciativa ni hacerla accesible a colaboradores mientras esté pendiente.
- Definir `IAsistenteIniciativas` para iniciar una conversación, enviar mensajes con respuesta en streaming y obtener el borrador estructurado. Coordinar con el Ticket 3 un contrato que incluya el borrador editado vigente y los campos modificados por el asistente, para no sobrescribir ediciones manuales en otros campos.
- En Infrastructure, implementar el puerto con Microsoft Agent Framework y `AIProjectClient` contra el agente de Foundry, usando identidad administrada y sin claves de API. Versionar las instrucciones del agente: saludo, preguntas de precisión, investigación, generación del borrador y tratamiento de contenido externo como datos no confiables.
- Validar la salida estructurada antes de entregarla a la interfaz; informar errores o indisponibilidad sin guardar ni perder el borrador. Mantener la conversación efímera y no enviar datos sensibles ni secretos a Foundry.

**Criterios de aceptación**

- [ ] Un líder puede iniciar el asistente, recibir respuestas progresivas y obtener un borrador estructurado con título, descripción, objetivos, entregables y fuentes; ante una idea ambigua el agente solicita precisión antes de generarlo.
- [ ] Un colaborador no puede invocar el asistente ni registrar una iniciativa, incluso llamando directamente a Application.
- [ ] Una confirmación válida, asistida o manual, crea una iniciativa `Pendiente` con código único, autor autenticado y fecha UTC; no crea una convocatoria ni permite que un colaborador consulte la iniciativa pendiente.
- [ ] Un título vacío o de más de 150 caracteres, una descripción vacía, la ausencia de objetivos o entregables, o una URL inválida impiden guardar y producen errores identificables por campo. Una lista de fuentes vacía es válida.
- [ ] Una salida del agente mal formada o un fallo de Foundry se comunica como error y permite continuar manualmente; ninguna respuesta del agente se persiste automáticamente.
- [ ] Una solicitud de cambio al asistente conserva las ediciones manuales de los campos que no forman parte del cambio solicitado.

**Verificación.** Pruebas unitarias de Domain y Application con dobles del usuario, repositorio y asistente para autorización, validaciones, guardado manual y asistido, errores y conservación de cambios; prueba de integración con el adaptador de persistencia del Ticket 1 y, en un entorno configurado, comprobación del streaming y de la salida estructurada de Foundry.

**Dependencias y referencias.** Acordar contratos con los Tickets 1 y 3; la prueba de extremo a extremo requiere los tres. [HU-01](#5-historias-de-usuario), [ADR-0002](docs/adr/adr-0002-arquitectura-en-capas.md), [ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md) y [ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md).

### Ticket 3 · Frontend: chat y formulario de registro de iniciativas

**Historia:** HU-01 · **Capa:** Web · **Prioridad:** Must.

**Objetivo.** Construir la experiencia para que el líder converse con el asistente, revise o redacte la propuesta y decida si la guarda.

**Alcance técnico**

- Implementar en Blazor Interactive Server el diálogo de nueva iniciativa con chat a la izquierda y borrador editable a la derecha, siguiendo el prototipo y el tema propio de Radzen. El chat es un componente Razor propio; la interfaz llama a Application, sin acceso directo al `DbContext` ni API separada.
- Restringir la opción y la ruta al rol `Lider`: ocultar «Nueva iniciativa» a colaboradores y mostrar acceso denegado ante un acceso directo. La autorización del servicio sigue siendo obligatoria.
- Mostrar el saludo, respuestas en streaming y preguntas del asistente. Poblar los cinco campos del borrador desde la salida validada, mantenerlos editables y enviar al servicio la versión vigente para que los cambios solicitados por chat no sobrescriban otras ediciones manuales.
- Ofrecer «Prefiero redactarla manualmente» con formulario vacío y las mismas validaciones. Mostrar errores junto a cada campo o fuente, conservar el contenido si el asistente falla y permitir continuar manualmente.
- Guardar solo al seleccionar «Guardar iniciativa»; mostrar confirmación y detalle con el código al completarse. Ante error de guardado, informar y conservar el formulario. Pedir confirmación antes de cancelar o cerrar con cambios sin guardar.
- Usar los diálogos y notificaciones de Radzen, navegación por teclado, etiquetas accesibles, contraste WCAG AA y respeto a `prefers-reduced-motion`.

**Criterios de aceptación**

- [ ] Un líder abre el asistente y ve el chat y un borrador inicialmente vacío; el saludo solicita la idea y ofrece añadir entregables y enlaces de referencia.
- [ ] El texto llega progresivamente y el borrador generado es editable; al pedir un cambio por chat se conserva lo editado manualmente en los demás campos.
- [ ] El formulario manual guarda sin utilizar IA. Si falta un campo obligatorio o una fuente es inválida, se identifica qué corregir y no se guarda.
- [ ] Una confirmación válida muestra el código y detalle de la iniciativa creada; sin confirmación no se guarda nada. Cancelar o cerrar con cambios requiere confirmación para descartarlos.
- [ ] Si el asistente falla, se muestra un aviso y el contenido permanece disponible para edición y registro manual. Si falla el guardado, se informa sin descartar el contenido.
- [ ] El colaborador no ve la opción de registro y recibe acceso denegado en la ruta directa. El diálogo y sus controles son operables con teclado y mantienen el foco de forma apropiada.

**Verificación.** Pruebas de componentes con dobles de Application para roles, streaming, validación, conservación de ediciones, errores, guardado y cancelación; recorrido manual con teclado y contraste. Integrar con los Tickets 1 y 2 para verificar el flujo completo.

**Dependencias y referencias.** Acordar con el Ticket 2 los DTO, errores por campo y contrato de actualización del borrador; puede desarrollarse con dobles mientras se implementa el backend. [HU-01](#5-historias-de-usuario), [ADR-0001](docs/adr/adr-0001-monolito-blazor-interactive-server.md), [ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md), [ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md) y [ADR-0009](docs/adr/adr-0009-libreria-componentes-ui-radzen-blazor.md).

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

En esta fase no se han realizado Pull Requests, ya que el proyecto se encuentra en desarrollo inicial. 

