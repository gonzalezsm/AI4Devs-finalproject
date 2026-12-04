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
  - **Pendiente:** registrada y abierta, aún sin postulaciones en evaluación.
  - **En selección:** con postulaciones en revisión por parte de los líderes.
  - **En curso:** asignada a una persona o equipo y en ejecución.
  - **Finalizada:** completada; sus resultados quedan en el histórico.
- El histórico de iniciativas finalizadas permite a otros equipos consultar los resultados y valorar su adopción.

**5. Edición de iniciativas (solo líderes)**

- Modificar el contenido de una iniciativa (título, descripción, objetivos, entregables, fuentes).
- Cambiar el estado de la iniciativa a lo largo de su ciclo de vida.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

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

- **Costo casi nulo sin uso:** Container Apps y Azure SQL escalan o se pausan a cero ([ADR-0004](docs/adr/adr-0004-hosting-azure-container-apps.md), [ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)).
- **Menor superficie de ataque:** sin API pública; la base de datos solo acepta la identidad administrada de la aplicación.
- **Sin secretos:** identidad administrada para SQL y Foundry, credencial federada para Graph y OIDC para el despliegue.
- **Testabilidad:** Domain y Application se prueban sin base de datos, red ni IA.
- **Evolución preparada:** se puede exponer una API reutilizando Application, cambiar de proveedor de IA o activar Power Automate implementando un puerto, sin tocar el dominio.

**Sacrificios y déficits.**

- **Arranque en frío:** el primer acceso tras inactividad tarda más (arranque del contenedor y reanudación de Azure SQL).
- **Estado en memoria:** al escalar a cero o reiniciar se pierden los circuitos de Blazor Server, por ejemplo una conversación con el asistente en curso.
- **Escalabilidad acotada:** las sticky sessions obligan al modo de revisión única (sin blue/green ni canary) y cada usuario conectado consume memoria del servidor.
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
| **Semillero.Infrastructure** | Adaptadores: persistencia, cliente del agente de IA, búsqueda de personas, Outbox y llaves de Data Protection. | EF Core + Microsoft.Data.SqlClient, Microsoft Agent Framework sobre `Azure.AI.Projects`, Microsoft Graph SDK, Azure.Identity |
| **Base de datos** | Iniciativas, postulaciones, equipos, histórico, mensajes del Outbox y llaves de Data Protection. | Azure SQL Database serverless (oferta gratuita, auto-pausa), autenticación solo Entra |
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
            CA["Container App<br/>Semillero.Web<br/>min 0 · max 1-2 réplicas<br/>sticky sessions"]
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

- **Azure Container Apps (Consumption):** ingress HTTP externo, `minReplicas: 0` para costo cero sin uso, revisión única y sticky sessions (requeridas por Blazor Server). La concesión gratuita mensual es de 180 000 vCPU-s, 360 000 GiB-s y 2 millones de solicitudes. Las sondas de salud no consultan la base de datos, para no despertarla.
- **Identidad administrada asignada por el usuario:** la única identidad de la aplicación en tiempo de ejecución. Accede a SQL, Foundry y Key Vault, y respalda la credencial federada del App registration para Graph (`AZURE_CLIENT_ID`).
- **Azure SQL Database (oferta gratuita):** serverless con auto-pausa (100 000 vCore-s y 32 GB al mes). Almacena también las llaves de Data Protection para sobrevivir a reinicios.
- **Microsoft Foundry:** proyecto con el agente del asistente; es el único costo variable (tokens).
- **GitHub Container Registry:** imágenes etiquetadas por SHA del commit ([ADR-0008](docs/adr/adr-0008-registro-contenedores-github-container-registry.md)).

**Proceso de despliegue (GitHub Actions).**

1. **CI:** ante un push o pull request: `dotnet restore`, `dotnet build`, `dotnet test` (Domain y Application) y escaneo de secretos y vulnerabilidades.
2. **Imagen:** build del Dockerfile multi-etapa (SDK → runtime ASP.NET) y publicación en `ghcr.io/gonzalezsm/<imagen>:<sha>` con `GITHUB_TOKEN` (`packages: write`), más una etiqueta de conveniencia.
3. **Inicio de sesión en Azure:** federación OIDC de GitHub con Entra, sin secretos almacenados en GitHub.
4. **Migraciones:** se genera y ejecuta un *bundle* de migraciones de EF Core con una identidad de CI distinta que tiene `db_ddladmin`. La aplicación nunca ejecuta `Database.Migrate()` al arrancar.
5. **Despliegue:** `az containerapp update --image ghcr.io/gonzalezsm/<imagen>:<sha>` (o Bicep) crea una nueva revisión que reemplaza a la anterior. Siempre se referencia el SHA, nunca `latest`.
6. **Verificación:** se comprueban las sondas de salud y el inicio de sesión. Para revertir, basta volver a desplegar el SHA anterior.

> Nota operativa: tras un periodo sin uso, el primer acceso sufre arranque en frío (réplica del contenedor y reanudación de Azure SQL). Se acepta en el MVP a cambio del costo cercano a cero ([ADR-0004](docs/adr/adr-0004-hosting-azure-container-apps.md), [ADR-0005](docs/adr/adr-0005-azure-sql-identidad-administrada.md)).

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

9. **Protección de datos de sesión.** Las llaves de ASP.NET Core Data Protection se persisten en la base de datos con `SetApplicationName`. Así los cookies de autenticación siguen siendo válidos entre reinicios y réplicas.

10. **Evolución de red.** En el MVP la base de datos usa un endpoint público protegido por identidad y firewall. Se prevé migrar a VNet y *private endpoint* cuando el uso lo justifique.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Historia de Usuario 1**

**Historia de Usuario 2**

**Historia de Usuario 3**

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

