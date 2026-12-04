---
title: "ADR-0008: GitHub Container Registry como registro de imágenes de contenedor"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "contenedores", "registro", "ghcr", "github-actions", "costos", "seguridad"]
supersedes: ""
superseded_by: ""
---

# ADR-0008: GitHub Container Registry como registro de imágenes de contenedor

## Status

**Accepted**

## Context

La aplicación "Semillero de investigación e innovación" es un monolito Blazor Web App sobre .NET 11 en modo Interactive Server ([ADR-0001](./adr-0001-monolito-blazor-interactive-server.md)) que se despliega como imagen de contenedor en **Azure Container Apps, plan de consumo, con escala a cero** ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)). El requisito de costo es cero o mínimo cuando la aplicación no se usa. El repositorio vive en GitHub (`gonzalezsm/AI4Devs-finalproject`) y el CI/CD se implementará con GitHub Actions.

[ADR-0004](./adr-0004-hosting-azure-container-apps.md) dejó pendiente la elección del registro de contenedores entre **Azure Container Registry (ACR)**, cuyo nivel Basic tiene un costo mensual fijo, y **GitHub Container Registry (GHCR, `ghcr.io`)**.

Hechos relevantes:

- En Azure Container Apps, para extraer imágenes de un **registro privado** se definen credenciales en `properties.configuration.registries` (`server`, `username` y `passwordSecretRef`, que apunta a un secreto del arreglo `secrets` de la Container App).
- La **extracción con identidad administrada solo está soportada para Azure Container Registry** (rol `AcrPull`); no aplica a GHCR.
- Los **secretos de Container Apps pueden referenciar secretos de Azure Key Vault** usando la identidad administrada de la Container App.
- Container Apps aplica una política de extracción **"always"**: revisa la imagen en cada inicio de contenedor. Con escala a cero, **cada arranque en frío descarga la imagen desde el registro**; si las credenciales han expirado, la aplicación no arranca. La guía de solución de problemas de extracción de imágenes indica verificar que las credenciales no hayan expirado.
- GHCR se autentica desde GitHub Actions con `GITHUB_TOKEN` para publicar (permiso `packages: write`) y, desde fuera de GitHub, con un **personal access token (classic) con scope `read:packages`** para extraer. Los paquetes pueden ser **públicos o privados**.
- La configuración sensible de la aplicación llega por variables de entorno e identidad administrada; las conexiones a Azure SQL ([ADR-0005](./adr-0005-azure-sql-identidad-administrada.md)) y a Microsoft Foundry ([ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md)) no usan secretos, por lo que la imagen no necesita contener información sensible.

## Decision

Se usa **GitHub Container Registry (`ghcr.io`)** como registro de imágenes de contenedor:

- **Publicación**: un workflow de GitHub Actions construye la imagen y la publica en `ghcr.io/gonzalezsm/<imagen>` autenticándose con **`GITHUB_TOKEN`** y `permissions: packages: write` (sin PAT para publicar).
- **Etiquetado**: cada imagen se etiqueta con el **SHA del commit** (etiqueta inmutable) y, adicionalmente, con una etiqueta de conveniencia (p. ej. `latest` o `main`). **El despliegue en Container Apps siempre referencia la etiqueta por SHA**, nunca la etiqueta de conveniencia.
- **Extracción desde Container Apps** (la identidad administrada no sirve con GHCR):
  - **Opción preferida si el paquete es privado**: credencial de **solo lectura** (PAT classic con scope únicamente `read:packages`, emitido por una cuenta o bot con alcance mínimo), configurada en `registries` y almacenada como **secreto de Container Apps**, idealmente como **referencia a Azure Key Vault** resuelta con la identidad administrada. El PAT tiene fecha de expiración, se rota periódicamente y su expiración se monitorea.
  - **Alternativa aceptable**: si el repositorio es público, publicar el **paquete como público**, lo que elimina la necesidad de credencial de extracción. Es viable porque la imagen no contiene secretos.
- **Regla de higiene de la imagen**: la imagen **nunca** debe contener secretos, cadenas de conexión con credenciales ni archivos `appsettings` con valores sensibles; toda configuración sensible llega por variables de entorno, secretos de Container Apps o identidad administrada.

Justificación: GHCR no tiene costo fijo de registro, se integra de forma nativa con el repositorio y con GitHub Actions y no requiere un recurso adicional en Azure, lo que se alinea con el requisito de costo cero o mínimo de [ADR-0004](./adr-0004-hosting-azure-container-apps.md). La pérdida de la extracción con identidad administrada se mitiga con una credencial de solo lectura gestionada en Key Vault o, si procede, con un paquete público sin credenciales.

## Consequences

### Positive

- **POS-001**: Costo de registro cero: no se paga el costo mensual fijo de ACR Basic, coherente con el objetivo de costo nulo sin uso.
- **POS-002**: Integración nativa con el repositorio y GitHub Actions: la publicación usa `GITHUB_TOKEN` sin credenciales adicionales y el paquete queda vinculado al repositorio.
- **POS-003**: Sin recurso de Azure adicional que aprovisionar, asegurar y mantener.
- **POS-004**: Trazabilidad e inmutabilidad de despliegues: cada revisión de la Container App apunta a la imagen exacta de un commit (etiqueta por SHA), lo que facilita auditoría y reversión.
- **POS-005**: Si el paquete es público, la extracción no requiere ningún secreto, manteniendo el sistema sin credenciales de larga duración.

### Negative

- **NEG-001**: Se pierde la extracción con identidad administrada (`AcrPull`), disponible solo con ACR; si el paquete es privado, el PAT de lectura se convierte en el **único secreto de larga duración** del sistema, en contraste con el modelo sin secretos de [ADR-0005](./adr-0005-azure-sql-identidad-administrada.md) y [ADR-0006](./adr-0006-asistente-ia-foundry-agent-framework.md).
- **NEG-002**: Riesgo operativo por expiración del PAT: con política de extracción "always" y escala a cero, un PAT expirado impide **cada arranque en frío** y la aplicación queda caída hasta renovar la credencial.
- **NEG-003**: Dependencia de la disponibilidad de `ghcr.io` y de la salida a internet del entorno de Container Apps; una indisponibilidad de GHCR durante un arranque en frío impide iniciar la aplicación.
- **NEG-004**: Para paquetes privados aplican los límites de almacenamiento y transferencia de GitHub Packages según el plan de la cuenta; superar la cuota gratuita podría generar costo o bloquear descargas.
- **NEG-005**: Los PAT classic con `read:packages` no se pueden restringir a un único paquete; una cuenta o bot dedicado con acceso mínimo es necesario para acotar el alcance.

## Alternatives Considered

### Azure Container Registry (nivel Basic)

- **ALT-001**: **Description**: Publicar la imagen en un ACR Basic y extraerla desde Container Apps con la identidad administrada asignada por el usuario y el rol `AcrPull`, sin secretos.
- **ALT-002**: **Rejection Reason**: Tiene un costo mensual fijo aunque la aplicación no se use, contrario al requisito de costo cero sin uso. Es la ventaja de seguridad más relevante (sin secretos de extracción) y sería el camino a seguir si se decide eliminar el PAT de larga duración o endurecer la red (p. ej. Container Apps en VNet con acceso privado al registro).

### Docker Hub

- **ALT-003**: **Description**: Publicar la imagen en Docker Hub (público o privado) y extraerla desde Container Apps.
- **ALT-004**: **Rejection Reason**: Microsoft Learn documenta que los límites de descarga de Docker Hub pueden impedir la extracción de imágenes; con escala a cero y descarga en cada arranque en frío, esto podría impedir que la aplicación arranque. Además no ofrece integración nativa con el repositorio ni ventajas frente a GHCR.

### No decidir / mantener la decisión abierta

- **ALT-005**: **Description**: Dejar el registro como decisión de implementación sin documentar, tal como quedó en [ADR-0004](./adr-0004-hosting-azure-container-apps.md).
- **ALT-006**: **Rejection Reason**: Bloquea la construcción del pipeline de CI/CD y deja sin definir el manejo de la credencial de extracción, que es un aspecto de seguridad y disponibilidad relevante.

## Implementation Notes

- **IMP-001**: Workflow de GitHub Actions: declarar `permissions: { contents: read, packages: write }`; autenticarse con `docker/login-action` contra `ghcr.io` usando `${{ github.actor }}` y `${{ secrets.GITHUB_TOKEN }}`; construir con el Dockerfile multi-etapa de [ADR-0004](./adr-0004-hosting-azure-container-apps.md) y publicar con las etiquetas `ghcr.io/gonzalezsm/<imagen>:${{ github.sha }}` y una etiqueta de conveniencia.
- **IMP-002**: Despliegue: actualizar la Container App (p. ej. `az containerapp update --image ghcr.io/gonzalezsm/<imagen>:<sha>` o parámetro de Bicep) siempre con la etiqueta por SHA, autenticando el pipeline en Azure con federación OIDC en lugar de secretos de service principal.
- **IMP-003**: Configuración de Container Apps (paquete privado), en Bicep: `configuration.registries: [{ server: 'ghcr.io', username: '<cuenta-o-bot>', passwordSecretRef: 'ghcr-pull-token' }]` y `configuration.secrets: [{ name: 'ghcr-pull-token', keyVaultUrl: 'https://<kv>.vault.azure.net/secrets/ghcr-pull-token', identity: '<resource-id-de-la-identidad-administrada>' }]`; la identidad administrada necesita el rol `Key Vault Secrets User` sobre el Key Vault. Si el paquete es público, omitir `registries` y el secreto.
- **IMP-004**: Rotación del PAT: emitirlo desde una cuenta o bot dedicado con solo `read:packages` y con fecha de expiración definida; antes de que expire, generar uno nuevo, actualizar el secreto en Key Vault y forzar una nueva revisión o reinicio para validar la extracción; revocar el PAT anterior.
- **IMP-005**: Alerta de expiración: registrar la fecha de expiración del PAT (p. ej. atributo `expires` del secreto en Key Vault) y configurar una alerta o recordatorio con antelación suficiente (p. ej. 14 días); monitorear en los registros del sistema de Container Apps los errores de extracción de imagen.
- **IMP-006**: Higiene de la imagen: revisar el Dockerfile y `.dockerignore` para excluir `appsettings.*.json` con valores sensibles, archivos `.env` y secretos de usuario; considerar un escaneo de secretos y vulnerabilidades en el workflow antes de publicar.
- **IMP-007**: Criterio de éxito: el workflow publica la imagen en `ghcr.io` sin PAT; la Container App arranca desde cero réplicas extrayendo la imagen por SHA; no hay costo de registro; y, si el paquete es privado, existe una alerta activa de expiración del PAT y un procedimiento de rotación probado.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-003**: [ADR-0005: Azure SQL Database con identidad administrada](./adr-0005-azure-sql-identidad-administrada.md)
- **REF-004**: [ADR-0006: Asistente de IA con Foundry y Agent Framework](./adr-0006-asistente-ia-foundry-agent-framework.md)
- **REF-005**: Contenedores en Azure Container Apps (registros de contenedores, credenciales e identidad administrada solo con ACR): https://learn.microsoft.com/azure/container-apps/containers#container-registries
- **REF-006**: Identidades administradas en Azure Container Apps (referencias a secretos de Key Vault): https://learn.microsoft.com/azure/container-apps/managed-identity
- **REF-007**: Solución de problemas de extracción de imágenes en Azure Container Apps: https://learn.microsoft.com/azure/container-apps/troubleshoot-image-pull-failures
- **REF-008**: Trabajar con el registro de contenedores de GitHub (GHCR): https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry
