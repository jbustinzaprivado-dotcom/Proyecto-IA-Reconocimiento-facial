## 7. Dudas abiertas (no se asume nada)
Basadas solo en el documento:

| # | Duda | Bloquea |
|---|---|---|
| 1 | El PDF trae **dos estructuras de backend** distintas: §9 (`routes_faces.py`…) y el Anexo (`routes/personas.py`, `core/`, `tests/`…). ¿Cuál se sigue? | **Resuelta (D72)** |
| 2 | `POST /api/personas/{id}/rostro` dice "Guardar embedding". ¿El cliente envía la imagen o el vector? | **Resuelta (D28)** |
| 3 | La `distancia` no está definida. Los ejemplos del PDF (0.87→0.26 y 0.91→0.18) cuadran con **2 × (1 − similitud)**. ¿Se adopta? | **Resuelta (D78)** |
| 4 | El umbral 0.75 es demostrativo. ¿Con qué valor inicial se arranca? | **Parcial (D79)**: 0.75 configurable por `.env`, que se calibra con datos reales en la Fase 2 |
| 5 | Los pasos 2 a 24 del Anexo son solo títulos. "Nota:" y "Flujo con tu frontend" están vacíos. ¿Existe la versión completa? | **Resuelta (D98)**: no existe una versión completa; se sigue con el diseño propio |
| 6 | Tipo de la columna `embedding`. No hay tabla de fotos, aunque §15 habla de "proteger fotografías". | **Resuelta (D74, D75)** |
| 7 | Faltan tablas de usuarios, roles y auditoría, que §8 y §15 exigen. | Fase 5 |
| 8 | Iluminación y calidad son texto en §7 ("Alta", "Buena"). No se define cómo se calculan ni quién etiqueta `resultado_real`. | Fase 4 |
| 9 | La autenticación no está especificada: JWT propio o Supabase Auth, y qué roles. | **Resuelta (D138)**: seguridad en FastAPI, JWT propio y tres roles |
| 10 | Nombres de las columnas de consentimiento (D8): **resueltos (D21)**. Nombre del interruptor mock/API real (D2): **resuelto (D30)** | **Resuelta** |

**Dudas nuevas (surgidas al planificar todas las fases, 2026-09-19).** Todas siguen pendientes y se consultan en el momento en que bloquean un paso:

| # | Fase | Duda | Bloquea |
|---|---|---|---|
| 11 | General | ¿Se crea un repositorio Git (init y `.gitignore` en la raíz)? Hoy la carpeta no es un repositorio | **Resuelta (D65)** |
| 12 | General | Versiones de paquetes: rangos con `^` que resuelve npm hoy y quedan fijadas en `package-lock.json`, o versiones exactas sin `^` | **Resuelta (D15)** |
| 13 | 1A | ESLint, Prettier y pruebas unitarias (Vitest) del frontend. El PDF no los menciona. La plantilla de Vite trae **oxlint** (no ESLint, como se dijo antes por error) | **Resuelta (D62, D63)** |
| 14 | 1A | Formato y tamaño máximo de imagen, y si se reduce antes de subirla | **Resuelta (D37)** |
| 15 | 1A | Quién redacta el texto legal del consentimiento | **Resuelta (D45)** |
| 16 | 1A | Contenido de los datos simulados | **Resuelta (D31)** |
| 17 | 1B | Migraciones: Alembic o crear tablas al arrancar | **Resuelta (D76)** |
| 18 | 1B | Puerto, CORS y zona horaria de las fechas (Perú o UTC) | **Resuelta (D79)**: puerto 8000, CORS por `.env`, fechas en UTC |
| 19 | 2 | Versión de InsightFace 2.0 y modelo a usar (`buffalo_l` u otro). Su API está por validar | **Resuelta (D99 a D102)**: 2.0 validado y `buffalo_l` |
| 20 | 2 | ¿Varios embeddings por persona o el promedio? | **Parcial (D82)**: gana el mejor de sus embeddings; se reevalúa cuando haya datos para calibrar (D112) |
| 21 | 2 | Criterio de "sin rostro", "varios rostros" y "desconocido", y umbrales mínimos de calidad | **Resuelta (D104 a D106)** en los criterios. Los valores numéricos son provisionales hasta que se calibren (D108, diferida por D112) |
| 22 | 4 | Mínimo de muestras para dejar de mostrar "sin calibrar", método de calibración y dataset inicial | Fase 4 |
| 23 | 5 | Proveedor de hosting de la demo (aún no elegido). Afecta al Dockerfile | **Resuelta (D149)**: Vercel, contenedor y Supabase; Render solo de ejemplo |
| 24 | 5 | Plazo de retención de datos, roles concretos y detección de vida sí o no | Fase 5 |
| 25 | 1A | Al instalar Tailwind: ¿se reemplazan los estilos de ejemplo de la plantilla (`src/index.css`, `src/App.css`) o se conservan hasta F4 y F9? | **Resuelta (D16)** |
| 26 | 1A | En F4: los archivos de ejemplo de la plantilla (`App.tsx` con el contador, `src/assets/*`, `public/icons.svg`, `App.css` vacío) ¿se eliminan en F4 o se conservan hasta F9? | **Resuelta (D18)** |
| 27 | 1A | En F4: los archivos nuevos del §9 ¿se crean vacíos o con un esqueleto mínimo que compile? | **Resuelta (D19)** |
| 28 | 1A | Paleta exacta del tema azul (tokens en `@theme`) y tipografía: ¿se toman los colores de la portada del PDF o se definen otros? | **Resuelta (D40, D41)** |
| 29 | 1A | Campos que devuelve `GET /api/dashboard/resumen`: ¿qué totales y estadísticas muestra el Dashboard? El PDF solo dice "registros, reconocimientos, coincidencias y estadísticas" (§8) | **Resuelta (D23)** |
| 30 | 1A | Forma de las respuestas de `POST /api/probabilidades/prediccion` y `GET /api/modelos/metricas`. El PDF no las define y la página Probabilidades las necesita (§8) | **Resuelta (D24)** |
| 31 | 1A | El §1 y §3 piden mostrar "confianza", pero el JSON de ejemplo del §10 no trae ese campo (solo `similitud`, `distancia`, `umbral`, `coincide` y `probabilidad_calibrada`). ¿Existe un campo `confianza`? | **Resuelta (D22)** |
| 32 | 1A | Tipo del campo `confianza`: ¿número de 0 a 1 o nivel (alta, media, baja)? El §1 habla de "niveles de confianza" | **Resuelta (D25)** |
| 33 | 1A | Tipo de `calidad_imagen` e `iluminacion` en las entradas de `prediccion`: ¿número o texto como en el §7 ("Buena", "Alta")? Se relaciona con la duda 8 | **Resuelta (D26)** |
| 34 | 1A | Propuesta de tipos de F5: qué campos pueden ser `null`, si el historial incluye `nombre` y los nombres nuevos de campos (totales del Dashboard, métricas) | **Resuelta (D27)** |
| 35 | 1A | ¿Qué devuelve `GET /api/modelos/metricas` cuando aún no hay un modelo entrenado? (error, valores en 0 o `null`) | **Resuelta (D32)** |
| 36 | 1A | ¿Todos los endpoints usan el envoltorio `{ success, resultado }` del §10, incluidas las listas? ¿Cómo se informan los errores? | **Resuelta (D29)** |
| 37 | 1A | Ubicación de los datos simulados: dentro de `api.ts` o en un archivo aparte (`services/mockData.ts`, fuera del árbol del §9). Y creación de `.env.example` y `.env.development` | **Resuelta (D36)** |
| 38 | 1A | Respuesta de `POST /api/personas/{id}/rostro` y de `POST /api/modelos/entrenar`, que el PDF no define | **Resuelta (D36)** |
| 39 | 1A | Textos de los errores que genera el propio cliente: tiempo agotado, sin conexión y respuesta inesperada | **Resuelta (D36)** |
| 40 | 1A | Comportamiento de los datos simulados: `reconocimiento` alterna acierto y rechazo, lo creado vive solo en memoria y `metricas` da error hasta llamar a `entrenar` | **Resuelta (D36)** |
| 41 | 1A | Listas sin paginación (el PDF no la menciona) y dirección del backend cuando falta `VITE_API_URL` (`http://localhost:8000`, provisional hasta la duda 18) | **Resuelta (D36)** |
| 42 | 1A | Qué grafica `ProbabilityChart`: el §8 pide "similitudes, umbrales, confianza, calibración y gráficos" pero no define qué gráficos ni de qué datos. `ModelMetrics` no trae una curva de calibración | **Resuelta (D39)** |
| 43 | 1A | `CameraCapture`: qué cámara usar en móvil (frontal o trasera), si la imagen se muestra en espejo y la calidad JPEG de la captura | **Resuelta (D38, D37)** |
| 44 | 1A | Contraste del cian del PDF (`#00A6D6`): 2.83:1 sobre blanco y 2.67:1 sobre `surface`, por debajo del 3:1 mínimo para elementos gráficos. Se usa en la línea "Probabilidad calibrada" y en el texto de su leyenda. Alternativas medidas: `#0096C0` (3.24:1 sobre `surface`, se distingue del azul 1.70:1), `#0088B3` (3.84:1, 1.44:1) y `#007BA3` (4.55:1, 1.21:1, casi igual al azul). También se puede distinguir la serie con trazo discontinuo | **Resuelta (D44)** |
| 45 | 1A | Dudas de las 5 páginas (F8): texto legal del consentimiento (duda 15), qué pasa si el alta de la persona funciona pero falla la subida de rostros (no hay endpoint para borrar), validación de nombre y correo, columnas y filtros del Historial y contenido de Probabilidades | **Resuelta (D45 a D51)** |
| 46 | 1A | Contraste del borde de los campos de texto: `#D4E1EB` (`line`) da 1.33:1 sobre blanco, por debajo del 3:1 para reconocer el contorno de un control. Afecta a nombre, correo, búsqueda y selectores. Alternativa con un color que ya está en la paleta: `#5B6770` (`muted`), 5.80:1 sobre blanco | **Resuelta (D53)** |
| 47 | 1B | Personas sin rostros: quien abandona el registro tras un fallo de subida deja una persona sin fotos (D46). ¿El backend la ignora en el reconocimiento, la marca o la limpia? | **Resuelta (D77)** |
| 48 | 1B | El backend debe repetir la validación de nombre (2 a 100 caracteres) y correo (D50) y devolver todos los errores, incluidos los 4xx y 5xx, como `{ success: false, error }` en español (D29). FastAPI usa `{ detail }` por defecto y hoy el cliente lo muestra como "Respuesta inesperada del servidor" | **Resuelta en el backend (D85 a D87)**. Falta comprobarlo con el frontend real en B-C |
| 49 | 1A | Dudas de F9: URL de cada página, menú de navegación en escritorio y móvil, página de inicio, título de la pestaña, favicon, página 404 y qué se hace con los ejemplos de la plantilla (D18) | **Resuelta salvo la limpieza (D54 a D60)** |
| 50 | 1A | Limpieza de la plantilla en F9: borrar `App.css` (vacío), `assets/*` (3) y `public/icons.svg`, y reemplazar el README de Vite por uno del proyecto. El usuario preguntó si `App.css` está en la estructura del §9: **no está**. El árbol del §9 lista `App.tsx` y ningún CSS, aunque es una vista parcial. Nada se borró hasta que respondió | **Resuelta (D61)** |
| 51 | 1A | Aplicar Prettier a los 18 archivos del frontend que cambiarían (442 líneas, 96 de ellas en `mockData.ts` por sus líneas largas). Se muestra la lista antes de formatear y se espera tu OK | **Resuelta (D63)**: aplicado |
| 52 | 1A | Prueba de la cámara real en Brave, Chrome o Edge con `docs/PRUEBA_MANUAL.md` (26 pasos). La hace el usuario y se registra como "probado por el equipo" | F10 (pendiente del usuario). Ahora con dos partes: A (datos simulados) y B (backend real, D98) |
| 53 | 1B | Starlette 1.6 marca como obsoleto usar `httpx` con su cliente de pruebas y sugiere `httpx2`, que existe (2.13.0). Da 2 advertencias en `pytest`, y hoy todo funciona con las versiones fijadas. ¿Se cambia la dependencia de pruebas aprobada? | **Resuelta (D97)**: se mantiene `httpx` y se documentan las advertencias |
| 54 | 1B | `requirements.txt` único, con `pytest`, `httpx` y `ruff` junto a las dependencias de producción. ¿Se separan en `requirements-dev.txt`? | **Resuelta (D97)**: separados |
| 55 | 1B, 5 | Límite del tamaño de la petición. Starlette recibe y guarda el archivo completo (en disco temporal a partir de 1 MB) antes de que la ruta compruebe los 5 MB, así que el límite protege la memoria de la ruta pero no el disco ni el ancho de banda. Un límite real se pone en el servidor o proxy que esté delante | Fase 5 **Parcial (D144)**: hay un límite de 26 MB en la aplicación (por el tamaño anunciado y por lo que llega); el del proxy del hosting sigue siendo el que protege de verdad el disco y el ancho de banda. |
| 56 | 1B, 5 | `activo`: ninguna ruta lo cambia todavía. Solo el reconocimiento lo respeta (ignora a las personas inactivas); el listado y el total del Dashboard cuentan a todas. ¿Qué significa desactivar a una persona y cómo se muestra? | **Resuelta (D142 y D146)**: el administrador desactiva y activa desde Personas |
| 57 | 1A | Con el servidor caído, la página Probabilidades dice "Aún no hay métricas del modelo: No se pudo conectar con el servidor": el prefijo asume un error del modelo. Cambiarlo toca el frontend, así que no se hizo | Pendiente de tu decisión (cosmético) |
| 58 | 5 | Los pines de `requirements.txt` salen de Windows. Al construir la imagen de Linux hay que comprobar la instalación de `numpy`, `opencv-python-headless` y `psycopg2-binary`, y `uvicorn` no traerá `uvloop` fijado | Fase 5 **Parcial (D150)**: los 39 paquetes tienen ruedas para Linux con Python 3.13 (instalación en seco); falta construir la imagen. |
| 59 | 2 | Umbrales y límites de calidad provisionales: InsightFace 0.40 (sin medir), SFace 0.363 (el de OpenCV) y calidad 80 px, 0.5, 0.02 y brillo 40 a 220. Solo se midieron con las fotos de muestra de InsightFace y variantes de la misma foto | **Diferida (D112)**: se calibra con fotos del equipo o con intentos reales etiquetados (Fase 4) |
| 60 | 2 | Avisos de librerías: `insightface` 2.0 usa una función de `scikit-image` obsoleta (se elimina en la 2.2) y OpenCV 5.0 imprime un aviso al cargar SFace y YuNet. No afectan a los resultados; no actualizar `scikit-image` sin probar | Al actualizar dependencias |
| 61 | 1A, 2 | Registro en el frontend: tras un rechazo de calidad, "Reintentar subida" repite las mismas fotos y no puede tener éxito; hoy se sale con "Abandonar" y registrando de nuevo (D110). Lo mejor sería cambiar las fotos y reintentar con la misma persona, pero toca código de F8 | **Resuelta (D147)**: se pueden cambiar las fotos y reintentar |
| 62 | 5 | Los pesos de InsightFace son solo para investigación no comercial: ¿licencia comercial de InsightFace o SFace para producción? También, qué hacer con las personas sin rostros que se acumulan (D77) | Fase 5 **Parcial (D149)**: la demo publicada usa SFace; InsightFace queda para local. Las personas sin rostros se limpian a mano (D142). |
| 63 | 3 | ¿De dónde salen las etiquetas de acierto o error que necesita la curva de falsos positivos y negativos? | **Resuelta (D114)**: modo evaluación opcional |
| 64 | 3 | ¿Dónde se calcula el análisis: en el servidor o en el navegador? | **Resuelta (D115)**: en el servidor, por modelo |
| 65 | 3 | ¿Se puede cambiar el umbral desde la interfaz? | **Resuelta (D116)**: solo consulta y simulación |
| 66 | 3 | ¿Se guardan las medidas de calidad de cada intento? | **Resuelta (D117)** |
| 67 | 3 | Margen de la confianza «alta» | **Resuelta (D118)**: configurable, 0.10 |
| 68 | 3 | Qué agrega el Dashboard | **Resuelta (D119)** |
| 69 | 3 | Reportes exportables y su contenido | **Resuelta (D120)**: CSV sin vectores |
| 70 | 3 | Columnas y filtros nuevos del Historial | **Resuelta (D121)** |
| 71 | 1A, 3 | Accesibilidad: `FaceResultCard` usa un `h3` justo debajo del `h1` de la página, y axe lo marca como `heading-order` (moderado). **Es de la Fase 1 y no lo introdujo la Fase 3.** Se corrige con `h2`, pero toca código cerrado | **Resuelta (D147)**: `h2` |
| 72 | 3 | La lista del modo evaluación muestra a todas las personas activas, también a las que no tienen rostros del modelo en uso; el servidor las rechaza con un mensaje claro solo al intentarlo. Evitarlo pide un dato nuevo en `GET /api/personas` (por ejemplo, cuántos rostros tiene) | **Resuelta (D142 y D147)**: `rostros` en `GET /api/personas` |
| 73 | 3, 5 | Los CSV y el análisis no tienen autenticación, y el del historial **lleva los nombres**. Cualquiera con acceso a la API puede descargarlo. Es la misma situación de todo el backend hasta la Fase 5 (duda 55 y siguientes) | **Resuelta (D138, D139 y D145)**: los CSV exigen sesión; el del historial, además, rol operador o administrador |
| 74 | 3, 4 | Fiabilidad de las etiquetas: son lo que el operador **dice**, no algo medido, y un intento con la persona equivocada elegida cuenta como error del sistema. Las reglas de muestra pequeña (30 y 10) son prácticas, no estadísticas. Para calibrar el umbral hacen falta muchos intentos evaluados, con personas distintas y en condiciones variadas. Tampoco se guarda **con quién** se confundió el sistema (D80) | Se reevalúa al calibrar (D112) y en la Fase 4 |
| 75 | 4 | Datos de entrenamiento y etiqueta `resultado_real` (duda 8) | **Resuelta (D128)** |
| 76 | 4 | Qué variables recibe el modelo, y cómo se hacen «calidad» e «iluminación» (duda 8) | **Resuelta (D129)** |
| 77 | 4 | Qué algoritmos se prueban | **Resuelta (D130)** |
| 78 | 4 | Método de calibración | **Resuelta (D131)** |
| 79 | 4 | Cómo se comprueba el modelo y cuántos datos hacen falta | **Resuelta (D132)** |
| 80 | 4 | Para qué se usa la probabilidad | **Resuelta (D133)** |
| 81 | 4 | Cómo se entrena y cómo se guarda | **Resuelta (D134)** |
| 82 | 4 | Alcance de la página Entrenamiento ML | **Resuelta (D135)** |
| 83 | 4, 5 | El modelo entrenado pertenece a la carpeta `MODELS_DIR` y al modelo facial, **no a la base de datos**: dos bases que compartan carpeta comparten modelo. Se vio al verificar: el modelo de una base de prueba habría aparecido en el backend con la base real. En desarrollo, usa una `MODELS_DIR` distinta por base; en la demo habrá una base por despliegue | Fase 5 |
| 84 | 4 | La probabilidad solo aprende lo que dicen las etiquetas. Si el operador elige a propósito un nombre distinto al de quien tiene delante, el intento cuenta como ejemplo **incorrecto** aunque el sistema haya acertado, y el modelo no puede separar esos casos: en la verificación dio log-loss 0.56 (casi azar) con datos así, y 0.09 con datos coherentes. La prueba manual lo advierte | Se reevalúa al entrenar con datos reales |
| 85 | 4, 5 | `ml_training_records` guarda un número de grupo (el id de la persona esperada) que sigue ahí si esa persona se borra, y no hay política de retención ni de borrado de ejemplos [PDF §11] | Fase 5 **Parcial (D142)**: al borrar a una persona, sus ejemplos pierden el grupo. Sigue sin haber retención automática. |
| 86 | 4, 5 | Sin historial de versiones del modelo: reentrenar reemplaza el anterior y la única forma de dejarlo de usar es borrar sus archivos. Un archivo `joblib` puede ejecutar código: la comprobación del hash y de la versión no protege contra quien pueda escribir en la carpeta | Fase 5 |
| 87 | 4 | Las cifras (50 ejemplos, 15 de cada tipo, 3 personas, corte de 0.5, 5 partes) y las fórmulas de calidad e iluminación son criterio propio y no se validaron con datos reales | Se reevalúan al entrenar con datos reales (D112) |
| 88 | 5 | Cómo se hace el login | **Resuelta (D138)** |
| 89 | 5 | Qué roles hay | **Resuelta (D139)** |
| 90 | 5 | Cómo se crea el primer administrador | **Resuelta (D140)** |
| 91 | 5 | Auditoría: qué se registra y quién la ve | **Resuelta (D143)** |
| 92 | 5 | Borrado de datos y plazos de conservación | **Resuelta (D142)**: borrado manual; **el plazo lo define el equipo** y sigue sin definirse |
| 93 | 5 | Alcance del despliegue | **Resuelta (D149)** |
| 94 | 5 | Modelo facial de la demo publicada | **Resuelta (D149)**: SFace |
| 95 | 5 | Qué extras de seguridad entran | **Resuelta (D144)**: solo límites, tamaño e inicios de sesión |
| 96 | 5 | **Cerrar sesión no invalida el token en el servidor**: sigue valiendo hasta que venza (60 minutos) o se cambie la contraseña. El token vive en `sessionStorage`, que un script dentro de la página podría leer (XSS); se mitiga con la política de contenido, no se elimina. No hay «refrescar sesión»: al vencer hay que entrar otra vez | Se reevalúa si se necesita una lista de sesiones revocadas |
| 97 | 5 | Detrás de un proxy, los límites por dirección se comparten entre todos si `TRUST_FORWARDED_FOR` está en `false`, y con `true` solo son fiables con **un** proxy propio delante. No se pudo comprobar con el proxy real de un hosting | Se comprueba al publicar: mirar la columna «Dirección» de Auditoría (`docs/DESPLIEGUE.md`) |
| 98 | 5 | La sesión y el bloqueo por intentos viven en la memoria de **un** proceso. Con varias instancias cada una cuenta aparte, y al reiniciar se pierden los contadores | Solo importa si se escala; se cambiaría por un almacén compartido |
| 99 | 5 | **No se puede rectificar** el nombre ni el correo de una persona ya registrada (Ley N.º 29733: derecho de rectificación). Hoy se elimina y se registra de nuevo | Pendiente de tu decisión (backend y frontend) |
| 100 | 5 | Pendientes **legales**: el consentimiento es provisional (`v0-provisional`); falta definir responsable, plazo y contacto, revisar si hay que inscribir el banco de datos ante la autoridad, y la **transferencia internacional** si el backend y la base están fuera del Perú. La auditoría no es inmutable en la base de datos | Antes de usarlo con personas reales (`docs/PRIVACIDAD.md`) |
| 101 | 5 | **No probado aquí:** la construcción de la imagen Docker, Render, Supabase (su pooler, IPv4/IPv6, plan gratuito) y Vercel; ni la concurrencia contra Postgres (PGlite acepta una conexión) | Lo pruebas tú al publicar, con `docs/DESPLIEGUE.md`; si algo falla, me pasas el registro |
| 102 | 5 | Sin detección de vida (una foto de una foto se acepta), sin recuperación de contraseña por correo ni segundo factor, y los modelos faciales pueden rendir distinto según el grupo de personas: no se midió | Fuera del alcance de esta versión |

**Elementos [Añadido] pendientes de aprobación:** JWT, límite de peticiones, detección de vida, pgvector, Dockerfile y carga perezosa del modelo. Los reportes CSV, los filtros del Historial y el análisis del umbral ya están aprobados (D113, D120 y D121).

**Sin resolver:** no se recibió el enunciado ni la rúbrica de la Actividad 05 (no bloqueante).
