---
title: "ADR-0002: Separación en capas Domain, Application, Infrastructure y Web dentro de la misma aplicación"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "capas", "clean-architecture", "dotnet"]
supersedes: ""
superseded_by: ""
---

# ADR-0002: Separación en capas Domain, Application, Infrastructure y Web dentro de la misma aplicación

## Status

**Accepted**

## Context

[ADR-0001](./adr-0001-monolito-blazor-interactive-server.md) establece una única aplicación desplegable (Blazor Web App en modo Interactive Server) sin API separada. Aun siendo un monolito, la aplicación combina responsabilidades de naturaleza distinta:

- Reglas de negocio con invariantes relevantes: transiciones válidas de estado de una iniciativa (Pendiente → En selección → En curso → Finalizada), postulaciones individuales o en equipo, aprobación/rechazo, asignación y plazo estimado.
- Reglas de autorización por rol: solo los líderes registran/editan iniciativas y aprueban/rechazan postulaciones; cualquier colaborador puede consultar el panel y postularse ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md)).
- Integraciones externas: Azure SQL mediante EF Core ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)), agente de IA en Microsoft Foundry ([ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)) y, a futuro, Power Automate vía eventos de integración ([ADR-0007](./adr-0007-integracion-power-automate-outbox.md)).

Sin una separación explícita, la lógica de negocio tiende a dispersarse en los componentes Blazor, la autorización queda solo en la UI y se dificulta probar, sustituir proveedores (p. ej. el de IA) o exponer una API en el futuro. El responsable del proyecto tomó la decisión explícita de que **sí debe existir separación de capas**, aunque sea una única aplicación desplegable.

## Decision

La solución se organiza en cuatro proyectos (capas) dentro del mismo artefacto desplegable:

- **Domain**: entidades (Iniciativa, Postulación, Equipo y sus miembros, estados), objetos de valor, reglas de negocio e invariantes (p. ej. transiciones de estado válidas) y eventos de dominio. No depende de ningún otro proyecto ni de librerías de infraestructura. *Nota: "Equipo" no es una entidad; los miembros pertenecen a la postulación (personas del directorio de Entra seleccionadas individualmente), según el modelo de datos del README (sección 3).*
- **Application**: casos de uso / servicios de aplicación, DTOs, validación de entrada, **autorización a nivel de caso de uso** (verificar el rol `Lider` en el servicio y no solo en la UI) y las interfaces (puertos) que necesita: repositorios o abstracción del `DbContext`, el agente de IA (`IAsistenteIniciativas` o similar) y el publicador de eventos de integración (`IIntegrationEventPublisher`).
- **Infrastructure**: implementación de los puertos: EF Core + Azure SQL, cliente del agente de Foundry con Microsoft Agent Framework, tabla y despacho de Outbox, persistencia de claves de Data Protection (descartada por [ADR-0010](./adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md)) y configuración de identidad administrada.
- **Web (presentación)**: componentes Blazor, autenticación/autorización con Microsoft.Identity.Web y raíz de composición (inyección de dependencias).

Regla de dependencias:

- Web → Application → Domain.
- Infrastructure → Application y Domain.
- Domain no depende de nadie.
- Web referencia a Infrastructure únicamente para registrar servicios en la raíz de composición.

Justificación: separa reglas de negocio de detalles técnicos, permite probar dominio y casos de uso sin base de datos, centraliza la autorización en la capa de aplicación y deja preparada la reutilización de Application si en el futuro se expone una API.

## Consequences

### Positive

- **POS-001**: Testabilidad: las reglas de dominio y los casos de uso pueden cubrirse con pruebas unitarias sin base de datos, sin red y sin el agente de IA (usando dobles de los puertos).
- **POS-002**: Seguridad en profundidad: la autorización por rol se aplica en los servicios de Application, de modo que una omisión en la UI no permite operaciones de líder a un colaborador.
- **POS-003**: Evolución: si se requiere una API HTTP u otro cliente, se pueden exponer los mismos casos de uso de Application sin reescribir la lógica de negocio.
- **POS-004**: Sustituibilidad: el proveedor de IA, el mecanismo de publicación de eventos (no-op hoy, Power Automate mañana) o el almacenamiento pueden cambiar implementando los puertos en Infrastructure.
- **POS-005**: Reglas de negocio explícitas y centralizadas en Domain (p. ej. transiciones de estado), lo que reduce inconsistencias entre pantallas.

### Negative

- **NEG-001**: Más proyectos, referencias y ceremonia (interfaces, DTOs, mapeos) para una aplicación pequeña, con mayor tiempo inicial de desarrollo.
- **NEG-002**: Riesgo de capas "pasamanos" (servicios que solo delegan sin agregar valor), lo que añade indirección sin beneficio.
- **NEG-003**: Requiere disciplina para respetar la regla de dependencias; sin controles automáticos es fácil introducir referencias indebidas (p. ej. Domain usando EF Core).
- **NEG-004**: Ciertas decisiones de EF Core (configuración de entidades, propiedades de navegación, constructores privados) pueden tensionar la pureza del modelo de dominio y requieren compromisos pragmáticos.

## Alternatives Considered

### Proyecto único sin capas

- **ALT-001**: **Description**: Toda la lógica (UI, reglas de negocio y acceso a datos) en el proyecto Blazor, con componentes que usan el `DbContext` directamente.
- **ALT-002**: **Rejection Reason**: Mezcla responsabilidades de UI y datos, dificulta las pruebas unitarias, deja la autorización solo en la UI y complica evolucionar hacia una API; contradice la decisión explícita del responsable.

### Vertical Slice Architecture

- **ALT-003**: **Description**: Organizar el código por funcionalidades (slices) que contienen su propio flujo de punta a punta, con mínima abstracción compartida.
- **ALT-004**: **Rejection Reason**: Es una opción válida para aplicaciones de este tamaño, pero el responsable prefiere capas explícitas con una regla de dependencias clara.

### Microservicios o API separada

- **ALT-005**: **Description**: Dividir el sistema en servicios independientes o separar frontend y backend mediante una API.
- **ALT-006**: **Rejection Reason**: Rechazado por [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md): agrega complejidad, costo y superficie expuesta sin beneficio para el alcance del MVP.

## Implementation Notes

- **IMP-001**: Estructura sugerida: `src/Semillero.Domain`, `src/Semillero.Application`, `src/Semillero.Infrastructure`, `src/Semillero.Web`, y proyectos de prueba `tests/Semillero.Domain.Tests`, `tests/Semillero.Application.Tests` (nombres orientativos).
- **IMP-002**: Cada capa expone un método de extensión para registro en DI (p. ej. `AddApplication()`, `AddInfrastructure(configuration)`), invocado desde `Program.cs` en Web.
- **IMP-003**: Los servicios de Application reciben el usuario actual mediante una abstracción (p. ej. `ICurrentUser` con identificador y roles), implementada en Web a partir del `AuthenticationState`/claims, y validan el rol `Lider` antes de ejecutar operaciones restringidas.
- **IMP-004**: Considerar como opción pruebas de arquitectura (p. ej. NetArchTest) que fallen si Domain referencia a Application/Infrastructure o si Application referencia a Infrastructure.
- **IMP-005**: Evitar capas pasamanos: los servicios de Application deben orquestar el caso de uso (autorizar, validar, invocar dominio, persistir y registrar eventos), no solo delegar.
- **IMP-006**: Criterio de éxito: las pruebas de dominio y aplicación se ejecutan sin infraestructura externa y no existen referencias que violen la regla de dependencias.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0003: Autenticación con Microsoft Entra ID y roles de aplicación](./adr-0003-autenticacion-entra-id-roles.md)
- **REF-003**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-004**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-005**: [ADR-0007: Integración futura con Power Automate mediante Outbox](./adr-0007-integracion-power-automate-outbox.md)
- **REF-006**: Principios de arquitectura comunes en aplicaciones .NET: https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- **REF-007**: NetArchTest (pruebas de arquitectura para .NET): https://github.com/BenMorris/NetArchTest
