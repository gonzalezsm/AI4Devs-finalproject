---
title: "ADR-0006: Asistente de IA con agente en Microsoft Foundry integrado mediante Microsoft Agent Framework"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "ia-generativa", "foundry", "agent-framework", "integracion"]
supersedes: ""
superseded_by: ""
---

# ADR-0006: Asistente de IA con agente en Microsoft Foundry integrado mediante Microsoft Agent Framework

## Status

**Accepted**

## Context

El registro de iniciativas (exclusivo de líderes) es asistido por un agente de IA generativa mediante chat. El flujo esperado es:

1. La IA saluda y solicita la idea, los entregables esperados y enlaces de referencia.
2. Si la idea es ambigua, hace preguntas para precisar el alcance.
3. Investiga el tema, mejora la redacción y genera un **borrador** con título, descripción, objetivos, entregables y fuentes.
4. El líder **revisa y edita** el borrador antes de guardarlo.

Requisitos y restricciones:

- El agente debe **vivir en Microsoft Foundry** (Foundry Agent Service), con gestión centralizada de instrucciones, modelo y herramientas (p. ej. búsqueda web/grounding para investigar el tema).
- La aplicación es un monolito Blazor Interactive Server en .NET 11 con capas ([ADR-0001](./adr-0001-monolito-blazor-interactive-server.md), [ADR-0002](./adr-0002-arquitectura-en-capas.md)) y se autentica ante servicios de Azure con identidad administrada ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)).
- Inicialmente se mencionó "Microsoft Copilot SDK 2.0". Tras el análisis: el GitHub Copilot SDK está orientado a agentes de programación y requiere el runtime y la autenticación de GitHub Copilot; Microsoft 365 Agents SDK se orienta a Copilot Studio y canales de Microsoft 365. Ninguno encaja con un asistente embebido en una aplicación web propia respaldado por un agente de Foundry.
- Microsoft recomienda **Microsoft Agent Framework** (SDK open source para .NET) como capa de orquestación para agentes de Foundry.
- Los agentes de Foundry facturan los tokens del modelo y las herramientas que usan (p. ej. búsqueda).

## Decision

- El agente se define y opera en **Microsoft Foundry (Foundry Agent Service)**: instrucciones, modelo y herramientas (incluida búsqueda web/grounding) se gestionan en el proyecto de Foundry.
- La aplicación lo consume con **Microsoft Agent Framework (.NET)** sobre `AIProjectClient` (Azure.AI.Projects), desde la capa **Infrastructure**, implementando un puerto definido en **Application** (p. ej. `IAsistenteIniciativas`) ([ADR-0002](./adr-0002-arquitectura-en-capas.md)).
- **Autenticación**: identidad administrada de la aplicación (`DefaultAzureCredential` / `ManagedIdentityCredential`) con el rol RBAC **"Foundry User"** sobre el proyecto de Foundry; sin claves de API.
- **Conversaciones por sesión de chat**: cada sesión del asistente se asocia a una conversación del agente.
- **Streaming** de respuestas hacia el componente de chat en Blazor Server.
- **Salida estructurada** del borrador (título, descripción, objetivos, entregables, fuentes) para poblar el formulario editable.
- **Humano en el bucle**: el líder revisa y edita el borrador antes de guardar; nada generado se persiste sin su confirmación.
- **Persistencia mínima**: la conversación es efímera; solo se persiste la iniciativa final (y opcionalmente el identificador de conversación).

## Consequences

### Positive

- **POS-001**: Gestión centralizada del agente en Foundry: instrucciones, modelo y herramientas pueden ajustarse sin redesplegar la aplicación.
- **POS-002**: Sin secretos: la aplicación se autentica con identidad administrada y RBAC de mínimo privilegio ("Foundry User").
- **POS-003**: El puerto en Application aísla al resto del sistema del SDK concreto, facilitando pruebas con dobles y un eventual cambio de proveedor.
- **POS-004**: Experiencia de usuario fluida gracias al streaming sobre el circuito de Blazor Server y a la salida estructurada que rellena el formulario directamente.
- **POS-005**: La revisión humana obligatoria y las fuentes citadas mitigan el riesgo de contenido impreciso en las iniciativas publicadas.

### Negative

- **NEG-001**: Costo variable por uso (tokens del modelo y herramientas como búsqueda), único componente del sistema sin costo cero garantizado; requiere monitoreo.
- **NEG-002**: Latencia apreciable en respuestas que involucran investigación/búsqueda, sumada al posible arranque en frío de la aplicación.
- **NEG-003**: El contenido generado puede ser impreciso o inventado; la calidad depende de la revisión del líder y de la verificación de las fuentes.
- **NEG-004**: Dependencia de servicios y SDKs en evolución (algunas APIs con avisos de preview), con riesgo de cambios incompatibles.
- **NEG-005**: Riesgo de prompt injection a través de los enlaces o textos aportados por el usuario que el agente consulta.

## Alternatives Considered

### Llamada directa a un modelo (Azure OpenAI chat completions)

- **ALT-001**: **Description**: Invocar directamente la API de chat completions de un modelo desplegado, con las instrucciones y la lógica de herramientas en el código de la aplicación.
- **ALT-002**: **Rejection Reason**: Incumple el requisito de que el agente viva en Foundry con gestión centralizada de instrucciones y herramientas; traslada a la aplicación la orquestación de herramientas como la búsqueda.

### SDK directo Azure.AI.Projects sin Agent Framework

- **ALT-003**: **Description**: Usar únicamente el SDK de Foundry (Azure.AI.Projects) para crear conversaciones y ejecutar el agente.
- **ALT-004**: **Rejection Reason**: Es técnicamente válido, pero ofrece menor nivel de abstracción y portabilidad que Agent Framework, que Microsoft recomienda como capa de orquestación.

### GitHub Copilot SDK

- **ALT-005**: **Description**: Construir el asistente sobre el SDK de GitHub Copilot (la mención inicial de "Microsoft Copilot SDK 2.0").
- **ALT-006**: **Rejection Reason**: Está orientado a agentes de programación y requiere el runtime y la autenticación de GitHub Copilot, lo cual no encaja con un asistente de negocio embebido en una aplicación interna.

### Microsoft 365 Agents SDK / Copilot Studio

- **ALT-007**: **Description**: Construir el agente en Copilot Studio o con Microsoft 365 Agents SDK y embeberlo en la aplicación.
- **ALT-008**: **Rejection Reason**: Se orienta a Copilot Studio y a canales de Microsoft 365; no cumple el requisito de que el agente viva en Foundry y complica la salida estructurada hacia el formulario de la aplicación.

## Implementation Notes

- **IMP-001**: Crear el proyecto de Foundry, desplegar el modelo y definir el agente con sus instrucciones (flujo: saludo, solicitud de idea/entregables/enlaces, preguntas de precisión, investigación, borrador) y herramientas de búsqueda/grounding.
- **IMP-002**: Asignar el rol "Foundry User" sobre el proyecto de Foundry a la identidad administrada asignada por el usuario de la Container App ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)); en desarrollo local, al desarrollador.
- **IMP-003**: Definir en Application el puerto `IAsistenteIniciativas` con operaciones para iniciar conversación, enviar mensaje con respuesta en streaming (`IAsyncEnumerable<...>`) y obtener el borrador estructurado (DTO con título, descripción, objetivos, entregables y fuentes). Implementarlo en Infrastructure con Agent Framework + `AIProjectClient`.
- **IMP-004**: Validar la salida estructurada contra el esquema esperado antes de poblar el formulario; ante fallos de formato, solicitar reintento al agente o permitir edición manual.
- **IMP-005**: Mitigar prompt injection: instrucciones del agente que traten el contenido de enlaces como datos no confiables, sin herramientas con efectos laterales, y revisión humana obligatoria antes de guardar.
- **IMP-006**: Restringir el asistente al rol `Lider` ([ADR-0003](./adr-0003-autenticacion-entra-id-roles.md)) tanto en la UI como en el servicio de Application, y monitorear consumo de tokens/costos en Foundry (presupuestos o alertas de costo).
- **IMP-007**: Criterio de éxito: un líder obtiene un borrador estructurado completo en una conversación, lo edita y lo guarda; colaboradores no pueden invocar el asistente; no hay claves de API en configuración.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-003**: [ADR-0003: Autenticación con Microsoft Entra ID y roles de aplicación](./adr-0003-autenticacion-entra-id-roles.md)
- **REF-004**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-005**: Tutorial de agente de IA en aplicación web con Foundry (.NET): https://learn.microsoft.com/azure/app-service/tutorial-ai-agent-web-app-semantic-kernel-foundry-dotnet
- **REF-006**: Documentación de Microsoft Foundry: https://learn.microsoft.com/azure/foundry/
- **REF-007**: SDKs de Foundry: https://learn.microsoft.com/azure/foundry/how-to/develop/sdk-overview
- **REF-008**: Microsoft Agent Framework: https://learn.microsoft.com/agent-framework/overview/agent-framework-overview
- **REF-009**: Facturación de agentes en Foundry: https://learn.microsoft.com/azure/foundry/concepts/billing-concepts#how-agents-are-billed
- **REF-010**: Integración de GitHub Copilot con Agent Framework: https://learn.microsoft.com/agent-framework/integrations/by-component/agent-services/github-copilot
- **REF-011**: Integración de Copilot Studio en aplicaciones web/nativas: https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/integrate-copilot-studio-web-native-apps
