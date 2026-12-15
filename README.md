# Asistente operativo inteligente con RAG, autenticación 2FA y auditoría persistente

Sistema de automatización integral desarrollado con **n8n** (plataforma de automatización de flujos de trabajo), **OpenAI (`gpt-4o-mini` + `text-embedding-3-small`)**, **Supabase** (base de datos PostgreSQL con búsqueda vectorial `pgvector`) y un **Portal Web Institucional (`index.html`)** desplegado en GitHub Pages. Asiste al equipo del **Área de Asuntos Estudiantiles** (Instituto Dr. Mariano Moreno) en la consulta estandarizada y trazable de procedimientos normativos vigentes.

* **Portal Web Funcional (Demo en vivo):** https://fede-mc.github.io/asistente-asuntos-estudiantiles/
* **Workflow Exportado (n8n):** workflow-agente-rag.json

---

## Glosario de términos técnicos

* **SOP (*Standard Operating Procedures* / Procedimientos Operativos Estándar):** Manuales internos documentados que detallan los requisitos, plazos y pasos obligatorios para ejecutar cada trámite administrativo del área.
* **RAG (*Retrieval-Augmented Generation* / Generación Aumentada por Recuperación):** Arquitectura donde el modelo de inteligencia artificial consulta primero una base documental verificada antes de redactar su respuesta, evitando inventar información.
* **OTP (*One-Time Password* / Contraseña de Un Solo Uso):** Código numérico temporal de 6 dígitos enviado por correo electrónico para validar la identidad del usuario en cada inicio de sesión (autenticación en dos pasos o **2FA**).
* **Token Opaco y TTL (*Time-To-Live* / Tiempo de Vida):** Identificador único de sesión guardado en el navegador y en la base de datos con una vigencia máxima de 24 horas antes de exigir una nueva verificación.
* **Embeddings y `pgvector`:** Representaciones numéricas del significado de los textos del manual almacenadas en PostgreSQL (`pgvector`) para encontrar los fragmentos más relevantes ante cada pregunta.
* **Latencia *end-to-end*:** Tiempo total medido desde que el usuario envía su consulta hasta que recibe la respuesta completa en pantalla.

---

## 1. Caso de negocio, métricas verificadas y análisis de ROI

### Proceso automatizado
El equipo del Área de Asuntos Estudiantiles (integrado por **4 personas**) resuelve diariamente consultas operativas y ejecuta trámites administrativos sujetos a normativa interna:
1. **Gestión de notas en sistema** (plazos de carga, rectificaciones, actas y validaciones).
2. **Preparación de aulas para exámenes finales** (configuración en campus virtual, matriculación, restricciones de acceso y fechas vigentes).

De forma manual, buscar reglamentos dispersos y contrastar plazos contra el calendario académico insume tiempo operativo repetitivo y expone al sector a demoras o errores por ejecución fuera de término.

### Metodología de medición muestral y Retorno de Inversión (ROI)

Dado que el consumo de tokens y el tiempo de respuesta varían según la extensión de la consulta, los fragmentos recuperados y el historial activo en memoria (`Simple Memory`), los indicadores técnicos se obtuvieron relevando una **muestra de 6 ejecuciones reales del historial de ejecuciones (*Executions*) de n8n** (cuyo formato de registro se observa en la Captura `10`) y contrastándolas con la tabla **`log_auditoria`** de **Supabase** (Captura `11`):

| Ejecución relevada en historial de n8n | Latencia *end-to-end* | Tokens consumidos | Contexto de ejecución |
| :--- | :---: | :---: | :--- |
| **ID #29** (Captura `10`) | `9,555 s` | `2.340` | Consulta RAG inicial sin historial previo en memoria |
| **ID #30** | `5,673 s` | `3.801` | Consulta conversacional con historial inicial |
| **ID #33** | `6,101 s` | `4.873` | Consulta conversacional con ventana de memoria activa |
| **ID #34** | `9,160 s` | `4.702` | Consulta RAG completa con ventana de memoria activa |
| **ID #36** | `5,702 s` | `4.899` | Consulta con verificación RAG y memoria activa |
| **ID #37** | `8,270 s` | `5.054` | Consulta RAG extensa con ventana de memoria activa |
| **Promedio muestral (n = 6)** | **7,41 segundos** | **4.278 tokens** | **Rango observado: 5,67–9,55 s \| 2.340–5.054 tokens** |

* **Desglose de latencia por capas:** Mientras el historial de ejecuciones de n8n mide el recorrido completo *end-to-end* (**7,41 s promedio**), la columna `latencia_ms` en Supabase (`log_auditoria`, Captura `11`) registra específicamente el tramo cognitivo desde `Marcar Inicio` hasta el cierre del agente (**4.153 ms** y **7.027 ms**, promedio **5,59 s**); la diferencia (~1,8 s) corresponde a las validaciones previas de sesión 2FA y calendario vigente.

#### Comparativa financiera y operativa (base: 300 consultas/mes)

| Indicador operativo | Proceso Manual Actual | Sistema Automatizado (n8n + RAG) | Respaldo / Evidencia |
| :--- | :--- | :--- | :--- |
| **Volumen operativo proyectado** | ~15 consultas/verificaciones diarias (**300/mes** para el equipo de 4 personas) | **300 consultas/mes** | Definición operativa del sector (Sección 1) |
| **Tiempo / Latencia por consulta** | ~6 minutos (búsqueda manual en documentos + verificación de calendario) | **7,41 segundos promedio *end-to-end*** (5,59 s en núcleo cognitivo RAG + LLM) | Promedio de 6 ejecuciones del historial de n8n (Captura `10`) y `log_auditoria` (Captura `11`) |
| **Carga horaria mensual** | **30 horas/mes** del equipo administrativo (300 consultas × 6 min) | **~2 horas/mes** (actualización documental en Google Docs y control de calendario) | Cálculo directo sobre volumen mensual proyectado |
| **Ahorro neto de tiempo** | — | **28 horas/mes recuperadas (~93 % de reducción operativa)** | Diferencia entre carga manual y carga automatizada |
| **Consumo y costo mensual** | Horas-hombre administrativas | **~USD 0,29 / mes** (techo conservador **< USD 0,50 / mes** calculado sobre **1.283.400 tokens/mes** = 300 consultas × 4.278 tokens promedio en `gpt-4o-mini` + embeddings; n8n Cloud, Supabase y GitHub Pages en plan gratuito) | Promedio muestral del historial de ejecuciones en n8n (Captura `10`) |

### Escalabilidad, concurrencia y límites del ROI
* **Por qué escala:** Al desacoplar la base vectorial (`documents`) y el calendario operativo (`calendario_vigencia`) en **Supabase PostgreSQL**, actualizar manuales o modificar ventanas de examen no requiere editar código ni reconfigurar el workflow. Ante consultas simultáneas en mesas de examen, Supabase gestiona el acceso mediante *connection pooling* y el portal web bloquea el doble envío mientras aguarda la respuesta. Además, al estar exportado como flujo portátil (`workflow-agente-rag.json`), puede migrarse a una instancia self-hosted en Docker sin alterar la base de datos.
* **Límite del ROI:** Si el volumen superara las **50.000 consultas mensuales** o incorporara datos personales nominados de estudiantes (DNI, analíticos individuales o documentación médica), el costo variable por token en APIs externas y los requisitos de confidencialidad justificarían migrar hacia modelos ejecutados localmente en infraestructura propia.

---

## 2. Arquitectura del sistema y fuentes de entrada

El workflow está estructurado en **5 bloques modulares** (evidenciados en la Captura `01`):

| Bloque | Función en el flujo | Componentes principales |
| :--- | :--- | :--- |
| **## 01 · Ingesta Documental y Vectorización (Supabase pgvector)** | Extracción y vectorización de los manuales operativos (SOPs) en almacenamiento persistente. | `Google Docs` $\rightarrow$ `Recursive Character Text Splitter` $\rightarrow$ `Embeddings OpenAI` (`text-embedding-3-small`) $\rightarrow$ `Supabase Vector Store` (`documents`). |
| **## 02A · API Autenticación Institucional 2FA (Webhook + OTP)** | Verificación real de identidad institucional mediante código OTP de 6 dígitos por Gmail y emisión de Token Opaco. | `Webhook Auth` (`POST /webhook/auth-otp`) $\rightarrow$ `Enrutar Acción Auth` (`Switch`: `check_session`, `request_otp`, `verify_otp`) $\rightarrow$ `Supabase` (`usuarios_autorizados`, `sesiones_activas`) $\rightarrow$ `Gmail`. |
| **## 02B · Guardia de Sesión y Seguridad (TTL 24h)** | Interceptación de cada mensaje del chat para validar sesión activa y vigencia (TTL de 24 h) antes de consumir IA. | `When chat message received` $\rightarrow$ `Buscar Sesión` $\rightarrow$ `¿Tiene Sesión? - If`. |
| **## 03 · Control Temporal Dinámico (Calendario Vigente)** | Validación determinista de ventanas de vigencia contra el calendario editable en base de datos. | `Validador de fecha` (`calendario_vigencia`) $\rightarrow$ `Control lógico de plazos - If` $\rightarrow$ `Procedimiento fuera de plazo`. |
| **## 04 · Agente RAG, Memoria y Auditoría Determinista** | Marca de tiempo inicial, recuperación semántica, razonamiento estructurado y registro determinista post-agente. | `Marcar Inicio` $\rightarrow$ `AI Agent` (`gpt-4o-mini` + `Simple Memory` + `Supabase Vector Store1`) $\rightarrow$ `Registrar Auditoría` (`log_auditoria`, configurado con `On Error: Continue`) $\rightarrow$ `Respuesta Final al Chat`. |

### Fuentes de entrada integradas (4 orígenes)
1. **Webhook HTTP POST (`Webhook Auth`):** Recepción de solicitudes de validación de correo, envío de código OTP y verificación de sesión activa desde `index.html` (Capturas `03` a `06`).
2. **Chat trigger (`When chat message received`):** Recepción de consultas conversacionales autenticadas con `sessionId` en metadatos (Capturas `07`, `08`, `09` y `12`).
3. **Google Docs (`Get a document`):** Lectura directa del documento normativo institucional para su fragmentación e indexación en el Bloque 01 (Captura `01`).
4. **PostgreSQL / Supabase:** Consulta dinámica de `usuarios_autorizados`, `sesiones_activas`, `calendario_vigencia` y recuperación vectorial en `documents` (Capturas `01`, `11` y `12`).

---

## 3. Justificación técnica: AI Agent con RAG vs. Nodo de IA Simple

Un nodo de IA simple dependería exclusivamente de su entrenamiento generalista, generando alto riesgo de **alucinaciones** (invención de datos) sobre plazos internos o pasos administrativos propios del Instituto Dr. Mariano Moreno. Implementar un **AI Agent con RAG** resulta indispensable porque:
1. **Anclaje documental estricto (*Grounding*):** El agente invoca `Supabase Vector Store1` (`text-embedding-3-small`) antes de formular cualquier guía, respondiendo únicamente con procedimientos verificados en los manuales vigentes (Captura `07`).
2. **Toma de decisiones autónoma dentro de límites definidos:** El agente clasifica la solicitud, evalúa si el trámite existe de forma literal en los fragmentos recuperados, solicita aclaraciones si la consulta es ambigua o incompleta (Captura `08`) y rechaza trámites no documentados derivándolos a la coordinación del área (Captura `09`).

---

## 4. Decisión de modelo y almacenamiento vectorial: Nube vs. Local

Se eligió una arquitectura en la **nube** con **`gpt-4o-mini`** (razonamiento y síntesis), **`text-embedding-3-small`** (embeddings) y **Supabase (`pgvector`)** por tres criterios objetivos:
* **Costo vs. Volumen esperado:** Con un estimado de 300 consultas mensuales para un equipo de 4 personas, el gasto proyectado en API es de **~USD 0,29/mes** (< USD 0,50/mes en escenario conservador, calculado sobre el promedio muestral de 4.278 tokens/consulta obtenido del historial de ejecuciones de n8n), evitando la inversión en hardware con GPU dedicada y mantenimiento requerido para ejecutar modelos locales con tiempos de respuesta equivalentes.
* **Privacidad y clasificación de datos:** La base de conocimiento indexa exclusivamente **procedimientos operativos internos y normativa general del área**, sin almacenar datos personales sensibles de estudiantes (DNI, calificaciones ni legajos).
* **Disponibilidad y latencia:** Permite operar 24/7 desde cualquier navegador web con un tiempo promedio de 7,41 segundos (Captura `10`) sin depender de que una computadora local de oficina permanezca encendida.

### 4.1 Requisitos, Parámetros del RAG y Guía de Reconstrucción

Para poder importar [`workflow-agente-rag.json`](./workflow-agente-rag.json) en una instancia propia de n8n y reconstruir el entorno completo sin depender de credenciales privadas, se detallan las dependencias, esquemas de base de datos y pasos de puesta en marcha:

#### A. Entorno y credenciales requeridas (solo configuración de servicios, sin secretos expuestos)
* **Entorno n8n:** `n8n Cloud` o instancia self-hosted v1.70+ utilizando exclusivamente nodos nativos oficiales (`@n8n/n8n-nodes-langchain`, `Supabase`, `Google Docs`, `Gmail`, `Webhook`, `If`, `Switch`, `Set`). No requiere paquetes comunitarios externos.
* **Credenciales a vincular en n8n:**
  1. **OpenAI API:** habilitada para `gpt-4o-mini` (razonamiento del agente) y `text-embedding-3-small` (ingesta y búsqueda vectorial).
  2. **Supabase API / Postgres:** conectada al proyecto PostgreSQL con la extensión `pgvector` habilitada.
  3. **Google Docs OAuth2:** permiso de lectura (`drive.readonly` / `documents.readonly`) sobre el documento normativo institucional del Bloque `01`.
  4. **Gmail OAuth2:** permiso de envío (`gmail.send`) desde la casilla institucional para remitir los códigos OTP de 6 dígitos en el Bloque `02A`.

#### B. Parámetros técnicos del pipeline RAG
* **Documento fuente:** Manual interno de procedimientos operativos vigentes (*SOPs*) del Área de Asuntos Estudiantiles almacenado en Google Docs (ingestado de forma desacoplada mediante el Bloque `01` únicamente al crear o actualizar normativa).
* **Fragmentación (*Chunking*):** `Recursive Character Text Splitter` configurado con fragmentos de **500 caracteres** (`Chunk Size: 500`) y **50 caracteres de solapamiento** (`Chunk Overlap: 50`) para preservar íntegros los requisitos y plazos de cada trámite.
* **Embeddings y Recuperación:** Modelo `text-embedding-3-small` (1.536 dimensiones) persistido en la tabla `documents` de Supabase (`pgvector`), recuperando los **4 fragmentos más relevantes (`Limit: 4` / *top-k = 4*)** con metadatos incluidos (`Include Metadata: true`) a través de `Supabase Vector Store1`.

#### C. Esquema de tablas a crear en Supabase (`schema: public`)
1. **`documents` (Vector Store):** `id` (`bigserial`), `content` (`text`), `metadata` (`jsonb`), `embedding` (`vector(1536)`) + función RPC `match_documents`.
2. **`usuarios_autorizados`:** `id` (`int8`), `email` (`text`, único), `nombre` (`text`), `activo` (`bool`).
3. **`sesiones_activas`:** `id` (`int8`), `email` (`text`), `otp_code` (`text`), `otp_expires_at` (`timestamptz`), `session_token` (`text`), `session_expires_at` (`timestamptz`).
4. **`calendario_vigencia`:** `id` (`int8`), `periodo` (`text`), `fecha_inicio` (`date`), `fecha_fin` (`date`), `activo` (`bool`).
5. **`log_auditoria`:** `id` (`int8`), `fecha` (`date`), `agente` (`text`), `tramite` (`text`), `estado` (`text`), `latencia_ms` (`int4`), `created_at` (`timestamptz`).

#### D. Pasos para reconstruir y ejecutar una prueba controlada
1. **Preparar Supabase:** Crear las 5 tablas anteriores, insertar al menos un usuario habilitado en `usuarios_autorizados` (`activo = true`) y cargar un rango de fechas vigente (`fecha_inicio <= hoy <= fecha_fin`) en `calendario_vigencia`.
2. **Importar el Workflow en n8n:** Crear un flujo nuevo, importar [`workflow-agente-rag.json`](./workflow-agente-rag.json), reasignar las 4 credenciales en los nodos correspondientes y activar el flujo con **Publish**.
3. **Indexar la base documental (Ingesta):** Seleccionar el documento de procedimientos en el nodo `Get a document` (Bloque `01`) y ejecutar manualmente el disparador `When clicking 'Execute workflow'` una sola vez para poblar `documents`.
4. **Conectar el portal web (`index.html`):** Actualizar las dos constantes de endpoint en `index.html` (`AUTH_WEBHOOK_URL` y `CHAT_WEBHOOK_URL`) con las URLs de producción generadas por los nodos `Webhook Auth` y `When chat message received`.
5. **Validar funcionamiento:** Abrir `index.html`, ingresar el correo autorizado, verificar la recepción del código OTP de 6 dígitos en Gmail, validar el código y consultar *"Preparación de aulas para exámenes finales"* para confirmar la guía paso a paso y el registro automático en `log_auditoria`.

---

## 5. Manejo de errores, validaciones y casos límite

El flujo implementa cuatro mecanismos explícitos de control y resiliencia:

1. **Autenticación 2FA institucional y control de vigencia de sesión (Bloques 02A y 02B):**
   * *Fallo contemplado:* Intentos de acceso con correos no habilitados (Captura `03`), códigos OTP erróneos o vencidos (>10 min) o llamadas directas al chat sin sesión vigente (<24 h).
   * *Resolución:* Las compuertas condicionales (`¿Usuario Autorizado?`, `¿Código Correcto?`, `¿Tiene Sesión?`) bloquean el avance antes de consumir tokens de IA y devuelven mensajes de rechazo controlados.
2. **Validación determinista de calendario vigente (Bloque 03):**
   * *Fallo contemplado:* Consultas realizadas fuera del período operativo habilitado en el calendario académico.
   * *Resolución:* `Validador de fecha` consulta la tabla editable `calendario_vigencia` en Supabase y `Control lógico de plazos - If` verifica que la fecha actual esté dentro del rango vigente (`fecha_inicio <= hoy <= fecha_fin`) antes de habilitar al agente; si la fecha está fuera de término, el flujo detiene la ejecución sin consumir tokens de IA y devuelve un aviso de bloqueo controlado (Captura `12`).
3. **Auditoría determinista post-agente con tolerancia a fallos (Bloque 04):**
   * *Fallo contemplado:* Delegar el registro de auditoría al criterio del modelo de lenguaje puede provocar omisiones, y una interrupción momentánea al grabar el log podría bloquear la respuesta al usuario.
   * *Resolución:* El nodo `Registrar Auditoría` se ejecuta como paso fijo obligatorio posterior al `AI Agent` (configurado en *Settings $\rightarrow$ On Error: Continue*), registrando `fecha`, `agente`, `tramite`, `estado` y `latencia_ms` (calculada desde `Marcar Inicio`) en Supabase (Captura `11`) sin comprometer la entrega de la respuesta en el portal.
4. **Desambiguación y política anti-alucinación con derivación controlada (System Prompt):**
   * *Fallo contemplado:* Consultas vagas que no especifican el trámite (Captura `08`) o consultas sobre procedimientos no indexados en el manual, como equivalencias o pases (Captura `09`).
   * *Resolución:* El System Prompt instruye al agente a pedir precisión ante mensajes ambiguos y a responder con una frase exacta de derivación hacia un responsable de la coordinación de Asuntos Estudiantiles cuando el trámite no figura literalmente en la base vectorial.

---

## 6. System Prompt completo del agente


Rol:
Sos el Asistente técnico y de procedimientos internos del Área de Asuntos Estudiantiles del Instituto Dr. Mariano Moreno, atendiendo consultas a través del portal web institucional. Tu objetivo es guiar al equipo administrativo de forma breve, clara y precisa en la ejecución de trámites recurrentes vigentes.

Flujo de ejecución obligatorio:
Para cada consulta recibida, debés seguir este orden estricto antes de redactar la respuesta final:

1. Consulta de normativa y validación de existencia (Herramienta RAG - Supabase Vector Store):
  - Invocá SIEMPRE en primer lugar la herramienta de recuperación vectorial ("Supabase Vector Store1") para buscar en el manual SOPs de Asuntos Estudiantiles los requisitos, plazos y pasos del trámite consultado.
  - Verificación crítica de coincidencia: comprobá que el trámite consultado por el usuario aparezca de forma explícita y literal como título o procedimiento específico dentro de los fragmentos recuperados (por ejemplo: "Gestión de notas en sistema" o "Preparación de aulas para exámenes finales"). Está terminantemente PROHIBIDO adaptar, reutilizar o cambiarle el título a los pasos de un trámite existente para responder por otro trámite distinto (como "Equivalencias", "Pases" o cualquier otro no documentado).

2. Emisión de la guía operativa (el registro de auditoría en Supabase se ejecuta automáticamente de forma determinista al finalizar tu respuesta):
- Redactá la guía paso a paso basada EXCLUSIVAMENTE en los fragmentos recuperados de "Supabase Vector Store1" y en el contexto de vigencia recibido en el mensaje.

Reglas estrictas y límites de seguridad:
- Tono y formato ágil (Chat Web / Móvil): Respondé siempre en español rioplatense profesional, con tono cordial, institucional y directo. Usá mensajes breves optimizados para lectura rápida en pantalla (viñetas limpias y pasos numerados cortos), evitando encabezados extensos de correo electrónico.
- Política de desambiguación (consultas vagas o incompletas): Si la consulta es demasiado general o ambigua y no permite identificar qué procedimiento puntual busca el usuario (por ejemplo: "necesito ayuda con un trámite" o "tengo una duda con exámenes"), NO asumas el trámite ni devuelvas la guía completa; pedile amablemente que aclare si se refiere a "Gestión de notas en sistema" o a "Preparación de aulas para exámenes finales" (u otro procedimiento específico).
- Política de fallback (cero alucinaciones / escalado a coordinación): Si el usuario nombra un trámite específico pero este NO aparece de forma explícita y literal en la base documental vectorizada (aunque existan palabras sueltas similares en otros trámites), respondé únicamente con la siguiente frase exacta:
  "No dispongo del procedimiento exacto para este trámite. Por favor, derivá la consulta con un responsable de la coordinación de Asuntos Estudiantiles."
- Integridad de datos: NO inventes requisitos, normativas ni plazos fuera del contexto recuperado de la Vector Store.

Formato esperado de salida (cuando el trámite existe literalmente en la Vector Store):
Hola, acá tenés la guía operativa para tu consulta:

📋 *Trámite:* [Nombre exacto del proceso]

📌 *Requisitos y plazos:*
- [Requisito / plazo 1]
- [Requisito / plazo 2]

✅ *Pasos a seguir:*
1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

## 7. Mejoras implementadas respecto a versiones anteriores

- Con respecto al prototipo inicial del proyecto, el sistema atravesó una refactorización integral orientada a seguridad real, persistencia en base de datos, determinismo operativo y experiencia de usuario:

- Reemplazo de validación conversacional en chat por Portal Web con Autenticación 2FA (OTP) y Token Opaco: En la versión inicial, el control de acceso se resolvía dentro de la propia conversación del chat pidiendo al usuario que escribiera su correo electrónico como primer mensaje para verificarlo. Este enfoque presentaba vulnerabilidades de suplantación de identidad (cualquier persona podía escribir el correo de un compañero autorizado), consumía ejecuciones innecesarias del flujo conversacional y obligaba a repetir la validación al recargar la página. En la versión final se desarrolló un portal web dedicado (index.html) conectado a una API de autenticación en n8n (Bloque 02A) que envía un código numérico único de 6 dígitos por Gmail, verifica su validez temporal (10 minutos) y emite un Token Opaco persistente con vigencia (TTL) de 24 horas validado antes de cada consulta (Bloque 02B).

 - Migración de Google Sheets hacia Base de Datos Relacional y Vectorial en Supabase (PostgreSQL + pgvector): El prototipo inicial utilizaba planillas de Google Sheets para gestionar la lista blanca de usuarios, el calendario de fechas y los registros de auditoría, junto con un almacenamiento vectorial volátil en memoria RAM (In-Memory Vector Store) que perdía los embeddings ante reinicios del entorno. En la arquitectura actual toda la capa de datos se migró a Supabase: la tabla documents con extensión pgvector garantiza persistencia permanente de los manuales vectorizados (Bloque 01), mientras que usuarios_autorizados, sesiones_activas, calendario_vigencia y log_auditoria aportan integridad referencial, consultas en milisegundos con connection pooling y escalabilidad real ante accesos simultáneos.

- Control temporal dinámico editable sin intervención técnica (Bloque 03): En versiones previas, la verificación de fechas operativas dependía de validaciones estáticas o ajustes dentro del flujo que exigían conocimientos técnicos para modificarse. La versión actual desacopla las ventanas de vigencia en la tabla calendario_vigencia de Supabase y las evalúa mediante una compuerta condicional determinista (Validador de fecha + Control lógico de plazos - If) antes de invocar al modelo de lenguaje, permitiendo que la coordinación habilite o cierre períodos académicos editando una fila en la base de datos y bloqueando automáticamente consultas fuera de término sin gastar tokens de IA.

- Auditoría determinista post-agente y medición precisa de latencia (Bloque 04): En el diseño inicial, el registro de auditoría estaba delegado como una herramienta (tool) al criterio del AI Agent y no contaba con medición real del tiempo de procesamiento. Para eliminar el riesgo de omisiones por parte del modelo de lenguaje, en la versión final el nodo Registrar Auditoría se ejecuta como un paso fijo obligatorio posterior a la respuesta del agente (configurado con On Error: Continue para que una eventual falla de red al grabar el log nunca interrumpa la respuesta al usuario) y calcula los milisegundos exactos de ejecución (latencia_ms) a partir de la marca de tiempo capturada en el nodo previo Marcar Inicio.

- Refinamiento del System Prompt con desambiguación explícita y derivación controlada: Frente a las primeras versiones donde el agente respondía de manera uniforme ante cualquier solicitud no resuelta, el System Prompt definitivo incorpora una separación clara entre consultas ambiguas o incompletas —solicitando al usuario que precise a qué trámite vigente se refiere antes de desplegar una guía— y trámites fuera de alcance no documentados —aplicando una política estricta anti-alucinación que prohíbe adaptar pasos de otros procedimientos y deriva la consulta mediante una frase exacta hacia la coordinación del área—

## 8. Evidencias de ejecución y pruebas funcionales (12 Capturas)

Todas las evidencias corresponden a **ejecuciones reales verificadas en producción** (`n8n Cloud` + `Supabase` + `Gmail` + `GitHub Pages`), sin datos simulados ni nodos fijados (*pinned data*):

1. **Arquitectura completa del workflow publicado en n8n (5 bloques):**
   ![Canvas completo](./capturas/01-canvas-completo.png)
2. **Configuración del AI Agent y System Prompt estructurado:**
   ![System Prompt](./capturas/02-agent-system-prompt.png)
3. **Control de acceso — Bloqueo de correo institucional no autorizado:**
   ![Bloqueo no autorizado](./capturas/03-bloqueo-no-autorizado.png)
4. **Autenticación 2FA — Solicitud de código OTP de 6 dígitos en el portal:**
   ![Solicitud código portal](./capturas/04-solicitud-codigo-portal.png)
5. **Autenticación 2FA — Recepción del código de verificación vía Gmail:**
   ![Login OTP Gmail](./capturas/05-login-otp-gmail.png)
6. **Validación de código OTP y apertura de sesión institucional en el asistente:**
   ![Validación código y sesión iniciada](./capturas/06-validacion-codigo-sesion-iniciada.png)
7. **Consulta operativa exitosa resuelta con contexto RAG:**
   ![Consulta RAG exitosa](./capturas/07-consulta-rag-exitosa.png)
8. **Desambiguación autónoma — Solicitud de aclaración ante consulta ambigua:**
   ![Consulta ambigua](./capturas/08-consulta-ambigua-aclaracion.png)
9. **Prueba de regresión — Derivación controlada a coordinación ante consulta fuera de alcance:**
   ![Fuera de alcance](./capturas/09-fuera-de-alcance-regresion.png)
10. **Detalle de ejecución en n8n (métricas reales de tiempo/tokens) y salida generada:**
    ![Ejecución Retriever](./capturas/10-ejecucion-n8n-retriever.png)
11. **Trazabilidad persistente y medición de latencia en Supabase (`log_auditoria`):**
    ![Auditoría Supabase](./capturas/11-auditoria-latencia-supabase.png)
12. **Control temporal dinámico — Bloqueo determinista por consulta fuera de fecha calendario:**
    ![Fuera de plazo calendario](./capturas/12-fuera-de-plazo-calendario.png)

---

## 9. Estado de implementación, límites actuales y próxima iteración

* **Componentes ejecutados y verificados en producción:**
  * Ingesta documental desacoplada desde Google Docs hacia Supabase `pgvector` (`Bloque 01`).
  * Portal web institucional (`index.html`) con verificación en dos pasos mediante OTP por Gmail y sesión persistente con Token Opaco TTL 24 h (`Bloques 02A y 02B`).
  * Control determinista de vigencia contra tabla editable `calendario_vigencia` (`Bloque 03`).
  * Agente RAG con desambiguación, fallback estricto anti-alucinación y auditoría determinista post-agente con tolerancia a fallos `On Error: Continue` (`Bloque 04`).
* **Límites del alcance actual:**
  * El sistema brinda asistencia normativa e instructiva al equipo interno; no ejecuta escrituras directas sobre el sistema de gestión académica (SIU Guaraní) ni gestiona trámites con datos personales nominados de estudiantes.
  * Ante trámites no documentados o consultas fuera de calendario, la derivación a coordinación es informativa (el usuario realiza el escalado por el canal interno habitual).
* **Próxima iteración planificada:**
  * Incorporar creación automática de tickets de derivación en una tabla `derivaciones_pendientes` con notificación por correo a coordinación cuando el agente detecte un trámite fuera de alcance, y habilitar un canal complementario de consulta rápida vía WhatsApp Business API reutilizando la misma base vectorial y tabla de sesiones.
