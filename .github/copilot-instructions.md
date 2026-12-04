# Instrucciones para Copilot

## Decisiones de arquitectura (ADR)

- Registra cada decisión de arquitectura como un ADR en el directorio `docs/adr/`.
- Genera los ADR con el agente `.github/agents/adr-generator.agent.md`, siguiendo su formato y convención de nombres (`adr-NNNN-titulo-de-la-decision.md`).
- Antes de crear un ADR, revisa los existentes en `docs/adr/` para usar el siguiente número consecutivo y relacionar decisiones previas.
- Al crear o reemplazar un ADR, actualiza la tabla de ADRs vigentes de esta sección.

### Lectura obligatoria de ADRs según la tarea

Antes de planificar o escribir código, identifica en la tabla las situaciones que aplican a la tarea y **lee completos los ADR correspondientes**. Si una tarea aplica a varias situaciones, lee todos los ADR indicados.

- Respeta las decisiones y las notas de implementación (IMP) de los ADR leídos.
- Si la tarea exige contradecir un ADR, detente e informa al usuario. Para cambiar la decisión, crea un ADR nuevo que reemplace al anterior (`supersedes`/`superseded_by`); no la cambies de forma implícita en el código.

| ADR | Decisión | Consultar obligatoriamente cuando la tarea… |
|---|---|---|
| [ADR-0001](../docs/adr/adr-0001-monolito-blazor-interactive-server.md) | Monolito Blazor Web App (.NET 11) en modo Interactive Server, sin API separada | Cree o modifique componentes o páginas Blazor; elija el modo de renderizado; proponga exponer endpoints o una API; o cree la solución o los proyectos. |
| [ADR-0002](../docs/adr/adr-0002-arquitectura-en-capas.md) | Capas Domain, Application, Infrastructure y Web, con regla de dependencias | Agregue cualquier clase, servicio, entidad, interfaz o referencia entre proyectos; implemente un caso de uso; o decida dónde va la lógica de negocio o la autorización. |
| [ADR-0003](../docs/adr/adr-0003-autenticacion-entra-id-roles.md) | Microsoft Entra ID (single tenant), rol de aplicación `Lider` asignado a un grupo y búsqueda de personas con Graph (`User.ReadBasic.All` delegado) | Toque inicio de sesión, autorización, políticas, roles, el usuario actual o una funcionalidad exclusiva de líderes; configure el registro de la aplicación en Entra o sus credenciales; o consulte Microsoft Graph o seleccione personas para una postulación. |
| [ADR-0010](../docs/adr/adr-0010-hosting-container-apps-replica-unica-sin-persistir-llaves.md) | Azure Container Apps (plan de consumo) con escala a cero, una sola réplica y claves de Data Protection sin persistir (reemplaza a ADR-0004) | Trabaje en el Dockerfile, el despliegue, la infraestructura como código, las sondas de salud, el escalado, Data Protection o la configuración del entorno en Azure. |
| [ADR-0005](../docs/adr/adr-0005-azure-sql-identidad-administrada.md) | Azure SQL (oferta gratuita, auto-pausa) con autenticación Entra mediante identidad administrada | Toque EF Core, el `DbContext`, las migraciones, las cadenas de conexión, los permisos de base de datos, los procesos en segundo plano o cualquier acceso periódico a datos. |
| [ADR-0006](../docs/adr/adr-0006-asistente-ia-foundry-agent-framework.md) | Agente en Microsoft Foundry consumido con Microsoft Agent Framework | Trabaje en el registro de iniciativas asistido por IA, el chat, el borrador generado, prompts o instrucciones del agente, o la integración con Foundry. |
| [ADR-0007](../docs/adr/adr-0007-integracion-power-automate-outbox.md) | Eventos de dominio y Outbox para la futura integración con Power Automate | Modifique cambios de estado de iniciativas o el registro de postulaciones, eventos de dominio o de integración, la tabla Outbox o integraciones con Power Automate o Teams. |
| [ADR-0008](../docs/adr/adr-0008-registro-contenedores-github-container-registry.md) | GitHub Container Registry (ghcr.io) para las imágenes de contenedor | Cree o modifique workflows de GitHub Actions, la publicación o el etiquetado de imágenes, la configuración de registro o secretos de la Container App, o las credenciales de extracción. |
| [ADR-0009](../docs/adr/adr-0009-libreria-componentes-ui-radzen-blazor.md) | Radzen.Blazor como librería de componentes UI, con tema propio basado en el prototipo | Cree o modifique la interfaz, componentes visuales, estilos, tema, diálogos o paneles laterales, el chat del asistente, el selector de personas, o agregue cualquier paquete de componentes UI. |
