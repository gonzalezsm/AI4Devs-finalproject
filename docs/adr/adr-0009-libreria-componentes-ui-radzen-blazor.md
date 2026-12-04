---
title: "ADR-0009: Librería de componentes UI: Radzen.Blazor con tema propio basado en el prototipo"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "ui", "blazor", "radzen", "componentes", "diseño", "accesibilidad"]
supersedes: ""
superseded_by: ""
---

# ADR-0009: Librería de componentes UI: Radzen.Blazor con tema propio basado en el prototipo

## Status

**Accepted**

## Context

"Semillero de investigación e innovación" es una aplicación web interna en la que los líderes registran iniciativas de investigación asistidos por un agente de IA, los colaboradores se postulan de forma individual o en equipo y los líderes aprueban o rechazan las postulaciones. Las iniciativas transitan por los estados **Pendiente**, **En selección**, **En curso** y **Finalizada**.

Decisiones previas que condicionan esta:

- [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md): monolito Blazor Web App sobre .NET 11 con modo de render **Interactive Server** global.
- [ADR-0002](./adr-0002-arquitectura-en-capas.md): separación en capas Domain, Application, Infrastructure y Web.
- [ADR-0003](./adr-0003-autenticacion-entra-id-roles.md): autenticación con Microsoft Entra ID y rol de aplicación `Lider`.
- [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md): agente en Microsoft Foundry consumido con **Microsoft Agent Framework**, con respuestas en **streaming** y **salida estructurada** del borrador.

Existe un **prototipo conceptual** (https://semillero-micompania-lab.frilleddock16.chatgpt.site), construido con HTML, CSS y JavaScript sin framework, que define una identidad visual propia:

- **Tokens CSS**: `--ink` #233530, `--muted` #78817d, `--green` #236451, `--light` #e6f0e9, `--line` #e5e9e5, `--bg` #f7f8f6. Barra lateral verde oscuro #172e2b de 208px. Botón primario con fondo #bcd7ae, texto verde oscuro, radio de 7px y peso 650. Tarjetas blancas con borde de 1px #e0e6dd, radio de 10px y sin sombra.
- **Tipografías**: DM Sans (cuerpo) y Manrope (títulos, pesos 600–750).
- **Etiquetas de estado** (radio de 4px): Pendiente #8e7d4b sobre #f5f1e6; En selección #8971a0 sobre #f1ecf7; En curso #527f98 sobre #eaf2f8; Finalizada #5a845a sobre #edf4e9.
- **Tono** plano, orgánico y editorial ("Donde las ideas echan raíces"); puntos de quiebre responsivos en 1500/1200/1000/760/420px; respeta `prefers-reduced-motion`; iconos SVG de línea; avatares con iniciales.
- **Interacciones**: navegación lateral; barra superior con búsqueda y panel de notificaciones; tarjetas KPI por estado que actúan como filtros; catálogo con pestañas por estado y contadores, búsqueda, selectores de categoría y equipo, ordenamiento, alternancia tarjeta/lista y marcador (bookmark); detalle de iniciativa en un **panel lateral derecho** (750px, fondo difuminado) con pestañas (La iniciativa, Postulaciones, Resultados, Historial); modal de confirmación con selector de fecha para "Aprobar y asignar"; modal de postulación con alternancia Individual/En equipo y motivación; **modal de IA** (~1060px) con chat a la izquierda (chips de sugerencias, preguntas de precisión, aviso de responsabilidad) y borrador editable a la derecha (título, descripción, categoría, equipo, objetivos, entregables, fuentes), con la opción "Prefiero redactarla manualmente".

Fuerzas en juego:

- El equipo es muy reducido y el costo debe ser cero o mínimo; no se justifica una licencia comercial.
- La librería debe soportar .NET 11 y funcionar correctamente en Interactive Server.
- Se requieren componentes complejos y accesibles (diálogos, paneles laterales, pestañas, tablas/listas, selectores de fecha, desplegables, notificaciones) cuyo desarrollo desde cero es costoso.
- La interfaz debe reproducir con fidelidad la identidad visual del prototipo, por lo que la librería debe ser fácilmente re-estilizable.
- El chat del asistente debe integrarse con el puerto de Application definido en [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md), basado en Agent Framework y salida estructurada.

## Decision

Se adopta **Radzen.Blazor** (NuGet 13.4.2, licencia MIT, con destinos net9 a net11) como **única librería base de componentes UI**, con un **tema propio derivado de los tokens del prototipo**:

- **Tema**: los temas de Radzen se basan en variables CSS; se crea una hoja de estilos propia que asigna los tokens del prototipo a las variables de Radzen y se cargan las tipografías **DM Sans** y **Manrope**.
- **Componentes de marca propios**: las piezas específicas de la identidad (tarjetas de iniciativa, hero, tarjetas KPI, etiquetas de estado, panel de borrador) se construyen como **componentes Razor propios con aislamiento CSS** en el proyecto Web, apoyados en primitivas de Radzen (DataGrid/DataList, Tabs, Dialog y diálogo lateral para el panel de detalle, DatePicker, DropDown, TextBox/TextArea, Notification, Badge, etc.).
- **Sin mezcla de librerías**: no se combina Radzen con una segunda librería grande de componentes.
- **Documentación**: se permite usar opcionalmente el servidor MCP de Radzen como apoyo de documentación durante el desarrollo.
- **Chat del asistente de IA**: Radzen ofrece `RadzenAIChat`, construido sobre `IChatClient` de Microsoft.Extensions.AI (streaming, llamadas a herramientas, sugerencias). Sin embargo, el agente de Foundry se consume mediante Agent Framework ([ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)) y el borrador es salida estructurada, por lo que su integración exige un adaptador (agente de Agent Framework ↔ `IChatClient`). Para el MVP se **construye un componente de chat propio siguiendo los patrones de Radzen**; se evaluará `RadzenAIChat` con un adaptador en un **spike corto**, y se permite adoptarlo si el spike tiene éxito sin romper las decisiones de [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md).
- **Selección de miembros de equipo**: el prototipo usa un campo de texto libre; en la implementación se usará un selector de personas basado en la búsqueda de usuarios de Entra ID (Microsoft Graph), coherente con [ADR-0003](./adr-0003-autenticacion-entra-id-roles.md) (ver IMP-010). *Nota: no existe el concepto de equipo ni la alternancia Individual/En equipo del prototipo; quien postula figura siempre como miembro y agrega personas una por una hasta el máximo configurable (README, HU-02).*

Justificación: Radzen.Blazor no tiene costo de licencia, soporta .NET 11, ofrece un catálogo amplio de componentes listos y accesibles que cubren las interacciones del prototipo, y su sistema de temas basado en variables CSS permite reproducir la identidad visual sin pelear contra un lenguaje de diseño ajeno (como Material o Fluent 2).

## Consequences

### Positive

- **POS-001**: Sin costo de licencia (MIT), coherente con el requisito de costo cero o mínimo del proyecto.
- **POS-002**: Soporte explícito de .NET 11 y funcionamiento en modo Interactive Server, alineado con [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md).
- **POS-003**: El sistema de temas basado en variables CSS permite trasladar los tokens del prototipo (colores, radios, tipografías) de forma centralizada, logrando alta fidelidad visual con poco CSS adicional.
- **POS-004**: Catálogo amplio de componentes (DataGrid/DataList, Tabs, Dialog y diálogo lateral, DatePicker, DropDown, Notification, Badge, etc.) que cubre las interacciones del prototipo y evita construir desde cero diálogos, tablas y selectores de fecha accesibles.
- **POS-005**: Los componentes de IA de Radzen se basan en Microsoft.Extensions.AI, abstracción estándar del ecosistema .NET, lo que deja abierta la adopción de `RadzenAIChat` mediante un adaptador sin cambiar de librería.

### Negative

- **NEG-001**: Dependencia de un proveedor externo y de su cadencia de versiones; cambios incompatibles en versiones mayores pueden requerir trabajo de migración.
- **NEG-002**: Radzen añade carga de JavaScript y CSS al navegador y, en Interactive Server, sus componentes interactivos consumen estado y tráfico del circuito SignalR, incrementando el uso de memoria por usuario ([ADR-0001](./adr-0001-monolito-blazor-interactive-server.md), NEG-001).
- **NEG-003**: Las sobrescrituras del tema deben mantenerse y verificarse en cada actualización de Radzen, ya que los nombres de variables o la estructura del DOM pueden cambiar.
- **NEG-004**: Si el tema propio queda incompleto, los estilos por defecto de Radzen pueden filtrarse y producir inconsistencias visuales frente al prototipo.
- **NEG-005**: `RadzenAIChat` no es utilizable directamente con Agent Framework y salida estructurada sin un adaptador; mientras tanto, el chat propio supone código adicional que mantener.

## Alternatives Considered

### Microsoft.FluentUI.AspNetCore.Components 5.1.0

- **ALT-001**: **Description**: Librería mantenida por Microsoft (MIT, destinos net8 a net11), con buena accesibilidad y coherencia visual con Entra ID y Microsoft 365.
- **ALT-002**: **Rejection Reason**: Su estilo Fluent 2, basado en web components, es difícil de re-estilizar para reproducir la identidad orgánica y editorial del prototipo; además no se confirmó la existencia de un componente de chat.

### MudBlazor 9.14.0

- **ALT-003**: **Description**: Librería MIT con una comunidad amplia y un catálogo extenso de componentes basados en Material Design.
- **ALT-004**: **Rejection Reason**: El aspecto Material Design exige sobrescrituras extensas para acercarse al prototipo, aumentando el costo de mantenimiento del tema.

### Blazor.Bootstrap 4.1.0 / Blazorise 2.4.4

- **ALT-005**: **Description**: Librerías basadas en Bootstrap: Blazor.Bootstrap (Apache-2.0) y Blazorise (licencia con posibles condiciones comerciales).
- **ALT-006**: **Rejection Reason**: Aspecto genérico de Bootstrap; Blazor.Bootstrap ofrece menos componentes avanzados y Blazorise introduce incertidumbre de licencia, contraria al requisito de costo cero.

### Syncfusion 35.2 / Telerik UI for Blazor 16.1

- **ALT-007**: **Description**: Suites comerciales con catálogos muy completos y soporte del fabricante.
- **ALT-008**: **Rejection Reason**: El costo de licencia no se justifica para una aplicación interna sencilla con equipo reducido; además, Telerik 16.1 solo tiene como destino net8.

### AntDesign 1.6.2

- **ALT-009**: **Description**: Implementación Blazor del sistema de diseño Ant Design.
- **ALT-010**: **Rejection Reason**: No tiene como destino net11, incompatible con la plataforma elegida en [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md).

### Componentes Blazor propios con solo CSS personalizado

- **ALT-011**: **Description**: No usar librería de componentes; construir todos los componentes con Razor y el CSS del prototipo.
- **ALT-012**: **Rejection Reason**: Ofrece máxima fidelidad visual, pero el costo de construir y mantener diálogos, paneles laterales, tablas y selectores de fecha accesibles (foco, teclado, ARIA) es alto para el alcance y el equipo del proyecto.

## Implementation Notes

- **IMP-001**: Solo el proyecto **Web** referencia el paquete `Radzen.Blazor`; Domain, Application e Infrastructure no deben depender de él ([ADR-0002](./adr-0002-arquitectura-en-capas.md)).
- **IMP-002**: Registrar los servicios con `builder.Services.AddRadzenComponents()` e incluir en `App.razor` el componente `<RadzenTheme>` (o la hoja CSS del tema base) seguido de una hoja propia `wwwroot/css/semillero-theme.css` que asigne los tokens del prototipo a las variables de Radzen (`--rz-primary`, `--rz-base-background-color`, `--rz-text-color`, `--rz-border-radius`, etc.).
- **IMP-003**: Cargar las tipografías DM Sans y Manrope, preferentemente **alojadas en la propia aplicación** (`wwwroot/fonts`) para evitar dependencias de terceros en tiempo de ejecución, y asignarlas a las variables tipográficas del tema.
- **IMP-004**: Centralizar el mapeo estado → color en un único componente `EstadoIniciativaBadge`, de modo que ninguna otra parte de la UI defina colores de estado.
- **IMP-005**: Implementar el panel de detalle de la iniciativa con el diálogo lateral de Radzen (`DialogService.OpenSideAsync`) y los modales de confirmación, postulación e IA mediante `DialogService`.
- **IMP-006**: Respetar `prefers-reduced-motion` (desactivar o reducir animaciones de diálogos y transiciones) y garantizar contraste **WCAG AA**; verificar específicamente el contraste de las etiquetas de estado del prototipo y ajustar tonos si no lo cumplen.
- **IMP-007**: Fijar la versión del paquete `Radzen.Blazor` (13.4.2) y actualizarla de forma deliberada, revisando las notas de versión y verificando visualmente el tema tras cada actualización.
- **IMP-008**: Los componentes interactivos de Radzen requieren un modo de render interactivo; la interactividad global en modo Server de [ADR-0001](./adr-0001-monolito-blazor-interactive-server.md) lo cubre.
- **IMP-009**: El componente de chat propio consume en streaming los tokens del puerto `IAsistenteIniciativas` de Application definido en [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md) y muestra el borrador estructurado en el panel editable. El spike de `RadzenAIChat` debe validar un adaptador Agent Framework ↔ `IChatClient` que preserve el streaming, la salida estructurada y el puerto de Application.
- **IMP-010**: La selección de miembros de equipo usa un selector de personas que busca usuarios de Entra ID mediante Microsoft Graph con el permiso delegado `User.ReadBasic.All` y credencial federada con identidad administrada, según [ADR-0003](./adr-0003-autenticacion-entra-id-roles.md) (IMP-007 a IMP-012); la llamada a Graph se implementa en Infrastructure detrás de un puerto de Application y el componente Radzen (p. ej. `RadzenAutoComplete` o `RadzenDropDown` con carga bajo demanda) solo consume ese puerto.
- **IMP-011**: Criterio de éxito: las pantallas del MVP reproducen la identidad visual del prototipo (colores, tipografías, radios, etiquetas de estado) sin estilos por defecto de Radzen visibles; los diálogos y el panel lateral son operables con teclado; y solo el proyecto Web referencia Radzen.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-003**: [ADR-0003: Autenticación con Microsoft Entra ID y roles de aplicación](./adr-0003-autenticacion-entra-id-roles.md)
- **REF-004**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-005**: Paquete Radzen.Blazor en NuGet: https://www.nuget.org/packages/Radzen.Blazor
- **REF-006**: Componentes Radzen Blazor: https://blazor.radzen.com/
- **REF-007**: Documentación de Radzen Blazor (temas y variables CSS): https://blazor.radzen.com/docs/
- **REF-008**: Componente AI Chat de Radzen: https://blazor.radzen.com/ai-chat
- **REF-009**: Paquete Microsoft.FluentUI.AspNetCore.Components en NuGet: https://www.nuget.org/packages/Microsoft.FluentUI.AspNetCore.Components
- **REF-010**: Paquete MudBlazor en NuGet: https://www.nuget.org/packages/MudBlazor
- **REF-011**: Prototipo conceptual del Semillero: https://semillero-micompania-lab.frilleddock16.chatgpt.site
- **REF-012**: Microsoft.Extensions.AI: https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai
