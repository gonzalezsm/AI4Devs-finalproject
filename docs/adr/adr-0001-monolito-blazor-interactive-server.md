---
title: "ADR-0001: Aplicación web monolítica con .NET 11, Blazor Interactive Server, Azure SQL y EF Core"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "dotnet", "blazor", "monolito", "stack"]
supersedes: ""
superseded_by: ""
---

# ADR-0001: Aplicación web monolítica con .NET 11, Blazor Interactive Server, Azure SQL y EF Core

## Status

**Accepted**

## Context

"Semillero de investigación e innovación" es una aplicación web interna de la organización. Los líderes registran iniciativas de investigación (título, descripción, objetivos, entregables y fuentes) asistidos por un agente de IA generativa vía chat; los colaboradores exploran las iniciativas y se postulan de forma individual o en equipo; los líderes aprueban o rechazan postulaciones, asignan la iniciativa y un plazo estimado. Existe un panel por estados (Pendiente, En selección, En curso, Finalizada) con histórico consultable.

Fuerzas y restricciones que influyen en la decisión:

- La aplicación es relativamente sencilla y forma parte de un proyecto de curso (AI4Devs), con un equipo muy reducido.
- Existe un requisito de costo muy bajo (idealmente cero cuando no se usa).
- El responsable del proyecto prefiere el ecosistema .NET y Azure SQL Database.
- Se debe decidir si la interfaz y la lógica de negocio se separan en una API independiente o si se construye una única aplicación desplegable.
- En Blazor, los modos de render WebAssembly y Auto ejecutan componentes en el navegador; los componentes que usan render Auto o WebAssembly deben compilarse en un proyecto cliente separado y no pueden acceder directamente a la base de datos, por lo que obligan a exponer una API.
- En el modo Interactive Server, los componentes se ejecutan en el servidor y la interacción con el navegador se realiza mediante una conexión en tiempo real (SignalR, preferentemente sobre WebSockets); el código de acceso a datos nunca se descarga al navegador.
- Versiones de .NET: .NET 11 es una versión STS soportada hasta noviembre de 2028; .NET 10 es LTS, también soportada hasta noviembre de 2028. Para el horizonte del proyecto ambas son equivalentes en ventana de soporte.

## Decision

Se construye una **única aplicación web (monolito)** con:

- **.NET 11** como plataforma (preferencia del responsable; ventana de soporte equivalente a .NET 10 LTS para este proyecto).
- **Blazor Web App** con modo de render **Interactive Server** de forma global (no se usan los modos WebAssembly ni Auto).
- **Azure SQL Database** como base de datos relacional (ver [ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **Entity Framework Core** como tecnología de acceso a datos.
- **Sin API separada** entre frontend y backend: los componentes Blazor invocan directamente los servicios de aplicación dentro del mismo proceso.

Justificación:

- Una API separada no aporta seguridad adicional real cuando la UI es Interactive Server, porque la lógica y el acceso a datos permanecen en el servidor y nunca se descargan al navegador.
- Usar WebAssembly o Auto obligaría a crear un proyecto cliente separado y exponer una API (con CORS, emisión/validación de tokens y contratos HTTP), multiplicando el código sin beneficio para el alcance actual.
- Un único despliegue minimiza infraestructura, costo y carga operativa, alineado con el requisito de costo mínimo.
- La posibilidad de exponer endpoints en el futuro se preserva mediante la separación en capas descrita en [ADR-0002](./adr-0002-arquitectura-en-capas.md).

## Consequences

### Positive

- **POS-001**: Menor cantidad de código y artefactos: no hay proyecto cliente WebAssembly, ni API HTTP, ni contratos/DTOs duplicados entre cliente y servidor.
- **POS-002**: La lógica de negocio, el acceso a datos y los secretos de integración permanecen siempre en el servidor; no se expone una superficie de API pública adicional que proteger.
- **POS-003**: Un único artefacto desplegable simplifica CI/CD, observabilidad y hosting de bajo costo (ver [ADR-0004](./adr-0004-hosting-azure-container-apps.md)).
- **POS-004**: Carga inicial rápida en el navegador (no se descarga el runtime de .NET en WebAssembly) y acceso directo a EF Core desde los servicios de aplicación.
- **POS-005**: Facilita el streaming de respuestas del agente de IA al componente de chat a través del circuito de Blazor Server (ver [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)).

### Negative

- **NEG-001**: Blazor Server mantiene el estado de cada circuito en la memoria del servidor; el consumo de memoria crece con el número de usuarios concurrentes.
- **NEG-002**: Depende de una conexión SignalR persistente (preferentemente WebSockets); cada interacción implica un viaje de ida y vuelta al servidor, por lo que la latencia de red afecta directamente la experiencia de usuario y una desconexión requiere reconexión del circuito.
- **NEG-003**: Al escalar a más de una réplica se requiere afinidad de sesión (sticky sessions), lo que condiciona las opciones de hosting y de despliegue (revisión única en Azure Container Apps).
- **NEG-004**: Si en el futuro se necesitan otros clientes (móvil, integraciones externas), habrá que exponer endpoints HTTP; el impacto se mitiga reutilizando la capa Application ([ADR-0002](./adr-0002-arquitectura-en-capas.md)).
- **NEG-005**: .NET 11 es una versión STS; si el proyecto se extiende más allá de noviembre de 2028 será necesario actualizar de versión mayor.

## Alternatives Considered

### Blazor WebAssembly + API separada

- **ALT-001**: **Description**: Interfaz Blazor WebAssembly ejecutada en el navegador que consume una API ASP.NET Core independiente con acceso a Azure SQL.
- **ALT-002**: **Rejection Reason**: Aumenta la superficie expuesta (API pública), requiere configurar CORS, adquisición y validación de tokens para la API, y duplica modelos/contratos; no aporta beneficio de seguridad para este caso y eleva el esfuerzo de desarrollo.

### Blazor con modo de render Auto

- **ALT-003**: **Description**: Render inicial en servidor y posterior ejecución en WebAssembly cuando el runtime está descargado.
- **ALT-004**: **Rejection Reason**: Los componentes con render Auto deben compilarse en un proyecto cliente separado y no pueden acceder directamente a la base de datos, por lo que exigen igualmente una API; agrega complejidad sin necesidad para una aplicación interna sencilla.

### SPA en JavaScript (React/Angular/Vue) + API .NET

- **ALT-005**: **Description**: Frontend SPA en un framework JavaScript con una API ASP.NET Core como backend.
- **ALT-006**: **Rejection Reason**: Fuera de la preferencia de stack del responsable (.NET de extremo a extremo); implica dos tecnologías, dos proyectos y una API pública que proteger.

### Mantener .NET 10 LTS

- **ALT-007**: **Description**: Usar .NET 10 (LTS) en lugar de .NET 11 (STS).
- **ALT-008**: **Rejection Reason**: Ambas versiones tienen soporte hasta noviembre de 2028, por lo que son equivalentes para el horizonte del proyecto; se elige .NET 11 por preferencia del responsable.

## Implementation Notes

- **IMP-001**: Crear la solución con la plantilla Blazor Web App configurando interactividad global en modo Server (`AddInteractiveServerComponents` / `AddInteractiveServerRenderMode`), sin proyecto `.Client`.
- **IMP-002**: Los componentes Blazor no deben usar `DbContext` directamente; deben invocar servicios de la capa Application ([ADR-0002](./adr-0002-arquitectura-en-capas.md)). Usar `IDbContextFactory` o servicios con ciclo de vida adecuado para evitar `DbContext` de larga vida dentro del circuito.
- **IMP-003**: Configurar el hosting con WebSockets habilitados y afinidad de sesión cuando haya más de una réplica ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)); persistir las claves de Data Protection en un almacén centralizado. *Nota: la persistencia de claves quedó descartada por [ADR-0010](./adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md).*
- **IMP-004**: Personalizar la UI de reconexión de Blazor para informar al usuario cuando el circuito se pierde (por ejemplo, tras el arranque en frío o un reinicio).
- **IMP-005**: Criterio de éxito: la aplicación se despliega como un único contenedor, todas las funcionalidades del MVP funcionan sin API HTTP pública y la latencia percibida en interacciones es aceptable para usuarios internos.

## References

- **REF-001**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-002**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-003**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-004**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-005**: Política de soporte de .NET: https://learn.microsoft.com/dotnet/core/releases-and-support
- **REF-006**: Modos de render de Blazor: https://learn.microsoft.com/aspnet/core/blazor/components/render-modes?view=aspnetcore-11.0
- **REF-007**: Guía de SignalR en Blazor: https://learn.microsoft.com/aspnet/core/blazor/fundamentals/signalr?view=aspnetcore-11.0
