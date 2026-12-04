---
title: "ADR-0007: Integración futura con Power Automate mediante eventos de dominio, patrón Outbox y publicador de eventos de integración"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "integracion", "power-automate", "outbox", "eventos"]
supersedes: ""
superseded_by: ""
---

# ADR-0007: Integración futura con Power Automate mediante eventos de dominio, patrón Outbox y publicador de eventos de integración

## Status

**Accepted**

## Context

La integración con Power Automate está **fuera del alcance del MVP**, pero el responsable del proyecto pidió **contemplarla en el diseño** para no requerir cambios estructurales más adelante. Los flujos de Power Automate **no viven en este repositorio**.

Escenarios previstos:

1. Cuando una iniciativa pasa al estado **"En selección"**, un flujo publica la iniciativa en un canal de Microsoft Teams.
2. Cuando una persona o un equipo **se postula**, un flujo notifica a los líderes y envía un correo de confirmación a las personas incluidas en la postulación.

Restricciones relevantes:

- La base de datos solo admite autenticación Entra con identidad administrada y mínimo privilegio ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)); abrirla a un servicio externo como Power Automate contradice ese modelo.
- Azure SQL serverless solo entra en auto-pausa sin sesiones activas ni CPU; no se permite polling continuo contra la base de datos ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- Una llamada HTTP directa a un flujo puede fallar después de confirmar la transacción, provocando la pérdida del evento.
- La arquitectura en capas ([ADR-0002](./adr-0002-arquitectura-en-capas.md)) permite definir puertos en Application con implementaciones intercambiables en Infrastructure.

## Decision

- El **dominio emite eventos de dominio** en las transiciones relevantes: `IniciativaPasoAEnSeleccion` y `PostulacionRegistrada`.
- Al guardar cambios, los eventos se convierten en **eventos de integración** y se escriben en una **tabla Outbox en la misma transacción** de EF Core que el cambio de negocio.
- En Application se define la interfaz **`IIntegrationEventPublisher`**:
  - **MVP**: implementación **no-op** (no publica nada; los registros del Outbox se marcan como procesados o simplemente se acumulan según se decida en la implementación).
  - **Futuro**: implementación que invoca por HTTPS un flujo de Power Automate con disparador **"When an HTTP request is received"**, con la URL/secreto almacenados en configuración segura.
- **Despacho del Outbox compatible con la auto-pausa de Azure SQL**: se ejecuta tras confirmar la transacción, dentro de la misma petición de usuario, y/o mediante reintentos acotados disparados por actividad; **no** se usa polling continuo en segundo plano.
- Los contratos de eventos de integración se versionan y son independientes del esquema de la base de datos.

Justificación: no se expone la base de datos a Power Automate, se ofrecen contratos de eventos estables y se garantiza la entrega confiable (los eventos no se pierden si el flujo falla, porque quedan persistidos en el Outbox para reintento).

## Consequences

### Positive

- **POS-001**: Entrega confiable: el evento y el cambio de negocio se confirman atómicamente; si el flujo falla, el evento permanece en el Outbox para reintentarse.
- **POS-002**: Desacoplamiento: Power Automate depende de contratos de eventos estables y no del esquema de la base de datos.
- **POS-003**: Seguridad: la base de datos no se abre a servicios externos, manteniendo el modelo de [ADR-0005](./adr-0005-azure-sql-identidad-administrada.md).
- **POS-004**: Activar la integración en el futuro se reduce a implementar y registrar un nuevo `IIntegrationEventPublisher`, sin cambios en dominio ni en casos de uso.
- **POS-005**: El mecanismo es reutilizable para otros destinos (p. ej. Azure Service Bus o Event Grid) si la integración evoluciona.

### Negative

- **NEG-001**: El disparador HTTP "When an HTTP request is received" y el conector de SQL Server de Power Automate son conectores **Premium** y requieren licencia Power Automate Premium. **Validado (2026-12-04)**: la organización cuenta con licencias Power Automate Premium.
- **NEG-002**: Complejidad adicional en el MVP (eventos de dominio, tabla Outbox, despachador) para una funcionalidad que aún no se usa.
- **NEG-003**: Sin polling continuo, un evento cuyo envío falló solo se reintenta cuando hay nueva actividad de usuario, por lo que la entrega puede retrasarse en periodos de inactividad.
- **NEG-004**: La entrega es "al menos una vez": los flujos de Power Automate deben tolerar eventos duplicados (idempotencia por identificador de evento).
- **NEG-005**: La URL del disparador HTTP de Power Automate actúa como credencial y debe protegerse y rotarse; su filtración permitiría invocar el flujo.

## Alternatives Considered

### Disparador del conector SQL de Power Automate

- **ALT-001**: **Description**: Usar los disparadores "When an item is created/modified" del conector de SQL Server para reaccionar a cambios en las tablas.
- **ALT-002**: **Rejection Reason**: Acopla los flujos al esquema de la base de datos y requiere acceso de red y credenciales hacia Azure SQL, contrario a [ADR-0005](./adr-0005-azure-sql-identidad-administrada.md); además, el sondeo del conector interferiría con la auto-pausa.

### Azure Service Bus o Event Grid

- **ALT-003**: **Description**: Publicar los eventos en un broker de mensajería de Azure y que Power Automate (u otros consumidores) se suscriban.
- **ALT-004**: **Rejection Reason**: Añade costo y complejidad no justificados para el MVP; queda como posible evolución reutilizando el mismo puerto `IIntegrationEventPublisher`.

### Llamada HTTP directa sin Outbox

- **ALT-005**: **Description**: Invocar el flujo de Power Automate directamente desde el caso de uso después de guardar.
- **ALT-006**: **Rejection Reason**: Si la llamada falla tras confirmar la transacción, el evento se pierde; no hay garantía de entrega.

### No considerar la integración ahora

- **ALT-007**: **Description**: Posponer cualquier diseño de integración hasta que se necesite.
- **ALT-008**: **Rejection Reason**: El responsable pidió explícitamente contemplarla en el diseño; incorporarla después implicaría cambios en el dominio y en la persistencia.

## Implementation Notes

- **IMP-001**: En Domain, las entidades `Iniciativa` y `Postulacion` registran eventos de dominio en una colección interna al ejecutar la transición o el registro correspondiente.
- **IMP-002**: En Infrastructure, un interceptor de `SaveChanges` (o la unidad de trabajo) convierte los eventos de dominio en mensajes del Outbox (id, tipo, versión de contrato, payload JSON, fecha de creación, fecha de procesamiento, intentos) dentro de la misma transacción.
- **IMP-003**: Tras confirmar la transacción, el caso de uso invoca el despacho de los mensajes pendientes mediante `IIntegrationEventPublisher`; los fallos se registran y se reintentan de forma acotada en peticiones posteriores. No crear `BackgroundService` con polling contra la base de datos ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)).
- **IMP-004**: En el MVP registrar la implementación no-op. En el futuro, implementar el publicador HTTP con `HttpClient` + políticas de reintento, y almacenar la URL del flujo como secreto (secreto de Container App o Key Vault), nunca en el repositorio.
- **IMP-005**: Incluir en cada evento un identificador único para que los flujos implementen idempotencia; documentar los contratos (`IniciativaPasoAEnSeleccion`, `PostulacionRegistrada`) para el equipo que construya los flujos.
- **IMP-006**: Asignar licencias Power Automate Premium (ya disponibles en la organización, NEG-001) a las cuentas propietarias de los flujos antes de activar la integración.
- **IMP-007**: Criterio de éxito: en el MVP, cada transición a "En selección" y cada postulación generan un registro en el Outbox en la misma transacción; al activar el publicador HTTP, los flujos reciben los eventos sin cambios en Domain ni Application.

## References

- **REF-001**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-002**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-003**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-004**: Patrón Transactional Outbox (ejemplo de Microsoft con Cosmos DB; el patrón es aplicable a Azure SQL + EF Core): https://learn.microsoft.com/azure/architecture/databases/guide/transactional-outbox-cosmos
- **REF-005**: Eventos de dominio en .NET: https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation
- **REF-006**: Autenticación OAuth para disparadores de solicitud HTTP en Power Automate (opción para proteger el disparador además de la URL): https://learn.microsoft.com/power-automate/oauth-authentication
