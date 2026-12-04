---
title: "ADR-0004: Hosting en Azure Container Apps (plan de consumo) con escala a cero"
status: "Superseded"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "hosting", "azure", "container-apps", "costos"]
supersedes: ""
superseded_by: "ADR-0010"
---

# ADR-0004: Hosting en Azure Container Apps (plan de consumo) con escala a cero

## Status

**Superseded** por [ADR-0010](./adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md): se mantiene Azure Container Apps con escala a cero, pero con una sola réplica y sin persistir las claves de Data Protection.

## Context

La aplicación es un monolito Blazor Web App en modo Interactive Server sobre .NET 11 ([ADR-0001](./adr-0001-monolito-blazor-interactive-server.md)). El requisito de costo es muy bajo, idealmente cero cuando la aplicación no se usa. El uso esperado es interno, intermitente y con baja concurrencia.

Consideraciones técnicas relevantes:

- Blazor Server depende de conexiones SignalR persistentes (WebSockets) y mantiene el estado del circuito en memoria; con varias réplicas requiere afinidad de sesión (sticky sessions).
- ASP.NET Core Data Protection cifra cookies de autenticación y estado; si las claves no se persisten en una ubicación centralizada, al reiniciar o escalar a cero se generan claves nuevas y se invalidan cookies y circuitos.
- El plan de consumo de Azure Container Apps incluye gratis, por suscripción y mes, 180,000 vCPU-segundos, 360,000 GiB-segundos y 2 millones de solicitudes HTTP; con 0 réplicas no hay cargos de recursos.
- En Azure Container Apps, las sticky sessions solo se soportan en modo de revisión única (single revision) con ingress HTTP.
- Azure App Service Free (F1) limita a 5 conexiones WebSocket por instancia (≈5 usuarios Blazor Server concurrentes), aplica cuotas de CPU diaria, no admite dominio personalizado y Microsoft lo indica solo para desarrollo y pruebas.
- Las funciones administradas de Azure Static Web Apps solo soportan hasta .NET 8 y solo triggers HTTP.

## Decision

Se aloja la aplicación en **Azure Container Apps, plan de consumo (Consumption)**, con **escala a cero**:

- La aplicación se empaqueta como **imagen de contenedor** (Dockerfile).
- Escalado: `minReplicas = 0` y `maxReplicas` bajo (1-2) para el MVP.
- **Ingress HTTP** con **modo de revisión única** y **sticky sessions** habilitadas (afinidad de sesión necesaria para Blazor Server si hay más de una réplica).
- **Claves de Data Protection persistidas en ubicación centralizada**: preferentemente una tabla en Azure SQL mediante `PersistKeysToDbContext`, o alternativamente Azure Blob Storage protegido con Key Vault.
- **Identidad administrada asignada por el usuario** adjunta a la Container App para acceder a Azure SQL ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)) y a Microsoft Foundry ([ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)) sin secretos.
- **No se usa Azure SignalR Service**: no es necesario en Azure Container Apps para este escenario.
- El **registro de contenedores** es **GitHub Container Registry (ghcr.io)**, según [ADR-0008](./adr-0008-registro-contenedores-github-container-registry.md).

Justificación: es la opción evaluada que permite costo de cómputo cero sin uso, soporta WebSockets sin el límite de 5 conexiones del nivel gratuito de App Service, admite .NET 11 al ser basada en contenedores y no obliga a separar una API.

## Consequences

### Positive

- **POS-001**: Costo de cómputo nulo cuando no hay tráfico (0 réplicas) y, con el uso esperado, alta probabilidad de permanecer dentro de la concesión gratuita mensual (180,000 vCPU-s, 360,000 GiB-s, 2 millones de solicitudes).
- **POS-002**: Independencia de la versión del runtime: al ser un contenedor, se puede usar .NET 11 sin depender del soporte de la plataforma de hosting.
- **POS-003**: Soporte de WebSockets y sticky sessions necesarios para Blazor Server, sin el límite de conexiones de App Service F1.
- **POS-004**: Identidad administrada nativa para acceder a Azure SQL y Foundry sin secretos.
- **POS-005**: Camino de evolución claro: integración con VNet propia, más réplicas o perfiles dedicados si el uso crece.

### Negative

- **NEG-001**: Arranque en frío: el primer acceso tras un periodo de inactividad tarda más (arranque del contenedor, más la posible reanudación de Azure SQL serverless de [ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **NEG-002**: Al escalar a cero o reiniciar se pierden los circuitos activos de Blazor Server en memoria; los usuarios conectados deben reconectarse y pueden perder estado no guardado (p. ej. una conversación con el asistente de IA en curso).
- **NEG-003**: Las sticky sessions restringen el despliegue al modo de revisión única, lo que limita estrategias como división de tráfico entre revisiones (blue/green o canary).
- **NEG-004**: Se añade la responsabilidad de construir, versionar y publicar imágenes de contenedor. Con GitHub Container Registry no hay costo de registro, pero la extracción de la imagen no puede usar identidad administrada ([ADR-0008](./adr-0008-registro-contenedores-github-container-registry.md)).
- **NEG-005**: Dependencia de una configuración correcta de Data Protection; si falla, las cookies de autenticación se invalidan tras cada reinicio.

## Alternatives Considered

### Azure App Service Free (F1)

- **ALT-001**: **Description**: Desplegar la aplicación en el nivel gratuito de App Service.
- **ALT-002**: **Rejection Reason**: Solo 5 WebSockets por instancia (≈5 usuarios concurrentes de Blazor Server), cuotas de CPU diaria, sin dominio personalizado y orientado por Microsoft solo a desarrollo y pruebas.

### Azure App Service Basic (B1)

- **ALT-003**: **Description**: Nivel de pago básico de App Service, sin las limitaciones de F1.
- **ALT-004**: **Rejection Reason**: Elimina los límites de F1 pero tiene un costo fijo mensual aunque la aplicación no se use, contrario al requisito de costo cero sin uso.

### Azure Static Web Apps Free + Blazor WebAssembly + funciones administradas

- **ALT-005**: **Description**: Frontend Blazor WebAssembly en Static Web Apps con API en Azure Functions administradas.
- **ALT-006**: **Rejection Reason**: Las funciones administradas solo soportan hasta .NET 8 y solo triggers HTTP (incompatible con .NET 11) y obligaría a una API separada, contrario a [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md).

## Implementation Notes

- **IMP-001**: Crear un Dockerfile multi-etapa (SDK para compilar, imagen runtime ASP.NET para ejecutar) y publicar la imagen desde GitHub Actions en GitHub Container Registry ([ADR-0008](./adr-0008-registro-contenedores-github-container-registry.md)).
- **IMP-002**: Configurar la Container App con ingress HTTP externo, `activeRevisionsMode: Single`, sticky sessions (`stickySessions.affinity: sticky`), `minReplicas: 0`, `maxReplicas: 1-2` y regla de escalado HTTP.
- **IMP-003**: Persistir las claves de Data Protection con `PersistKeysToDbContext` sobre Azure SQL (o Blob Storage + Key Vault) y fijar `SetApplicationName` para que todas las réplicas compartan el anillo de claves.
- **IMP-004**: Asignar la identidad administrada asignada por el usuario a la Container App y exponer su `ClientId` por configuración (p. ej. `AZURE_CLIENT_ID`) para Azure SQL y Foundry; esa misma identidad respalda la credencial federada del registro de aplicación para llamar a Microsoft Graph ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md), IMP-008).
- **IMP-005**: Las sondas de salud (health probes) no deben consultar la base de datos, para no impedir la auto-pausa de Azure SQL serverless ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **IMP-006**: Criterio de éxito: con la aplicación sin uso el número de réplicas llega a 0; tras un reinicio, los usuarios siguen autenticados (cookies válidas); el consumo mensual permanece dentro de la concesión gratuita en el uso esperado del MVP.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0003: Autenticación con Microsoft Entra ID y roles de aplicación](./adr-0003-autenticacion-entra-id-roles.md)
- **REF-003**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-004**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-005**: Facturación del plan de consumo de Azure Container Apps: https://learn.microsoft.com/azure/container-apps/billing#consumption-plan
- **REF-006**: Sticky sessions en Azure Container Apps: https://learn.microsoft.com/azure/container-apps/sticky-sessions
- **REF-007**: .NET en Azure Container Apps: https://learn.microsoft.com/azure/container-apps/dotnet-overview
- **REF-008**: Hospedaje de Blazor Server en Azure Container Apps: https://learn.microsoft.com/aspnet/core/blazor/host-and-deploy/server/?view=aspnetcore-11.0#azure-container-apps
- **REF-009**: Configuración predeterminada de Data Protection: https://learn.microsoft.com/aspnet/core/security/data-protection/configuration/default-settings?view=aspnetcore-11.0
- **REF-010**: Identidades administradas en Azure Container Apps: https://learn.microsoft.com/azure/container-apps/managed-identity
- **REF-011**: Límites de Azure App Service: https://learn.microsoft.com/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-app-service-limits
- **REF-012**: Cuotas y monitoreo de App Service: https://learn.microsoft.com/azure/app-service/web-sites-monitor
- **REF-013**: Dominios personalizados en App Service: https://learn.microsoft.com/azure/app-service/app-service-web-tutorial-custom-domain
- **REF-014**: Restricciones de funciones administradas en Static Web Apps: https://learn.microsoft.com/azure/static-web-apps/apis-functions#constraints
- **REF-015**: [ADR-0008: GitHub Container Registry como registro de imágenes de contenedor](./adr-0008-registro-contenedores-github-container-registry.md)
