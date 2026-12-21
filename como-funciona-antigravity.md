# Cómo funciona Google Antigravity

Google Antigravity es una plataforma de desarrollo y productividad orientada a agentes (*agent-first*). A diferencia de un chat tradicional donde el modelo solo responde texto, Antigravity coordina agentes capaces de leer y modificar archivos, ejecutar comandos en una terminal aislada (*sandbox*), investigar documentación, delegar subtareas a otros agentes y generar entregables verificables.

> [!NOTE]
> La disponibilidad de modelos, precios y versiones cambia con el tiempo. Para consultar los datos más recientes, revisa la documentación oficial en [antigravity.google/docs](https://antigravity.google/docs/getting-started.md).

---

## 1. Flujo de trabajo de un agente

Cuando envías una solicitud, el agente sigue un ciclo estructurado de razonamiento, acción y verificación:

```mermaid
flowchart LR
    A["Solicitud del usuario"] --> B["Contexto y personalizaciones"]
    B --> C["Planificación y selección de herramientas"]
    C --> D["Ejecución (archivos, terminal, web, MCP)"]
    D --> E["Verificación y artefactos"]
    E --> F{"¿Objetivo cumplido?"}
    F -- "No" --> C
    F -- "Sí" --> G["Respuesta final"]
```

1. **Recopilación de contexto**: lee las instrucciones del proyecto (reglas como `GEMINI.md` o `AGENTS.md`), detecta *skills* relevantes, archivos mencionados con `@` y el estado del repositorio.
2. **Planificación**: para tareas complejas, desglosa el trabajo en pasos, mantiene una lista de progreso visible y decide si conviene ejecutar tareas en paralelo o delegarlas a subagentes.
3. **Ejecución con herramientas**: utiliza herramientas controladas por políticas de permisos para leer/editar archivos, ejecutar comandos dentro del *Terminal Sandbox*, buscar información o llamar a servidores MCP externos.
4. **Orquestación de subagentes y tareas en segundo plano**: puede lanzar subagentes independientes (por ejemplo, para investigación de solo lectura o subtareas aisladas) y dejar comandos largos ejecutándose en segundo plano sin bloquear la conversación.
5. **Artefactos y verificación**: además de código, genera entregables estructurados en Markdown (planes, informes, diagramas Mermaid, listas de tareas) y valida los cambios mediante pruebas, compilación o revisión de *diffs*.

---

## 2. Las cuatro superficies de Antigravity

Antigravity ofrece distintas interfaces para trabajar según el flujo que prefieras:

| Superficie | Qué es | Cuándo usarla |
| :--- | :--- | :--- |
| **Antigravity App** | Aplicación de escritorio (Electron) independiente del IDE | Gestionar proyectos, conversaciones, subagentes, tareas programadas y plugins desde un solo lugar. |
| **Antigravity IDE y extensiones** | IDE independiente basado en VS Code y extensiones oficiales (VS Code, JetBrains, Android Studio, Visual Studio, Zed, Xcode, Eclipse) | Editar código con autocompletado, comandos en línea y agente integrado en el editor. |
| **Antigravity CLI (`agy`)** | Interfaz ligera de terminal | Trabajar rápido desde la consola, usar scripts o ejecutar sesiones en entornos remotos. |
| **Antigravity Python SDK** | Librería de Python (`google-antigravity`, Python 3.10+) | Automatizar, integrar y orquestar agentes de forma programática en pipelines o pruebas. |

> [!IMPORTANT]
> Las cuentas de **Google Workspace**, **Team** (Gemini for business), **Pay-As-You-Go** y **Gemini Enterprise** son compatibles con **Antigravity App**, **Antigravity CLI (`agy`)** y las **extensiones de IDE**, pero **no** con el IDE independiente de Antigravity.

### Detalles clave de cada superficie

- **Antigravity App**:
  - **Barra lateral izquierda**: *New Conversation*, *Projects*, *Scheduled Tasks* (tareas cron y temporizadores), *Plugins* (gestión de plugins, *Marketplace*, *Skills & Rules*, *Custom Agents* y *MCP Servers*) y *Settings*.
  - **Lienzo de chat**: soporta comandos `/` (*slash commands*), menciones `@` (archivos, carpetas, conversaciones previas, terminales, reglas y herramientas MCP) y carga de imágenes o archivos arrastrando o pegando.
  - **Panel auxiliar**: muestra subagentes activos, tareas en segundo plano, artefactos, archivos modificados y terminales.
- **Antigravity IDE**:
  - **Antigravity Tab (pasiva)**: autocompletado contextual, *Supercomplete* (sugerencias de *diffs* completos), *Tab to Jump* y *Tab to Import*.
  - **Inline Command (`⌘+I` / `Ctrl+I`, instructiva)**: edición o generación localizada en la selección o posición del cursor.
  - **Sidebar Chat & Agent (colaborativa)**: planificación y ejecución de tareas de varios pasos, con *Code Lenses*, *diffs* visuales y corrección automática de diagnósticos.
- **Antigravity CLI (`agy`)**:
  - Se inicia ejecutando `agy`, admite autenticación con Google, SSO empresarial o proyecto de Google Cloud, y se configura en `~/.gemini/antigravity-cli/settings.json`.
  - Dentro de la interfaz puedes usar `/help`, `/usage`, `/credits` (solo créditos personales de Google One) y `/exit` o `/quit`.
- **Antigravity Python SDK**:
  - Se instala con `pip install google-antigravity` e incluye el binario de ejecución en los *wheels* de PyPI.
  - Permite crear un agente mediante `async with Agent(config) as agent:`, recibir tokens en *streaming* e inspeccionar `response.thoughts` y `response.tool_calls` en tiempo real. Por defecto inicia en modo de solo lectura; pasar `CapabilitiesConfig()` habilita herramientas de escritura.

---

## 3. Modelos y orquestación

Antigravity permite elegir el modelo y su nivel de razonamiento (*thinking level*: `Low`, `Medium`, `High` y `Extra` / `xhigh`, según el modelo):

- **Gemini 4 Neon**: modelo insignia de razonamiento de Gemini, pensado para tareas complejas y análisis profundo.
- **Gemini 4 Carbon**: modelo de frontera de Gemini disponible en planes de pago y empresariales.
- **Gemini 4 Hydrogen**: modelo rápido disponible en todos los planes (es el modelo predeterminado en niveles gratuitos, Google AI Plus, pruebas promocionales de Pro y *Antigravity Starter Quota*).
- **Orchestrator**: configuración dual que combina un modelo planificador (como Gemini 4 Neon o Gemini 4 Carbon) con un modelo ejecutor más rápido (como Gemini 4 Hydrogen) para equilibrar calidad y velocidad.
- **Modelos de terceros**: en planes elegibles también pueden habilitarse modelos asociados (como Anthropic Claude), sujetos a las reglas del plan o del administrador en cuentas empresariales.
- **Clave API propia (BYOK)**: configurar una clave personal de Gemini API (por ejemplo, desde Google AI Studio) solo está soportado en cuentas personales de Google, no en cuentas gestionadas de Workspace, Team o Enterprise.

Para ver la disponibilidad exacta por plan, consulta [Models](https://antigravity.google/docs/models.md).

---

## 4. Sistema de personalización

Antigravity permite adaptar el comportamiento del agente al proyecto y al equipo mediante cinco piezas principales:

| Tipo | Archivo / Carpeta | Alcance | Uso principal |
| :--- | :--- | :--- | :--- |
| **Rules** | `GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md` | Contextual / jerárquico | Estilo de código, restricciones de API y normas locales del proyecto. |
| **Skills** | `skills/<nombre>/SKILL.md` | Bajo demanda (*progressive disclosure*) | Procedimientos de varios pasos, *runbooks* y flujos especializados. |
| **Plugins** | `plugins/<nombre>/plugin.json` | Paquete | Agrupar *skills*, reglas, agentes, *hooks* y configuraciones MCP como una unidad instalable. |
| **Hooks** | `hooks.json` | Eventos del ciclo de vida | Ejecutar scripts o comandos en puntos específicos (por ejemplo, antes de ejecutar una herramienta). |
| **MCP Servers** | `mcp_config.json` | Integración de herramientas | Conectar el agente a servicios externos y proveedores de herramientas mediante Model Context Protocol. |

### Descubrimiento y prioridad

El agente busca personalizaciones automáticamente en el proyecto y en la configuración local de la máquina. En caso de conflicto de nombres, el orden de prioridad (de mayor a menor) es:

1. **Proyecto (workspace)**: búsqueda jerárquica desde el directorio actual hasta la raíz del repositorio (por ejemplo, `.agents/` o archivos `GEMINI.md` / `AGENTS.md`).
2. **Configuraciones declaradas del workspace**: registradas en `skills.json` o `plugins.json`.
3. **Configuración global local**: `~/.gemini/config/` (aplica a todos los proyectos de tu equipo).
4. **Personalizaciones integradas (*built-in*)**: empaquetadas con la aplicación y montadas por nombre.
5. **Configuraciones declaradas globales**: archivos JSON globales.

### Divulgación progresiva (*progressive disclosure*) y deduplicación

Para evitar saturar la ventana de contexto del modelo:

- De las **Skills**, inicialmente solo se cargan su nombre y descripción; el contenido completo de `SKILL.md` se lee únicamente cuando el agente o el usuario la activa.
- Las **Rules** marcadas como `model_decision` funcionan igual; solo las reglas `always_on` se cargan de forma incondicional.
- Todas las reglas se **deduplican** por ruta resuelta para no inyectarse más de una vez en el mismo turno.

---

## 5. Seguridad, permisos y *Terminal Sandbox*

Antigravity aplica controles de seguridad en dos niveles: **global** y **por proyecto** (los ajustes del proyecto tienen prioridad sobre los globales):

- **Política de ejecución de herramientas**: define si los comandos requieren aprobación (`always-proceed`, `request-review`, `strict`, `proceed-in-sandbox`).
- **Terminal Sandbox**: ejecuta los comandos del agente en un entorno restringido (por defecto con acceso al workspace y sin acceso de red ni a archivos fuera del proyecto).
- **Acceso a archivos fuera del workspace**: configurable como `allow`, `ask` o `deny`.
- **Política de acceso a internet**: configurable como `allow`, `ask` o `deny`.
- **Reglas granulares (*permission grants*)**: permisos y bloqueos específicos para archivos, comandos, URLs y dominios permitidos en el navegador.
- **Listas de comandos**: *allowlist* (siempre permitidos) y *denylist* (siempre bloqueados).

En organizaciones con Google Workspace o Enterprise, el administrador controla además qué modelos están permitidos, las políticas máximas de permisos, *Remote Control*, *Hosted Remote Agents* (desactivado por defecto) y los límites de gasto desde la **Gemini Admin Console** (`gemini.admin.google.com`).

---

## 6. Cuentas, planes y cuotas

El modelo de cuotas y facturación depende del tipo de cuenta:

| Tipo de cuenta / plan | Público | Cuota y facturación |
| :--- | :--- | :--- |
| **Personal (Free / AI Plus)** | Cuentas `@gmail.com` o personales | Cuota base con reinicio semanal (*Antigravity Starter Quota*). |
| **Personal (Google AI Pro / Ultra)** | Suscripciones individuales de pago | Cuotas más altas con reinicios cada 5 horas y semanales; opción de *AI credit overages* con créditos de Google One. |
| **Antigravity Starter Quota (Workspace)** | Cuentas de Workspace sin licencia de pago ni PAYG | Cuota inicial limitada por defecto (salvo que el administrador la desactive). |
| **Team Standard / Team Premium** (*Gemini for business*) | Equipos en Google Workspace (1 a 200 asientos) | Cuota por asiento compartida entre productos Gemini for business y Antigravity (sin reinicios de 5h/semanales de consumidor). *Team Premium* ofrece 5× la cuota de *Team Standard*. Excedentes y modelos de terceros requieren créditos prepagados PAYG habilitados por el administrador. |
| **Workspace Pay-As-You-Go (PAYG)** | Organizaciones Workspace | Sin cuota base incluida; todo el consumo se factura por token mediante créditos prepagados de la organización. |
| **Google Cloud Project Pay As You Go** | Desarrolladores con proyecto propio en GCP | Facturación por token a Cloud Billing mediante Vertex AI API (`aiplatform.googleapis.com`), bajo términos de Google Cloud. |
| **Gemini Enterprise** | Empresas | Licencias por asiento con cuotas incluidas agrupadas (*pooled*) o edición PAYG y controles administrativos centralizados. |

---

## 7. Comandos rápidos habituales

En la interfaz de chat puedes escribir `/` para activar flujos específicos:

- `/plan`: planificar paso a paso antes de ejecutar cambios complejos.
- `/goal`: ejecutar una tarea larga de forma autónoma y minuciosa hasta cumplir el objetivo.
- `/swarm`: coordinar múltiples agentes en paralelo sobre un mismo objetivo.
- `/schedule`: crear automatizaciones recurrentes o temporizadores.
- `/browser`: tareas que implican navegar, buscar o interactuar con aplicaciones web.
- `/compact`: resumir y compactar el contexto cuando una conversación se vuelve larga.
- `/grill-me`: alinear decisiones de diseño mediante una entrevista interactiva antes de implementar.
- `/learn`: persistir correcciones o aprendizajes para futuras tareas.
- `/plugin` y `/theme`: gestionar plugins o personalizar la apariencia de la interfaz.

---

## 8. Referencias oficiales

- **Primeros pasos**: https://antigravity.google/docs/getting-started.md
- **Modelos y niveles de pensamiento**: https://antigravity.google/docs/models.md
- **Planes, cuotas y créditos**: https://antigravity.google/docs/plans.md
- **Google Workspace**: https://antigravity.google/docs/workspace.md
- **Pay As You Go (Google Cloud)**: https://antigravity.google/docs/pay-as-you-go.md
- **Gemini Enterprise**: https://antigravity.google/docs/enterprise.md
- **Skills, Rules, Hooks, Plugins y MCP**: https://antigravity.google/docs/skills.md · https://antigravity.google/docs/rules.md · https://antigravity.google/docs/hooks.md · https://antigravity.google/docs/plugins.md · https://antigravity.google/docs/mcp.md
- **Permisos y Sandbox**: https://antigravity.google/docs/permissions.md · https://antigravity.google/docs/sandbox.md
- **SDK de Python**: https://github.com/google-antigravity/antigravity-sdk-python
- **Soporte**: https://antigravity.google/support
