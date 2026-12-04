---
title: "ADR-0010: Hosting en Azure Container Apps con réplica única y claves de Data Protection no persistidas"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "hosting", "azure", "container-apps", "data-protection", "costos"]
supersedes: "ADR-0004"
superseded_by: ""
---

# ADR-0010: Hosting en Azure Container Apps con réplica única y claves de Data Protection no persistidas

## Status

**Accepted**

## Context

[ADR-0004](./adr-0004-hosting-azure-container-apps.md) eligió Azure Container Apps (plan de consumo) con escala a cero y, además, decidió persistir las claves de ASP.NET Core Data Protection en una ubicación centralizada (tabla en Azure SQL mediante `PersistKeysToDbContext`) para que las cookies de autenticación sobrevivieran a reinicios y fueran compartidas entre réplicas (`maxReplicas` de 1 a 2).

Al revisar esa decisión, el responsable del proyecto concluyó:

- La aplicación tendrá **poco uso** y **no se prevé escalar a múltiples instancias**.
- Mientras un usuario usa la aplicación, la réplica permanece activa y conserva sus claves en memoria y en el sistema de archivos del contenedor. La réplica desaparece principalmente tras un periodo prolongado sin uso (escala a cero).
- Si las claves se pierden, el efecto es que el usuario debe **iniciar sesión nuevamente**. Con Microsoft Entra ID ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md)) suele ser un redireccionamiento silencioso, porque la sesión de Microsoft sigue vigente.
- En Blazor Interactive Server, un reinicio de la réplica **ya pierde el circuito** en memoria y obliga a recargar la página ([ADR-0001](./adr-0001-monolito-blazor-interactive-server.md)), de modo que persistir las claves no evita esa interrupción.
- El responsable **acepta el costo en experiencia de usuario** de perder la sesión tras un reinicio, a cambio de eliminar este manejo del alcance de la aplicación.

Hechos técnicos que se mantienen de [ADR-0004](./adr-0004-hosting-azure-container-apps.md):

- El plan de consumo incluye gratis, por suscripción y mes, 180,000 vCPU-segundos, 360,000 GiB-segundos y 2 millones de solicitudes HTTP; con 0 réplicas no hay cargos de recursos.
- Blazor Server depende de conexiones SignalR persistentes (WebSockets) y mantiene el estado del circuito en memoria.
- En Azure Container Apps, las sticky sessions solo se soportan en modo de revisión única con ingress HTTP.
- Azure App Service Free (F1) limita a 5 conexiones WebSocket por instancia; las funciones administradas de Static Web Apps solo soportan hasta .NET 8.

## Decision

Se aloja la aplicación en **Azure Container Apps, plan de consumo (Consumption)**, con **escala a cero** y **una sola réplica**:

- La aplicación se empaqueta como **imagen de contenedor** (Dockerfile), publicada en **GitHub Container Registry** ([ADR-0008](./adr-0008-registro-contenedores-github-container-registry.md)).
- Escalado: `minReplicas = 0` y **`maxReplicas = 1`**. La réplica única es un requisito de esta decisión: con más de una réplica, cada una generaría claves distintas y las cookies emitidas por una serían inválidas en la otra.
- **Ingress HTTP** con **modo de revisión única**. Las sticky sessions se mantienen habilitadas por no tener costo, aunque con una réplica no tienen efecto.
- **Las claves de Data Protection no se persisten** en un almacén centralizado: se usa la configuración predeterminada de ASP.NET Core (anillo de claves en el sistema de archivos efímero del contenedor). No se crea la tabla `DataProtectionKeys` ni se usa Blob Storage o Key Vault para este fin.
- Se **acepta** que, tras un reinicio, una nueva revisión o el escalado a cero, las cookies previas queden inválidas y el usuario deba iniciar sesión de nuevo.
- **Identidad administrada asignada por el usuario** adjunta a la Container App para acceder a Azure SQL ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)) y a Microsoft Foundry ([ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)) sin secretos, y para respaldar la credencial federada de Microsoft Graph ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md)).
- **No se usa Azure SignalR Service**.

Justificación: mantiene el costo de cómputo cero sin uso y el soporte de WebSockets y .NET 11 de [ADR-0004](./adr-0004-hosting-azure-container-apps.md), y elimina un componente (tabla, configuración y dependencia de la base de datos al arrancar) cuyo único beneficio, conservar la sesión tras un reinicio, el responsable considera prescindible para el uso esperado.

## Consequences

### Positive

- **POS-001**: Menor alcance y complejidad: no hay tabla `DataProtectionKeys`, migración, configuración de `PersistKeysToDbContext` ni almacenamiento adicional.
- **POS-002**: Las claves nunca salen del contenedor, por lo que no existe un almacén de claves que proteger, cifrar o respaldar.
- **POS-003**: El arranque de la aplicación no necesita consultar la base de datos para cargar el anillo de claves, lo que favorece la auto-pausa de Azure SQL serverless ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **POS-004**: Se conservan los beneficios de [ADR-0004](./adr-0004-hosting-azure-container-apps.md): costo de cómputo nulo sin tráfico, soporte de WebSockets, .NET 11 en contenedor e identidad administrada sin secretos.

### Negative

- **NEG-001**: Tras cada reinicio de la réplica, **cada despliegue de una nueva revisión** o escalado a cero, las sesiones existentes se invalidan y los usuarios deben volver a iniciar sesión (normalmente un redireccionamiento silencioso con Entra).
- **NEG-002**: Si el reinicio ocurre durante el ida y vuelta de inicio de sesión con Entra, la validación de las cookies temporales de OIDC falla (*correlation failed*) y el usuario ve un error y debe reintentar. Un formulario enviado justo después de un reinicio puede fallar por token antifalsificación inválido.
- **NEG-003**: La aplicación **no puede escalar horizontalmente** sin revisar esta decisión: aumentar `maxReplicas` exige volver a persistir las claves en un almacén compartido.
- **NEG-004**: En cada arranque, ASP.NET Core registra advertencias por almacenar claves en un directorio no persistente y sin cifrado en reposo; se aceptan como ruido esperado.
- **NEG-005**: Se mantienen las consecuencias negativas de [ADR-0004](./adr-0004-hosting-azure-container-apps.md): arranque en frío, pérdida de circuitos de Blazor Server al reiniciar, modo de revisión única (sin blue/green ni canary) y gestión de imágenes de contenedor.

## Alternatives Considered

### Mantener ADR-0004: claves persistidas en Azure SQL

- **ALT-001**: **Description**: Persistir el anillo de claves en una tabla de Azure SQL con `PersistKeysToDbContext` y `SetApplicationName`, permitiendo de 1 a 2 réplicas.
- **ALT-002**: **Rejection Reason**: Añade una tabla, configuración y dependencia de la base de datos al arrancar para evitar un nuevo inicio de sesión que, en el uso esperado, es poco frecuente y casi transparente; el responsable acepta ese costo de experiencia de usuario.

### Claves persistidas en Azure Blob Storage protegidas con Key Vault

- **ALT-003**: **Description**: Persistir el anillo de claves en Blob Storage (`PersistKeysToAzureBlobStorage`) y cifrarlo con una clave de Key Vault (`ProtectKeysWithAzureKeyVault`).
- **ALT-004**: **Rejection Reason**: Agrega dos recursos de Azure, permisos y configuración para el mismo beneficio que ALT-001, con mayor complejidad.

### Volumen persistente montado en el contenedor (Azure Files)

- **ALT-005**: **Description**: Montar un recurso compartido de Azure Files en la Container App y usar `PersistKeysToFileSystem` sobre esa ruta.
- **ALT-006**: **Rejection Reason**: Requiere una cuenta de almacenamiento y la configuración del montaje en el entorno de Container Apps, sin aportar valor suficiente para una aplicación de poco uso y réplica única.

## Implementation Notes

- **IMP-001**: Crear un Dockerfile multi-etapa (SDK para compilar, imagen runtime ASP.NET para ejecutar) y publicar la imagen desde GitHub Actions en GitHub Container Registry ([ADR-0008](./adr-0008-registro-contenedores-github-container-registry.md)).
- **IMP-002**: Configurar la Container App con ingress HTTP externo, `activeRevisionsMode: Single`, sticky sessions (`stickySessions.affinity: sticky`), `minReplicas: 0`, **`maxReplicas: 1`** y regla de escalado HTTP.
- **IMP-003**: No llamar a `PersistKeysToDbContext`, `PersistKeysToAzureBlobStorage`, `PersistKeysToFileSystem` ni `ProtectKeysWith*`; no crear la entidad ni la tabla `DataProtectionKeys`. Esta nota deja sin efecto la persistencia de claves mencionada en [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md) (IMP-003) y [ADR-0002](./adr-0002-arquitectura-en-capas.md) (capa Infrastructure).
- **IMP-004**: Asignar la identidad administrada asignada por el usuario a la Container App y exponer su `ClientId` por configuración (p. ej. `AZURE_CLIENT_ID`) para Azure SQL y Foundry; esa misma identidad respalda la credencial federada del registro de aplicación para llamar a Microsoft Graph ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md), IMP-008).
- **IMP-005**: Las sondas de salud no deben consultar la base de datos, para no impedir la auto-pausa de Azure SQL serverless ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **IMP-006**: Si en el futuro se requiere más de una réplica o conservar sesiones entre reinicios, crear un ADR que reemplace a este y vuelva a persistir las claves en un almacén compartido.
- **IMP-007**: Criterio de éxito: con la aplicación sin uso el número de réplicas llega a 0; nunca hay más de una réplica activa; tras un reinicio, el usuario vuelve a iniciar sesión sin errores persistentes; el consumo mensual permanece dentro de la concesión gratuita en el uso esperado.

## References

- **REF-001**: [ADR-0004: Hosting en Azure Container Apps (plan de consumo) con escala a cero](./adr-0004-hosting-azure-container-apps.md) (reemplazado por este ADR)
- **REF-002**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-003**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-004**: [ADR-0003: Autenticación con Microsoft Entra ID y roles de aplicación](./adr-0003-autenticacion-entra-id-roles.md)
- **REF-005**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-006**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-007**: [ADR-0008: GitHub Container Registry como registro de imágenes de contenedor](./adr-0008-registro-contenedores-github-container-registry.md)
- **REF-008**: Configuración predeterminada de Data Protection: https://learn.microsoft.com/aspnet/core/security/data-protection/configuration/default-settings?view=aspnetcore-11.0
- **REF-009**: Facturación del plan de consumo de Azure Container Apps: https://learn.microsoft.com/azure/container-apps/billing#consumption-plan
- **REF-010**: Sticky sessions en Azure Container Apps: https://learn.microsoft.com/azure/container-apps/sticky-sessions
- **REF-011**: Hospedaje de Blazor Server en Azure Container Apps: https://learn.microsoft.com/aspnet/core/blazor/host-and-deploy/server/?view=aspnetcore-11.0#azure-container-apps
