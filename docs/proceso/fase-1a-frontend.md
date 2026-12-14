### Informe Fase 1A: Frontend (2026-09-19)
**Estado:** en curso. **F1 a F9 completados y F10 en curso.** Falta solo tu prueba de la cámara real.

**Decisiones aplicadas:** D4 (Tailwind v4), D5 (`react-router-dom` instalado), D15 (versiones con `^`), D16 (estilos de la plantilla reemplazados), D17 (`App.css` vacío), D18 (ejemplos conservados), D19 (esqueleto mínimo), D20 (convención de exportación, por confirmar), D21 a D27 (contrato de datos de F5), D28 a D36 (cliente de la API y datos simulados de F6), D37 a D44 (componentes de F7), D45 a D53 (páginas de F8), D54 a D61 (navegación y limpieza de F9) y D62 a D71 (verificación final de F10).

**F1: crear el proyecto [PDF §12]**
- Comando: `npm create vite@latest frontend -- --template react-ts` (create-vite 9.2.1). Terminó con código 0 y **sin preguntas interactivas**.
- Ubicación: `ProyectoMiercoles/frontend/`.
- Archivos creados: `.gitignore`, `.oxlintrc.json`, `README.md`, `index.html`, `package.json`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`, `vite.config.ts`, `public/` (`favicon.svg`, `icons.svg`) y `src/` (`main.tsx`, `App.tsx`, `App.css`, `index.css`, `assets/hero.png`, `assets/react.svg`, `assets/vite.svg`).
- La pantalla de ejemplo de Vite (contador y logos) **no se modificó**. Se reemplaza en F4 y F9.
- Hallazgo: la plantilla usa **oxlint** como linter y fija `typescript` en `~6.0.2`.

**F2: instalar dependencias [PDF §12 y D5]**
- Comandos: `npm --prefix frontend install` y `npm --prefix frontend install axios react-webcam recharts lucide-react react-router-dom`.
- Resultado: 27 y 72 paquetes agregados. **0 vulnerabilidades. Sin conflictos de dependencias.** No se usó `--force` ni `npm audit fix`.
- Se creó `package-lock.json`. `node_modules` pesa 146.7 MB.

| Paquete | En `package.json` | Instalado |
|---|---|---|
| react / react-dom | ^19.2.8 | 19.3.0 |
| axios | ^1.20.0 | 1.20.0 |
| react-webcam | ^7.2.0 | 7.2.0 |
| recharts | ^3.10.1 | 3.10.1 |
| lucide-react | ^1.47.0 | 1.47.0 |
| react-router-dom | ^7.18.4 | 7.18.4 |
| vite | ^8.3.0 | 8.3.0 |
| typescript | ~6.0.2 | 6.0.3 |
| @vitejs/plugin-react | ^6.1.1 | 6.1.1 |
| oxlint | ^1.81.0 | 1.83.0 |

**Verificación**
- `npm ls --depth=0`: lista correcta, sin errores.
- `npm run build` (`tsc -b && vite build`): compiló en 385 ms, 20 módulos. Generó `dist/`, que Git ya ignora, y **se eliminó**.
- `npm run lint` (oxlint): terminó con código 0.
- Fuera de `frontend/` no cambió nada, salvo `docs/PROCESO.md`.
- **No probado en navegador** (`npm run dev` no se ejecutó). Queda para F10.

**F3: Tailwind CSS v4 [PDF §4 y §16, D4, D16, D17]**
- Comando: `npm --prefix frontend install tailwindcss @tailwindcss/vite`. Agregó 17 paquetes, **0 vulnerabilidades**. Instalados: `tailwindcss` 4.3.3 y `@tailwindcss/vite` 4.3.3 (el plugin acepta Vite 5.2 a 8, y el proyecto usa 8.3.0).
- `frontend/vite.config.ts`: se importa `@tailwindcss/vite` y se agrega a `plugins` junto a `react()`. No se crearon `tailwind.config.js` ni configuración de PostCSS, porque v4 no los requiere.
- `frontend/src/index.css`: reemplazado. Tenía 100 líneas de estilos de ejemplo y ahora solo contiene `@import "tailwindcss";` (D16).
- `frontend/src/App.css`: vaciado (0 bytes) y conservado, porque `App.tsx` lo importa (D17). `App.tsx` no se tocó.
- Efecto visible: la pantalla de ejemplo de Vite queda **sin estilos** hasta F4 y F9. Es lo esperado.

**Verificación de F3**
- `npm ls`: `tailwindcss` y `@tailwindcss/vite` en 4.3.3.
- `npm run build`: compiló en 141 ms, 20 módulos. `npm run lint`: código 0.
- El CSS compilado (6.06 kB, antes 4.10 kB) contiene el encabezado de Tailwind v4 y las variables `--tw-`, y **ya no contiene** los estilos de ejemplo.
- `dist/` generado y eliminado.
- **No probado en navegador** (F10).

**F4: estructura de carpetas [PDF §9, D18, D19, D20]**
- Se crearon **11 archivos** en `frontend/src/`, siguiendo el árbol del §9:
  - `components/`: `CameraCapture.tsx`, `FaceResultCard.tsx`, `SimilarityBar.tsx`, `ProbabilityChart.tsx`.
  - `pages/`: `Dashboard.tsx`, `RegistroFacial.tsx`, `Reconocimiento.tsx`, `Probabilidades.tsx`, `Historial.tsx`.
  - `services/api.ts` y `types/facial.ts`.
- Contenido (esqueleto mínimo, D19): los 4 componentes y las 5 páginas tienen `export default function <Nombre>() { return null }`, 3 líneas cada uno. `api.ts` y `facial.ts` contienen solo `export {}`.
- `App.tsx` **no se modificó** (D18). Se conservan también `src/assets/*` y `public/icons.svg`.
- Convención aplicada (D20): `export default` en componentes y páginas, y estilo sin punto y coma con comillas simples, igual que la plantilla. El PDF no la define, así que **queda por confirmar**.
- Ningún código importa todavía los archivos nuevos.

**Verificación de F4**
- Estructura: los 11 archivos existen en `src/`.
- TypeScript los incluye y valida: `tsc -p tsconfig.app.json --listFilesOnly` lista **11 de 11**.
- `npm run build`: compiló en 138 ms, 20 módulos. El resultado es idéntico al anterior porque Vite solo empaqueta lo que se importa. La validación de los archivos nuevos la hace `tsc -b`, que pasó.
- `npm run lint`: código 0.
- `dist/` generado y eliminado. Los ejemplos de la plantilla siguen intactos.
- **No probado en navegador** (F10).

**F5: tipos de datos [PDF §10 y §11, D21 a D27]**
- `frontend/src/types/facial.ts` pasó de `export {}` a 64 líneas con **1 tipo y 9 interfaces**. Ningún archivo los importa todavía.

| Tipo | Campos | Origen |
|---|---|---|
| `ConfidenceLevel` | `'alta' \| 'media' \| 'baja'` | D25 |
| `ApiResponse<T>` | `success`, `resultado` | PDF §10 |
| `Person` | `id`, `nombre`, `email`, `activo`, `created_at`, `consentimiento_at`, `consentimiento_version` | PDF §11, D21 |
| `PersonCreate` | `nombre`, `email`, `consentimiento_version`. El servidor pone `consentimiento_at` | Añadido, D27 |
| `RecognitionResult` | `persona_id` (o `null`), `nombre` (o `null`), `similitud`, `distancia`, `umbral`, `coincide`, `probabilidad_calibrada` (o `null`), `confianza` | PDF §10, D22, D27 |
| `HistoryItem` | Los de `recognition_logs` (§11), más `nombre` | PDF §11. `nombre` Añadido |
| `DashboardSummary` | `total_personas`, `total_reconocimientos`, `total_coincidencias` | D23. Nombres Añadidos |
| `PredictionInput` | `similitud`, `distancia`, `calidad_imagen` y `iluminacion` (número de 0 a 1) | PDF §7, D26 |
| `PredictionResult` | `probabilidad_calibrada` (o `null`) | D24 |
| `ModelMetrics` | `precision`, `recall`, `f1`, `tasa_falsos_positivos`, `tasa_falsos_negativos`, `matriz_confusion`, `n_muestras` | PDF §7, D24 |

- Convenciones aplicadas, **por confirmar en el backend (1B)**: las fechas son texto ISO 8601 (`string`); `matriz_confusion` es `number[][]` con la disposición de scikit-learn `[[TN, FP], [FN, TP]]`, anotada con un comentario en el código; los campos de consentimiento de `Person` no admiten `null`, porque todo registro exige consentimiento (D8).

**Verificación de F5**
- **Prueba de tipos en modo estricto, fuera del proyecto** (script en el directorio temporal): asigna el JSON de ejemplo del §10 con `confianza`, un caso sin candidato con `null` y los demás tipos, y todo se acepta. Además, **5 casos incorrectos son rechazados**: `confianza` numérica, `confianza` fuera de los tres niveles, `similitud` en `null`, falta de `umbral` y `calidad_imagen` como texto. Terminó con código 0.
- `npm run build`: compiló en 139 ms, 20 módulos. Es igual al anterior porque nadie importa aún los tipos; los valida `tsc -b`, que pasó. `npm run lint`: código 0.
- `dist/` generado y eliminado. Solo cambiaron `types/facial.ts` y este documento.
- **No probado en navegador** (F10).

**F6: cliente de la API y datos simulados [PDF §10, D28 a D36]**

| Archivo | Cambio |
|---|---|
| `src/services/api.ts` | De `export {}` a 98 líneas: cliente Axios, las 9 funciones, el interruptor de datos simulados y el manejo de errores |
| `src/services/mockData.ts` | **Nuevo**, 189 líneas, fuera del árbol del §9 (D36): datos y respuestas simuladas |
| `src/types/facial.ts` | 73 líneas. `ApiResponse<T>` pasa a ser `ApiSuccess<T>` o `ApiError` (D29) y se agrega `RostroResult` |
| `.env.example` | **Nuevo**: documenta `VITE_API_URL` y `VITE_USE_MOCKS` |
| `.env.development` | **Nuevo**: `VITE_USE_MOCKS=true`, para que `npm run dev` funcione sin backend |

| Endpoint | Función | Devuelve |
|---|---|---|
| `POST /api/personas` | `createPerson` | `Person` |
| `POST /api/personas/{id}/rostro` | `uploadFaces` (campo `imagenes`) | `RostroResult` |
| `POST /api/reconocimiento` | `recognize` (campo `imagen`) | `RecognitionResult` |
| `GET /api/personas` | `listPersons` | `Person[]` |
| `GET /api/reconocimiento/historial` | `getHistory` | `HistoryItem[]` |
| `POST /api/probabilidades/prediccion` | `predictProbability` | `PredictionResult` |
| `POST /api/modelos/entrenar` | `trainModel` | `ModelMetrics` |
| `GET /api/modelos/metricas` | `getModelMetrics` | `ModelMetrics` |
| `GET /api/dashboard/resumen` | `getDashboardSummary` | `DashboardSummary` |

**Funcionamiento**
- **Configuración:** la dirección sale de `VITE_API_URL` (por defecto `http://localhost:8000`, provisional). Los datos simulados solo se activan si `VITE_USE_MOCKS` vale exactamente `true`. El tiempo límite es de 60 s (D34).
- **Errores:** las funciones no fallan por problemas de la API, siempre devuelven un `ApiResponse`. Se respeta el envoltorio que envíe el servidor, incluso con estado HTTP de error. Los errores generados por el cliente son "El servidor tardó demasiado en responder", "No se pudo conectar con el servidor" y "Respuesta inesperada del servidor". Los errores que no sean de Axios (fallos de programación) se relanzan y no se ocultan.
- **Datos simulados** (retardo de 600 ms, D35): 5 personas (ids 10 a 14; Carlos con id 12 como el ejemplo del §10; Diego inactivo) y 8 registros de historial. `recognize` alterna acierto (el ejemplo del PDF) y rechazo. `trainModel` deja el modelo como entrenado. Las métricas se calculan desde la matriz `[[47, 3], [6, 44]]`: precisión 0.94, recall 0.88, F1 0.91, falsos positivos 0.06, falsos negativos 0.12 y 100 muestras. Todo vive en memoria y las respuestas son copias.
- **Detalles no cubiertos por la propuesta aprobada, aplicados por defecto, por confirmar:**
  - `uploadFaces` con una persona inexistente devuelve el error "Persona no encontrada".
  - Cada `recognize` simulado se registra también en el historial y cambia los totales del Dashboard.
  - `predictProbability` devuelve `null` hasta entrenar y después una curva logística alrededor del umbral 0.75.
  - Las distancias de los datos siguen `2 × (1 − similitud)`, coherente con los ejemplos del PDF, aunque esa fórmula sigue sin confirmar (duda 3).
  - El error de métricas se muestra como "Modelo no entrenado", con mayúscula inicial. D32 lo escribía en minúscula.
  - El historial se ordena con lo más nuevo primero. El PDF no define el orden.

**Verificación de F6**
- `npm run build` (`tsc -b`, con `noUnusedLocals`, `erasableSyntaxOnly` y `verbatimModuleSyntax` activos): compiló en 152 ms. `npm run lint`: código 0. `dist/` generado y eliminado.
- **Pruebas de tipos, fuera del proyecto:** la de F5 sigue pasando. La nueva acepta éxito y error, y **rechaza 6 casos incorrectos**: error sin `error`, éxito sin `resultado`, error con `resultado`, `success` como texto, `imagenes_guardadas` como texto y acceso a `resultado` tras comprobar `success === false`.
- **Prueba de ejecución real, fuera del proyecto:** carga `api.ts` con el servidor de Vite y ejecuta **21 pruebas, las 21 pasan**.
  - *Modo simulado (11):* retardo de al menos 590 ms; 5 personas con consentimiento; copias que no se alteran al mutarlas; alta de persona con id 15; 2 imágenes guardadas y error de persona inexistente; alternancia acierto, rechazo, acierto; historial con 11 registros y el más nuevo primero; métricas con error antes de entrenar; métricas coherentes tras entrenar; probabilidad creciente con la similitud; totales del Dashboard 6, 11 y 6.
  - *Contra un servidor HTTP local falso (10):* usa la API real y no los datos simulados; conserva el envoltorio aunque el estado sea 404; responde "Respuesta inesperada del servidor" tanto ante un cuerpo sin envoltorio como ante un 500 con `{ detail }` de FastAPI; `uploadFaces` envía multipart con `imagenes` dos veces; `recognize` envía `imagen` una vez y sin `imagenes`; `createPerson` y `predictProbability` envían el JSON esperado; `trainModel` hace `POST /api/modelos/entrenar`; con el servidor caído responde "No se pudo conectar con el servidor".
- **Lo que las pruebas no cubren:**
  1. La rama de **tiempo agotado** (60 s) no se ejecutó. Solo la validó TypeScript.
  2. Las pruebas corrieron en Node y **no en navegador**. En el navegador un fallo de red es `ERR_NETWORK`. El código trata como falta de conexión cualquier fallo sin respuesta, pero no lo probé en un navegador.
  3. La dirección por defecto `http://localhost:8000` no se probó.
  4. Falta comprobar que una compilación de producción no incluya los datos simulados. Se verifica en F10, porque todavía ningún archivo importa `api.ts`.
- Dentro del proyecto no quedó ningún archivo de prueba. Solo cambiaron los 5 archivos de la tabla y este documento.

**F7: componentes [PDF §1, §8 y §9, D37 a D43]**

| Archivo | Líneas | Qué hace |
|---|---|---|
| `components/CameraCapture.tsx` | 200 | Vista previa de cámara y botón "Capturar", carga de archivos siempre disponible, miniaturas con botón para quitar, contador "N de M" y selector si hay varias cámaras. Props: `maxImages` y `onChange(images: Blob[])` |
| `components/FaceResultCard.tsx` | 66 | Recibe un `RecognitionResult`: identidad candidata o "Sin candidato", insignia "Coincide / No coincide", barra de similitud, distancia, confianza (alta, media, baja) y probabilidad calibrada o "Sin calibrar" |
| `components/SimilarityBar.tsx` | 31 | Barra de 0 a 1 con marca en el umbral. Recorta la barra si el valor sale de 0 a 1. Expone `role="meter"` |
| `components/ProbabilityChart.tsx` | 71 | Recibe `HistoryItem[]`. Líneas de similitud y probabilidad calibrada por intento, con huecos cuando es `null`, y línea del umbral del intento más reciente. Estado vacío "Aún no hay intentos para graficar." |
| `utils/image.ts` | 48 | **Nuevo, fuera del §9.** Valida formato y tamaño, reduce a JPEG de máximo 1280 px con calidad 0.9 y pinta de blanco el fondo de los PNG transparentes |
| `utils/format.ts` | 18 | **Nuevo, fuera del §9.** Decimales de 2 cifras, porcentaje con espacio duro y fecha corta local (es-PE) |
| `index.css` | 16 | Colores del PDF y de estados como variables de tema (D40). La tipografía es la predeterminada de Tailwind, es decir, sans-serif del sistema (D41). No se agregó nada |

**Textos de interfaz aplicados (por confirmar):** "Capturar", "Subir imagen" y "Subir imágenes", "Frontal (predeterminada)", "Solicitando acceso a la cámara…", "No se pudo acceder a la cámara. Puedes subir una imagen desde tu equipo.", "No se pudo capturar la imagen. Inténtalo de nuevo.", "Formato no permitido. Usa JPEG o PNG.", "La imagen supera los 20 MB.", "No se pudo leer la imagen.", "La imagen procesada supera los 5 MB.", "Máximo N imágenes: se descartaron las sobrantes.", "Identidad candidata", "Coincide", "No coincide", "Sin candidato", "Sin calibrar" y "Umbral 0.75".

**Verificación de F7**
- **Estática:** `npm run build` (161 ms) y `npm run lint` (código 0). `tsc -b` validó tipos, íconos de `lucide-react` y las API de Recharts y `react-webcam`. `dist/` generado y eliminado.
- **Prueba en navegador real** (navegador integrado, con una página de prueba **fuera del proyecto**; el servidor se detuvo y el enlace a `node_modules` se quitó, y el `node_modules` del proyecto quedó intacto, 97 carpetas antes y después):
  - La página carga sin errores en consola. El fondo (`#F5F9FC`) y los títulos (`#0B5ED7`) salen con los colores del PDF.
  - **Escritorio y móvil (375 px):** los componentes se ven bien y no hay desbordamiento horizontal.
  - **Gráfico:** 2 líneas con los colores de las variables CSS, huecos donde la probabilidad es `null`, línea de umbral discontinua, estado vacío y tooltip "Probabilidad calibrada: 97 %" y "Similitud: 0.91".
  - **Cámara simulada** (mitad roja a la izquierda y mitad azul a la derecha): la vista previa está en espejo (`scale: -1 1`) y **la foto guardada no** (píxel izquierdo rojo, derecho azul). Pide `facingMode: "user"`. El selector lista 3 opciones y al elegir la trasera pide `deviceId: { exact }`. Con 3 fotos se deshabilitan "Capturar" y la carga. Quitar una fotografía rehabilita los botones.
  - **Carga de archivos:** un PNG de 4000×3000 con la mitad transparente salió como JPEG de 1280×960 (237 KB a 8 KB) con la parte transparente en blanco. Se muestran los mensajes de formato no permitido, archivo corrupto y más de 20 MB. Con 3 PNG de 100×80 y solo 2 lugares libres se procesan 2, se avisa de las sobrantes y no se agrandan. La etiqueta pasa de "Subir imagen" a "Subir imágenes" y `multiple` cambia según `maxImages`.
  - **Sin cámara** (el navegador integrado la bloquea): aparece "No se pudo acceder a la cámara…", "Capturar" queda deshabilitado y la carga de archivos sigue activa.
  - **Contraste** (WCAG): todos los pares de texto pasan 4.5:1. El mínimo son el ámbar sobre su fondo (4.51) y el verde sobre su fondo (4.57). **El cian `#00A6D6` da 2.83:1 y no pasa.** Ver duda 44.
- **Defecto encontrado por la prueba y corregido:** `react-webcam` captura por defecto al tamaño con que se muestra el video, no al de la cámara. La foto guardada salió de 718×538 con una cámara de 640×480, y en un celular habría salido de unos 326 px de ancho, lo que perjudica el reconocimiento. Se agregó `forceScreenshotSourceSize`. Repetida la prueba, la foto sale de 640×480 tanto con el video mostrado a 718 px como a 326 px.
- **D44 aplicado (cian):** `--color-accent` pasó de `#00A6D6` a `#0096C0` (3.43:1 sobre blanco y 3.24:1 sobre `surface`, por encima del 3:1 exigido a las líneas). Como el texto de la leyenda necesita 4.5:1 y `#0096C0` no lo alcanza, la leyenda usa ahora el color de texto normal (`#17324D`, 12.40:1) y solo el ícono conserva el color de la serie. Verificado: `tsc`, build y lint; el CSS compilado contiene `#0096c0` y ya no `#00a6d6`; en el navegador la línea sale `rgb(0, 150, 192)`, los íconos de la leyenda conservan el color de cada serie y el texto sale `rgb(23, 50, 77)`. Se comprobó con estilos calculados y no con una captura, porque el panel del navegador estaba oculto y la captura salió en blanco. Al ofrecerte la opción dije que "supera el mínimo de contraste". Eso valía para la línea pero no para el texto de la leyenda, y por eso añadí el cambio de la leyenda.
- **Retoques visuales tras ver el render:** líneas rectas (`linear`) en vez de suavizadas, porque una curva sugiere valores entre intentos que no existen; margen derecho del gráfico de 28 px para que no se corte la última fecha; y etiqueta del umbral abajo a la derecha para que no choque con las líneas.
- **Lo que las pruebas no cubren:**
  1. **La cámara real.** El navegador integrado la bloquea, así que solo se probó con un flujo simulado. La captura con tu webcam se prueba en F10 en tu navegador (funciona en `localhost`; en producción exige HTTPS).
  2. La **orientación EXIF** de fotos de celular no se probó. Se asume que `createImageBitmap` la aplica por defecto.
  3. La liberación de las miniaturas (`revokeObjectURL`) al desmontar el componente no se verificó.
  4. Solo se probó en un navegador basado en Chromium, no en Firefox ni Safari.
  5. Se probó con 8 a 11 intentos, no con cientos.
  6. No se probó con lectores de pantalla. Los atributos ARIA están puestos.
  7. Ninguna página usa aún los componentes (F8 y F9), así que la compilación de producción no cambió de tamaño.
- **Observaciones:** el formato de fecha de `Intl` para es-PE sale como "14/9, 08:10" (mes sin cero a la izquierda). Si el valor sale de 0 a 1, la barra se recorta pero el número mostrado es el real (por ejemplo 1.40).

**F8: páginas [PDF §8 y §9, D45 a D52]**

| Archivo | Líneas | Qué hace |
|---|---|---|
| `pages/Dashboard.tsx` | 31 | Tres tarjetas (personas, reconocimientos, coincidencias) y botón "Actualizar" |
| `pages/RegistroFacial.tsx` | 260 | Nombre, correo, `CameraCapture` de 1 a 5 fotos, consentimiento provisional, dos pasos (`createPerson` y `uploadFaces`), fallo parcial y confirmación |
| `pages/Reconocimiento.tsx` | 86 | `CameraCapture` de 1 imagen, "Reconocer", `FaceResultCard`, aviso del §15 y "Nueva consulta" |
| `pages/Probabilidades.tsx` | 99 | Indicadores de umbral, `ProbabilityChart` y métricas del modelo con matriz de confusión |
| `pages/Historial.tsx` | 107 | Tabla de intentos con filtros de resultado y de persona |
| `hooks/useApi.ts` | 46 | **Nuevo, fuera del §9.** Carga de datos con estados de carga, error y "reintentar" |
| `components/QueryState.tsx` | 35 | **Nuevo, fuera del §9.** "Cargando…" y error con "Reintentar" |
| `components/StatCard.tsx` | 12 | **Nuevo, fuera del §9.** Tarjeta de un indicador |

Las páginas no usan el router: la navegación es de F9. `CameraCapture`, `api.ts` y los datos simulados no se modificaron.

**Funcionamiento destacado**
- **Registro:** "Registrar" se habilita solo con nombre válido, correo válido, al menos 1 foto y la casilla marcada. Los errores de campo salen al salir del campo. Mientras guarda, todos los controles quedan bloqueados con un `fieldset` deshabilitado. Si `createPerson` falla, el formulario sigue editable con sus datos y fotos. Si falla la subida, el formulario se reemplaza por "La persona quedó registrada, pero no se pudieron subir las fotos: {error}" con "Reintentar subida" y "Abandonar y empezar de nuevo". Reintentar reutiliza a la persona ya creada, y solo termina en el resumen "Registro completado" cuando la subida funciona.
- **Consentimiento:** se envía `consentimiento_version: "v0-provisional"`, el nombre y el correo recortados. La fecha la fija el servidor. El texto marca en amarillo `[Responsable del tratamiento]`, `[plazo de conservación]` y `[contacto]`, y avisa que falta revisión legal. **No es asesoría legal.**
- **Probabilidades:** el umbral actual sale del intento más reciente. Las similitudes promedio se calculan en el navegador. Las métricas se muestran en porcentaje [Añadido]. Cualquier error de métricas aparece como "Aún no hay métricas del modelo: {mensaje}", sin comparar el texto con "Modelo no entrenado", porque el backend real podría escribirlo distinto (D32 lo escribía en minúscula).
- **Historial:** se ordena en el navegador de lo más nuevo a lo más viejo. Los filtros de resultado y de persona no distinguen mayúsculas.

**Textos de interfaz aplicados (por confirmar):** los de los títulos y botones ("Dashboard", "Actualizar", "Registro facial", "Registrar", "Registrando…", "Reintentar subida", "Abandonar y empezar de nuevo", "Registrar otra persona", "Reconocimiento", "Reconocer", "Reconociendo…", "Nueva consulta", "Probabilidades", "Historial"), "Cargando…", "Reintentar", "Subiendo fotos…", "Registro completado", "Persona registrada: {nombre}", "Imágenes guardadas: {n}", "Consentimiento informado", "He leído y acepto el tratamiento de mis imágenes faciales.", "Toma o sube de 1 a 5 fotos. Necesitas al menos 1.", "Escribe el nombre (mínimo 2 caracteres).", "El nombre no puede superar 100 caracteres.", "Escribe un correo válido.", "Este resultado es una ayuda para la decisión y no debe usarse como única base para decisiones importantes.", "Aún no hay intentos registrados.", "Ningún intento coincide con los filtros.", "Ocurrió un error inesperado." y las etiquetas de la matriz de confusión ("Predicho: coincide", "Real: no coincide"…).

**Verificación de F8**
- **Estática:** `npm run build` (152 ms) y `npm run lint` con código 0 y **sin advertencias**. `dist/` generado y eliminado.
- **Prueba en navegador real**, con una página de prueba **fuera del proyecto** (servidor de Vite con los datos simulados y, aparte, una API HTTP falsa que puede fallar a demanda). Al terminar se detuvieron los servidores y se quitó el enlace a `node_modules`, y el del proyecto quedó intacto (97 carpetas antes y después).
  - **Dashboard:** carga, "Cargando…" al actualizar con el botón deshabilitado, y los totales suben tras un nuevo reconocimiento (8 a 9 y 4 a 5).
  - **Historial:** 8 filas de lo más nuevo a lo más viejo; filtro de resultado (4 y 4); búsqueda "ANA" sin importar mayúsculas (2), combinada con "coincide" (1); mensaje sin resultados; contador "N de 8 intentos"; 2 filas "Sin candidato" y 3 "Sin calibrar".
  - **Probabilidades:** indicadores 0.75, 0.85 y 0.50, que cuadran con los datos; gráfico con 2 líneas; sin modelo, el aviso con "Reintentar"; tras entrenar, precisión 94 %, recall 88 %, F1 91 %, falsos positivos 6 %, falsos negativos 12 %, 100 muestras y la matriz 47, 3, 6 y 44.
  - **Reconocimiento:** con la cámara simulada, un acierto ("Carlos", "Coincide") y un rechazo ("Sin candidato", "No coincide", "Sin calibrar"); controles bloqueados mientras reconoce; "Nueva consulta" borra el resultado y reinicia la cámara; quitar la imagen borra el resultado.
  - **Registro:** validación con `aria-invalid` y borde rojo; nombre de 101 caracteres, de solo espacios y correo sin punto son rechazados; el flujo completo guarda el nombre recortado, la versión `v0-provisional` y 2 imágenes; tras "Registrar otra persona" el formulario queda vacío y la cámara arranca de nuevo.
  - **Fallo parcial** (contra la API falsa): si `createPerson` falla, 0 altas y el formulario conserva todo. Si la subida falla y se reintenta, **la persona se crea una sola vez** (1 alta) con 2 intentos de subida, el reintento envía 1 imagen en el campo `imagenes`. La línea de tiempo del registro exitoso es formulario, "Subiendo fotos…" y "Registro completado", **sin mostrar el aviso de fallo**. Tras dos fallos, "Abandonar y empezar de nuevo" limpia todo, con 1 alta y 2 intentos de subida.
  - **Errores de carga** (respuesta inesperada de la API): Dashboard, Probabilidades (dos errores independientes, el segundo con el prefijo de métricas) e Historial (sin filtros ni tabla) muestran el mensaje con "Reintentar".
  - **Móvil (375 px):** ninguna de las 5 páginas desborda. La tabla del Historial (681 px) se desplaza dentro de su contenedor de 325 px; el gráfico mide 327 px; el texto legal se desplaza en su recuadro.
- **Contraste:** los textos de los colores nuevos pasan 4.5:1 (el aviso provisional sobre `tint` justo en 4.50, las marcas 4.51 y el mensaje de éxito 4.57). **El borde de los campos, `#D4E1EB`, da 1.33:1 sobre blanco y no cumple el 3:1** para reconocer el contorno de un campo. **Resuelto con D53:** los campos usan ahora `#5B6770`. Se aplicó en `RegistroFacial.tsx`, `Historial.tsx` y el selector de cámara de `CameraCapture.tsx`, y se verificó con `tsc`, build y lint y en el navegador con estilos calculados: los campos salen `rgb(91, 103, 112)`, el borde de error sigue en `rgb(185, 28, 28)` y el de la tabla se mantiene suave en `rgb(212, 225, 235)`.

**Hallazgos durante F8**
- **Aviso de fallo al subir por primera vez (defecto propio, corregido antes de probar):** al releer el flujo vi que, con la persona ya creada y la subida en curso, se habría mostrado un instante "no se pudieron subir las fotos". Se cambió para mostrar "Subiendo fotos…" y el aviso solo si falla. La línea de tiempo lo confirmó.
- **Advertencia de lint en `useApi`:** llamaba a `setState` dentro de un efecto, lo que provoca renderizados en cascada. Se reestructuró para derivar el estado de "cargando" sin ese `setState`.
- **Artefactos de la prueba, no defectos de la aplicación:**
  - el navegador integrado deja el panel oculto con frecuencia, y con la página oculta no reproduce video ni animaciones. Por eso dos veces "No se pudo capturar la imagen" salió correctamente, y las pruebas largas se hicieron por partes o con carga de archivos;
  - mi cámara simulada devolvía siempre el mismo flujo, que `react-webcam` detiene al desmontar; una cámara real entrega uno nuevo en cada llamada;
  - `blur()` no dispara eventos sin foco de ventana, así que la validación se probó con `focusout`.

**Lo que las pruebas no cubren:**
1. **La cámara real.** Sigue pendiente para F10 en tu navegador.
2. La API falsa devuelve datos mínimos. No se probó el backend real, que aún no existe.
3. Solo se probó en un navegador basado en Chromium, no en Firefox ni Safari.
4. No se probó con lectores de pantalla ni solo con teclado.
5. Las páginas no están enlazadas entre sí ni con `App.tsx`. Eso es F9, así que la compilación de producción sigue sin incluirlas.
6. No se probó el caso de la API caída desde las páginas (sí desde `api.ts` en F6) ni una lista de cientos de intentos.
7. El texto de consentimiento es provisional y no está revisado legalmente.

**F9: navegación y diseño general [PDF §9, D54 a D60]**

| Archivo | Cambio |
|---|---|
| `src/App.tsx` | Reemplazado: de 116 líneas de ejemplo a 147 de aplicación. Diseño, menú, rutas con carga bajo demanda, título por página y página 404 |
| `src/main.tsx` | Envuelve la aplicación en `BrowserRouter` (12 líneas) |
| `index.html` | `lang="es"`, título "Reconocimiento facial" y favicon |
| `public/favicon.svg` | Ícono `ScanFace` de `lucide` en blanco sobre `#0B5ED7` (586 bytes), en lugar del logo de Vite (9522 bytes). Lleva el aviso de la licencia ISC dentro del archivo |

**Funcionamiento**
- **Rutas:** `/` Dashboard, `/registro`, `/reconocimiento`, `/probabilidades`, `/historial` y `*` que muestra "Página no encontrada" con el enlace "Ir al Dashboard". La 404 está dentro de `App.tsx`, para no salir del árbol del §9.
- **Menú:** barra lateral fija desde 768 px. En móvil, cabecera fija con el nombre y un botón que abre la lista (`aria-expanded`, `aria-controls` y etiqueta "Abrir menú" o "Cerrar menú"). El menú se cierra con Escape, al elegir una página, al pulsar la página actual y al retroceder en el navegador: su estado está ligado a la ruta en que se abrió, sin efectos. El enlace activo lleva `aria-current="page"`.
- **Título de pestaña:** "{página} · Reconocimiento facial". Las direcciones con barra final, como `/historial/`, se reconocen igual.
- **Accesibilidad:** enlace "Saltar al contenido" como primer elemento tabulable, que lleva el foco a `<main>`.
- **Carga bajo demanda:** cada página es un paquete aparte y `Suspense` muestra "Cargando…".

**Textos de interfaz aplicados (por confirmar):** "Saltar al contenido", "Abrir menú", "Cerrar menú", "Página no encontrada", "La dirección que abriste no existe." e "Ir al Dashboard". Las etiquetas del menú son los nombres de los módulos del §8.

**Verificación de F9**
- **Estática:** `npm run build` (2531 módulos, 1.57 s) y `npm run lint` con código 0 y sin advertencias. `dist/` generado y eliminado.
- **Tamaño de los paquetes** (salida del build; son tamaños comprimidos de archivo, no una medición por red):

| Paquete | Sin comprimir | Comprimido |
|---|---|---|
| Principal (React, router, íconos, `App`) | 267.55 kB | 85.56 kB |
| `Probabilidades` (incluye **Recharts**) | 374.45 kB | 107.92 kB |
| `api` (Axios y cliente de la API) | 51.37 kB | 19.29 kB |
| `CameraCapture` | 13.23 kB | 5.00 kB |
| `RegistroFacial` | 6.57 kB | 2.34 kB |
| `Reconocimiento` | 4.86 kB | 1.80 kB |
| `Historial` | 3.86 kB | 1.27 kB |
| `Dashboard` | 1.05 kB | 0.54 kB |
| CSS | 18.58 kB | 4.35 kB |

  Toda la compilación pesa **224.6 kB comprimidos**. La primera visita, al Dashboard, descarga unos **111 kB comprimidos**. Sin carga bajo demanda se descargarían los 225 kB desde el inicio: se ahorra cerca de la mitad.
- **Los datos simulados no están en la compilación de producción.** Se buscaron en los paquetes los textos "example.com", "ana.torres", "Modelo no entrenado" y "Persona no encontrada" del simulador y no aparecen; solo están los textos reales de `api.ts` y del registro. Esto cierra la comprobación que quedó pendiente en F6.
- **Compilación de producción en el navegador** (`vite preview`): título dinámico, `lang="es"`, favicon, barra lateral y enlace activo; el paquete de Probabilidades **no** se descarga al inicio y sí al visitarla; las 5 rutas muestran su URL, título, encabezado y enlace activo; la 404 con su título y sin enlace activo; la barra final; adelante y atrás. Sin backend ni datos simulados, el Dashboard muestra "No se pudo conectar con el servidor", como debe.
- **Móvil (375 px):** cabecera fija, barra lateral oculta, menú con todos los casos de arriba, y sin desbordamiento horizontal.
- **Aplicación real en desarrollo con datos simulados,** de punta a punta con clics en el menú: registro de una persona (Dashboard pasa de 5 a 6 personas), reconocimiento ("Carlos", "Coincide"), Historial con 9 intentos y el nuevo primero, Probabilidades con 0.75, 0.85 y 0.50 y "Modelo no entrenado", y Dashboard final con 6 personas, 9 reconocimientos y 5 coincidencias. **Consola sin errores.**
- **Contraste:** todos los textos de la navegación pasan 4.5:1 (el enlace activo, el mínimo, en 5.23:1).
- **Lo que las pruebas no cubren:**
  1. **Ninguna captura de pantalla.** Fallaron por tiempo agotado porque la ventana de Claude quedó detrás de otra. F9 se verificó por DOM y estilos calculados, no a ojo.
  2. El **aspecto visible del enlace "Saltar al contenido"** al recibir foco: la regla de CSS existe, pero el navegador integrado no da foco de ventana y no se pudo ver. Solo se comprobó que es el primer tabulable y que lleva el foco a `<main>`.
  3. Los anchos intermedios (entre 375 y 1024 px), incluido el corte de 768 px de la barra lateral.
  4. `BrowserRouter` **en un hosting real**: `vite preview` ya devuelve `index.html` en toda ruta. Con el hosting sin elegir, la regla necesaria queda para la Fase 5.
  5. La cámara real, Firefox, Safari, el teclado real (Tab) y lectores de pantalla.
- **Archivos de plantilla sin uso:** `App.css`, `hero.png`, `react.svg`, `vite.svg` e `icons.svg` ya no los referencia nadie en el proyecto. `icons.svg` (5 KB) todavía se copiaba a `dist/`. Se borraron después, tras tu aprobación (D61, más abajo).

**F10: verificación final [D62 a D70]**

**Estado:** casi completo. Prettier ya está aplicado (duda 51). Falta solo tu prueba de la cámara real (duda 52).

**Dependencias de desarrollo instaladas.** Se comprobó antes que fueran compatibles con Vite 8, React 19 y Node 24. No viajan a producción. `npm audit`: **0 vulnerabilidades**, antes y después.

| Paquete | Versión | Para qué |
|---|---|---|
| `vitest` | 5.0.1 | Ejecutar las pruebas |
| `@testing-library/react` | 16.3.3 | Probar componentes y páginas |
| `@testing-library/dom` | 10.4.2 | Dependencia pareja obligatoria de la anterior. **No estaba en la lista aprobada** |
| `jsdom` | 30.1.0 | Simula el navegador en las pruebas |
| `prettier` | 3.9.8 | Formateo |

**Configuración:** `vite.config.ts` (bloque de pruebas con jsdom), `src/setupTests.ts`, los scripts `test`, `test:watch`, `format` y `format:check`, `.prettierrc.json` (sin punto y coma, comillas simples, comas finales y 100 caracteres), `.prettierignore` y `tsconfig.test.json` (D70).

**Pruebas: 14 archivos y 100 pruebas, 1267 líneas**, junto a cada archivo (D68).

| Área | Archivos y pruebas |
|---|---|
| Lógica | `format` (3), datos simulados (9), cliente de la API contra un servidor HTTP local (10), `useApi` (5), `image` (3) |
| Componentes | `SimilarityBar` (3), `FaceResultCard` (3), `CameraCapture` (9) |
| Páginas | `Dashboard` (3), `Historial` (8), `Probabilidades` (6), `Reconocimiento` (7), `RegistroFacial` (16, con validación, consentimiento y **fallo parcial sin duplicar la persona**) |
| Aplicación | `App` (15): rutas, títulos, 404, enlace activo, menú móvil y enlace "Saltar al contenido" |

**Prueba de mutación.** Para comprobar que las pruebas pueden fallar, se rompió a propósito el código real en 7 puntos y se restauró cada archivo (comprobado por hash idéntico). **Se detectaron las 7:** el registro que olvida a la persona creada, el Historial ordenado al revés, el campo `imagen` en vez de `imagenes`, la barra final de la URL, el recorte de `SimilarityBar`, el guarda de `useApi` y la alternancia del reconocimiento simulado. En la primera ronda se detectaron 6: la séptima delató una prueba mía **sin valor** ("ignora el resultado tras desmontar", que no podía fallar porque nada era observable) y se reemplazó por una observable, la respuesta lenta de un intento anterior que llega tras un "Reintentar".

**Auditoría de accesibilidad con `axe-core` 4.13.0**, instalado fuera del proyecto. Reglas WCAG 2.0, 2.1 y 2.2 de nivel A y AA más las buenas prácticas. Vistas auditadas: Dashboard, Registro (sin errores y con un error de validación), Reconocimiento, Probabilidades, Historial y 404, en escritorio (1024 px) y en móvil (375 px, con el menú cerrado y abierto). **Resultado final: 0 infracciones.** Encontró dos defectos reales míos, ya corregidos:
- `aria-describedby="nombre-error"` (y el del correo) apuntaba siempre a un elemento que solo existe cuando hay un error. Ahora se declara solo mientras el mensaje está en pantalla. Verificado con axe y con una prueba.
- **`scrollable-region-focusable` (grave), solo en móvil:** la tabla del Historial se desplaza horizontalmente pero no se podía enfocar con el teclado. El contenedor pasó a ser una región con nombre y `tabIndex`, igual que la matriz de confusión de Probabilidades. Verificado: se desplaza, recibe el foco y axe ya no marca nada.

axe deja "a revisar a mano" 16 elementos de contraste en Probabilidades (12 en móvil): axe no puede calcular el fondo de texto que contiene un ícono o es texto SVG del gráfico. Esos colores se calcularon a mano en F7 (leyenda `#17324D` sobre `surface`, 12.40:1; ejes `#5B6770`, 5.48:1).

**Otros hallazgos durante F10**
- **`npm run build` fallaba** en cuanto existió `api.test.ts`, porque `tsc -b` revisaba las pruebas con los tipos de la aplicación (solo `vite/client`) y esta usa `node:net`, `Buffer` y `http`. Sin correr el `build` esto le habría roto la compilación a todo el equipo. Se resolvió con un proyecto de TypeScript aparte para las pruebas (D70). Comprobado: ese proyecto revisa los 15 archivos de prueba y el de la aplicación no incluye ninguno.
- El lint avisó de una dependencia faltante en el doble de `react-webcam` de una prueba. Corregido con un guarda de ejecución única.
- Dos pruebas mías fallaron por leer mal el navegador simulado: dentro de un `<fieldset disabled>` los controles quedan bloqueados (`:disabled`), pero su propiedad `.disabled` sigue en `false`. Se corrigieron para usar `:disabled`. Es lo que aplica el navegador de verdad. Además, Testing Library trata el espacio duro como un espacio normal al buscar texto.
- El código de pruebas **no entra en la compilación de producción** (se buscó en los paquetes) y su tamaño no cambia (222.4 kB comprimidos, antes 222.3).

**Git (D65).** `git init -b main` en la raíz, con `.gitignore` propio. **Sin ningún commit** ni subida. Estado: solo `.gitignore`, `docs/` y `frontend/` aparecen como pendientes. Con `git check-ignore` se comprobó que se ignoran `Proyecto_machinelearning-main/`, el `package-lock.json` vacío de la raíz, `node_modules`, `dist`, los `.local` y `backend/.env`, y que se versionan `frontend/.env.development`, `frontend/.env.example` y `frontend/package-lock.json`. Dos detalles no consultados: la rama se llama `main` porque no tenías una por defecto configurada, y el `.gitignore` incluye además entradas de Python y de `.env` para el backend futuro **[Añadido]**.

**`docs/PRUEBA_MANUAL.md`.** Lista de 26 pasos en 6 bloques (permiso y vista previa, captura, registro, reconocimiento, fallos de cámara y móvil simulado), con tabla de resultados y aviso de que el reconocimiento es simulado.

**Comprobaciones finales:** `npm run build` (966 ms) sin errores, `npm run lint` sin avisos, `npm test` con 100 de 100, `npm audit` con 0 vulnerabilidades. `npm run format:check` **falló a propósito** hasta que aprobaste Prettier, que ya está aplicado (ver más abajo). Cambiaba 18 archivos del frontend (442 líneas): `mockData.ts` (96), `Probabilidades.test.tsx` (61), `Historial.test.tsx` (55), `Historial.tsx` (39), `Probabilidades.tsx` (29), `RegistroFacial.tsx` (29) y otros 12 de menos de 21 líneas cada uno. Los archivos de `docs/` quedan fuera de su alcance.

**Prettier aplicado (D63).** `npm run format` reformateó **exactamente los 18 archivos previstos**, comprobado por fecha de modificación: ni uno más ni uno menos, y el resto quedó sin cambios. Después: `format:check` conforme ("All matched files use Prettier code style!"), `npm run build` (1.21 s) sin errores, lint sin avisos, **100 de 100 pruebas**, `npm audit` con 0 vulnerabilidades, y Git sigue sin commits.

**Hallazgo al aplicarlo (D71).** Una búsqueda de ` ` dio 0 resultados, porque al escribir esos archivos mis herramientas habían convertido el escape en el carácter invisible literal: 11 apariciones en 5 archivos (`format.ts`, `format.test.ts`, `FaceResultCard.test.tsx`, `Historial.test.tsx` y `Probabilidades.test.tsx`). No afectaba al comportamiento, pero un espacio duro invisible en el código puede cambiarse por uno normal sin que nadie lo note. Se restauró como escape visible ` ` con un script, y se repitió toda la verificación.

**Lo que F10 no cubre:**
1. La cámara real (duda 52, pendiente de ti).
2. axe detecta solo una parte de los problemas de accesibilidad. No sustituye una prueba con lector de pantalla ni solo con teclado, que no se hicieron. Tampoco se auditaron con axe los estados con resultado de reconocimiento, con el registro completado o con fallo parcial, ni la matriz de confusión con un modelo entrenado.
3. Las pruebas con jsdom no ejecutan la conversión real de imágenes ni la cámara: eso solo se verificó en el navegador con una cámara simulada (F7).
4. La rama de tiempo agotado (60 s) del cliente de la API sigue sin ejecutarse.
5. Firefox, Safari y el celular real quedan fuera (D67).

**Desviaciones y correcciones**
- Se usó `--prefix` para no cambiar de carpeta. Equivale a ejecutar los comandos dentro de `frontend/`.
- Se sumó `react-router-dom` a las 4 librerías del §12 (D5).
- Corrección: antes se dijo que la plantilla traía ESLint y que TypeScript sería 7.0.2. Lo correcto es oxlint y 6.0.3.

- F3 sigue el §4 y §16 del PDF, no el §12 (que no incluye Tailwind). La instalación sigue la documentación oficial de Tailwind v4.

- F4: `api.ts` y `facial.ts` llevan `export {}` y no una función o tipo con nombre, como sí tienen los otros nueve. Cualquier nombre sería inventar el contrato de datos, que se define en F5 y F6.
- F4: durante la verificación, mi primer script fue bloqueado por el sistema (confundió un texto del script con una ruta protegida) y no se ejecutó. El segundo falló por una ruta mal escrita de `tsc`. Ambos fueron errores del script de verificación, sin efecto en el proyecto. Se reformularon y se repitieron.

- F5: los nombres de los tipos van en inglés (`Person`, `RecognitionResult`…), aunque el borrador aprobado los mostraba con etiquetas en español (Persona…). Es la aplicación de D6: código interno en inglés y campos del JSON en español, como el PDF.
- F5: el proyecto tiene `verbatimModuleSyntax` activo, así que los archivos que usen estos tipos deberán importarlos con `import type` (afecta a F6, F7 y F8).

- F6: `ApiResponse<T>` se definió en F5 con `success: boolean` y en F6 pasó a una unión de éxito y error (D29). Es un cambio a un archivo de F5, consecuencia directa de la decisión sobre el formato de errores.
- F6: `mockData.ts` está fuera del árbol del §9, como se aprobó (D36). Contiene datos y también funciones de respuesta simulada.
- F6: solo `*.local` está ignorado por Git, así que `.env.development` y `.env.example` **se versionan**. No contienen secretos. Según la convención de Vite, para probar el backend real sin editar el archivo versionado se puede crear `.env.development.local` con `VITE_USE_MOCKS=false`. No lo he probado aquí.

- F7: `utils/image.ts` y `utils/format.ts` están fuera del árbol del §9, como se aprobó (D43).
- F7: el límite de 5 MB (D37) se aplica a la imagen ya procesada y el de 20 MB al archivo original, según se aclaró. Se verificó el de 20 MB y no se probó el de 5 MB, porque una imagen de 1280 px pesa muy por debajo.
- F7: por defecto, Recharts pinta el texto de la leyenda con el color de cada serie. Se cambió al color de texto normal (D44).
- F7: `-scale-x-100` de Tailwind v4 usa la propiedad CSS `scale` y no `transform`. Cualquier comprobación del espejo debe leer `scale`.

- F8: `hooks/useApi.ts`, `components/QueryState.tsx` y `components/StatCard.tsx` están fuera del árbol del §9, como se aprobó (D48).
- F8: para bloquear la cámara mientras se guarda o se reconoce se usa un `fieldset` deshabilitado que envuelve a `CameraCapture`, sin tocar ese componente.
- F8: cada página define sus propias clases de botones y campos, porque un componente `Button` compartido no estaba en la propuesta aprobada. Hay pequeñas repeticiones de estilo.
- F8: la nota del §8 sobre "auditoría" en el Historial no se implementa: hoy los intentos no traen quién los hizo. Depende de usuarios y roles (Fase 5).

- F9: la limpieza de la plantilla (D18) no se ejecutó al principio: el usuario respondió con una pregunta sobre `App.css` en vez de marcar opciones. Se le contestó que `App.css` no está en el árbol del §9, y se procedió con el código de F9, que no depende de esos archivos. Después marcó las dos opciones.
- F9, **limpieza ejecutada (D61):** se comprobó por segunda vez que no hay referencias, se borraron por ruta explícita los 5 archivos (`App.css` de 0 bytes, `hero.png` de 13057, `react.svg` de 4126, `vite.svg` de 8709 e `icons.svg` de 5031, 30923 bytes en total) y la carpeta `assets`, que quedó vacía. El README de Vite se reemplazó por uno del proyecto que solo afirma lo verificado. Después, `npm run build` (1.02 s) y `npm run lint` con código 0. La compilación bajó de 224.6 a **222.3 kB comprimidos** y `dist/` ya solo contiene `index.html`, `favicon.svg` y los paquetes. `dist/` se eliminó.
- F9: en una pregunta anterior dije que esos archivos sumaban 26 KB. El dato correcto es 30.9 KB.

- F10: `.gitignore` con entradas para el backend, rama `main` y `@testing-library/dom` como dependencia extra no anunciada: ver arriba.
- F10: las cifras de Prettier del documento de propuesta (18 archivos, 442 líneas) son de la vista previa. Al contarlas de nuevo con otro directorio de trabajo salieron 20 porque incluyeron `docs/`, que Prettier no formatea desde `frontend/`.

**Dudas abiertas para el siguiente paso:** duda 52 (prueba de cámara, pendiente del usuario) y dudas 47 y 48 (backend, 1B).
