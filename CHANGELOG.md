# Changelog

Todos los cambios relevantes de PlumA se documentan en este fichero.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el versionado es SemVer con sufijos `-alpha` / `-beta`. Las notas íntegras
de cada versión publicada, junto con su manifiesto SHA-256, están adjuntas a
la entrada correspondiente de
[GitHub Releases](https://github.com/Token-Vean/Pluma/releases).

## [0.7.4] — sin publicar

Versión de seguridad. Responde a la reevaluación del 22 de noviembre de 2026
sobre la rama principal (b45ed2f) y el ZIP de Windows 0.7.3. La etiqueta 0.7.3
identificaba dos configuraciones de seguridad distintas (el ZIP publicado y la
rama principal con los controles de noviembre); desde esta versión, cada
configuración distribuida lleva su propio número.

### Seguridad

- **Ollama 0.21.2 → 0.40.17 en el perfil bundled (CVE-2026-103663).** CERT
  Polska amplió el 17 de noviembre el intervalo afectado de la vulnerabilidad
  de path traversal en `/api/pull`: abarca todas las versiones anteriores a
  0.35.0, incluida la 0.21.2 que fijaba PlumA. Un digest de capa manipulado
  permite escribir fuera del almacén de modelos y, en la imagen Docker
  oficial, ejecutar código como root al reiniciar (CVSS 9,4 con permiso de
  escritura en el directorio de bibliotecas; 6,9 sin él). El Compose no
  publica el puerto de Ollama en el anfitrión, lo que reducía el alcance
  directo, pero el instalador ejecuta `ollama pull` en ese contenedor.
- **Versión mínima de Ollama exigida por el backend.** `bootstrap.py` consulta
  `/api/version` al arrancar y no deja la aplicación lista si el motor es
  anterior a 0.35.0 (`VERSION_MINIMA_OLLAMA`) o no informa de su versión. Se
  aplica también en modo host, donde PlumA reutiliza el Ollama del usuario: la
  interfaz muestra cómo actualizarlo.
- **`OLLAMA_NO_CLOUD=1` en el servicio Ollama del Compose**, como literal.
  Desactiva en el propio motor los modelos cloud y la búsqueda web, una capa
  que no depende de los controles de PlumA. `INSTALACION.md` explica cómo
  activarlo en un Ollama nativo (modo host).
- **La comprobación previa a la inferencia falla cerrado ante metadatos
  ambiguos.** `llm.verificar_modelo_local()` aceptaba cualquier respuesta HTTP
  200 de `/api/show` sin `remote_host`/`remote_model`, incluido un objeto JSON
  vacío. Ahora exige la estructura de un modelo almacenado en el equipo
  (`details` con formato o familia, y `model_info` o `modelfile`) y, si no la
  encuentra, no envía el documento.
- **El registro del OCR ya no incluye el nombre del fichero.** El aviso de
  OCR descartado por baja calidad llevaba una etiqueta derivada del nombre
  original; un apellido o una referencia de expediente podía quedar en los
  logs, en contra de lo que declara `CUMPLIMIENTO.md`. Ahora registra solo la
  posición de la página o imagen.
- La integración continua escanea con Trivy también la imagen
  `ollama/ollama` del perfil bundled (informativo, no bloquea), y
  `security_static_check.py` falla si el Compose fija una versión de Ollama
  anterior a la mínima, si falta `OLLAMA_NO_CLOUD` o si el workflow no escanea
  la misma imagen que usa el Compose.

### Paquete para Windows

- **El paquete se genera desde el repositorio.** El lanzador
  `PlumA - Instalar y abrir.vbs`, la carpeta `ayuda` y el panel PowerShell
  (`panel/PlumAPanel.ps1` y `panel/scripts/`) solo existían en el ZIP: la
  etiqueta publicada no permitía saber qué contenía el paquete. Ahora están
  versionados (`packaging/windows/` y `panel/`) y
  `scripts/empaquetar_windows.py` construye el ZIP a partir de los objetos de
  Git de una referencia, con orden, fechas y permisos fijos, y escribe el
  `.sha256`. Con `--verificar` comprueba que un ZIP coincide fichero a fichero
  con una etiqueta. La estructura del paquete es la de la 0.7.3.
- **«1. Comprobar requisitos» avisa de un Ollama afectado.** El panel lee la
  versión del Ollama del equipo y, si es anterior a 0.35.0, lo marca como
  requisito pendiente y explica cómo actualizarlo, antes de instalar.
- La ayuda (`LEEME.txt`) y el aviso final de la instalación en modo host
  mencionan la versión mínima de Ollama y `OLLAMA_NO_CLOUD=1`.

### Incluido en la rama principal desde la 0.7.3

- Bloqueo de modelos cloud de Ollama por su nombre (PR #20).
- Filtrado de modelos remotos por los metadatos de Ollama en el catálogo y
  comprobación con `/api/show` antes de procesar texto o imágenes (PR #23).
- `pypdf` 6.21.2 → 7.3.1: corrige, entre otros, CVE-2026-119203 y
  CVE-2026-150312 (consumo de memoria con tablas CMap manipuladas en un PDF).

### Pendiente antes de publicar

- Fijar `ollama/ollama:0.40.17` por digest tras validarlo (procedimiento en
  `KNOWN_ISSUES.md`).
- Validar el motor nuevo en modo nativo y en Docker, incluido `cap_drop: ALL`,
  con un flujo de texto y otro de imagen sobre documentos sintéticos,
  registrando las conexiones salientes durante la inferencia.
- Publicar la etiqueta y adjuntar a la release el ZIP y el `.sha256`
  generados desde ella.

## [0.7.3] — 2026-10-30

### Seguridad

- `pillow` 12.3.0 → 13.0.0: corrige 4 avisos críticos y 23 altos (desbordamientos
  de heap en los decodificadores TIFF y JPEG y en FreeType, inyección de
  argumentos en la llamada a Ghostscript, lecturas fuera de límites). PlumA
  decodifica imágenes y páginas de PDF aportadas por el usuario. Pillow 13
  exige Python 3.11 o superior; la imagen Docker ya usa 3.12 y
  `requires-python` ya era `>=3.11`.
- `pypdf` 6.19.0 → 6.21.2: 7 avisos moderados y 1 bajo de denegación de
  servicio por PDF manipulado, publicados después de la subida a 6.19.0.
- `certifi` 2026.4.22 → 2026.10.19: retira las raíces emSign cuyas CA
  intermedias quedaron comprometidas.
- **BadHost / CVE-2026-48710, defensa en profundidad.** La exención CSRF de
  `/api/estado` y `/api/csrf` se decidía con `request.url.path`, que Starlette
  reconstruye a partir de la cabecera `Host`. Pasa a usar la ruta ASGI cruda
  `request.scope["path"]`, igual que Tipo; también en los registros de
  `local_access.py` y en la cabecera `Cache-Control` de `api.py`. No era
  explotable con Starlette 1.3.1 ni desde un navegador, pero ya no depende de
  ello. `security_static_check.py` impide reintroducir `request.url.path`.
- `pypdf` 6.16.1 → 6.19.0: corrige ocho vulnerabilidades de denegación de
  servicio publicadas después del corte de la v0.7.2 (CVE-2026-102993 a
  CVE-2026-103000): etiquetas de página romanas o alfabéticas desmesuradas,
  tokens de objetos indirectos, consumo de memoria en el mapeo y el análisis de
  fuentes, flujos `FlateDecode`, campos de formulario y PDF con muchos ficheros
  incrustados. PlumA lee PDF aportados por el usuario; el sandbox de lectores
  acota el impacto al proceso hijo, pero no lo elimina.
- `anyio` 4.13.0 → 4.14.2: corrige CVE-2026-63374 (suplantación de
  certificados TLS por codificación incorrecta de nombres de dominio
  internacionalizados; PYSEC-2026-4024 y PYSEC-2026-4025 en pip-audit). PlumA
  solo abre conexiones HTTP locales con Ollama, sin TLS, así que no es
  explotable en su uso normal; se actualiza para mantener limpia la auditoría.

### Corregido

- **«El modelo devolvió JSON inválido; se omiten propuestas».** La respuesta se
  pedía en modo JSON blando (solo instrucción en el prompt) y cualquier defecto
  de sintaxis del modelo —un salto de línea literal dentro de un valor, comillas
  sin escapar al citar un pasaje entrecomillado del documento, una coma final,
  `None` en lugar de `null`— descartaba la propuesta entera. Tres cambios:
  - `PLUMA_OLLAMA_JSON_MODE=schema` (nuevo valor por defecto): la extracción
    envía a Ollama el esquema JSON exacto de la respuesta
    (`extractor.esquema_json_respuesta()`), y el muestreo queda restringido a
    JSON válido con esas claves; los campos de lista con catálogo se limitan a
    sus valores permitidos. Si Ollama rechaza la gramática para un modelo, se
    reintenta una vez sin `format`. La ruta de visión no cambia.
  - `llm.extraer_json_texto()` acepta caracteres de control dentro de cadenas
    y, como último recurso, aplica `llm.reparar_json()`: escapa comillas
    internas, saltos de línea y tabuladores, elimina comas finales y convierte
    literales de Python. Solo corrige la forma; no añade contenido.
  - La extracción monolítica (modos esencial y personalizado) reintenta una vez
    con el prompt reforzado ante JSON inválido, como ya hacía la extracción por
    áreas.
- **`repeat_penalty: 1.15` en `pluma-runtime.yaml` penalizaba la propia sintaxis
  JSON** (comillas, dos puntos y las claves que se repiten en cada campo). Pasa
  a 1.0.
- **Tiempo de espera de Ollama no configurable.** La lectura textual estaba
  fijada en 300 s en el código. Ahora se controla con `OLLAMA_TIMEOUT_SECONDS`.
  Además, `OLLAMA_VISION_TIMEOUT_SECONDS` y `PLUMA_OLLAMA_JSON_MODE` no llegaban
  al contenedor aunque se definieran en `.env`, porque `docker-compose.yml` no
  las pasaba; ahora sí.
- **Contenido de la respuesta del modelo en el log.** La detección de tipo
  registraba los primeros 200 caracteres de una respuesta inválida, que pueden
  contener texto del documento. Ahora, como la extracción, solo registra
  metadatos (`llm.describir_error_json()`: longitud, error y posición).

- **Los campos manuales (`extraible: no`) se trataban como extraíbles.**
  PyYAML sigue YAML 1.1 y carga `no` sin comillas como el booleano `False`, no
  como la cadena `"no"` con la que compara el código. En ISAD(G) completo se
  enviaban al modelo los 26 campos en lugar de 14 (los 12 manuales sin
  instrucción); en el modo esencial de ISAAR(CPF), ISDF e ISDIAH entraban los
  obligatorios manuales; `aplicar_defaults()` nunca aplicaba los valores por
  defecto y la interfaz no marcaba esos campos como manuales.
  `extractor.cargar_esquema()` normaliza ahora el valor (`False` → `no`,
  `True` → `si`, `Sí` → `si`) y rechaza cualquier otro con un error que indica
  el campo y el fichero. Los YAML no necesitan cambios.
- **Evidencias de documentos visuales presentadas como verificadas.** Tras la
  lectura visual previa, las evidencias se cotejaban con la transcripción
  generada por el propio modelo y podían aparecer como «evidencia verificada en
  texto» con confianza alta. `Entrada` incorpora `origen_texto`
  (`documento` | `lectura_visual`). Cuando el texto procede de la lectura
  visual, una evidencia encontrada en la transcripción se marca como
  `no_verificable`, se descarta su span y la confianza alta baja a media; si
  ni siquiera aparece en la transcripción, queda `no_localizada` con confianza
  baja.
- **Lectura visual previa repetida al fallar.** Si la lectura de `api.py` no
  devolvía texto, `extractor.extraer()` volvía a lanzarla sobre las mismas
  imágenes antes de pasar a la extracción directa por visión, duplicando las
  llamadas más lentas. `Entrada.lectura_visual_intentada` evita la repetición,
  y el aviso de `api.py` ya no contradice al del extractor.
- **Propuestas vacías sin explicación cuando el prompt no cabía en la ventana
  de contexto.** Con `OLLAMA_NUM_CTX=4096` —el valor de `.env.example`— las
  instrucciones de ISAD(G) esencial y un documento de más de una página
  superaban la ventana. Ollama no devuelve error en ese caso: descarta el
  principio del prompt (system prompt, reglas y campos) y responde 200 OK. El
  modelo, sin instrucciones, devolvía JSON degradado y todos los campos
  aparecían como «Sin evidencia en el documento», sin ninguna advertencia.
  - `llm.presupuesto_documento()` estima cuántos caracteres de documento caben
    y `extractor.ajustar_documento_a_contexto()` envía principio (70 %) y final
    (30 %) con una marca de omisión cuando no caben todos.
  - `llm.generar()` acepta `diagnostico` y lo rellena con las métricas de
    Ollama (`prompt_eval_count`, `eval_count`, `done_reason`, `thinking`).
    `llm.evaluar_contexto()` detecta prompt truncado, contexto agotado durante
    la generación y salida cortada por `num_predict`. Si hubo truncado o
    contexto agotado, la llamada se repite una vez con un recorte prudente.
  - La detección de tipo documental aplica el mismo presupuesto y descarta el
    resultado si la llamada desbordó, en lugar de inyectar un tipo elegido sin
    ver el catálogo.
- **`parsear_respuesta()` ya no descarta en silencio respuestas degradadas.**
  Acepta los campos en la raíz sin el envoltorio `campos`, los campos como
  lista y las claves por id o por nombre normalizado (las claves exactas se
  asignan primero, para que un alias no robe el valor de otro campo). Avisa
  cuando la respuesta no contiene ninguno de los campos pedidos y cuando
  ninguno trae valor. Estos avisos no disparan el reintento por JSON inválido,
  que no arregla un desbordamiento.

### Añadido

- `contexto_modelo.texto_cotejo_evidencias` en la ficha técnica
  (`documento`, `lectura_visual` o `ninguno`): indica contra qué se
  cotejaron las evidencias.
- `tests/test_extraible_y_lectura_visual.py`: extraibilidad de todos los
  esquemas incluidos, booleanos YAML, valores por defecto, cotejo de
  evidencias según el origen del texto y lectura visual no repetida.
- Advertencias consolidadas de contexto: documento recortado (con caracteres
  enviados sobre el total), ventana insuficiente para las instrucciones,
  desbordamiento no resuelto, salida cortada y respuesta solo con razonamiento.
- Bloque `contexto_modelo` en la ficha técnica de auditoría: ventanas
  configuradas, llamadas, recortes, reintentos y desbordamientos. Solo
  metadatos, sin contenido documental.
- Variables `PLUMA_CARACTERES_POR_TOKEN` (4.0) y `PLUMA_RESERVA_SALIDA_TOKENS`
  (1024) en `docker-compose.yml`.
- `tests/test_contexto_modelo.py`: recorte, lectura de métricas, respuestas
  degradadas y reintento tras desbordamiento, con un Ollama simulado.

### Documentado

- `.env.example` propone `OLLAMA_NUM_CTX=8192`, alineado con
  `docker-compose.yml` y el README, y explica qué ocurre si el prompt no cabe.
  El comentario anterior presentaba 4096 como razonable para documentos
  medianos, lo que no se sostiene con los prompts actuales.
- README, «Ajuste de longitud y contexto»: presupuesto, recorte y variables.
- Licencia: `LICENSE` contiene solo el texto íntegro de la AGPL-3.0, para que
  GitHub la reconozca; el aviso de copyright queda en el README.
  `frontend/static/LICENSE.txt`, el que enlaza la interfaz, tenía solo el aviso
  abreviado y una nota de «paso pendiente»: ahora incluye el aviso, el enlace
  al código fuente y el texto íntegro de la licencia.
- Se retiran de la raíz `RELEASE_NOTES_0.7.0.md` y `RELEASE_NOTES_0.7.1.md`;
  su contenido está en las entradas 0.7.0 y 0.7.1 de este fichero.

## [0.7.2] — 2026-09-07

Versión de mantenimiento derivada de una auditoría de seguridad completa sobre
la v0.7.1. Sin cambios funcionales: la API, los esquemas y los exportadores no
se tocan. Todo lo que sigue es endurecimiento o actualización de dependencias.

### Seguridad

- **Los controles de seguridad del procesamiento dejan de ser configurables
  desde `.env`.** `USAR_SANDBOX_PARSERS`, `SANDBOX_TIMEOUT_SEGUNDOS`,
  `SANDBOX_MEMORIA_MB`, `INCLUIR_HASH_DOCUMENTO_AUDITORIA` y
  `PERMITIR_APAGADO_UI` pasan a valor literal en `docker-compose.yml` y se
  añaden a la lista de claves bloqueadas del saneador (`instalar.sh` y
  `tools/windows/enforce-local-config.ps1`). El caso crítico era
  `USAR_SANDBOX_PARSERS`: un `.env` manipulado o heredado de una instalación
  anterior con el valor a `false` desactivaba el aislamiento en proceso hijo de
  los parsers de PDF/DOCX/imagen —la defensa central frente a entrada no
  confiable— sin que nada avisara. Es la misma clase de problema corregida con
  `OLLAMA_IMAGE` en la v0.7.0.
- **El contenido del documento ya no puede cerrar el bloque delimitado del
  prompt.** El texto que se entrega al modelo va entre `<<<DOCUMENTO_INICIO>>>`
  y `<<<DOCUMENTO_FIN>>>`, pero esos literales no se filtraban del contenido: un
  documento que los incluyera cerraba el bloque de forma prematura y todo lo que
  viniera después el modelo lo leía como instrucción y no como contenido. Se
  añade `extractor.neutralizar_delimitadores()`, que neutraliza la construcción
  sintáctica completa —ninguna secuencia de tres o más ángulos sobrevive dentro
  del bloque— y se aplica en `extractor.construir_prompt()` y en
  `identificador_tipo.detectar()`, que tiene su propio prompt con los mismos
  centinelas. Las secuencias `stop` de `schemas/pluma-runtime.yaml` no cambian.
- **Los nombres de fichero se sanean antes de incrustarse en el prompt.** El
  nombre del fichero subido aparecía sin filtrar en la cabecera de cada tramo de
  OCR local (`router._ocr_imagenes`) y en la etiqueta de cada pieza de un
  documento compuesto (`api._combinar_documentos`). Se añade
  `extractor.etiqueta_segura()`, que neutraliza delimitadores, colapsa saltos de
  línea —que permitirían simular una sección nueva del prompt— y trunca a 120
  caracteres.
- **El cliente HTTP hacia Ollama deja de honrar las variables de proxy del
  entorno.** `httpx.AsyncClient` usa `trust_env=True` por defecto, de modo que
  un `HTTP_PROXY`/`ALL_PROXY` heredado del sistema —habitual en equipos
  corporativos— habría sido el único camino por el que el texto íntegro de un
  documento podía salir del equipo pese a que `validate_ollama_url()` aprobara
  la URL. Se añade `llm.cliente_local()` con `trust_env=False` y
  `follow_redirects=False` explícito, y se usa en las tres llamadas de `llm.py`
  y en las dos de `bootstrap.py`.
- **Las cabeceras de seguridad se aplican ahora a todas las respuestas.** El
  middleware `CabecerasSeguridad` era el más interno de la pila, así que los 403
  de Host no local, los 403 de CSRF y los 411/413 de límite de cuerpo salían sin
  CSP, sin `X-Frame-Options`, sin `Referrer-Policy` ni `Permissions-Policy`. Se
  reordena el registro en `main.py` para que sea el más externo, y el comentario
  del bloque pasa a describir la pila efectiva real (el anterior afirmaba un
  orden que no era el que Starlette construía).
- `pypdf` 6.13.3 → 6.16.1: corrige CVE-2026-71870 (consumo de memoria al
  analizar entradas `/ToUnicode` con valores anómalos, corregido en 6.15.0),
  CVE-2026-84310 (tiempos y memoria al recuperar los outlines de un documento
  con anidamiento reutilizado) y CVE-2026-84311 (ídem al extraer el texto de
  páginas con muchos objetos XForm). Los tres son de agotamiento de recursos y
  dos de ellos caen sobre la ruta de `_extraer_texto_pdf()`. Todos publicados
  después del corte de la v0.7.1.

### Añadido

- `scripts/security_static_check.py` comprueba que los cinco controles de
  seguridad del procesamiento figuran en `docker-compose.yml` como valor
  literal y no como `${VAR:-...}`, de modo que una regresión que los devuelva a
  sustitución desde `.env` rompa CI en lugar de pasar inadvertida.
- `tests/test_release_configuration.py` sustituye la aserción sobre
  `PERMITIR_APAGADO_UI` —que esperaba la sustitución `${PERMITIR_APAGADO_UI:-false}`—
  por dos pruebas nuevas: `test_controles_seguridad_no_configurables_desde_env()`
  verifica los cinco literales en `docker-compose.yml`, y
  `test_env_example_no_declara_controles_seguridad()` impide que `.env.example`
  vuelva a declararlos como si surtieran efecto.
- `test_version_coherence()` cubre ahora también
  `.github/workflows/security-checks.yml`, `backend/Dockerfile` y
  `backend/pyproject.toml`. El workflow quedaba fuera y era el caso con
  consecuencia real: escanea con Trivy la imagen que construye el compose, así
  que un tag desincronizado hace que `docker compose build app` produzca
  `pluma-app:<nueva>` mientras Trivy busca `pluma-app:<vieja>`, el job no la
  encuentra en local y termina intentando descargarla de Docker Hub.

### Documentado

- `.env.example` deja de declarar las cinco variables de seguridad como
  configurables y pasa a documentarlas como valores en vigor fijados en
  `docker-compose.yml`, con la explicación de por qué. Antes inducía a pensar
  que definirlas en `.env` surtía efecto.
- `backend/requirements.txt`: se hace constar que la transitiva no está cerrada
  —faltan al menos `sniffio` y `colorama`— y que la reproducibilidad completa
  requiere regenerar el fichero con `pip-compile` según `HASHES.md`.

## [0.7.1] — 2026-07-14

Versión de mantenimiento centrada en seguridad de dependencias y correcciones
de la auditoría interna de v0.7.0. Sin cambios funcionales que rompan la API:
`/api/describir` añade un parámetro opcional retrocompatible.

### Seguridad

- Dependencias Python actualizadas (grupo Dependabot de 2026-06-22):
  `fastapi` 0.136.0→0.138.0, `starlette` 1.0.1→1.3.1, `uvicorn` 0.45.0→0.49.0,
  `python-multipart` 0.0.27→0.0.32, `pypdf` 6.12.0→6.13.3,
  `pypdfium2` 5.7.1→5.10.1, `httptools` 0.7.1→0.8.0. Se conserva el marcador
  `; sys_platform != "win32"` de `uvloop` (Dependabot lo eliminaba y rompería
  la instalación nativa en Windows).
- `Pillow` 12.2.0→12.3.0: corrige los avisos PYSEC-2026-2253 a PYSEC-2026-2257
  detectados por `pip-audit` en CI (posteriores al grupo de Dependabot).
- GitHub Actions actualizadas: `actions/checkout@v6`, `actions/setup-python@v6`,
  `aquasecurity/trivy-action@v0.36.0`.
- `x-forwarded-proto` y `x-forwarded-port` se añaden a las cabeceras de proxy
  rechazadas en modo local estricto (completa la lista existente).
- Se incorpora una comprobación de dependencias en Windows y se fija
  explícitamente el marcador de plataforma de `uvloop`, evitando que una
  actualización automática intente instalarlo en Windows.

### Corregido

- `/api/describir` ya no bloquea el event loop: el parseo documental
  (sandbox, OCR) y el cálculo del hash SHA-256 se ejecutan en un hilo
  aparte con `asyncio.to_thread`. El polling de `/api/estado` deja de
  congelarse mientras se procesa un documento.
- La ficha técnica de auditoría genera el timestamp con zona horaria
  (`datetime.now().astimezone()`) en lugar de hora local naïve.
- Scripts de arranque, desinstalación y auditoría alineados con la imagen
  `pluma-app:0.7.1`.
- Restaurada la selección automática de perfil: Ollama nativo cuando contiene
  algún modelo y perfil `bundled` con descarga del modelo base en caso contrario.
- Documentación de instalación, cumplimiento y seguridad realineada con el
  comportamiento efectivo de la versión.

### Añadido

- `/api/describir` acepta el parámetro de formulario opcional
  `preferencia_entrada` (`auto` | `pdf_texto` | `pdf_escaneado` | `imagen` |
  `texto`). El router ya lo implementaba pero la API no lo exponía; permite a
  la interfaz saltar rutas costosas cuando el usuario conoce el tipo de
  documento. La preferencia aplicada se refleja en la respuesta
  (`documento.preferencia_entrada`). Valor por defecto `auto`: comportamiento
  idéntico a 0.7.0 si no se envía.

## [0.7.0] — 2026-06-15

### Añadido

- Flujo **OCR-first**: los PDF con capa textual suficiente se procesan directamente como texto; los PDF escaneados e imágenes pasan por OCR local con Tesseract antes de recurrir a visión multimodal.
- Soporte operativo para documentos compuestos por varios ficheros, con lista ordenable y procesamiento manual mediante botón único.
- Selector de modelos de Ollama descargados por el usuario.
- Preferencia separada para modelos visuales y textuales.
- Scripts de auditoría local `scripts/auditar_seguridad.ps1` y `scripts/auditar_seguridad.sh`.
- Documento `SECURITY_NOTES.md` con criterio de aceptación de vulnerabilidades y mitigaciones.
- Selector explícito de **tipo de entrada** en la interfaz: automático, PDF con OCR/texto, PDF escaneado/sin OCR, imagen o texto/DOCX.
- Casilla opcional para activar/desactivar la detección de tipo documental con IA. Por defecto puede dejarse desactivada para evitar una llamada adicional al modelo.

### Cambiado

- La imagen Docker pasa a `pluma-app:0.7.0`.
- La ruta visual usa `/api/chat`, `think=false`, `keep_alive` y parámetros conservadores de contexto/salida.
- La visión multimodal queda como fallback, no como vía principal para documentos escaneados.
- El backend acepta la pista `preferencia_entrada` y evita OCR/renderizado/visión cuando el usuario declara que el PDF ya tiene capa textual.
- El frontend solo envía el modelo a `/api/describir` cuando el usuario lo ha elegido manualmente; si no, deja que el backend seleccione el modelo textual o visual según la ruta real de procesamiento.
- La imagen base pasa a `python:3.12-slim-bookworm` para la rama 0.7.x.

### Seguridad

- La imagen final elimina `pip`, `setuptools` y `wheel` del runtime, porque Pluma no instala dependencias en ejecución. Esto elimina la principal vulnerabilidad corregible detectada por Docker Scout en la imagen v0.6.2/v0.7 preliminar.
- Se alinean `requirements.in` y `requirements.txt`.
- Se actualiza el script de comprobación estática para exigir coherencia de versión `0.7.0`.
- Se documenta el umbral de release: 0 críticas, 0 altas corregibles y 0 medias corregibles; las vulnerabilidades sin fixed version deben quedar justificadas y mitigadas.

## [0.6.2-beta] — histórico de desarrollo

### Añadido

- OCR local previo a la IA mediante Tesseract dentro del contenedor de aplicación.
  Para PDF escaneados e imágenes, PlumA intenta extraer texto primero y solo usa
  visión multimodal si el OCR no ofrece texto suficiente.
- Variables de configuración OCR: `PLUMA_OCR_LOCAL`, `PLUMA_OCR_LANG`,
  `PLUMA_OCR_PSM`, `PLUMA_OCR_TIMEOUT_SEGUNDOS`, `PLUMA_OCR_MAX_IMAGENES`,
  `PLUMA_OCR_MIN_CARACTERES` y `PLUMA_OCR_MIN_ALFANUM_RATIO`.
- Dependencias de sistema para OCR: `tesseract-ocr`, `tesseract-ocr-spa` y
  `tesseract-ocr-eng`.

### Cambiado

- Los documentos visuales pasan por una arquitectura OCR-first: si el OCR local
  es suficiente, la detección de tipo y la extracción archivística se ejecutan
  sobre texto consolidado. Esto evita llamadas visuales lentas a Ollama en los
  casos en que no son necesarias.
- Timeout del parser aislado aumentado a 120 segundos para permitir OCR local
  en documentos escaneados razonables.

## [0.6.1-beta]

### Cambiado

- Modo visual rápido: la lectura de imágenes se realiza una vez por imagen,
  con prompt corto, contexto reducido, imagen normalizada y salida acotada.
  Después la extracción archivística se ejecuta sobre el texto consolidado,
  evitando reenviar imágenes a la detección de tipo y a la extracción principal.
- Se recupera de forma opcional la idea de perfiles Ollama derivados mediante
  `crear_modelos_pluma.bat` / `crear_modelos_pluma.sh`: `pluma-texto`
  y `pluma-vision`. No son obligatorios; PlumA sigue funcionando contra
  modelos base descargados en Ollama.

- Ruta visual segura para Ollama: los documentos con imágenes se envían por
  `/api/chat`, con `think=false`, sin `format=json` nativo y con timeout de
  visión ampliado. Esto evita fallos observados con algunos modelos
  multimodales cuando combinan imagen y gramática JSON estricta.
- Selección diferenciada de modelos: PlumA mantiene preferencias para texto
  (`MODELO_BASE` / `PLUMA_MODELOS_PREFERIDOS`) y para visión
  (`PLUMA_MODELOS_VISUALES_PREFERIDOS`), priorizando modelos Qwen visuales
  cuando existen localmente.
- La interfaz cambia automáticamente al modelo visual recomendado al añadir
  imágenes, salvo que el usuario seleccione manualmente otro modelo.
- El modelo derivado de Ollama deja de ser obligatorio: el comportamiento del
  asistente vive en `schemas/pluma-runtime.yaml` y se inyecta desde el backend.
  Para rendimiento local, se añaden perfiles derivados opcionales `pluma-texto`
  y `pluma-vision`.
- El instalador detecta Ollama nativo en el host con el modelo base ya
  descargado y, en ese caso, activa el modo `host`
  (`host.docker.internal:11434`) sin levantar el contenedor de Ollama. En
  caso contrario activa el profile `bundled` de Docker Compose.
- Lectura visual previa configurable (`MODELO_VISUAL_LECTURA`,
  `PLUMA_LECTURA_VISUAL_PREVIA`, `MAX_TRANSCRIPCION_VISUAL`).

### Seguridad

- La imagen del contenedor de Ollama queda fijada en `docker-compose.yml` y
  deja de ser configurable por variable de entorno (`OLLAMA_IMAGE`
  eliminada): el saneador del instalador no la cubría y permitía sustituir
  desde un `.env` manipulado el contenedor que recibe el texto íntegro de
  los documentos.
- `cap_drop: ALL` y `restart: "no"` también en el contenedor de Ollama,
  alineándolo con el de la aplicación. Ollama ya no rearranca con cada
  inicio de Docker Desktop.
- Instalador de Windows con detección de modo a fallo cerrado: un error del
  saneador de configuración aborta la instalación en lugar de interpretarse
  en silencio como "modo host".
- `127.0.0.1` explícito en instaladores y documentación (el puerto se
  publica solo en loopback IPv4; `localhost` puede resolver a `::1`).
- Puerto de la interfaz fijado por diseño en `127.0.0.1:8082`. `PUERTO`
  desaparece de `.env`, README e instaladores como variable de usuario;
  `security_static_check.py` verifica el invariante por comparación literal.

### Documentación

- README, `.env.example` y `KNOWN_ISSUES.md` realineados con la versión en
  desarrollo (defaults reales de `OLLAMA_NUM_CTX`/`OLLAMA_NUM_PREDICT`,
  arquitectura sin `Modelfile`, sección "Garantías de aislamiento local"
  con la limitación de `internal: false` reconocida).
- Notas de release por versión retiradas de la raíz del repositorio y
  consolidadas en este fichero; las íntegras quedan en GitHub Releases.

## [0.5.0-beta] — 2026-04-25

Primera beta pública. Notas íntegras y manifiesto del repositorio en la
[release v0.5.0-beta](https://github.com/Token-Vean/Pluma/releases/tag/v0.5.0-beta).

Resumen: cobertura funcional completa de las normas declaradas (ISAD(G),
DACS, ISAAR(CPF), ISDF, ISDIAH, RIC simplificado); modo local estricto por
defecto con rechazo de Ollama remoto y de exposición en red; sandbox de
parsers; CSRF con Origin/Referer y token; SBOM CycloneDX y workflow de CI
con Bandit, pip-audit, Trivy y pytest; texto íntegro de la AGPL-3 en
`LICENSE`; interfaz bilingüe ES/EN; instaladores para Windows, Linux y
macOS.

## [0.4.6-alpha] y anteriores

Las versiones alpha (0.4.1 a 0.4.6) se documentaron en ficheros
`RELEASE_NOTES_0.4.x-alpha.md` que han sido retirados de la raíz del
repositorio. Su contenido queda disponible en el historial git y, para las
versiones que tuvieron release publicada, en GitHub Releases.

<!--
Nota de mantenimiento: al preparar cada release, (1) cerrar aquí la sección
"en desarrollo" con la fecha, (2) copiar las notas íntegras a la entrada de
GitHub Releases, (3) adjuntar el manifiesto SHA-256 como asset de la
release, no como fichero del árbol.
-->
