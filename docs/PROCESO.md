# Sistema Inteligente de Reconocimiento Facial: proceso e informes por fase

- **Estado general:** en [`ESTADO.md`](ESTADO.md).
- **Fuente principal:** `Proyecto_Inteligencia Artificial y Reconocimiento_Facial_IA_ML_DL.pdf` (10 páginas), citado como **[PDF §n]**. El "Anexo" es la segunda parte del PDF (pasos 1 a 26 del backend).
- **Actividad Nro. 05:** IA con librerías: Python, FastAPI, Uvicorn, OpenCV, NumPy, InsightFace, ArcFace, ONNX Runtime o PyTorch, scikit-learn, PostgreSQL/Supabase.

## 1. Reglas de trabajo (acordadas)
1. Ninguna decisión queda al azar. Todo lo ambiguo se consulta antes de actuar.
2. Cada elemento se etiqueta **[PDF §n]** si viene del documento o **[Añadido]** si lo propone Claude y requiere OK.
3. Se trabaja el **frontend primero**, luego el backend y después las fases de ML y producción.
4. Al cerrar cada fase se emite un informe que documenta **todo lo realizado hasta ese momento** (sección 8). Cada paso F#/B# agrega su entrada al informe.
5. No se genera código ni proyecto hasta que el equipo lo autorice de forma explícita.

## 2. Decisiones registradas
En [`proceso/decisiones.md`](proceso/decisiones.md), una fila por decisión (P1 a P3 y D1 a D153). Buscar por número: `| D112 |`.

## 3. Contrato de API
Los 8 primeros endpoints son **[PDF §10]**. El Dashboard, el análisis y los reportes, y los campos de consentimiento, son **[Añadido]** y ya están aprobados (D9, D8, D113 y D120).

| Método | Endpoint | Función | Origen |
|---|---|---|---|
| POST | `/api/personas` | Registrar persona | PDF §10 |
| POST | `/api/personas/{id}/rostro` | Guardar embedding facial | PDF §10 (ver duda 2) |
| POST | `/api/reconocimiento` | Comparar rostro capturado | PDF §10 |
| GET | `/api/personas` | Listar personas | PDF §10 |
| GET | `/api/reconocimiento/historial` | Consultar resultados | PDF §10 |
| POST | `/api/probabilidades/prediccion` | Calcular probabilidad calibrada | PDF §10 |
| POST | `/api/modelos/entrenar` | Entrenar modelo ML | PDF §10 |
| GET | `/api/modelos/metricas` | Consultar métricas | PDF §10 |
| GET | `/api/dashboard/resumen` | Totales para el Dashboard | Añadido (D9) |
| GET | `/api/modelos/estado` | Datos disponibles para entrenar y si hay modelo | Añadido (D127) |
| GET | `/api/analisis/resumen` | Estadísticas, curva de umbrales y métricas de un modelo | Añadido (D115) |
| GET | `/api/reportes/historial.csv` | Descargar el historial (con nombres) | Añadido (D120) |
| GET | `/api/reportes/analisis.csv` | Descargar la curva de umbrales | Añadido (D120) |

**Cambio en la tabla `personas` [PDF §11]:** se agregan `consentimiento_at` y `consentimiento_version` (D8 y D21).

**Cambio en el JSON de reconocimiento [PDF §10]:** se agrega el campo `confianza`, calculado en el backend (D22), y, en el modo evaluación, `etiqueta` (D114). `POST /api/reconocimiento` acepta el campo opcional `esperado` y el historial trae `modelo` y `etiqueta` en cada intento. Con un modelo de probabilidad entrenado, `probabilidad_calibrada` deja de ser `null` (D133).

**Convenciones de la API (D28 a D34):**
- Todas las respuestas usan el envoltorio `{ success, resultado }`. Los errores usan `{ success: false, error: "mensaje" }`.
- El registro de rostro envía el campo `imagenes` (1 a 5 archivos) y el reconocimiento envía `imagen`, ambos como formulario multipart. El backend genera el embedding.
- `GET /api/modelos/metricas` responde con el error "modelo no entrenado" si aún no hay modelo.
- El frontend espera 60 segundos por petición antes de dar error.
- Estados y textos de error del backend (D80 a D90): 201 al crear persona, 404 persona inexistente, 409 correo repetido o sin rostros registrados, 413, 415, 400 y 422 en imágenes y datos inválidos, 403 entrenamiento deshabilitado (D134), 503 motor facial no disponible (D103), 422 rostro no utilizable (D104 y D105).

## 4. Entorno de desarrollo (medido el 2026-09-19)
| Componente | Dato |
|---|---|
| Equipo | ASUS TUF Gaming A15 (portátil), Windows 11 Home |
| CPU | AMD Ryzen 5 7535HS, 6 núcleos / 12 hilos |
| RAM | 16 GB DDR5 (2×8) a 4800 MT/s. Libre al medir: 2.7 GB |
| Disco | C: 58 GB libres. D: 149 GB libres. Ambos SSD |
| GPU | NVIDIA RTX 2050 (4 GB VRAM, controlador 591.74, CUDA 13.1) y Radeon integrada |
| Cámara | USB2.0 HD UVC WebCam, funcionando |
| Software | Python 3.13.7, Node v24.19.0, npm 11.17.0, Git 2.55.0. **Sin Docker. Sin compilador C++** |

**Implicaciones:**
- Cerrar programas al desarrollar, porque la RAM libre es baja.
- Las pruebas de rendimiento deben hacerse con el cargador conectado.
- El rendimiento de esta laptop **no representa** al despliegue gratuito.
- El Dockerfile de la Fase 5 no se podrá probar localmente.

## 5. Investigación previa
**Instalación en Windows.** `pip install --dry-run --only-binary=:all:` indica que `insightface` (2.0), `opencv-python-headless` y `psycopg2-binary` tienen instalador binario para Python 3.13, así que no hace falta compilador. Es una simulación y no instalé nada. `insightface` 2.0 es una versión mayor nueva cuya API está **por validar** en la Fase 0 del backend.

**Versiones vigentes en npm (2026-09-19).** Las realmente instaladas están en el informe de la Fase 1A. La plantilla de Vite fija `typescript` en `~6.0.2`, así que se instaló 6.0.3 y no la 7.0.2 de esta tabla.
| Paquete | Versión |
|---|---|
| create-vite | 9.2.1 |
| vite | 8.3.0 |
| react | 19.3.0 |
| typescript | 7.0.2 |
| tailwindcss | 4.3.3 |
| react-router-dom | 7.18.4 |
| react-webcam | 7.2.0 (acepta react ≥ 16.2) |
| recharts | 3.10.1 (acepta react 16 a 19) |

**Licencias.**
- El código de InsightFace es MIT, pero **los modelos preentrenados (incluido `buffalo_l`/ArcFace) son solo para investigación no comercial**. El uso comercial requiere licencia (recognition-oss-pack@insightface.ai).
- YuNet (MIT) y SFace (Apache-2.0), del zoo de OpenCV, son la alternativa permisiva. Según fuentes secundarias, **falta revisar el archivo LICENSE** al integrarlos.

**Costos (fuentes secundarias, reverificar antes de contratar).**
| Servicio | Datos |
|---|---|
| Render | Gratis: 512 MB, 0.1 CPU, se apaga a los 15 min. Starter US$7 (512 MB). Standard US$25 (2 GB, 1 CPU) |
| Supabase | Gratis: 500 MB, se pausa tras 1 semana sin uso, 2 proyectos. Pro US$25/mes (8 GB). pgvector incluido |

Mínimo estimado para producción real: unos US$50/mes, más la licencia de InsightFace si se usa. La demo puede ser gratuita, con arranques lentos.

**Tailwind v4.** Instalación: paquetes `tailwindcss` y `@tailwindcss/vite`, plugin en `vite.config.ts` e `@import "tailwindcss";` en el CSS. No requiere `tailwind.config.js` ni PostCSS. Según guías de terceros, exige Chrome 111+, Safari 16.4+ y Firefox 128+.

## 6. Plan por fases
El orden es secuencial. Las fases 3 y 4 dependen de los registros de la Fase 2.

### Fase 0: Análisis y preparación
Análisis del PDF, decisiones y entorno. Al iniciar el backend se añade una prueba de humo con ambos motores. Ver informe (sección 8).

### Fase 1: MVP
**1A. Frontend** (primero):
| Paso | Actividad | Origen |
|---|---|---|
| F1 | Crear proyecto: `npm create vite@latest frontend -- --template react-ts` en la raíz | PDF §12 |
| F2 | Instalar `axios react-webcam recharts lucide-react` y `react-router-dom` | PDF §12 y D5 |
| F3 | Instalar y configurar Tailwind v4 | PDF §4/§16 y D4 |
| F4 | Estructura de carpetas: 4 componentes, 5 páginas, `services/api.ts`, `types/facial.ts`, `App.tsx` | PDF §9 |
| F5 | `types/facial.ts` con los campos de §10 y §11 y los tipos del resumen y consentimiento | PDF §10/§11, D8, D9 |
| F6 | `services/api.ts` con Axios, los 9 endpoints y el interruptor mock/API real | PDF §10, D2, D9 |
| F7 | Componentes `CameraCapture` (cámara y archivo, 1 a 5 fotos), `FaceResultCard`, `SimilarityBar` y `ProbabilityChart` | PDF §1/§9, D7 |
| F8 | Páginas Dashboard, RegistroFacial (con consentimiento), Reconocimiento, Probabilidades e Historial | PDF §8, D3, D8 |
| F9 | `App.tsx` con navegación y layout responsive tema claro azul | PDF §9, D5, D10 |
| F10 | Verificación: `npm run build`, lint y prueba manual en navegador (cámara incluida) | Añadido |

**1B. Backend** (pasos 1 a 24 del Anexo): estructura, entorno, `requirements.txt`, `.env`, config, conexión BD, modelos, schemas, servicios, rutas, `main.py`, ejecución y pruebas. Desbloqueada por las decisiones D72 a D79 (la duda 5 sigue sin respuesta y no bloquea). Se hace por hitos: B-A (entorno, estructura, configuración, base de datos, modelos y `health`), B-B (esquemas, servicios, rutas y errores) y B-C (pruebas e integración con el frontend).

### Fase 2: Reconocimiento real (pasos 25 y 26 del Anexo)
Interfaz `FaceEngine` con InsightFace/ArcFace (defecto) y SFace. Detección, validación de calidad, alineación, embedding y comparación 1:N con similitud coseno y umbral configurable. Cada intento se guarda en `recognition_logs`. En Postgres los embeddings usan pgvector; en SQLite, binario.

### Fase 3: Probabilidades y análisis
Pantalla de resultado, Dashboard, Historial, curva de falsos positivos y negativos para elegir el umbral. La confianza se calcula por reglas y no se presenta como probabilidad. **Completa (D113 a D125):** modo evaluación, análisis del umbral con curva y simulador, Dashboard con tasa e intentos por día, Historial con modelo y etiqueta, y reportes CSV.

### Fase 4: Machine Learning
Dataset, Regresión Logística, Random Forest y Gradient Boosting, calibración y métricas [PDF §7]. Página Entrenamiento ML. Con pocos datos, la interfaz muestra "sin calibrar". **Completa (D127 a D137):** falta entrenar con datos reales.

### Fase 5: Producción (demo)
Autenticación, roles, auditoría, consentimiento, borrado de datos, pruebas y despliegue de demostración. Página Usuarios/login. **Completa, sin publicar (D138 a D153):** acceso, roles, auditoría, landing de Aurora Biometrics, contenedor, guía de despliegue y verificación contra PostgreSQL. Falta que el equipo publique en Vercel, un hosting de contenedores y Supabase.

## 7. Dudas abiertas (no se asume nada)
En [`proceso/dudas.md`](proceso/dudas.md), con las resueltas y las pendientes (1 a 102).

## 8. Informes por fase

### Plantilla de informe
Cada informe incluye: objetivo, decisiones aplicadas, actividades realizadas con fecha, comandos y resultado, archivos creados o modificados, verificación, desviaciones respecto al PDF, dudas abiertas y estado.

| Fase | Informe |
|---|---|
| Fase 0: Análisis y preparación (2026-09-19) | [`proceso/fase-0.md`](proceso/fase-0.md) |
| Fase 1A: Frontend (2026-09-19) | [`proceso/fase-1a-frontend.md`](proceso/fase-1a-frontend.md) |
| Fase 1B: Backend (2026-09-20) | [`proceso/fase-1b-backend.md`](proceso/fase-1b-backend.md) |
| Fase 2: Reconocimiento real (2026-09-20) | [`proceso/fase-2-reconocimiento.md`](proceso/fase-2-reconocimiento.md) |
| Fase 3: Probabilidades y análisis (2026-09-20) | [`proceso/fase-3-probabilidades.md`](proceso/fase-3-probabilidades.md) |
| Fase 4: Machine Learning (2026-09-20) | [`proceso/fase-4-machine-learning.md`](proceso/fase-4-machine-learning.md) |
| Fase 5: Producción (demo) | [`proceso/fase-5-produccion.md`](proceso/fase-5-produccion.md) |

## 9. Fuentes consultadas
- Instalación de Tailwind con Vite: <https://tailwindcss.com/docs/installation/using-vite>
- Licencia de modelos InsightFace: <https://github.com/deepinsight/insightface/blob/master/python-package/README.md> y <https://www.insightface.ai/solutions/face-recognition-licensing>
- OpenCV Zoo (YuNet, SFace): <https://github.com/opencv/opencv_zoo>
- Planes de Render: <https://render.com/docs/compute-plans>
- Precios de Supabase (resúmenes de terceros, reverificar en supabase.com/pricing): <https://uibakery.io/blog/supabase-pricing>
- PGlite (PostgreSQL en WebAssembly) y py-pglite, para probar contra PostgreSQL sin instalarlo: <https://pglite.dev> y <https://github.com/wey-gu/py-pglite>
- Seguridad por filas en PostgreSQL y en Supabase (verificar en su documentación actual): <https://www.postgresql.org/docs/current/ddl-rowsecurity.html> y <https://supabase.com/docs/guides/database/postgres/row-level-security>
