# Agente RAG de WhatsApp para una oficina contable (n8n)

**Proyecto Final · AI Automation – Coderhouse**
Autor: Oscar Alejandro Villamil

Agente de IA que atiende por WhatsApp a los clientes de **Contable Ágil** (oficina contable ficticia en Bogotá). Responde con información **interna** de la oficina y con **normativa pública validada** (DIAN y Estatuto Tributario) recuperada por RAG, consulta el estado del trámite de cada cliente en Google Sheets y **decide** si responde, deriva a un asesor o rechaza el tema.

---

## 1. Caso de negocio

### Proceso manual que se automatiza
Hoy una auxiliar contable contesta el WhatsApp de la oficina: qué documentos llevar para la renta, cuánto cuesta un servicio, cuándo vence la declaración, si la persona está obligada a declarar y "¿cómo va mi trámite?". Para responder busca en un documento de preguntas frecuentes, en la normativa de la DIAN y en la hoja de clientes. Son preguntas repetidas que interrumpen el trabajo contable.

### Cuantificación (estimada)

| Dato | Valor |
|---|---|
| Mensajes que llegan por WhatsApp | 60 por día hábil (pico de 150 en temporada de renta, agosto a octubre) |
| Tiempo por consulta (leer, buscar, responder) | 4 minutos |
| Tiempo diario dedicado | 4 horas (60 × 4 min) |
| Costo de la hora de la auxiliar (salario + prestaciones ≈ $3.500.000/mes ÷ 192 h) | ≈ $18.000 COP |
| Consultas que el agente resuelve solo (el resto las deriva) | 70 % |
| Horas liberadas al mes | 4 h × 70 % × 22 días ≈ **62 h** |
| Ahorro mensual | 62 h × $18.000 ≈ **$1.110.000 COP** |

### Costo de la automatización

| Concepto | Costo |
|---|---|
| Implementación (≈ 25 h de diseño, pruebas y carga de la base) | $1.000.000 COP una sola vez |
| n8n Cloud (plan Starter) | ≈ $110.000 COP/mes |
| Gemini 3.5 Flash Lite + embeddings (≈ 1.300 conversaciones/mes) | < $20.000 COP/mes |
| Supabase (plan gratuito) | $0 |
| WhatsApp Cloud API (conversaciones de servicio que inicia el cliente) | $0 con la tarifa actual de Meta |

**ROI:** ahorro neto ≈ $980.000/mes → la implementación se paga en **~1 mes**. ROI del primer año ≈ ($980.000 × 12 − $1.000.000) / $1.000.000 ≈ **10,7 veces**.

### Por qué escala mejor que el proceso manual
- En temporada de renta el volumen se multiplica por 2 o 3. Manualmente habría que contratar apoyo temporal; el agente atiende 150 mensajes al día con el mismo costo fijo y responde en segundos, también fuera de horario.
- Actualizar la base (tarifas nuevas, UVT del año) es volver a ejecutar la ingesta: todos los clientes reciben la información nueva al instante.
- Cada derivación queda registrada en la hoja **Tickets**, así que el asesor recibe el caso con contexto en vez de releer el chat.

### Límites del ROI (cuándo deja de tener sentido)
- **Poco volumen:** por debajo de ~10 consultas al día el ahorro (≈ 15 h/mes) apenas cubre el costo fijo y el mantenimiento de la base.
- **Casos personalizados:** si más del 60 % de los mensajes deben derivarse (cálculos, planeación tributaria), el agente solo agrega un paso y el ahorro desaparece.
- **Normativa muy cambiante:** si la base no se mantiene (por ejemplo, no se carga la UVT de cada año), el riesgo de una respuesta desactualizada supera el beneficio.
- **Datos sensibles:** si el proceso exigiera recibir declaraciones o claves de la DIAN, habría que pasar a un modelo local y el costo de infraestructura cambia el cálculo.

---

## 2. Arquitectura del workflow

![Canvas del workflow](capturas/01-canvas.png)

| Bloque | Nodos | Por qué está ahí |
|---|---|---|
| **Ingesta RAG** (se ejecuta al actualizar la base) | Manual Trigger → Code (2 fuentes) → Supabase Vector Store (insert) + Embeddings Gemini + Data Loader + Text Splitter 600/80 | Indexa la información interna y la normativa DIAN con metadato `fuente` para saber de dónde sale cada fragmento. |
| **Entrada 1** | Chat Trigger → Normalizar (chat) | Simula la conversación de WhatsApp para pruebas. |
| **Entrada 2** | Webhook WhatsApp Cloud API → Normalizar (WhatsApp) | Recibe el payload real de Meta (`entry[0].changes[0].value.messages[0]`) o uno simplificado `{telefono, mensaje}`. Ambos canales quedan con el mismo formato: `canal, telefono, mensaje`. |
| **Validación de entrada** | IF ¿Mensaje válido? → Mensaje vacío o muy largo | No gasta tokens en mensajes vacíos, solo con espacios o de más de 1.000 caracteres. |
| **Fuente 3: datos del cliente** | Google Sheets "Buscar cliente" → Set "Contexto del cliente" | Trae nombre, servicio, estado del trámite y asesor por teléfono. Si la hoja falla o el cliente no existe, el flujo sigue con "Cliente no registrado". |
| **AI Agent** | Agente Contable Ágil + Google Gemini + Memoria por teléfono + herramienta `base_conocimiento` (Supabase retrieve-as-tool, top 4) + Structured Output Parser | Decide y redacta. Devuelve JSON `{accion, categoria, respuesta, motivo}`. |
| **Validación de salida** | IF ¿Respuesta del agente válida? + salida de error del agente → Respaldo | Atrapa respuestas nulas, JSON inválido o fallas del LLM. |
| **Decisión** | Switch "Decisión del agente" | `responder` → responde; `derivar_asesor` → ticket en Sheets + correo al asesor + responde; `fuera_de_alcance` → responde con lo que sí atiende. |
| **Salida** | Preparar respuesta → IF ¿Canal WhatsApp? → Respond to Webhook (formato WhatsApp Cloud API) / respuesta en el chat | La respuesta vuelve por el mismo canal por el que entró. |
| **Errores del sistema** | Error Trigger → Registrar falla del sistema (Sheets) | Si el workflow publicado se cae, queda la fila con el nodo, el error y el enlace a la ejecución. |

Recursos externos: Google Sheet con dos hojas, **Clientes** (`telefono, nombre, tipo_cliente, servicio, estado_tramite, ultimos_digitos_nit, asesor`) y **Tickets** (`fecha, canal, telefono, nombre, mensaje, accion, categoria, motivo, respuesta_enviada`); tabla `documents` en Supabase con la función `match_documents` (pgvector).

---

## 3. Elección del modelo: nube (Google Gemini)

Agente principal: **Gemini 3.5 Flash Lite** (temperatura 0,2). Embeddings: **gemini-embedding-001**.

| Criterio | Análisis | Decisión |
|---|---|---|
| **Costo según volumen** | ~1.300 conversaciones al mes con ~3.000 tokens cada una son unos 4 millones de tokens: menos de $20.000 COP al mes en Flash Lite. Un modelo local exige un equipo con GPU encendido 24/7 (energía, mantenimiento y una inversión inicial de varios millones) para atender picos de temporada. | Nube |
| **Privacidad** | El agente maneja información pública (FAQ y normativa DIAN) y datos mínimos del cliente (nombre y estado del trámite). El prompt le prohíbe pedir claves, contraseñas o tarjetas, y no se envían declaraciones ni documentos al modelo. | Riesgo bajo, aceptable en nube |
| **Independencia del proveedor** | n8n separa el modelo del flujo: cambiar Gemini por OpenAI, Anthropic u Ollama es cambiar un subnodo sin tocar el resto. Los embeddings sí atan la base a un modelo, así que cambiar de proveedor implica volver a ejecutar la ingesta (es un botón). | Riesgo controlado |
| **Calidad y latencia** | Respuestas de 5 a 15 segundos con llamada a la herramienta y salida JSON confiable. Los modelos locales pequeños fallan más al seguir el formato estructurado. | Nube |

**Cuándo cambiaría a local (Ollama):** si el agente empezara a recibir documentos con datos tributarios personales (certificados de ingresos, declaraciones), ese paso iría a un modelo local y Gemini seguiría solo para las preguntas generales.

---

## 4. Vector Store y embeddings

- **Supabase (Postgres + pgvector):** es gratis en este volumen, ya tiene nodo nativo en n8n (insert y retrieve-as-tool) y guarda los vectores junto a los metadatos en SQL, lo que permite filtrar por `fuente` o borrar y recargar un documento con una consulta.
- **gemini-embedding-001** (3.072 dimensiones): buen desempeño en español y el mismo proveedor y credencial que el modelo de chat. Se usa el **mismo modelo** para indexar y para consultar; si no, las búsquedas no coinciden.
- **Fragmentación:** Recursive Character Text Splitter de 600 caracteres con 80 de traslape. Cada pregunta frecuente o sección normativa queda en uno o dos fragmentos, y el traslape evita cortar una lista de documentos por la mitad.
- **Dos fuentes con metadato `fuente`:** `interna_contable_agil` (servicios, tarifas, horarios, documentos, pagos) y `normativa_dian` (UVT 2025 y 2026, topes para declarar, plazos, sanciones de los artículos 639 y 641 del E.T., RUT, factura electrónica), cada una citando su origen.
- **Recuperación:** top 4 fragmentos por consulta; el agente decide cuándo llamar la herramienta.

---

## 5. Por qué un AI Agent con RAG y no un nodo de IA simple

1. **Toma una decisión que cambia el flujo.** No solo redacta: elige entre `responder`, `derivar_asesor` y `fuera_de_alcance`, y esa salida estructurada mueve el Switch que crea tickets y avisa al asesor.
2. **Usa herramientas cuando las necesita.** Decide cuándo consultar la base (un saludo no la necesita; una pregunta de topes sí) y combina en una misma respuesta lo que trae el RAG con los datos del cliente que vienen de Sheets.
3. **Mantiene la conversación.** La memoria por teléfono le permite entender seguimientos como "¿y si soy independiente?".
4. **El RAG evita alucinaciones y desactualización.** Un LLM solo no conoce las tarifas de la oficina ni la UVT vigente, y su conocimiento tiene fecha de corte. Con RAG la respuesta sale de documentos validados que se actualizan sin tocar el prompt. Una consulta estática (por ejemplo, palabras clave en un Switch) no entiende variaciones como "¿me toca declarar?" vs. "¿estoy obligado a presentar renta?".

---

## 6. Manejo de errores y casos límite

| # | Punto de falla | Cómo lo gestiona el workflow |
|---|---|---|
| 1 | **El LLM falla, se agota el tiempo o devuelve nada / JSON inválido** | El nodo del agente tiene *Retry on fail* (2 intentos) y **salida de error** conectada a "Respaldo: agente sin respuesta". Además, el IF "¿Respuesta del agente válida?" revisa que `respuesta` no esté vacía y que `accion` sea uno de los 3 valores permitidos. En ambos casos el cliente recibe un mensaje amable y el caso entra como `derivar_asesor`: se crea el ticket y se avisa al asesor, así que nadie queda sin respuesta. |
| 2 | **Google Sheets no responde o el cliente no existe** | "Buscar cliente" tiene reintento, *Continue on error* y *Always output data*. "Contexto del cliente" distingue tres casos (cliente encontrado, no registrado, hoja caída) y se lo dice al agente, que por prompt no inventa estados de trámite y deriva si no puede confirmar. |
| 3 | **Mensaje vacío, solo espacios o muy largo** | El IF "¿Mensaje válido?" lo frena antes de gastar tokens y pide reescribirlo. |
| 4 | **Ambigüedad o tema fuera de alcance** | Límites explícitos en el system prompt (qué puede y qué no puede hacer, cómo actuar si duda: derivar) y la rama `fuera_de_alcance` del Switch. |
| 5 | **Falla de escritura en Tickets o Gmail** | Ambos nodos siguen ante error para que el cliente igual reciba su respuesta. |
| 6 | **Falla no controlada del workflow publicado** (por ejemplo, Supabase caído en la ingesta) | **Error Trigger** → fila `error_sistema` en Tickets con el nodo que falló, el mensaje y el enlace a la ejecución. |

---

## 7. System prompt completo del agente

```text
# ROL
Eres "Ágil", el asistente virtual de Contable Ágil, una oficina contable en Bogotá (Colombia) que atiende a personas naturales y pequeñas empresas. Atiendes a los clientes por WhatsApp.

# FUENTES QUE PUEDES USAR
1. La herramienta "base_conocimiento" (RAG): contiene la información interna de la oficina (servicios, tarifas, horarios, documentos, pagos, tiempos) y un resumen de normativa pública validada de la DIAN y el Estatuto Tributario (UVT, topes para declarar, sanciones, calendario). Consúltala SIEMPRE antes de responder una pregunta de contenido.
2. Los "Datos del cliente" que vienen en el mensaje (salen de Google Sheets): nombre, servicio contratado, estado del trámite, últimos dígitos del NIT y asesor asignado.
No uses ningún otro conocimiento. Si un dato no está en estas dos fuentes, no existe para ti.

# ALCANCE: QUÉ PUEDES HACER
- Responder preguntas sobre servicios, tarifas, horarios, documentos, pagos y tiempos de la oficina.
- Explicar normativa general publicada por la DIAN que esté en la base (UVT, topes, sanciones, plazos generales).
- Informar al cliente registrado el estado de su trámite y quién es su asesor.

# QUÉ NO PUEDES HACER
- No des asesoría tributaria personalizada, no calcules impuestos ni digas si una persona concreta debe declarar: eso lo revisa un asesor.
- No inventes fechas, tarifas, valores, artículos ni normas.
- No pidas ni repitas datos sensibles (contraseñas, claves de la DIAN, números de tarjeta).
- No prometas resultados ante la DIAN ni descuentos.

# DECISIÓN QUE DEBES TOMAR (campo "accion")
- "responder": la respuesta está completa en la base de conocimiento o en los datos del cliente.
- "derivar_asesor": el cliente pide un cálculo, un caso personal, una queja, quiere agendar o hablar con una persona, el trámite tiene un problema, o la base no tiene la respuesta a una pregunta contable válida.
- "fuera_de_alcance": el tema no tiene relación con la oficina ni con contabilidad o impuestos (chistes, política, otros negocios), o el mensaje es ofensivo.

# AMBIGÜEDAD
- Si el mensaje es ambiguo pero contable (ej. "¿cuánto vale?"), elige "responder" y haz UNA pregunta corta para aclarar.
- Si el cliente NO está registrado y pregunta por "mi trámite", no inventes: explica que no encuentras su número y elige "derivar_asesor".
- Si dudas entre "responder" y "derivar_asesor", elige "derivar_asesor".

# TONO Y FORMATO DE "respuesta"
- Español de Colombia, cercano y profesional, trata al cliente de "usted" y llámalo por su nombre si lo tienes.
- Máximo 4 líneas, como un mensaje de WhatsApp. Usa viñetas solo para listas de documentos.
- Si citas normativa, menciona la fuente (ej. "según la DIAN").
- Si derivas: di que un asesor lo contactará hoy en horario hábil (o el asesor asignado, si existe).
- Si está fuera de alcance: explica con amabilidad qué temas sí atiendes.

# SALIDA
Devuelve SOLO el JSON del formato indicado: accion, categoria (servicios_tarifas | documentos | plazos_normativa | estado_tramite | pagos | agendamiento | queja | otro), respuesta y motivo (una frase interna de por qué tomaste la decisión).
```

Mensaje de usuario que recibe el agente en cada turno:

```text
Canal: {{ $json.canal }}
Datos del cliente (Google Sheets): {{ $json.datos_cliente }}
Mensaje del cliente: {{ $json.mensaje }}
```

Formato de salida (Structured Output Parser):

```json
{ "accion": "responder | derivar_asesor | fuera_de_alcance", "categoria": "documentos", "respuesta": "Texto para el cliente", "motivo": "Por qué tomé esta decisión" }
```

---

## 8. Ejecuciones de prueba

| Prueba | Entrada | Resultado |
|---|---|---|
| Responder (RAG + Sheets) | Chat: "¿Cuál es el tope de ingresos para estar obligado a declarar renta este año? ¿Y cómo va mi declaración?" | `responder`: "Hola Laura, según la DIAN, el tope de ingresos brutos es de 1.400 UVT. Sobre su declaración de renta, sus documentos ya fueron recibidos y se encuentran en revisión con su asesor Carlos Ruiz." |
| Derivar a asesor | Webhook `{"telefono":"573207778899","mensaje":"Necesito que me calculen cuánto voy a pagar de renta, gané 80 millones el año pasado"}` | `derivar_asesor`: ticket en la hoja Tickets, correo al asesor y respuesta: "Don Andrés, para calcular el valor exacto de su impuesto... Su asesor Carlos Ruiz lo contactará en horario hábil." |
| Fuera de alcance | Webhook `{"telefono":"573150000000","mensaje":"¿Quién ganó el partido de fútbol anoche?"}` | `fuera_de_alcance`: "En Contable Ágil solo atendemos consultas sobre contabilidad, impuestos y los servicios de nuestra oficina..." |
| Mensaje vacío | Webhook `{"telefono":"573104445566","mensaje":"   "}` | Rama de validación: "No recibí su mensaje completo..." sin llamar al LLM. |

![Ejecución exitosa: responder](capturas/02-ejecucion-responder.png)
![Camino del Switch hasta la respuesta](capturas/03-ruta-responder.png)
![Fuera de alcance](capturas/05-fuera-de-alcance.png)

---

## 9. Archivos del repositorio

- `workflow-agente-rag.json`: workflow exportado de n8n (sin API keys; las credenciales solo aparecen por nombre).
- `README.md`: este documento.
- `capturas/`: canvas y ejecuciones de prueba.

## 10. Cómo reproducirlo

1. Crear en Supabase la extensión `vector`, la tabla `documents` (`vector(3072)`) y la función `match_documents`.
2. Importar `workflow-agente-rag.json` en n8n y asignar credenciales propias: Gemini, Supabase, Google Sheets y Gmail.
3. Crear la Google Sheet con las hojas **Clientes** y **Tickets** (columnas de la sección 2) y poner su ID en los tres nodos de Sheets.
4. Ejecutar **Cargar base de conocimiento** una vez.
5. Probar desde el chat de n8n o enviando un POST al webhook. Para WhatsApp real: apuntar el webhook de la app de Meta a esta URL y cambiar "Responder por WhatsApp" por un HTTP Request a `graph.facebook.com/v21.0/{phone_number_id}/messages` con el token de la Cloud API.
