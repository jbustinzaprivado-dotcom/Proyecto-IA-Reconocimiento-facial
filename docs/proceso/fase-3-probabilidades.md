### Informe Fase 3: Probabilidades y análisis (2026-09-20)

**Estado:** hitos **F3-A (backend), F3-B (frontend) y F3-C (verificación e informe) completados**. Decisiones D113 a D125. Se consultaron 8 dudas en 2 rondas (63 a 70) y se aprobó la propuesta. **Los umbrales y los límites de calidad siguen provisionales (D112)**: esta fase agrega las herramientas para medirlos, no la medición.

**Qué hace ahora el sistema**
1. **Modo evaluación** (opcional) en Reconocimiento: indicas quién está frente a la cámara y el intento queda como acierto, falso positivo, falso negativo o rechazo correcto (D114).
2. **Análisis del umbral** en Probabilidades: métricas con el umbral en uso, curva de falsos positivos y negativos para cada umbral, simulador con deslizador (solo simula, D116), histograma y aviso de muestra pequeña (D115 y D123).
3. **Dashboard** con la tasa de coincidencia y los intentos por día (D119). **Historial** con modelo, etiqueta y sus filtros (D121).
4. **Reportes CSV** del historial (con nombres) y del análisis (D120).
5. Cada intento guarda ahora nitidez, brillo, tamaño y confianza de detección del rostro (D117) y el margen de la confianza «alta» se configura (D118).

**Qué se creó o cambió**

| Ruta | Contenido |
|---|---|
| `backend/app/services/analysis_service.py`, `report_service.py` | Curva de 101 umbrales, métricas, histograma, intentos por día y los dos CSV |
| `backend/app/services/recognition_service.py`, `quality_service.py`, `face_service.py` | Etiquetas, `esperado`, medidas de calidad que ahora se conservan y margen de confianza |
| `backend/app/api/routes/analysis.py`, `reports.py`, `recognition.py`, `deps.py`, `main.py` | `GET /api/analisis/resumen`, los dos reportes y el campo `esperado` |
| `backend/app/models/recognition_model.py`, migración `ef304d279997` | 7 columnas nuevas en `recognition_logs` (con clave foránea con nombre y `SET NULL`) |
| `backend/app/core/config.py`, `.env.example` | `CONFIDENCE_MARGIN` |
| `frontend/src/pages/` | `Reconocimiento`, `Historial`, `Dashboard` y `Probabilidades` ampliadas |
| `frontend/src/components/` | `EvaluationSelector`, `EtiquetaBadge`, `AnalysisPanel`, `MetricsPanel`, `ThresholdSimulator`, `ThresholdCurveChart`, `HistogramChart`, `DailyAttemptsChart`; `FaceResultCard` muestra la evaluación |
| `frontend/src/services/`, `hooks/`, `types/`, `utils/` | `api.ts`, `mockData.ts` y `mockAnalysis.ts` (datos simulados), `useApi.ts` (empieza de nuevo si cambia el fetcher), `facial.ts`, `etiqueta.ts` y `analysis.ts` |
| `docs/`, README y `.env.example` | Decisiones, contrato de API, prueba manual (Parte B, sección H) y READMEs |

**Verificación**
- **Backend: 461 pruebas** (315 antes; 458 sin modelos reales y 3 con ellos, con los pesos reales), `ruff` sin avisos en 68 archivos y formato correcto. `alembic check` sin cambios pendientes sobre una base migrada; contra un `dev.db` antiguo dice "Target database is not up to date", lo esperado (ver más abajo).
- **Frontend: 232 pruebas** (100 antes), `tsc`, `oxlint` y Prettier sin avisos, y `npm run build` correcto.
- **Prueba de mutación del backend: 55 mutaciones** (etiquetas, curva, métricas, histograma, días, CSV, migración, calidad), **las 55 detectadas**. No fue a la primera: sobrevivieron el redondeo de los bordes del histograma, el de la malla de umbrales, el modelo del historial y una medida ausente de nitidez, y se agregaron pruebas.
- **Prueba de mutación del frontend: 78 mutaciones** (mocks, utilidades, las cuatro páginas, el selector, el simulador, `api.ts` y `useApi`), **las 78 detectadas**, con hash idéntico al restaurar. Tampoco a la primera: **sobrevivieron 3** (una matriz de confusión con VP y VN iguales, así que el orden no importaba; el orden de los modelos, porque los datos ya venían ordenados; y el reinicio del deslizador con otro modelo) y se corrigieron las pruebas.
- **Backend real con InsightFace y fotos de prueba** (base temporal fuera del proyecto; 3 personas, 2 con rostros): 14 peticiones de reconocimiento con y sin `esperado`. Acierto, falso positivo (persona equivocada y desconocido aceptado), falso negativo y rechazo correcto salieron como se esperaba; `esperado` inexistente, no numérico y una persona sin rostros dieron 422 con su mensaje y **no se guardaron**. Con 9 intentos guardados, la curva en 0.40 dio VP 3, FP 3, FN 1 y VN 1, que coincide con lo hecho a mano. Los dos CSV bajan con BOM, aviso en la primera línea y sin vectores.
- **Navegador integrado con el backend real:** Probabilidades, Historial y Dashboard leen los datos reales (9 coincidencias de 12 intentos = 75 %; el deslizador a 0.98 deja 1 coincidencia de 9). Un intento por la interfaz con el modo evaluación dio "Acierto", otro "Rechazo correcto" con un desconocido, y el error de una persona sin rostros se muestra sin perder la elección.
- **Navegador integrado con datos simulados:** las cuatro páginas, el deslizador, el modo evaluación y los filtros. **axe-core:** sin violaciones en Probabilidades, Historial y Dashboard. En Reconocimiento solo marca `heading-order`, que es del `h3` de la tarjeta de resultado de la Fase 1 (duda 71). Con 375 px de ancho no hay desbordamiento horizontal en Probabilidades, Historial ni Reconocimiento (el Dashboard no se midió en móvil).

**Hallazgos durante la Fase 3**
1. **Un error real del filtro "Sin evaluar" del Historial**, que dejaba pasar los intentos con etiqueta de error. Lo encontró una prueba nueva y se corrigió.
2. **Una prueba que no comprobaba lo que decía** ("bloquea la elección mientras reconoce" solo miraba que se llamara una vez). Al escribirla bien apareció un hueco real: se podía cambiar la persona con un reconocimiento en curso y ver una etiqueta junto a otra persona (D122).
3. **Cifras que parecían contradecirse** en el navegador: "Coincidencias: 4 de 8" junto a "Verdaderos positivos: 6". Son poblaciones distintas (todos los intentos contra los evaluados) y así lo hace el backend, pero la pantalla no lo decía; ahora lo dice (D123).
4. **"1 intentos", "1 rechazos"**: se agregó una función de plurales.
5. **Una prueba que dependía de la zona horaria de la máquina** (el desfase enviado al análisis): no habría detectado el error en una máquina en UTC. Se fijó la zona en la prueba.
6. **La primera pasada de las pruebas contra el backend real la atendió un proceso que no pude identificar**: no dejó filas en ninguna base ni líneas en el registro del servidor que arranqué. Repetí todo contra ese servidor, comprobando las filas de la base (3 personas, 9 intentos, 2 vectores) y las 14 peticiones en su registro; los resultados fueron idénticos. Lo dejo escrito porque no sé explicarlo, aunque no cambia ningún resultado.
7. **Sin capturas de pantalla:** en esta sesión las capturas del navegador integrado dieron tiempo de espera (como en fases anteriores). Todo se comprobó leyendo el DOM y los tamaños calculados: **no vi cómo se ven los gráficos, los colores ni los espacios**. Conviene que los mires tú.
8. **Herramienta:** un script mío escrito con `heredoc` en la consola se rompió por las comillas; los scripts se escriben a archivo (ya estaba anotado).

**Lo que la Fase 3 no cubre (todavía)**
1. **Calibración:** no se calibró ningún umbral. Con las herramientas de esta fase el equipo puede hacerlo con intentos evaluados, pero hacen falta muchos, con personas distintas y condiciones variadas. Con pocos, el propio análisis avisa de que es una muestra pequeña.
2. **Las etiquetas son la palabra de quien evalúa** (duda 74). Un error al indicar quién está delante cuenta como error del sistema. Tampoco se guarda con quién se confundió el sistema (D80).
3. **Las reglas de muestra pequeña** (30 intentos evaluados, 10 de personas y 10 de desconocidos) son prácticas, no estadísticas: no hay intervalos de confianza.
4. **Sin autenticación:** el análisis y los CSV están abiertos, y el del historial **lleva nombres** (duda 73, Fase 5).
5. **Los días del análisis usan el desfase horario que tiene el navegador al pedirlo**, aplicado a todo el periodo. En zonas con cambio de hora de verano, un intento cerca de la medianoche podría caer en el día vecino. Perú no tiene cambio de hora.
6. **No se probó con muchos intentos.** El análisis lee todos los intentos del modelo (no solo los 200 del historial) y calcula la curva con NumPy; con miles debería ir bien, pero no se midió.
7. **El bloque anterior de Probabilidades** ("Intentos y umbral", con el gráfico de similitud y probabilidad) no se tocó: sigue mezclando los intentos de todos los modelos. El análisis nuevo sí es de un solo modelo.
8. **La lista del modo evaluación** ofrece también a personas sin rostros del modelo en uso (duda 72).
9. **Los datos simulados** de `npm run dev` son de ejemplo (D124): no representan el reconocimiento real.
10. **Cámara real y modo evaluación:** se probaron con archivos de imagen inyectados en el navegador integrado, no con la cámara. La sección H de `docs/PRUEBA_MANUAL.md` es para que la hagas tú.
11. **Sin cambios en las Fases 4 y 5:** no hay modelo de ML, ni autenticación, ni despliegue.

**Cosas que debes hacer tú**
1. Si ya tienes un `backend/dev.db`, ejecuta `venv/Scripts/alembic.exe upgrade head` **antes de arrancar** (necesita las migraciones `43d8f5f41e85` y `ef304d279997`).
2. La prueba manual con la cámara real: Partes A y B de `docs/PRUEBA_MANUAL.md` (la B ahora incluye la sección H, modo evaluación y análisis).
3. Decidir las dudas 61, 71 y 72, que tocan código cerrado del frontend o el contrato de `GET /api/personas`.

**Dudas abiertas para el siguiente paso:** 20 (varios vectores contra promedio), 61, 71 y 72; 73 y 74 se reevalúan en la Fase 5 y al calibrar.

#### Cierre de la Fase 3 (D125)

| | Estado |
|---|---|
| **Real** | Etiquetas de acierto y error, análisis por modelo (curva, métricas, histograma, días), reportes CSV, medidas de calidad guardadas, margen de confianza configurable, modo evaluación, análisis del umbral con simulador, Dashboard e Historial ampliados |
| **Provisional** | Umbrales y límites de calidad (D112) y las reglas de muestra pequeña |
| **Sin cubrir** | Calibración, fiabilidad de las etiquetas, autenticación, volumen, capturas de pantalla, cámara real con el modo evaluación, cambio de hora de verano y las Fases 4 y 5 |

**Riesgo:** un umbral elegido con pocas etiquetas, o con etiquetas mal puestas, puede ser peor que el provisional. La curva ayuda a ver el equilibrio entre falsos positivos y negativos, pero no decide por sí sola.
