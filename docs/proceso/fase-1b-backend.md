### Informe Fase 1B: Backend (2026-09-20)

**Estado:** hitos **B-A, B-B y B-C completados**; con ellos, la Fase 1 está completa. Decisiones aplicadas: D72 a D79 en B-A, D80 a D91 en B-B y D92 a D98 en B-C, más P2, P3, D12 y D29.

**Entorno.** `backend/venv` con Python 3.13.7 y **38 paquetes con versión exacta** en `requirements.txt`. Directos: `fastapi` 0.141.1, `uvicorn` 0.53.0, `python-multipart` 0.0.32, `SQLAlchemy` 2.0.54, `psycopg2-binary` 2.9.13, `numpy` 2.5.3, `opencv-python-headless` 5.0.0.93 (en lugar de `opencv-python` del §12), `pydantic-settings` 2.15.0, `alembic` 1.20.0, `pytest` 9.1.1, `httpx` 0.28.1 y `ruff` 0.16.8. No están instalados todavía `scipy` y `scikit-learn` (Fase 4) ni `onnxruntime` e `insightface` (Fase 2). Antes se comprobó que todas tienen instalador binario para tu Python: no hace falta compilador.

**Qué se creó** (594 líneas de código y pruebas; 32 archivos versionables):

| Ruta | Contenido |
|---|---|
| `app/main.py` | Aplicación FastAPI con CORS restringido a los orígenes de `CORS_ORIGINS` y a los métodos GET y POST |
| `app/core/config.py` | Configuración con `pydantic-settings`: motor validado (`simulated`, `insightface` o `sface`), umbral entre 0 y 1, límites de imágenes positivos, ruta de SQLite anclada a `backend/` para no depender de dónde se arranque |
| `app/database/connection.py`, `types.py` | Motor y sesión de SQLAlchemy con claves foráneas activas en SQLite, y el tipo `UTCDateTime` que guarda y devuelve siempre fechas con zona UTC |
| `app/models/` | Las tres tablas del §11: `personas` (con `consentimiento_at` y `consentimiento_version`), `face_embeddings` (bytes `float32` y `modelo`) y `recognition_logs` (candidato y probabilidad opcionales) |
| `app/schemas/common_schema.py` | El envoltorio de éxito y de error (D29) y el estado de `health` |
| `app/api/routes/health.py` | `GET /api/health` con la comprobación de la base de datos, y 503 con el envoltorio de error si cae |
| `alembic/`, `alembic.ini` | Migraciones. Una inicial, `tablas iniciales`. La URL sale de `DATABASE_URL`, con modo por lotes para SQLite |
| `tests/` | 33 pruebas |
| `.env`, `.env.example`, `.gitignore`, `pyproject.toml`, `README.md`, `models/.gitkeep` | Configuración y documentación. `.env` no se versiona |

**Verificación de B-A**
- **`pytest`: 33 pruebas.** Configuración (12), `health` y CORS (5), modelos (10) y migraciones (6). Cubren, entre otras cosas, que el correo es único, que la base de datos (no solo el ORM) borra en cascada los embeddings y deja el historial sin candidato, que una fecha en otra zona vuelve como el mismo instante en UTC, que una fecha sin zona se rechaza, que el embedding sobrevive como bytes `float32`, y que el origen ajeno y el método DELETE se rechazan por CORS.
- **Migración a Postgres sin Postgres:** una prueba compila la migración con el dialecto de Postgres y comprueba `activo BOOLEAN DEFAULT true`, `BYTEA`, `TIMESTAMP WITH TIME ZONE` y las cascadas. No se probó contra un servidor Postgres real.
- **`alembic check`:** "No new upgrade operations detected", es decir, modelos y migración coinciden. Hay además una prueba que falla si un modelo cambia y falta su migración.
- **`ruff`:** lint y formato sin avisos en 23 archivos.
- **Servidor real con Uvicorn, arrancado desde la raíz del proyecto:** `/api/health` responde 200 con `{"success": true, "resultado": {...}}`; `/docs` y `/openapi.json` responden, con la ruta y sus respuestas 200 y 503; CORS acepta `http://localhost:5173` y rechaza otro origen con 400; y la base de datos quedó en `backend/dev.db`, sin crear ninguna en la raíz. Se detuvo al terminar.
- **Prueba de mutación:** se rompió a propósito el código real en 8 puntos y se restauró cada archivo (hash idéntico). **Se detectaron las 8:** correo sin restricción de unicidad, claves foráneas de SQLite desactivadas, fechas sin zona al leer, umbral sin límites, `health` con 500 en vez de 503, valor por defecto `1` en la migración (rompería Postgres), CORS abierto a cualquier origen y ruta de SQLite sin anclar.
- **Reproducibilidad:** un entorno virtual **nuevo**, creado solo desde `requirements.txt`, queda idéntico (38 paquetes, 0 diferencias) y pasa las 33 pruebas.
- **Git:** los 32 archivos del backend aparecen como versionables; `venv/`, `.env`, `dev.db` y los archivos de pesos de `models/` quedan ignorados, y `models/.gitkeep` sí se versiona. Sigue sin haber ningún commit.

**Hallazgos durante B-A**
- **La migración autogenerada por Alembic tenía dos defectos que la herramienta no avisa.** Escribía el tipo `app.database.types.UTCDateTime` sin importarlo (fallaría con `NameError`, y una migración no debe depender del código de la aplicación) y usaba `server_default=sa.text('1')` para un booleano, que solo vale en SQLite y **falla en Postgres o Supabase**. Se enseñó a Alembic a escribir un tipo neutro (`sa.DateTime(timezone=True)`), se regeneró y se corrigió el valor por defecto a `sa.true()`. Las pruebas de migración y de mutación lo protegen.
- `ruff` clasificaba mal el paquete `alembic` por la carpeta local del mismo nombre (se configuró como tercero) y no debe reformatear las migraciones generadas (se excluyeron). Marcó además el patrón antiguo `db: Session = Depends(...)`, que se cambió por `Annotated`.
- Error mío en una prueba: en modo "sin conexión" Alembic escribe el SQL en `output_buffer` y no en `stdout`.
- **Advertencias de Starlette:** el cliente de pruebas prefiere ahora `httpx2` (duda 53). No se cambió nada.
- Un comprobador mío de Git interpretó como "ignorada" una regla de excepción (`!models/.gitkeep`) porque `git check-ignore -v` también imprime esas. Se confirmó con `git check-ignore -q` que `.gitkeep` se versiona y que un archivo de pesos se ignora.

**Lo que B-A no cubre:**
1. **Ninguna ruta de negocio todavía.** Una ruta inexistente responde `{"detail": "Not Found"}` de FastAPI y no el envoltorio de D29, hasta el manejador de errores de B-B (duda 48). *(Resuelto en B-B.)*
2. **Nunca se probó contra un Postgres o Supabase reales**, solo la compilación del SQL. Queda para cuando exista `DATABASE_URL` real.
3. `alembic downgrade` con datos dentro no se probó, solo sobre esquemas vacíos.
4. Solo se probó en Windows y sin `--reload`. No hay Dockerfile.
5. El motor sigue siendo simulado (D73) y la API no tiene autenticación (D3). No debe publicarse así.

#### Hito B-B: reglas de negocio, rutas y errores (2026-09-20)

**Estado:** completado. Sin dependencias nuevas (`numpy`, `opencv-python-headless` y `python-multipart` ya estaban) y sin cambios en los modelos: `alembic check` sigue sin operaciones pendientes. Antes de escribir código se consultaron 11 dudas en 3 rondas y se aprobó la propuesta (D80 a D91).

**Los 9 endpoints del contrato, más `health`**

| Endpoint | Éxito | Errores |
|---|---|---|
| `POST /api/personas` | 201 | 409 correo repetido, 422 datos inválidos |
| `GET /api/personas` | 200, por nombre | |
| `POST /api/personas/{id}/rostro` (`imagenes`, 1 a 5) | 200, reemplaza | 400, 404, 413, 415, 422, 501 |
| `POST /api/reconocimiento` (`imagen`) | 200 | 400, 409, 413, 415, 422, 501 |
| `GET /api/reconocimiento/historial` | 200, 200 más recientes | |
| `GET /api/dashboard/resumen` | 200 | |
| `POST /api/probabilidades/prediccion` | 200 con `null` | 422 |
| `GET /api/modelos/metricas` | | 404 "Modelo no entrenado." |
| `POST /api/modelos/entrenar` | | 501 "El entrenamiento se habilitará en la Fase 4." |

Todos los errores salen como `{ "success": false, "error": "..." }` en español, también el 404 y el 405 de rutas inexistentes, los `{ detail }` de FastAPI y un 500 genérico ("Error interno del servidor."), cuyo detalle va solo al registro del servidor.

**Qué se creó** (1 065 líneas de aplicación y 1 892 de pruebas en total en el backend)

| Ruta | Contenido |
|---|---|
| `app/core/errors.py` | `ApiException`, traducción de errores de validación a español, manejadores de 404, 405 y 422, y el capturador de 500 |
| `app/core/constants.py` | Reglas fijas: versiones de consentimiento, límites de nombre y correo, tope del historial, margen de confianza y píxeles máximos |
| `app/schemas/` | `persona_schema.py` (validación y normalización), `recognition_schema.py`, `probability_schema.py` |
| `app/services/face_service.py` | Interfaz `FaceEngine`, motor simulado, lectura y validación de imágenes |
| `app/services/embedding_service.py` | Guardado `float32` little-endian y comparación 1:N con NumPy |
| `app/services/persona_service.py`, `recognition_service.py`, `probability_service.py` | Alta, listado y reemplazo de rostros; reconocimiento, historial, confianza y totales; respuestas honestas sin modelo |
| `app/api/deps.py`, `app/api/routes/` | Dependencias y las rutas `personas`, `recognition`, `dashboard` y `probabilities` |
| `app/main.py` | Registro de rutas y manejo de errores **antes** de CORS (ver hallazgo 3) |
| `tests/` | 8 archivos nuevos y `conftest.py` ampliado |

**Verificación de B-B**
- **`pytest`: 186 pruebas** (33 de B-A y **153 nuevas**): errores (14), servicio de embeddings (12), servicio de rostros e imágenes (27), personas (18), rostros (20), reconocimiento (35), historial y Dashboard (12), probabilidades y ML (15). Cubren, entre otras cosas: normalización de nombre y correo, duplicado sin distinguir mayúsculas y que el siguiente alta funcione tras el 409; reemplazo de rostros y todo o nada; que una imagen se juzga por sus bytes y no por su nombre ni el tipo enviado; el límite exacto de tamaño (igual pasa, un byte más no); el PNG pequeño que se expande a 36 megapíxeles; la búsqueda 1:N con vectores conocidos y el borde exacto del umbral; que un rechazo nunca nombra a nadie ni en la respuesta ni en el historial; que ninguna respuesta contiene embeddings; que un 500 no revela la causa, la deja en el registro y conserva las cabeceras CORS.
- **`ruff`:** lint y formato sin avisos en 46 archivos. **`alembic check`:** sin cambios pendientes.
- **Prueba de mutación:** se rompió a propósito el código real en **74 puntos** (errores, validación, imágenes, motor simulado, embeddings, reconocimiento, historial, Dashboard, rutas y ML), con hash idéntico al restaurar cada archivo. **Se detectaron los 74**, pero no a la primera: 2 sobrevivieron (la consulta sin normalizar en la comparación 1:N y el tope superior de `distancia` en `prediccion`, que ninguna prueba ejercitaba) y se agregaron pruebas para ambos; y una mutación "detectada" lo estaba solo porque yo la escribí mal (fallaba por un nombre sin importar), así que se rehízo bien y volvió a detectarse.
- **Servidor real:** Uvicorn con un archivo SQLite creado con `alembic upgrade head` y peticiones HTTP reales: alta, correo repetido, errores múltiples, subida de 2 rostros, reconocimiento de un rostro registrado (similitud 1.0) y de uno desconocido (0.06, "Sin candidato"), 415 con un archivo falso, historial, Dashboard, los 3 endpoints de ML, ruta inexistente y la petición previa de CORS de un POST multipart desde `http://localhost:5173`. Tras **reiniciar** el servidor, el rostro seguía reconocido y los totales se conservaron. El servidor no registró ningún error. Se comprobó también que las tildes viajan como UTF-8 y no como escapes. Se detuvo y se borró la base temporal.

**Hallazgos durante B-B**
1. **Un error de mi consulta:** dije que las pruebas confirmaban que el frontend muestra el error de `entrenar`. Es cierto solo para `metricas` (la página Probabilidades muestra "Aún no hay métricas del modelo: ..."); ninguna página llama a `entrenar`. Se corrigió en el chat; la decisión D88 no cambia.
2. **La resta 0.85 − 0.75 da 0.0999999... en coma flotante**, por lo que una coincidencia con margen exacto de 0.10 se habría marcado "media" en vez de "alta". Se agregó una tolerancia de 1e-9 y una prueba en el borde.
3. **Un 500 debe salir con cabeceras CORS**; si no, el navegador lo muestra como un fallo de red y el frontend nunca ve el mensaje. Se resolvió con un capturador propio colocado dentro de CORS. La mutación que lo coloca fuera confirmó que la respuesta pierde las cabeceras y una prueba lo detecta. No se contrastó con el comportamiento de un manejador de `Exception` de Starlette.
4. **La protección contra bombas de descompresión no podía ser la variable de OpenCV.** `OPENCV_IO_MAX_IMAGE_PIXELS` solo sirve si se fija antes de importar `cv2` y lanza `cv2.error` en vez de devolver `None`. Se leen las dimensiones de la cabecera PNG o JPEG antes de decodificar.
5. **La similitud de imágenes sin relación es 0.0 o muy baja** (0.0 en una prueba y 0.06 en la prueba con servidor real): el coseno de vectores sin relación oscila alrededor de 0 y lo negativo se recorta a 0 (D91). No se midió cómo se comportará un motor real.
6. **La mutación destapó una prueba débil:** el orden alfabético con tildes daba el mismo resultado con o sin quitar tildes para "Álvaro" contra "Alberto". Se agregó "Alzira", que sí distingue.
7. Errores míos en pruebas nuevas, corregidos en la prueba y no en el código: supuse que el motor daba similitud positiva a dos imágenes de ruido, y generé una imagen con un tipo de dato distinto del que se había registrado.
8. El encabezado `Allow` de un 405 lista un solo método (una limitación de Starlette). Se conserva tal cual y no se corrigió.

**Lo que B-B no cubre**
1. **El reconocimiento no es real.** Las pruebas usan imágenes sintéticas de ruido, **ninguna foto de una cara**. Con este motor, dos fotos de la misma persona pueden no coincidir y dos de personas distintas pueden pasar el umbral por casualidad.
2. **Nunca se probó contra un Postgres o Supabase reales**, solo SQLite. El acceso a datos usa SQLAlchemy sin sintaxis propia de SQLite, pero no está comprobado.
3. **La concurrencia no se probó con peticiones simultáneas.** El correo único se apoya en la restricción de la base de datos; la prueba de duplicado es secuencial.
4. **El rendimiento no se midió.** Cada reconocimiento lee todos los vectores y los compara con NumPy: está bien para una demo, no para miles de personas (pgvector queda para después, D74).
5. **El límite de tamaño llega tarde** (duda 55) y **`activo` no tiene función todavía** (duda 56).
6. **Sin integración con el frontend real.** Los campos de cada respuesta se compararon con los tipos de `frontend/src/types/facial.ts` y las pruebas fijan el conjunto exacto de campos, pero no se ha abierto ninguna página contra este backend: es el hito B-C.
7. La API sigue sin autenticación ni límite de peticiones (D3). No debe publicarse así.
8. **Mutaciones que no se probaron por equivalentes o irrelevantes:** la semilla de la proyección, el orden BGR/RGB del motor simulado y la comprobación de imagen de tamaño cero (que OpenCV rechazaría igual).

**Dudas abiertas para el siguiente paso:** 5, 53 y 54 (no bloquean) se vuelven a preguntar en B-C; 52 (prueba de cámara, pendiente del usuario); 55 y 56 (Fase 5).

#### Hito B-C: integración con el frontend real y cierre de la Fase 1 (2026-09-20)

**Estado:** completado. Se consultaron 8 dudas en 2 rondas más una consulta durante la integración, y se aprobó la propuesta (D92 a D98). **Con esto termina la Fase 1**, salvo tu prueba de la cámara real (duda 52).

**Qué se creó o cambió**

| Ruta | Cambio |
|---|---|
| `frontend/.env.api`, `frontend/package.json`, `frontend/README.md` | Modo API: `npm run dev:api`. **No se tocó nada de `src/`** |
| `backend/app/core/config.py`, `.env.example`, `.env` (local) | CORS por defecto con `http://localhost:5173` y `http://127.0.0.1:5173` |
| `backend/app/core/constants.py` | Versión de consentimiento aceptada: `v0-provisional` (D95) |
| `backend/app/services/probability_service.py` | Texto de `metricas` (D96) |
| `backend/requirements.txt`, `requirements-dev.txt` | Separación de producción y desarrollo (D97) |
| `backend/tests/` | 3 pruebas nuevas (CORS con `127.0.0.1` y 2 de migraciones) y las que usaban `v1`, ajustadas |
| `README.md` (raíz), `backend/README.md`, `docs/PRUEBA_MANUAL.md` | README de la raíz [Añadido], comandos y advertencias, y Parte B de la prueba manual (G1 a G11) |

**Verificación de B-C**
- **Navegador integrado con el backend real** (Uvicorn con una base SQLite temporal y `npm run dev:api`), imágenes sintéticas por la entrada de archivos y mediciones de las peticiones:
  1. **Estado vacío:** Dashboard con 0, 0 y 0; Historial "Aún no hay intentos registrados."; Reconocimiento con el error real del 409 ("Aún no hay rostros registrados. Registra a una persona primero."); Probabilidades sin modelo.
  2. **Registro:** "Persona registrada: Ana Torres", 2 imágenes guardadas, con la petición previa de CORS (200), `POST /api/personas` 201 y `POST .../rostro` 200. La base guardó el correo en minúsculas y el nombre sin espacios sobrantes.
  3. **Correo repetido con otras mayúsculas:** "Ya existe una persona registrada con ese correo." en pantalla.
  4. **Reintentar subida (duda 46), por primera vez con un backend real:** con el motor `insightface` (no disponible) la subida dio 501 y la página mostró "La persona quedó registrada, pero no se pudieron subir las fotos: El motor facial «insightface» aún no está disponible." con los botones "Reintentar subida" y "Abandonar y empezar de nuevo". Se reinició el backend con el motor simulado y el reintento completó el registro **sin crear a la persona dos veces** (2 personas en total).
  5. **Reconocimiento:** la imagen de Ana dio "Ana Torres, Coincide, similitud 1.00, confianza Alta"; la de Luis, "Luis Ramírez"; una imagen ajena dio "Sin candidato, No coincide, similitud 0.11, distancia 1.78, confianza Baja".
  6. **Historial, Dashboard y Probabilidades con datos:** 5 filas del más nuevo al más viejo con "Sin candidato" en el rechazo y la hora en tu zona horaria; totales 2, 5 y 4; indicadores de umbral 0.75, similitud promedio de coincidencias 1.00 y de rechazos 0.11, y el gráfico con los 5 intentos.
  7. **Servidor caído:** "No se pudo conectar con el servidor" con botón "Reintentar".
  8. **Regresión:** `npm run dev` sigue con datos simulados (5 personas, 8 intentos y 4 coincidencias) y no hizo ninguna petición al puerto 8000 aunque el backend estaba encendido.
- **Frontend:** `lint`, `format:check` y `build` sin avisos; **100 pruebas** pasan.
- **Backend:** **189 pruebas** (186 más 3 nuevas), `ruff` limpio en 46 archivos.
- **Mutación de las pruebas nuevas:** 4 mutaciones (borrar `personas` antes que sus dependientes en el `downgrade`, CORS sin `127.0.0.1`, una migración que ya no crea un índice y un `downgrade` que deja una tabla). Se detectaron las 4. La primera la detectó otra prueba antes que la nueva, así que se repitió con la prueba nueva sola: el orden de borrado para Postgres y la de datos la detectan por sí mismas.
- **Entornos nuevos desde los `requirements`:** el de **desarrollo** (`requirements-dev.txt`) queda con los mismos 38 paquetes y versiones que el actual, `pip check` limpio, 189 pruebas y `ruff` sin avisos. El de **producción** (`requirements.txt`) tiene 28 paquetes, ninguno de pytest, httpx ni ruff, `pip check` limpio, y arrancó la API con `alembic upgrade head`, alta, subida de rostro, reconocimiento y Dashboard correctos, sin errores en el registro del servidor.
- **Migración con datos:** una prueba aplica las migraciones, guarda datos, las aplica otra vez sin perderlos, baja a `base` con los datos dentro, vuelve a subir y guarda de nuevo. Otra comprueba, con el SQL de Postgres, que el `downgrade` borra los historiales y los embeddings antes que `personas`.

**Hallazgos durante B-C**
1. **El único desajuste real de la integración: el consentimiento (D95).** El frontend envía `v0-provisional`, el backend solo aceptaba `v1` y el registro fallaba con "Versión de consentimiento no válida." Ninguna prueba del backend lo detectaba, porque todas usaban `v1`, igual que los datos simulados: **el error nació de suponer el valor a partir del mock en vez de leer `RegistroFacial.tsx`**. Como pediste, no se tocó el frontend: se te consultó y se corrigió el backend.
2. **Cambié un texto que habías aprobado (D96) sin consultarlo antes.** "Aún no hay un modelo entrenado." pasó a "Modelo no entrenado.", porque la página Probabilidades lo mostraba duplicado. Es un cambio de una línea, fácil de revertir si prefieres el otro.
3. **Un texto del frontend que confunde (duda 57):** cuando el servidor no responde, la página Probabilidades dice "Aún no hay métricas del modelo: No se pudo conectar con el servidor". No se cambió porque es del frontend.
4. **El origen `127.0.0.1` del CORS (D92) casi no se usa:** en este equipo Vite solo escucha en `localhost` y en `::1`, así que `http://127.0.0.1:5173` no abre. Solo sirve si el equipo arranca Vite con `--host 127.0.0.1`. Está probado con la petición previa de CORS (prueba automática), pero no en un navegador.
5. **Errores míos al manejar el navegador, no de la aplicación:** un primer clic que no llegó a enviar la petición (probablemente antes de que el botón se habilitara), y adjuntar imágenes a un campo que ya estaba lleno (Reconocimiento acepta 1), con lo que se ignoraron y se reconoció 3 veces la misma imagen. Se detectó porque los tres resultados eran idénticos y el registro del servidor lo confirmó; se repitió con "Nueva consulta". Esas 3 consultas de más quedaron en la base temporal, que se borró.
6. **`vite --mode api` no afecta al código:** ninguna línea de `src/` lee `MODE`; solo `VITE_API_URL` y `VITE_USE_MOCKS`.
7. **Este equipo:** el Python de Windows no entiende las rutas de estilo `/c/...` de Git Bash (una imagen no se escribió y `curl -F` falló en silencio); se usaron rutas de Windows.
8. **Los pines vienen de Windows** (duda 58): al construir la imagen de Linux de la Fase 5 hay que comprobar la instalación (por ejemplo, `uvicorn` sin `uvloop`, que Windows no trae).

**Lo que B-C no cubre**
1. **La cámara real con el backend real:** solo la comprobará tu Parte B (pendiente). El navegador integrado bloquea la cámara; se usó la entrada de archivos.
2. **No se hizo revisión visual con datos reales** (capturas): se leyó el texto de la página y las peticiones de red. Un texto cortado o una tabla desbordada con nombres largos no se vería.
3. **Fallos de subida por imagen** (413, 415, 400) no se provocaron desde la interfaz, porque el frontend valida antes de enviar; solo se probó el 501 y los demás con pruebas del backend.
4. **El reconocimiento sigue sin ser real** y **Postgres o Supabase reales, la concurrencia y el rendimiento siguen sin probarse**.
5. **No se repitió la auditoría de accesibilidad** con datos reales.

**Cierre de la Fase 1**

| | Estado |
|---|---|
| Frontend | 5 páginas, 100 pruebas, funciona con datos simulados y con el backend real |
| Backend | 9 endpoints más `health`, 189 pruebas, migración con Alembic, errores en español |
| Real | Registro, validación, duplicados, consentimiento, reemplazo de rostros, comparación 1:N, historial, Dashboard, errores y CORS |
| **Simulado o ausente** | **Reconocimiento facial** (motor simulado), modelo de probabilidades, autenticación, borrado de datos, Postgres real |
| Git | `git init` hecho, **sin ningún commit** (D65). Decide tú cuándo hacerlo |
| Pendiente del usuario | Prueba de cámara con `docs/PRUEBA_MANUAL.md`, Partes A y B (duda 52) |

**Dudas abiertas para el siguiente paso:** 52 (tuya), 57 (texto del frontend), 58 (Fase 5), 55 y 56 (Fase 5), y las de la Fase 2: 19 (versión y modelo de InsightFace), 21 (criterio de "sin rostro", "varios rostros" y calidad) y 20 (parcial).
