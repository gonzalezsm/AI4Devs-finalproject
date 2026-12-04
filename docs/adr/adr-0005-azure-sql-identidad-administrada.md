---
title: "ADR-0005: Azure SQL Database gratuita (serverless) con acceso exclusivo por identidad administrada y autenticación solo Entra"
status: "Accepted"
date: "2026-12-04"
authors: "gonzalezsm (responsable del proyecto)"
tags: ["architecture", "decision", "base-de-datos", "azure-sql", "seguridad", "identidad-administrada", "costos"]
supersedes: ""
superseded_by: ""
---

# ADR-0005: Azure SQL Database gratuita (serverless) con acceso exclusivo por identidad administrada y autenticación solo Entra

## Status

**Accepted**

## Context

[ADR-0001](./adr-0001-monolito-blazor-interactive-server.md) establece Azure SQL Database con EF Core como persistencia. Es necesario definir el nivel de servicio, el modelo de autenticación de la aplicación hacia la base de datos y el aislamiento de red, bajo el requisito de costo muy bajo (idealmente cero sin uso).

Hechos relevantes:

- La **oferta gratuita de Azure SQL Database** incluye 100,000 vCore-segundos de cómputo serverless al mes por base de datos y hasta 32 GB de almacenamiento. Al agotar el límite se puede elegir **AutoPause** (la base de datos se pausa el resto del mes, sin cargos) o **BillForUsage** (se continúa facturando el uso).
- Limitaciones de la oferta gratuita: restauración a un punto en el tiempo (PITR) de 7 días, sin retención a largo plazo (LTR) y copias de seguridad con redundancia local (LRS).
- La **auto-pausa** de serverless solo ocurre cuando hay 0 sesiones activas y 0 uso de CPU durante el retraso configurado; la reanudación tarda, por lo que las primeras conexiones pueden fallar transitoriamente.
- Azure SQL admite **autenticación solo Microsoft Entra** (sin logins SQL) y conexión con **identidad administrada** mediante Microsoft.Data.SqlClient.
- La regla de firewall "Allow Azure services and resources to access this server" permite tráfico desde cualquier recurso de Azure, incluso de otros clientes.
- La aplicación se hospeda en Azure Container Apps (plan de consumo) con una identidad administrada asignada por el usuario ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)).

## Decision

- **Nivel**: Azure SQL Database con la **oferta gratuita (serverless)**, configurando el comportamiento al agotar el límite en **AutoPause** (no BillForUsage).
- **Autenticación**: habilitar **Microsoft Entra-only authentication** en el servidor lógico; no existen logins SQL con contraseña.
- **Identidad de la aplicación**: identidad administrada asignada por el usuario, mapeada a un usuario contenido con mínimo privilegio:
  - `CREATE USER [<mi-name>] FROM EXTERNAL PROVIDER;`
  - Roles `db_datareader` y `db_datawriter`, sin permisos DDL.
- **Cadena de conexión** (sin secretos):
  - Producción: `Server=tcp:<server>.database.windows.net,1433;Database=<db>;Authentication=Active Directory Managed Identity;User ID=<client-id>;Encrypt=True;TrustServerCertificate=False;`
  - Desarrollo local: `Authentication=Active Directory Default` (credenciales del desarrollador).
  - Requiere el proveedor **Microsoft.Data.SqlClient**.
- **Migraciones de esquema**: se ejecutan desde CI/CD con una **identidad distinta** con permisos DDL; **nunca** las ejecuta la aplicación en tiempo de ejecución.
- **TLS mínimo 1.2** en el servidor.
- **Red (MVP)**: acceso público con firewall; **la identidad es el perímetro real** (Entra-only + mínimo privilegio). Se reconoce que la regla "Allow Azure services and resources to access this server" admite tráfico desde cualquier recurso de Azure, por lo que la protección depende de la autenticación.
- **Compatibilidad con auto-pausa**: no usar health probes contra la base de datos ni tareas en segundo plano con polling (incluido el despachador del Outbox de [ADR-0007](./adr-0007-integracion-power-automate-outbox.md), que debe ejecutarse solo bajo actividad de usuario o ser disparado); habilitar `EnableRetryOnFailure` en EF Core para tolerar la reanudación.
- **Evolución futura**: private endpoint, deshabilitar el acceso público y Container Apps en VNet propia (con costo asociado).

## Consequences

### Positive

- **POS-001**: Costo de base de datos cero dentro de la oferta gratuita; con AutoPause no hay cargos inesperados si se agota la cuota mensual.
- **POS-002**: Sin credenciales que almacenar, rotar o filtrar: la aplicación se autentica con su identidad administrada y los desarrolladores con su cuenta Entra.
- **POS-003**: Mínimo privilegio: aun si la aplicación se viera comprometida, su identidad no puede modificar el esquema (sin DDL).
- **POS-004**: Separación de responsabilidades entre la identidad de runtime (lectura/escritura) y la identidad de despliegue (migraciones).
- **POS-005**: Camino de evolución definido hacia aislamiento de red privado sin cambiar el modelo de autenticación.

### Negative

- **NEG-001**: Si se agota la cuota gratuita de 100,000 vCore-segundos, la base de datos queda pausada el resto del mes y la aplicación deja de funcionar hasta el siguiente ciclo (o hasta cambiar a BillForUsage).
- **NEG-002**: Latencia de reanudación tras auto-pausa: la primera petición después de inactividad puede tardar y requiere reintentos, sumándose al arranque en frío de Container Apps ([ADR-0004](./adr-0004-hosting-azure-container-apps.md)).
- **NEG-003**: Protección de datos limitada para un entorno productivo: PITR de solo 7 días, sin LTR y backups LRS.
- **NEG-004**: El endpoint público es alcanzable desde cualquier recurso de Azure si se habilita la regla de servicios de Azure; la seguridad depende completamente de Entra-only y del mínimo privilegio.
- **NEG-005**: Restricciones de diseño: se prohíben health probes contra la BD y procesos en segundo plano con polling, lo que condiciona el diseño del Outbox y de futuras tareas programadas.

## Alternatives Considered

### Autenticación SQL con usuario y contraseña

- **ALT-001**: **Description**: Login SQL con contraseña almacenada como secreto de la Container App o en Key Vault.
- **ALT-002**: **Rejection Reason**: Introduce credenciales que hay que gestionar y rotar y que pueden filtrarse; la identidad administrada elimina ese riesgo.

### Private endpoint desde el inicio

- **ALT-003**: **Description**: Deshabilitar el acceso público y conectar desde Container Apps integrada en una VNet propia mediante private endpoint.
- **ALT-004**: **Rejection Reason**: Para el MVP añade costo (private endpoint, entorno de Container Apps con VNet) y complejidad de red; queda como evolución futura.

### Azure SQL serverless de pago o nivel DTU Basic

- **ALT-005**: **Description**: Usar el nivel serverless facturable o el nivel Basic basado en DTU.
- **ALT-006**: **Rejection Reason**: Genera costo fijo (DTU) o variable sin necesidad, cuando la oferta gratuita cubre el uso esperado del MVP.

### Otra base de datos (Cosmos DB o PostgreSQL)

- **ALT-007**: **Description**: Usar Azure Cosmos DB o Azure Database for PostgreSQL.
- **ALT-008**: **Rejection Reason**: El responsable prefiere Azure SQL en el stack; el modelo relacional con EF Core encaja con iniciativas, postulaciones y estados.

## Implementation Notes

- **IMP-001**: Crear el servidor lógico con administrador Entra (grupo de administradores), habilitar Entra-only authentication y TLS mínimo 1.2; crear la base de datos aplicando la oferta gratuita con comportamiento AutoPause.
- **IMP-002**: Con un administrador Entra, crear el usuario contenido de la identidad administrada (`CREATE USER [<mi-name>] FROM EXTERNAL PROVIDER;`) y asignar `db_datareader` y `db_datawriter`. Crear un usuario distinto para la identidad de CI/CD con permisos DDL (p. ej. `db_ddladmin`) para migraciones.
- **IMP-003**: Ejecutar migraciones de EF Core desde el pipeline (p. ej. script idempotente o bundle de migraciones) usando la identidad de CI/CD; no llamar a `Database.Migrate()` al iniciar la aplicación.
- **IMP-004**: Configurar EF Core con `UseSqlServer(..., o => o.EnableRetryOnFailure())` y tiempos de espera de conexión suficientes para la reanudación de serverless.
- **IMP-005**: Asegurar que ninguna sonda de salud, temporizador ni `BackgroundService` consulte la base de datos de forma periódica; validar en el portal que la base de datos entra en auto-pausa tras el periodo de inactividad.
- **IMP-006**: Monitorear el consumo mensual de vCore-segundos; si se acerca al límite, evaluar ajustar el retraso de auto-pausa o cambiar a BillForUsage.
- **IMP-007**: Criterio de éxito: la aplicación se conecta sin secretos, la identidad de runtime no puede ejecutar DDL, la base de datos se pausa sin uso y el costo mensual de Azure SQL es cero en el uso esperado.

## References

- **REF-001**: [ADR-0001: Aplicación web monolítica con Blazor Interactive Server](./adr-0001-monolito-blazor-interactive-server.md)
- **REF-002**: [ADR-0002: Separación en capas dentro de la misma aplicación](./adr-0002-arquitectura-en-capas.md)
- **REF-003**: [ADR-0004: Hosting en Azure Container Apps](./adr-0004-hosting-azure-container-apps.md)
- **REF-004**: [ADR-0007: Integración futura con Power Automate mediante Outbox](./adr-0007-integracion-power-automate-outbox.md)
- **REF-005**: Oferta gratuita de Azure SQL Database: https://learn.microsoft.com/azure/azure-sql/database/free-offer?view=azuresql
- **REF-006**: Preguntas frecuentes de la oferta gratuita: https://learn.microsoft.com/azure/azure-sql/database/free-tier-faq?view=azuresql
- **REF-007**: Nivel serverless de Azure SQL Database: https://learn.microsoft.com/azure/azure-sql/database/serverless-tier-overview?view=azuresql
- **REF-008**: Autenticación Microsoft Entra con SqlClient: https://learn.microsoft.com/sql/connect/ado-net/sql/azure-active-directory-authentication?view=sql-server-ver17
- **REF-009**: Seguridad de red de Azure SQL Database: https://learn.microsoft.com/azure/azure-sql/database/secure-database?view=azuresql#network-security
