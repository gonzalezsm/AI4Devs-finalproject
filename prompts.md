> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras


## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:**
- Herramienta: ChatGPT
- Modelo: GPT 6.1 Sol High
- Contexto avanzado: memoria con conocimiento organizacional

```
quiero crear una pequeña aplicación que funcione como semillero de temas de investigación e innovación que los distintos equipos de trabajo en mi organización requieren invertir tiempo pero no se han asignado a alguien. 
La dinámica es proponer temas que se requieren investigar, profundizar y aterrizar en alguna propuesta completa para que los líderes valoren si el resultado es algo que pueda aprovechar los demás equipos. 
Ej: Definir estándar de tokenización de interfaces gráficas de las aplicaciones, investigar cómo crear un MCP de un producto existente en .Net Core, implementar una prueba conceptual de RAG en una aplicación existente, implementar una prueba de concepto para migrar a contenedores una aplicación que se despliega en IIS. 
A partir de esas ideas, se definen objetivos y posibles entregables (código fuente de la prueba de concepto, análisis de costos, resumen de pros y contras, etc). 
La idea es que entonces esa app disponga de esa info a todos los miembros de los equipos y una o más personas en conjunto seleccionen un tema pendiente y apliquen para ellos resolverlo, de ahí sigue un flujo donde se aprueba si dichas personas asumirán eso, la propuesta pasa en curso y finalmente se finaliza, quedando un histórico. 

Considerando lo anterior, ayúdame a definir el MVP de este producto que considere al menos incluya el permitir proponer temas pendientes (esta funcionalidad debe ser asistida mediante IA generativa), definir objetivos y entregables esperados, explorar las iniciativas disponibles, que una o varias personas se postulen para resolver una, aprobar o rechazar la asignación, pasarla a en curso y finalizarla conservando el histórico y sus resultados. 
El formato esperado de salida debe incluir: 
- Objetivo y propósito
- Qué soluciona
- Valor que aporta
- A quién va dirigida la solución
- Características y funcionalidades principales
```

**Prompt 2:**
- Herramienta: ChatGPT
- Modelo: GPT 6.1 Sol High
- Contexto avanzado: memoria con conocimiento organizacional

```
Construye un prototipo de una aplicación web para esta idea: "Semillero de Investigación e Innovación en MiCompañía":
El semillero de investigación e innovación es un espacio interno donde los equipos proponen temas que vale la pena investigar y que aún no tienen responsables. 
Cada iniciativa reúne una descripción, objetivos y entregables esperados. 
Las personas pueden explorar las propuestas y postularse de forma individual o en equipo. 
Los líderes aprueban o rechazan la asignación y, al finalizar el trabajo, los resultados quedan en un histórico que permite a otros equipos consultarlos y valorar su adopción.
El registro de una iniciativa comienza con un chat. La IA generativa saluda e invita a la persona a describir su idea y, si ya los tiene, a compartir los entregables que espera y enlaces a material de referencia. Si la idea es demasiado amplia o ambigua, la IA hace preguntas para precisar el alcance. Con esa información, investiga el tema, mejora la redacción y prepara un borrador con título, descripción, objetivos, entregables y fuentes de consulta. La persona revisa y modifica el borrador antes de guardar la versión final en el semillero.
Los líderes podrán ver las personas o equipos postulados y asignarle a alguno de estos la iniciativa, también da un plazo estimado de la fecha en que se espera alcanzar el resultado.

Las funcionalidades mínimas a esperadas son:

- Registrar iniciativas (asistida por IA) (solo líderes)
- Postularse a una iniciativa (cualquier colaborador de la organización)
- Aprobar/Rechazar postulaciones (solo líderes)
- Panel de iniciativas (saber cuáles están Pendientes, En Selección, En Curso, Finalizadas) (cualquier colaborador de la organización)
- Editar una iniciativa (contenido o cambio de estado) (solo líderes)
```

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md, se adjuntó documento con alcance funcional de la aplicación generado desde ChatGPT

```
El archivo readme.md contiene una plantilla con el fichero del proyecto que trabajaremos en este repositorio. Lo iremos completando por partes conforme maduremos la idea y su solución.
Te adjunto un documento con el alcance funcional de la aplicación que estamos desarrollando, por favor, ayúdame a completar las secciones 0.3, 1.1 y 1.2 del readme.md con la información que contiene el documento adjunto.
```

---

## 2. Arquitectura del Sistema

Adjunto prompts que encapsulan varios aspectos de la arquitectura del sistema.

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
Ahora, tengo estos deseables a nivel de arquitectura, pero aún no son finales, aún no escribas nada, estamos en análisis de arquitectura:
- Será una aplicación web .Net 11 con Azure SQL Server como motor de base de datos, el frontend utilizará blazor
- La autenticación será mediante Microsoft Entra, para que solo miembros de la organización puedan ingresar a la aplicación. Por ende, este sistema no debe administrar usuarios y credenciales.
- Puede ser mediante grupo de seguridad de entra que se determine si un usuario es líder o por defecto colaborador.
- La aplicación debe ser desplegada en Azure, usando servicio de bajo costo (idealmente algún plan gratuito o de costo cero cuando no está siendo utilizada). En este punto requiero opciones y sus respectivas implicaciones a nivel de codificación. Usa el MCP de Microsoft Learn para consultar la información y justificar las implicaciones.
- El asistente de IA que apoyará en el flujo de registro de iniciativas vivirá en Foundry como un “agent”, será integrado a esta aplicación, para ello debe utilizar Microsoft Copilot SDK 2.0
- Previstas que estarán fuera del alcance del MVP pero que a nivel de diseño deben considerarse:
	o Cuando una iniciativa pase a estado “En selección”, debe ejecutar un workflow de PowerFlow de Microsoft (no estará dentro del alcance de este repositorio, pero ese flujo se encargará de publicar en un canal de Teams la iniciativa para que toda la organización se entere.
	o Cuando una persona/equipo se postule, también se ejecutará un flujo de PowerFlow que notificará a los líderes y enviará correo de confirmación de postulación a las personas incluidas.  (tampoco estará dentro del repositorio).

- Dado que es una aplicación relativamente sencilla, no estoy seguro si vale la pena separar el backend del frontend mediante un API. Sin embargo, a nivel de seguridad requiero que la base de datos quede lo más aislada posible, pero creo que la separación de componentes no aporta mucho, confirma este punto de vista y sugiere la forma adecuada de gestionar esa separación y comunicación. Por ejemplo, restringir a que solo una identidad administrada permite conexión a la base de datos y que la aplicación se ejecute utilizando esa identidad.

Tomando en cuenta todo lo anterior, procede a generar recomendaciones que faciliten la toma de decisiones de los aspectos relevantes de stack y arquitectura
```

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
Recopila toda la información de arquitectura y stack que hemos discutido y genera las ADRs correspondientes utilizando el agente "ADR Generator" e incluye en incluye en copilot-instructions.md una tabla con las ADRs creadas y una referencia de cuándo el agente debe utilizarlas (para obligar a que lea la ADR pertinente según la tarea a resolver).
```

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
Ahora, con la información recopilada hasta este momento completa las secciones 2.1, 2.2, 2.4 y 2.5 del readme, para el diagrama usa mermaid
```

---

### **2.1. Diagrama de arquitectura:**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

### **2.2. Descripción de componentes principales:**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
considerando la arquitectura, diseño, capas definidas, genera la posible estructura de ficheros del repositorio, también considera que en "docs" se deben almacenar además de adrs, también el prd (product requirement document), un directorio "guides" con guías operativas y manuales de configuración y despliegue de servicios requeridos por la aplicación
```

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

### **2.4. Infraestructura y despliegue**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

### **2.5. Seguridad**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

### **2.6. Tests**

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

---

### 3. Modelo de Datos

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
considerando las historias de usuario descritas en el readme del repositorio elabora una propuesta del modelo de datos de la aplicación y genera un diagrama en la sección 3.1 del readme.md
```

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
completa la sección 3.2 del readme, considerando el modelo definido en 3.1 y las recomendaciones que describe 3.2
```

---

### 4. Especificación de la API

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

---

### 5. Historias de Usuario

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

```
tomando en consideración el alcance funcional definido hasta ahora, completa la sección 5 del readme.md con las 3 historias de usuario que te menciono a continuación:
- Historia para registrar una iniciativa
- Historia para postular a uno o más miembros para una iniciativa
- Historia para visualizar las iniciativas que hay en sus diferentes estados

Redactalas usando el formato GIVEN-WHEN-THEN, contemplando detalles funcionales y de reglas de negocio
```

---

### 6. Tickets de Trabajo

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

---

### 7. Pull Requests

**Prompt 1:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 2:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

**Prompt 3:**
- Herramienta: GitHub Copilot
- Modelo: Opus 5.5 High
- Contexto avanzado: copilot-instructions.md

