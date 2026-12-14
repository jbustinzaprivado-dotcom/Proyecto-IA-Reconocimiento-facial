### Informe Fase 4: Machine Learning (2026-09-20)

**Estado:** hitos **F4-A (backend), F4-B (frontend) y F4-C (verificación e informe) completados**. Decisiones D127 a D137. Se consultaron 8 dudas en 2 rondas (75 a 82) y se aprobó la propuesta; las 8 respuestas fueron las recomendadas. **No hay un modelo entrenado con datos reales:** la fase entrega el proceso completo y verificado; el modelo lo entrena el equipo cuando reúna los intentos evaluados.

**Qué hace ahora el sistema**
1. El Modo evaluación alimenta una tabla `ml_training_records` [PDF §11] (sin nombres) con ejemplos de «el candidato era o no la persona correcta» (D128).
2. Una página nueva, **Entrenamiento ML** [PDF §8], dice cuántos ejemplos hay y cuántos faltan, y entrena y compara los tres algoritmos del PDF (D130), con calibración sigmoide (D131) y una comprobación que deja fuera personas completas (D132).
3. Con un modelo entrenado, **cada reconocimiento** muestra y guarda `probabilidad_calibrada`. Solo informa: «coincide» lo sigue decidiendo la similitud contra el umbral (D133).
4. Entrenar viene **apagado** (`ML_TRAINING_ENABLED=false`): sin login, cualquiera con acceso a la API podría reentrenar el modelo (D134).

**Qué se creó o cambió**

| Ruta | Contenido |
|---|---|
| `backend/app/services/ml_scores.py`, `ml_dataset_service.py`, `ml_model_service.py` | Calidad e iluminación de 0 a 1; los ejemplos y lo que falta; entrenar, comprobar, guardar y predecir |
| `backend/app/services/probability_service.py`, `recognition_service.py`, `app/api/routes/probabilities.py`, `recognition.py` | Endpoints de ML (`estado` nuevo; `entrenar`, `metricas` y `prediccion` ya no son «sin modelo») y la probabilidad en cada reconocimiento |
| `backend/app/models/ml_model.py` y migración `803f3c0384e4` | Tabla `ml_training_records` |
| `backend/app/schemas/probability_schema.py`, `core/constants.py`, `core/config.py`, `.env.example` | Esquemas, mínimos y fórmulas, e `ML_TRAINING_ENABLED` |
| `backend/requirements.txt` | 6 paquetes de producción más: `scikit-learn` 1.9.1, `scipy` 1.18.1, `joblib` 1.6.0, `threadpoolctl` 3.7.0, `cloudpickle` 3.1.2 y `narwhals` 2.26.0 (34 en total) |
| `frontend/src/pages/EntrenamientoML.tsx` y `components/` `ModelResults`, `AlgorithmComparison` | La página nueva |
| `frontend/src/App.tsx`, `types/facial.ts`, `services/api.ts`, `mockData.ts`, `mockMl.ts`, `utils/ml.ts`, `pages/Probabilidades.tsx` | Ruta y menú, tipos, cliente, datos simulados y el bloque de ML |
| `docs/`, README, `PRUEBA_MANUAL.md` (sección I) | Decisiones, contrato, informe y prueba manual |

**Verificación**
- **Backend: 570 pruebas** (461 antes), `ruff` sin avisos y `alembic check` limpio. Las pruebas usan **datos inventados**: prueban que el proceso hace lo que dice, no que reconozca bien.
- **Frontend: 297 pruebas** (232 antes), `tsc`, `oxlint`, Prettier y `npm run build` correctos.
- **Prueba de mutación del backend: 66 mutaciones** (calidad e iluminación, ejemplos, mínimos, validación por persona, calibración, selección, guardado y carga, candado, endpoints, migración), **las 66 detectadas**. No fue a la primera: sobrevivieron 2 (el número de partes de la comprobación, que ninguna prueba miraba, y un filtro redundante que quité porque `COUNT(DISTINCT)` ya ignora lo vacío) y una no se aplicó por el formato.
- **Prueba de mutación del frontend: 45 mutaciones (los datos simulados y sus mensajes, la página, sus resultados, el bloque de ML de Probabilidades, la ruta, el menú y el cliente), **las 45 detectadas**. Tampoco a la primera: sobrevivieron 3 (dos huecos de las pruebas sobre los desconocidos y una `key` de React redundante, que quité porque recargar el estado ya vuelve a montar los resultados).**
- **Backend real con InsightFace y fotos de prueba** (base y carpeta de modelos temporales, en el puerto 8001; 3 personas registradas y unos 70 intentos evaluados): la página lee los datos reales, muestra «deshabilitado» mientras el interruptor está apagado, entrena en unos 4 segundos al encenderlo y muestra los resultados. Con datos coherentes (aciertos y desconocidos) el modelo elegido fue la Regresión Logística con log-loss 0.09 y matriz `[[27, 0], [0, 42]]`, y un reconocimiento real dio «Probabilidad calibrada 90 %» para una coincidencia y 8 % para un desconocido. **Esas cifras son de fotos muy distintas entre sí y no dicen nada sobre personas reales.**
- **Navegador integrado:** con datos simulados, el flujo completo (evaluar 24 intentos, actualizar, entrenar, resultados). **axe-core:** sin violaciones en Entrenamiento ML (escritorio con datos simulados y móvil con datos reales) ni en el bloque de ML de Probabilidades. Con 375 px no desborda: la tabla comparativa se desplaza dentro de su región.

**Hallazgos durante la Fase 4**
1. **Mi primer guion de datos era contradictorio** (D84): generé «negativos» pidiendo «se espera a Ana» y mostrando la cara de Beto. El sistema identificó bien a Beto con similitud altísima, pero el intento cuenta como incorrecto por lo que dijo el operador. Con esos datos el modelo dio log-loss 0.56 (casi azar) y probabilidades tímidas (0.58 para una coincidencia de 0.95): es la respuesta honesta a datos que se contradicen. Con datos coherentes dio 0.09. La prueba manual advierte de esto.
2. **Una mutación dejó un modelo en la carpeta real `backend/models/ml`** («se entrena aunque esté apagado»), y ese modelo habría contaminado las pruebas siguientes. Lo borré, hice que el fixture `client` use siempre una carpeta temporal y agregué una comprobación que falla si una prueba escribe en la carpeta real.
3. **Al verificar con el backend real descubrí que en el puerto 8000 corre tu propio servidor** (arrancado a las 15:45 con el comando del README y con tu `dev.db`, que tiene tus dos personas y tus intentos de esta tarde). **No lo toqué ni escribí nada en tu base**: mi primer script solo llegó a hacer una lectura, y comprobé tu `dev.db` en modo solo lectura. Pasé mi verificación al puerto 8001 con base propia. Antes de eso, un modelo de prueba se guardó en la carpeta de modelos que compartimos (duda 83): lo borré de inmediato y reinicié con una carpeta propia. Puede que sea la misma clase de causa que el proceso que no pude identificar en la Fase 3; no lo puedo confirmar.
4. **Tu servidor sigue con el código anterior**: no recarga solo. Hasta que lo reinicies, no tiene nada de lo de la Fase 4.
5. **El modelo depende de la carpeta y no de la base** (duda 83), lo que solo importa mientras se usen varias bases con la misma carpeta.
6. **Singular y plural** en los mensajes de lo que falta («Falta 1 intento», «Faltan 3 personas»): lo vi al leerlos y lo corregí.
7. **En el frontend:** «Ejemplos» y «Muestras» mostraban el mismo número y quité una; y agregué el botón «Actualizar» [Añadido] al ver que los conteos no se refrescaban.
8. **`GET /api/modelos/estado` escribe**: convierte los intentos pendientes en ejemplos. Es idempotente, pero un `GET` con efecto merece anotarse.

**Lo que la Fase 4 no cubre (todavía)**
1. **No hay un modelo entrenado con datos reales.** La probabilidad dirá «Sin calibrar» hasta que el equipo reúna al menos 50 intentos evaluados (15 de cada tipo, 3 personas distintas). Y con unas pocas decenas de intentos el resultado es orientativo.
2. **La comprobación con tan pocas personas es gruesa** (con 3 personas son 3 partes) y los desconocidos, que no tienen identidad, la hacen algo optimista (D132).
3. **Las cifras y las fórmulas son mías** y no se validaron (duda 87).
4. **Las etiquetas son la palabra del operador** (dudas 74 y 84).
5. **La probabilidad vale para este entorno**: esta cámara, estas personas y estas condiciones. Se muestra también en los rechazos.
6. **Sin historial de versiones**, sin forma de desactivar un modelo malo salvo borrar sus archivos, y sin protección contra quien pueda escribir en la carpeta de modelos (duda 86).
7. **Entrenar es síncrono:** con 500 ejemplos tardó unos 6 segundos, pero no se midió con miles y el frontend espera 60 segundos por petición. El candado vale para un solo proceso.
8. **Tamaño:** `scikit-learn`, `scipy` y `joblib` ocupan unos 163 MB instalados en Windows, que pesarán al elegir hosting (Fase 5).
9. **No hay carga de CSV ni datos sintéticos** (no se eligieron); y no se tomaron capturas de pantalla: todo se comprobó leyendo el DOM.
10. **Sin retención ni borrado de ejemplos** (duda 85). **Sin Fase 5:** ni login, ni roles, ni despliegue.

**Cosas que debes hacer tú**
1. **Reinicia tu API** para que cargue la Fase 4, y **antes** ejecuta `venv/Scripts/alembic.exe upgrade head` dentro de `backend/` (hay una migración nueva, `803f3c0384e4`). Tu `venv` ya tiene `scikit-learn` instalado.
2. Para entrenar, pon `ML_TRAINING_ENABLED=true` en `backend/.env` y reinicia; vuélvelo a poner en `false` al terminar.
3. La prueba manual, ahora con la sección I (`docs/PRUEBA_MANUAL.md`).
4. Decidir las dudas 61, 71 y 72 (código cerrado del frontend o el contrato de `GET /api/personas`).

#### Archivos agregados sobre la estructura del PDF (cierra lo pendiente de D126)

Los 28 archivos y carpetas del árbol del Anexo existen con su nombre y ubicación. **Ninguno se reemplazó ni se renombró**; el PDF trae además dos estructuras que no coinciden (§9 y Anexo) y se siguió la del Anexo (D72). Lo agregado:

| Ruta | Por qué |
|---|---|
| `app/core/errors.py`, `constants.py` | Errores en español con su código HTTP; reglas fijas en un solo sitio |
| `app/database/types.py` | Guardar vectores y fechas igual en SQLite y en Postgres (D74) |
| `app/api/deps.py` | Dependencias compartidas de las rutas: base de datos, motor facial, calidad |
| `app/api/routes/dashboard.py` | Totales del Dashboard (D9) |
| `app/api/routes/analysis.py`, `reports.py` | Análisis del umbral y CSV (Fase 3, D115 y D120) |
| `app/schemas/common_schema.py`, `probability_schema.py`, `analysis_schema.py` | Envoltorio `{success, resultado}`, y los esquemas de las rutas que el Anexo no lista |
| `app/services/persona_service.py`, `recognition_service.py` | Sacar la lógica de las rutas (D91) |
| `app/services/quality_service.py`, `face_engines/` | Calidad del rostro y los motores InsightFace, SFace y simulado (Fase 2, D100 y D105) |
| `app/services/analysis_service.py`, `report_service.py` | Análisis y CSV (Fase 3) |
| `app/services/ml_scores.py`, `ml_dataset_service.py`, `ml_model_service.py`, `app/models/ml_model.py` | Modelo de probabilidad (Fase 4). La tabla `ml_training_records` sí está en el PDF §11 |
| `app/scripts/download_models.py` | Descarga explícita y verificada de los pesos (D102) |
| `alembic/`, `alembic.ini` | Migraciones versionadas (D76) |
| `pyproject.toml`, `requirements-dev.txt`, `requirements-insightface.txt`, `.env.example` | Herramientas, separación de dependencias (D97 y D101) y variables documentadas |
| `tests/` (más de 30 archivos; el PDF solo trae `test_health.py`) | Pruebas automáticas, **aprobadas por el equipo (D126)** |

**Tablas del PDF §11:** `personas`, `face_embeddings`, `recognition_logs` y `ml_training_records` existen. `personas` y `recognition_logs` tienen columnas agregadas (consentimiento, modelo, medidas del rostro y etiqueta).

#### Cierre de la Fase 4 (D137)

| | Estado |
|---|---|
| **Real** | Tabla de ejemplos, entrenamiento y comparación de tres algoritmos con calibración y comprobación por persona, guardado con hash y versión, probabilidad calibrada en cada reconocimiento, interruptor de entrenamiento, página Entrenamiento ML y datos simulados con las mismas reglas |
| **Provisional** | Cifras (50, 15, 3, corte de 0.5, 5 partes), fórmulas de calidad e iluminación, umbrales y calidad de la Fase 2 (D112) |
| **Sin cubrir** | Un modelo entrenado con datos reales, carga de CSV, versiones y borrado del modelo, retención de ejemplos, volumen, capturas de pantalla, cámara real con el modelo, login, roles y despliegue (Fase 5) |

**Riesgo:** una probabilidad calibrada con pocos ejemplos, o con etiquetas que se contradicen, parece más segura de lo que es. Por eso solo informa, viene con «Sin calibrar» hasta que hay un modelo, y la página avisa de que las cifras valen lo que valgan las etiquetas y los ejemplos.
