---
title: "ADR-0003: Autenticación con Microsoft Entra ID y autorización por rol de aplicación asignado a grupo de seguridad"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "seguridad", "autenticacion", "autorizacion", "entra-id"]
supersedes: ""
superseded_by: ""
---

# ADR-0003: Autenticación con Microsoft Entra ID y autorización por rol de aplicación asignado a grupo de seguridad

## Status

**Accepted**

## Context

La aplicación es de uso interno: solo deben ingresar miembros de la organización. Existen dos perfiles funcionales:

- **Colaborador**: cualquier persona de la organización; puede consultar el panel de iniciativas y postularse (individualmente o en equipo).
- **Líder**: registra iniciativas asistido por IA, edita contenido y estado, y aprueba o rechaza postulaciones.

Restricciones y requisitos:

- La aplicación **no debe gestionar usuarios ni credenciales** propias.
- La organización utiliza Microsoft Entra ID como proveedor de identidad.
- La asignación del perfil Líder debe administrarse fuera del código y de la base de datos de la aplicación, preferentemente con grupos de seguridad.
- En tokens JWT, si un usuario pertenece a más de 200 grupos, el claim `groups` se omite y se emite un claim de "overage" que obliga a consultar Microsoft Graph para obtener las membresías.
- La autorización debe aplicarse tanto en la UI como en la capa Application ([ADR-0002](./adr-0002-arquitectura-en-capas.md)).
- Al postularse en equipo, el usuario debe seleccionar a los demás miembros entre las personas de la organización (selector de personas, [ADR-0009](./adr-0009-libreria-componentes-ui-radzen-blazor.md)). Esto exige consultar el directorio de Entra ID mediante Microsoft Graph, con el menor privilegio posible y sin introducir secretos.

## Decision

- **Autenticación** mediante OpenID Connect con **Microsoft.Identity.Web**, usando un **registro de aplicación de un solo inquilino (single tenant)**, de modo que solo cuentas del inquilino de la organización puedan iniciar sesión. La aplicación no almacena credenciales ni administra usuarios.
- **Autorización** mediante un **rol de aplicación (App Role) `Lider`** definido en el registro de la aplicación y **asignado a un grupo de seguridad de Entra** (Enterprise application → Users and groups).
- Cualquier usuario autenticado del inquilino es **Colaborador por defecto**, sin necesidad de rol.
- El token emite el claim `roles`; la aplicación configura `RoleClaimType = "roles"` y define políticas de autorización (p. ej. `[Authorize(Roles = "Lider")]` o una policy nombrada) en los componentes Blazor y verificaciones equivalentes en los servicios de Application.
- **Búsqueda de personas (miembros de equipo)** mediante Microsoft Graph con **permiso delegado `User.ReadBasic.All`** (en nombre del usuario que inició sesión), usando `EnableTokenAcquisitionToCallDownstreamApi` y `AddMicrosoftGraph` de Microsoft.Identity.Web. El permiso solo expone el perfil básico (`id`, `displayName`, `givenName`, `surname`, `mail`, `userPrincipalName`, `securityIdentifier`, foto) y no requiere consentimiento de administrador; aun así se otorgará **consentimiento de administrador para todo el inquilino** para que los usuarios no vean la solicitud de consentimiento.
- **Credencial del cliente sin secretos**: como la adquisición de tokens para Graph convierte a la aplicación en cliente confidencial, se usará una **credencial de identidad federada (FIC) respaldada por la identidad administrada** de la Container App ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)), configurada en Microsoft.Identity.Web con `SourceType = SignedAssertionFromManagedIdentity`. No se usarán secretos de cliente en producción.
- La opción **"Assignment required"** de la aplicación empresarial queda **a evaluar**: activarla restringiría el acceso a usuarios/grupos asignados explícitamente, lo que exigiría asignar a todos los colaboradores (p. ej. mediante un grupo amplio), ya que todos deben poder entrar.

Justificación frente al uso del claim `groups`: con App Roles el código trabaja con nombres de rol legibles y estables, no con ObjectIds de grupos en configuración, y se evita el problema de overage de grupos.

## Consequences

### Positive

- **POS-001**: La aplicación no gestiona contraseñas, MFA ni ciclo de vida de cuentas; se heredan las políticas de seguridad de la organización (MFA, acceso condicional) definidas en Entra ID.
- **POS-002**: El código usa el nombre de rol `Lider`, independiente de los ObjectIds de grupos, lo que simplifica la configuración entre entornos.
- **POS-003**: El claim `roles` no sufre el problema de overage de grupos, por lo que no es necesario consultar Microsoft Graph para resolver membresías.
- **POS-004**: La administración de quién es líder se realiza agregando o quitando miembros del grupo de seguridad, sin despliegues ni cambios en la base de datos.
- **POS-005**: La autorización se aplica de forma consistente en UI y en la capa Application, reforzando la seguridad en profundidad.
- **POS-006**: La selección de miembros de equipo usa identidades reales del directorio (ObjectId), evitando nombres escritos a mano y permitiendo notificar a las personas correctas ([ADR-0007](./adr-0007-integracion-power-automate-outbox.md)).
- **POS-007**: El permiso delegado `User.ReadBasic.All` es de mínimo privilegio: la aplicación solo ve lo que el usuario autenticado puede ver y únicamente propiedades básicas del perfil; la FIC con identidad administrada elimina la gestión y rotación de secretos.

### Negative

- **NEG-001**: Asignar grupos a aplicaciones empresariales requiere licencia **Microsoft Entra ID P1 o superior** en el inquilino. **Validado (2026-12-04)**: el inquilino de la organización cuenta con Entra ID P1.
- **NEG-002**: Los cambios de membresía en el grupo se reflejan en la aplicación solo cuando se renueva el token (nuevo inicio de sesión), no de forma inmediata.
- **NEG-003**: Dependencia del administrador de Entra ID de la organización para crear el registro de la aplicación, definir el App Role y asignar el grupo.
- **NEG-004**: Si se habilita "Assignment required", se añade la tarea operativa de mantener asignados a todos los colaboradores; si no se habilita, cualquier usuario del inquilino puede ingresar como colaborador (comportamiento deseado, pero debe ser consciente).
- **NEG-005**: La llamada a Graph agrega una dependencia externa y la gestión de una caché de tokens. En Interactive Server con escala a cero ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)), una caché en memoria se pierde al reiniciar la réplica, por lo que la aplicación debe manejar `MsalUiRequiredException` (re-desafío al usuario) o usar una caché distribuida.
- **NEG-006**: Configurar la FIC requiere que el administrador de Entra agregue la credencial federada al registro de la aplicación; en desarrollo local, donde no hay identidad administrada, se necesita una credencial alternativa (p. ej. certificado de desarrollo o secreto en *user secrets*), nunca versionada.

## Alternatives Considered

### Claim `groups` con ObjectId del grupo

- **ALT-001**: **Description**: Emitir el claim `groups` en el token y autorizar comparando contra el ObjectId del grupo de líderes configurado en la aplicación.
- **ALT-002**: **Rejection Reason**: Introduce GUIDs en la configuración y el riesgo de overage (más de 200 grupos en JWT) que obliga a consultar Microsoft Graph.

### Gestión de roles en la base de datos propia

- **ALT-003**: **Description**: Autenticar con Entra ID pero mantener en Azure SQL una tabla de usuarios y roles administrada desde la aplicación.
- **ALT-004**: **Rejection Reason**: La aplicación no debe administrar usuarios; duplica información de identidad y añade pantallas y procesos de administración.

### ASP.NET Core Identity con cuentas locales

- **ALT-005**: **Description**: Registro e inicio de sesión con usuario y contraseña gestionados por la aplicación.
- **ALT-006**: **Rejection Reason**: Contradice el requisito de no gestionar credenciales, aumenta la superficie de ataque y no aprovecha el SSO corporativo.

### Búsqueda de personas con permiso de aplicación (sin usuario)

- **ALT-007**: **Description**: Consultar Graph con la identidad administrada usando el permiso de aplicación `User.ReadBasic.All` o `User.Read.All` (flujo client credentials).
- **ALT-008**: **Rejection Reason**: Requiere consentimiento de administrador, concede acceso al directorio completo sin contexto de usuario y amplía el impacto ante un compromiso de la aplicación; el permiso delegado es suficiente y de menor privilegio.

### Campo de texto libre para miembros de equipo

- **ALT-009**: **Description**: Capturar los nombres o correos de los miembros como texto, como en el prototipo.
- **ALT-010**: **Rejection Reason**: Permite errores y suplantaciones, no garantiza que las personas pertenezcan a la organización y dificulta las notificaciones a los postulados.

## Implementation Notes

- **IMP-001**: Crear un registro de aplicación single tenant con URI de redirección de la aplicación (local y producción) y definir el App Role `Lider` (allowed member types: Users/Groups).
- **IMP-002**: En la aplicación empresarial, asignar el rol `Lider` al grupo de seguridad de líderes (Users and groups). La licencia Entra ID P1 requerida ya está disponible (NEG-001).
- **IMP-003**: Configurar `AddMicrosoftIdentityWebApp` con `TenantId` y `ClientId` en configuración; establecer `TokenValidationParameters.RoleClaimType = "roles"`. Las credenciales del cliente, si se requieren, deben almacenarse fuera del código (preferir certificados o credenciales de identidad federada/identidad administrada frente a secretos).
- **IMP-004**: Definir una policy (p. ej. `EsLider`) usada en componentes Blazor (`[Authorize(Policy = "EsLider")]`, `AuthorizeView`) y validar el rol en los servicios de Application mediante la abstracción de usuario actual ([ADR-0002](./adr-0002-arquitectura-en-capas.md)).
- **IMP-005**: Evaluar con el responsable y el administrador de Entra si se habilita "Assignment required".
- **IMP-006**: Criterio de éxito: usuarios fuera del inquilino no pueden iniciar sesión; colaboradores no pueden ejecutar operaciones de líder ni desde la UI ni invocando servicios directamente; miembros del grupo de líderes obtienen el claim `roles` con `Lider`.
- **IMP-007**: En el registro de la aplicación, agregar el permiso delegado de Microsoft Graph `User.ReadBasic.All` y otorgar consentimiento de administrador para el inquilino. No solicitar `User.Read.All`, `Directory.Read.All` ni permisos de aplicación.
- **IMP-008**: Agregar al registro de la aplicación una **credencial de identidad federada** cuyo sujeto sea la identidad administrada asignada por el usuario de la Container App ([ADR-0004](./adr-0004-hosting-azure-container-apps.md), la misma usada para Azure SQL y Foundry), y configurar `AzureAd:ClientCredentials` con `SourceType = SignedAssertionFromManagedIdentity` y `ManagedIdentityClientId` igual al `ClientId` de esa identidad. Requiere Microsoft.Identity.Web 2.12.0 o superior.
- **IMP-009**: Registrar `.EnableTokenAcquisitionToCallDownstreamApi().AddMicrosoftGraph(o => o.Scopes = "User.ReadBasic.All")` (paquete `Microsoft.Identity.Web.GraphServiceClient`). El `GraphServiceClient` se usa solo en Infrastructure, detrás de un puerto de Application (p. ej. `IDirectorioPersonas`), según [ADR-0002](./adr-0002-arquitectura-en-capas.md).
- **IMP-010**: La búsqueda usa `GET /users?$search="displayName:{texto}"` (o `$filter` con `startsWith`) con el encabezado `ConsistencyLevel: eventual`, `$select` limitado a propiedades básicas, `$top` pequeño, filtro `userType eq 'Member'` para excluir invitados, longitud mínima del texto y *debounce* en la UI. Sanitizar el texto de búsqueda.
- **IMP-011**: Persistir de cada miembro solo el ObjectId de Entra (y el nombre para mostrar como dato de referencia); no almacenar perfiles completos. Manejar `MsalUiRequiredException` con `MicrosoftIdentityConsentAndConditionalAccessHandler` o evaluar una caché de tokens distribuida.
- **IMP-012**: Criterio de éxito: el selector devuelve solo miembros del inquilino con propiedades básicas; no existen secretos de cliente en la configuración de producción; el token de Graph solo contiene el ámbito `User.ReadBasic.All`.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-003**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-004**: Límites del servicio de directorio (overage de grupos): https://learn.microsoft.com/entra/identity/users/directory-service-limits-restrictions
- **REF-005**: Configurar tokens con group claims y app roles: https://learn.microsoft.com/security/zero-trust/develop/configure-tokens-group-claims-app-roles
- **REF-006**: Group claims en Microsoft Entra: https://learn.microsoft.com/entra/identity/hybrid/connect/how-to-connect-fed-group-claims
- **REF-007**: [ADR-0007: Integración futura con Power Automate mediante eventos de dominio y Outbox](./adr-0007-integracion-power-automate-outbox.md)
- **REF-008**: [ADR-0009: Librería de componentes UI Radzen.Blazor](./adr-0009-libreria-componentes-ui-radzen-blazor.md)
- **REF-009**: Referencia de permisos de Microsoft Graph (`User.ReadBasic.All`): https://learn.microsoft.com/graph/permissions-reference#userreadbasicall
- **REF-010**: Llamar a Microsoft Graph con Microsoft.Identity.Web: https://learn.microsoft.com/entra/msidweb/call-downstream-apis/microsoft-graph
- **REF-011**: Autenticación sin certificados (FIC con identidad administrada) en Microsoft.Identity.Web: https://learn.microsoft.com/entra/msidweb/authentication/certificateless
- **REF-012**: Permisos del selector de personas (Microsoft Graph Toolkit): https://learn.microsoft.com/graph/toolkit/components/people-picker#microsoft-graph-permissions
