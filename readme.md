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

Semillero de investigación e innovación: un espacio interno de la organización donde se publican temas que vale la pena investigar y que aún no tienen responsables. Los líderes registran iniciativas con la ayuda de un asistente de IA generativa que, mediante un chat, precisa el alcance, investiga el tema y redacta un borrador con título, descripción, objetivos, entregables y fuentes. Cualquier colaborador puede explorar las iniciativas y postularse de forma individual o en equipo; los líderes aprueban o rechazan las postulaciones y asignan un plazo estimado. Al finalizar, los resultados quedan en un histórico consultable para que otros equipos valoren su adopción.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

### 0.5. URL o archivo comprimido del repositorio

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido


---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

**Propósito.** Canalizar y dar seguimiento a las ideas de investigación e innovación de la organización, conectando los temas que merecen ser explorados con las personas o equipos dispuestos a trabajarlos.

**Qué soluciona.**

- Muchas ideas valiosas se pierden porque no tienen responsables ni un lugar donde documentarse.
- Las propuestas suelen redactarse de forma ambigua o demasiado amplia, lo que dificulta entender su alcance y entregables.
- No existe visibilidad sobre qué temas están disponibles, cuáles están en curso y cuáles ya se completaron.
- Los resultados de investigaciones previas no se comparten, por lo que otros equipos no pueden reutilizarlos ni valorar su adopción.

**Valor que aporta.**

- Registro ágil y de calidad: la IA generativa guía al líder mediante un chat, hace preguntas para acotar el alcance, investiga el tema y propone un borrador bien redactado con objetivos, entregables y fuentes de consulta.
- Participación abierta: cualquier colaborador puede descubrir iniciativas y postularse, individualmente o en equipo.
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
- Pueden postularse de forma individual o en equipo.

**3. Aprobación o rechazo de postulaciones (solo líderes)**

- Los líderes ven las personas o equipos postulados a cada iniciativa.
- Aprueban o rechazan las postulaciones y asignan la iniciativa a una de ellas.
- Al asignar, establecen un plazo estimado para alcanzar el resultado.

**4. Panel de iniciativas (cualquier colaborador)**

- Vista general de las iniciativas agrupadas por estado:
  - **Pendiente:** registrada pero aún no publicada; solo la ven los líderes.
  - **En selección:** convocatoria abierta; recibe postulaciones y los líderes las revisan.
  - **En curso:** asignada a una persona o equipo y en ejecución.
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
| **Semillero.Domain** | Modelo del negocio: `Iniciativa`, `Postulacion`, `Equipo` y sus miembros, máquina de estados (Pendiente → En selección → En curso → Finalizada), invariantes de transición y eventos de dominio (`IniciativaPasoAEnSeleccion`, `PostulacionRegistrada`). | C# .NET 11 puro, sin dependencias externas |
| **Semillero.Infrastructure** | Adaptadores: persistencia, cliente del agente de IA, búsqueda de personas y Outbox. | EF Core + Microsoft.Data.SqlClient, Microsoft Agent Framework sobre `Azure.AI.Projects`, Microsoft Graph SDK, Azure.Identity |
| **Base de datos** | Iniciativas, postulaciones, equipos, histórico y mensajes del Outbox. | Azure SQL Database serverless (oferta gratuita, auto-pausa), autenticación solo Entra |
| **Asistente de IA** | Conversa con el líder, precisa el alcance, investiga el tema y genera un borrador estructurado (título, descripción, objetivos, entregables, fuentes) que la persona revisa antes de guardar. | Agente en Microsoft Foundry Agent Service (modelo + búsqueda web/grounding), consumido con Microsoft Agent Framework con streaming |
| **Identidad y acceso** | Inicio de sesión de miembros de la organización; rol de aplicación `Lider` asignado a un grupo de seguridad; búsqueda de personas para conformar equipos. | Microsoft Entra ID (single tenant, P1), Microsoft Graph (`User.ReadBasic.All` delegado) |
| **Integración futura** | Publicar en Teams las iniciativas que pasan a En selección y notificar a líderes y postulantes. Fuera del alcance del MVP: en el MVP el publicador es un no-op. | Patrón Outbox + flujos de Power Automate (Premium) con disparador HTTP |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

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

5. **Mínimo privilegio en Microsoft Graph.** Para elegir miembros de equipo se usa el permiso delegado `User.ReadBasic.All`, que solo expone datos básicos del perfil. Solo se buscan miembros del tenant (`userType eq 'Member'`) y solo se persisten el ObjectId y el nombre visible. Los permisos de aplicación (app-only) se descartaron por ser excesivos.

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
    Postulacion ||--|{ MiembroPostulacion : "incluye (1..3)"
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
        nvarchar(10) Modalidad "NOT NULL, CHECK Individual, Equipo"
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
- **Asignación sin clave circular.** La persona o equipo asignado es la postulación en estado `Aprobada`; un índice único filtrado sobre `Postulacion(IniciativaId) WHERE Estado = 'Aprobada'` garantiza una sola por iniciativa. El plazo (`FechaEstimadaEntrega`) se guarda en la iniciativa.
- **El equipo es la postulación.** Un equipo solo existe en el contexto de una postulación, así que sus miembros se modelan en `MiembroPostulacion` (1 en modalidad Individual, 2 a 3 en Equipo) sin una tabla `Equipo` independiente; en Domain puede representarse como objeto de valor.
- **Reglas entre filas en el dominio.** Que una persona no figure en dos postulaciones `PorRevisar` de la misma iniciativa y que la iniciativa siga `EnSeleccion` al confirmar (HU-02) se validan en Domain/Application; el `RowVersion` de `Iniciativa`, que se actualiza al registrar cada postulación, detecta cambios concurrentes.
- **Trazabilidad e histórico.** `CambioEstadoIniciativa` registra quién movió cada iniciativa en el ciclo Pendiente → En selección → En curso → Finalizada, y `ResultadoIniciativa` alimenta el histórico consultable de iniciativas finalizadas.
- **Tabla técnica.** `OutboxMessage` guarda los eventos `IniciativaPasoAEnSeleccion` y `PostulacionRegistrada` en la misma transacción, sin claves foráneas para mantener contratos independientes del esquema ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).
- **Lo que no se persiste.** La conversación con el asistente de IA es efímera; solo se guarda la iniciativa final ([ADR-0006](docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md)). Tampoco se guardan las llaves de Data Protection ([ADR-0010](docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)).


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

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
> **quiero** postularme a una iniciativa de forma individual o junto con otros compañeros,
> **para** participar en temas de investigación que me interesan.

*Reglas de negocio*

- Solo se aceptan postulaciones a iniciativas en estado **En selección**.
- La persona que postula siempre forma parte de la postulación.
- Modalidades:
  - **Individual:** un solo miembro, quien postula.
  - **En equipo:** de 2 a 3 miembros en total, incluida quien postula.
- Los compañeros se eligen con un buscador de personas sobre Microsoft Graph (permiso delegado `User.ReadBasic.All`). Solo aparecen cuentas miembro del tenant, no invitados. De cada miembro se guardan únicamente su ObjectId y su nombre visible ([ADR-0003](docs/adr/adr-0003-autenticacion-entra-id-roles.md)).
- La motivación es obligatoria (máx. 1 000 caracteres).
- Una persona no puede figurar en más de una postulación **Por revisar** de la misma iniciativa, ni como solicitante ni como miembro de un equipo.
- La postulación se crea en estado **Por revisar**, con fecha y solicitante. Su registro genera el evento `PostulacionRegistrada` en el Outbox, en la misma transacción. Con ese evento, un flujo de Power Automate futuro notificará a los líderes y enviará la confirmación a los miembros ([ADR-0007](docs/adr/adr-0007-integracion-power-automate-outbox.md)).

*Criterios de aceptación*

```gherkin
Escenario: Postulación individual
  Dado que soy un usuario autenticado
  Y consulto el detalle de una iniciativa en estado "En selección"
  Cuando selecciono "Quiero participar", elijo la modalidad "Individual", escribo mi motivación y confirmo
  Entonces se registra una postulación "Por revisar" con mi usuario como único miembro
  Y veo un mensaje de confirmación
  Y el contador de postulaciones de la iniciativa aumenta en uno

Escenario: Postulación en equipo
  Dado que estoy postulando a una iniciativa en estado "En selección"
  Y elegí la modalidad "En equipo"
  Cuando busco y agrego a uno o dos compañeros, escribo la motivación y confirmo
  Entonces se registra una postulación "Por revisar" cuyos miembros somos yo y los compañeros seleccionados
  Y se guarda el ObjectId y el nombre visible de cada miembro

Escenario: Búsqueda de compañeros en el directorio
  Dado que estoy agregando miembros a una postulación en equipo
  Cuando escribo al menos 2 caracteres del nombre o el correo de una persona
  Entonces veo sugerencias con el nombre y el correo de personas miembro de la organización
  Y no aparecen cuentas de invitados ni personas que ya agregué

Escenario: Límite de miembros del equipo
  Dado que mi equipo ya tiene 3 miembros, incluido yo
  Cuando intento agregar otro compañero
  Entonces el buscador queda deshabilitado y se indica que el máximo es de 3 miembros

Escenario: Equipo sin compañeros
  Dado que elegí la modalidad "En equipo" y no agregué a ningún compañero
  Cuando intento confirmar la postulación
  Entonces la postulación no se registra y se me pide agregar al menos un compañero o cambiar a "Individual"

Escenario: Motivación faltante
  Dado que no escribí la motivación
  Cuando intento confirmar la postulación
  Entonces la postulación no se registra y se señala el campo obligatorio

Escenario: Persona con una postulación activa en la misma iniciativa
  Dado que un compañero ya figura en una postulación "Por revisar" de esta iniciativa
  Cuando intento confirmar una postulación que lo incluye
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
  Cuando busco compañeros para mi equipo
  Entonces veo un aviso de que la búsqueda no está disponible por el momento
  Y puedo reintentar o postularme de forma individual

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
  - **En curso:** persona o equipo asignado y fecha estimada de entrega.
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
  Y las "En curso" muestran la persona o equipo asignado y la fecha estimada de entrega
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

**Ticket 1**

**Ticket 2**

**Ticket 3**

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

