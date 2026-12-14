### Informe Fase 2: Reconocimiento real (2026-09-20)

**Estado:** hitos **F2-A (motores) y F2-B (rostros y calidad) completados**. **F2-C (calibración) no se ejecuta:** el equipo decidió no calibrar ahora (D112) y la Fase 2 se cierra con umbrales provisionales. Decisiones D99 a D112. Se consultaron 8 dudas en 2 rondas y se aprobó la propuesta; durante la verificación se consultó además el problema del registro sin rostros (D110 y D111).

**Validación de InsightFace 2.0 (duda 19).** Se leyó el paquete descargado y luego se instaló y ejecutó. Es un instalador puro de Python (no hace falta compilador), con `FaceAnalysis` y modelos que se descargan al primer uso a `~/.insightface`. Depende de `opencv-python`, que choca con `opencv-python-headless`; instalado sin dependencias funciona con el OpenCV liviano y `onnxruntime` 1.30.0 en CPU. No se encontró telemetría propia (solo desactiva la de ONNX Runtime). Trae un complemento de detección de vida que no se usa.

**Entorno.** 17 paquetes nuevos en `requirements-insightface.txt`, todos con versión exacta: `insightface` 2.0, `onnxruntime` 1.30.0, `onnx` 1.23.0, `scipy` 1.18.1, `scikit-image` 0.26.0, `pillow` 12.3.0, `requests` 2.34.2, `tqdm` 4.70.1, `protobuf`, `flatbuffers`, `ml_dtypes`, `networkx`, `ImageIO`, `tifffile`, `lazy-loader`, `charset-normalizer` y `urllib3`. SFace no agrega ninguno. Hay 55 paquetes en el entorno de desarrollo con InsightFace y 28 en el de producción.

**Pesos descargados** con `download_models`, con el tamaño verificado y guardados en `backend/models/` (ignorada por Git):

| Archivo | Tamaño | SHA-256 de lo descargado |
|---|---|---|
| `buffalo_l.zip` (se extrajeron 5 modelos y se borró el zip) | 288 621 354 bytes | `80ffe37d8a5940d59a7384c201a2a38d4741f2f3c51eef46ebb28218a7b0ca2f` |
| `face_recognition_sface_2021dec.onnx` | 38 696 353 bytes | `0ba9fbfa01b5270c96627c4ef784da859931e02f04419c829e83484087c34e79` |
| `face_detection_yunet_2023mar.onnx` | 232 589 bytes | `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4` |

Los hashes son de la primera descarga: sirven para detectar cambios futuros, no prueban que el origen fuera el esperado.

**Qué se creó o cambió** (entre `app/` y `tests/` el backend suma ahora 5 057 líneas)

| Ruta | Contenido |
|---|---|
| `app/services/face_engines/` | Interfaz `FaceEngine` (`detect` y `embed`), `SimulatedEngine`, `InsightFaceEngine`, `SFaceEngine` y `build_engine` |
| `app/services/quality_service.py` | Tamaño, nitidez e iluminación, con sus mensajes |
| `app/services/face_service.py` | `extract_embedding`: un solo rostro y calidad, más la lectura y validación de imágenes |
| `app/scripts/download_models.py` | Descarga explícita con confirmación, tamaño, SHA-256 y el reintento por el certificado del antivirus |
| `app/main.py`, `app/api/deps.py`, `app/api/routes/health.py` | Carga al arrancar, 503 con motivo y `health` con el modelo |
| `app/core/config.py`, `constants.py` | Motor por defecto, carpeta de modelos, umbral opcional y límites de calidad |
| `app/models/recognition_model.py` y migración `43d8f5f41e85` | Columna `modelo` en `recognition_logs` |
| `app/services/persona_service.py`, `app/api/routes/personas.py` | D110 y D111 |
| `requirements-insightface.txt`, `.env.example`, `pyproject.toml` | Dependencias opcionales, variables nuevas y `line-ending = "lf"` |
| `tests/` | `fakes.py` y 4 archivos nuevos (`test_face_engines`, `test_quality_service`, `test_download_models` y `test_engine_startup`), ampliaciones en los demás y `conftest.py` reescrito |

**Verificación**
- **`pytest`: 315 pruebas** (189 de antes y **126 nuevas**), 312 sin modelos reales y 3 con ellos. `ruff` sin avisos en 59 archivos y `alembic check` sin cambios pendientes.
- **Entornos nuevos:** el de desarrollo con `requirements-insightface.txt` queda con los mismos 55 paquetes que el actual y pasa las 315 pruebas. Uno solo con `requirements.txt` (28 paquetes) **ejecuta SFace con los pesos reales** (1 rostro, vector de 128) y avisa con un mensaje claro cuando se pide InsightFace sin instalarlo.
- **Motores reales con las fotos de muestra que trae InsightFace** (fuera del proyecto): en la foto de grupo, InsightFace y SFace detectan los mismos 6 rostros; vectores de 512 y de 128 números, de largo 1; la misma cara da el mismo vector.
- **Mediciones en esta laptop** (Windows, CPU; sin controlar si el cargador estaba conectado): InsightFace carga en unos 2 s y usa 301 MB tras cargar, 498 MB tras inferir y **634 MB de pico**; responde en **unos 150 ms** por HTTP (292 ms la primera). SFace carga en 0.09 s, usa **223 MB** y responde en **unos 20 ms**. Con solo dos imágenes, no es una prueba de carga.
- **Prueba de mutación: 62 mutaciones** del código nuevo (calidad, un solo rostro, motores, umbral, arranque, `health`, migración, descarga, D110 y D111), con hash idéntico al restaurar. **61 se detectaron y 1 es equivalente** (que "completar un registro" no guarde la versión de consentimiento, porque hoy solo existe una versión válida). No fue a la primera: sobrevivieron 5 (mensajes de oscuridad comparados con la constante misma, bajada de la migración con datos, certificados que no se aplicó por el formato, y dos de D110) y se agregaron pruebas.
- **Navegador integrado con el backend real y InsightFace:** registro con 2 fotos, y rechazos con su mensaje (foto de grupo: "Se detectaron 6 rostros. ...", borrosa, oscura y una imagen lisa: "No se detectó un rostro."). Reconocimiento con variantes de la misma foto (otra escala, brillo, giro y JPEG que no se registraron): coincidió con similitud **0.96 y 0.93**, contra **0.01** para otra persona ("Sin candidato"). El Dashboard, el Historial y `recognition_logs` (columna `modelo`) quedaron coherentes; los rechazos de calidad no se guardan en el historial.
- **SFace en la misma base:** con solo vectores de InsightFace, reconocer da 409 "Aún no hay rostros registrados." (separación por modelo, D107); tras registrar 2 personas, las variantes dan 0.594 y 0.937 (umbral 0.363) y dos personas ajenas 0.139 y 0.092.
- **D110 y D111 en el navegador:** foto borrosa rechazada con "Imagen 1: ...", "Abandonar", registrar de nuevo con el mismo correo y una foto buena: **la misma persona** (id 1, una sola) queda completa.

**Hallazgos durante la Fase 2**
1. **Avast intercepta el HTTPS** con una raíz que Python 3.13 rechaza por un detalle de formato. `curl` sí funcionaba. No se desactivó la verificación de certificados: el script reintenta solo por ese motivo, sin la comprobación estricta X.509, y lo avisa (D102).
2. **El límite de 260 caracteres de las rutas de Windows** rompió la instalación de `onnx` en una carpeta temporal larga (trae carpetas de prueba muy profundas). No es un problema de InsightFace, pero un equipo con el proyecto en una ruta muy larga podría verlo.
3. **Registro atascado (D110):** el hallazgo más importante. Las imágenes de ruido de las pruebas nunca lo mostraron: solo con caras reales apareció que los rechazos de calidad son el caso normal y dejaban a la persona sin poder registrarse con su correo.
4. **La nitidez simple no sirve** (D105): la varianza del Laplaciano baja con la oscuridad, así que una foto oscura y enfocada se declaraba borrosa. Dividida por la varianza de los píxeles es estable (0.05 a 0.11 en originales y oscurecidas, por debajo de 0.02 desde un desenfoque de sigma 1.5). Sube con el ruido: una foto muy ruidosa pasaría por nítida.
5. **Una detección dudosa de 44×59 px con confianza 0.51** apareció en una foto muy borrosa y habría contado como "un segundo rostro" (D104).
6. **El motor simulado se quedó corto para probar la calidad** y se agregó un `FakeEngine` de pruebas: la lógica de un solo rostro y calidad se prueba sin pesos.
7. **Tres errores míos de herramienta, ya corregidos:** editar archivos con Python en Windows los dejó con saltos de línea CRLF mientras el resto tenía LF (ahora `ruff` fuerza LF); mis scripts con barras invertidas en línea se estropeaban al pasar por la consola (se escriben a archivo); y en Windows el Python no entiende rutas `/c/...` de Git Bash.
8. **Avisos de librerías:** `insightface` 2.0 usa una función de `scikit-image` marcada como obsoleta (se elimina en la 2.2; `scikit-image` queda fijado en 0.26.0) y OpenCV 5.0 imprime "Targets are not supported by the new graph engine" al cargar SFace y YuNet. Ninguno afectó a los resultados.
9. **Desvío de la propuesta:** `requirements-insightface.txt` **no** entra en `requirements-dev.txt` (un `pip install -r` normal habría instalado `opencv-python` encima). Se instala aparte con `--no-deps`.
10. **Cambié tu `.env` local** (`FACE_ENGINE=insightface`, umbral vacío). Si ya tenías un `backend/dev.db`, **no tiene la columna `modelo`**: ejecuta `venv/Scripts/alembic.exe upgrade head` antes de arrancar.

**Lo que la Fase 2 no cubre (todavía)**
1. **Calibración:** los umbrales (InsightFace 0.40 sin medir; SFace 0.363 de referencia) y los límites de calidad (80 px, 0.5, 0.02 y brillo 40 a 220) son provisionales. Se midieron solo con las fotos de muestra de InsightFace y variantes hechas con OpenCV **de la misma foto**, que no representan fotos distintas de una persona real. Se difirió (D112).
2. **Ninguna cara real de las personas del equipo se ha usado**, ni la cámara real con el reconocimiento real.
3. **Fotos de fotos:** no hay detección de vida; una foto impresa o en un celular se acepta.
4. **Sesgo y condiciones difíciles** (edad, tono de piel, gafas, mascarilla, ángulos): no se midieron.
5. **Hosting:** no se probó en un servidor; `buffalo_l` (unos 500 MB) probablemente no cabe en 512 MB. Es CPU, sin GPU.
6. **El candado de inferencia** serializa las peticiones y no se probó con concurrencia real; las rutas con OpenCV en carpetas con caracteres no ASCII (por ejemplo "ñ") tampoco.
7. **Postgres o Supabase reales**, sin cambios: sigue sin probarse (Fase 5).
8. **Frontend sin cambios:** el "Reintentar subida" sigue repitiendo las mismas fotos tras un rechazo de calidad (duda 61).

**Dudas abiertas para el siguiente paso:** la 20 (varios vectores contra promedio, que se reevalúa cuando se calibre) y las nuevas 59 a 62.

#### Cierre de la Fase 2 (D112)

El equipo eligió **no calibrar ahora**, así que F2-C no se ejecutó y la fase se cierra así:

| | Estado |
|---|---|
| **Real** | Detección, alineación y vectores con InsightFace y SFace; un solo rostro por foto; validación de calidad; comparación 1:N por modelo; historial con el modelo; carga al arrancar; descarga explícita de los pesos; separación de dependencias |
| **Provisional** | Umbrales (InsightFace 0.40 sin medir, SFace 0.363 de referencia) y límites de calidad (80 px, 0.5, 0.02 y brillo 40 a 220) |
| **Sin cubrir** | Fotos de fotos (Fase 5), sesgo por edad, tono de piel o accesorios, hosting con poca RAM, licencia comercial de InsightFace, cámara real con el reconocimiento real (la Parte B de la prueba manual, pendiente del usuario) y Postgres real |

**Riesgo de no calibrar:** con un umbral sin medir, el sistema puede aceptar a alguien que no es (falsa coincidencia) o no reconocer a quien sí es. Con las fotos de muestra los desconocidos dieron similitudes de 0.01 a 0.14 y las variantes de la misma foto de 0.59 a 0.96, pero eso no representa a personas reales. La interfaz ya dice que el resultado es una ayuda para la decisión y no debe usarse como única base, y los README lo advierten.

**Cómo calibrar más adelante, sin rehacer nada:** (1) con fotos del equipo, con consentimiento, en una carpeta fuera del repo; o (2) con los intentos reales que se vayan guardando, una vez que exista la etiqueta de acierto o error (Fase 4, duda 8). Los vectores no se pierden al cambiar un umbral: solo se cambia `RECOGNITION_THRESHOLD` o el valor por defecto del motor.
