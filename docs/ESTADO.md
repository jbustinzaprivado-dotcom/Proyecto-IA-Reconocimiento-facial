# Estado de Aurora Biometrics

Qué hay y qué falta, en una página. Se **reescribe** al cerrar cada tarea: aquí no se acumula historia.

**Actualizado:** 2026-12-14. Ese día se instaló desde cero: 966 pruebas del backend pasan y 3 se omiten (necesitan los pesos de los modelos); las 655 del frontend pasan y la web compila. No se probaron el reconocimiento con modelos reales ni la cámara.

## Hoy

- Las cinco fases están programadas: reconocimiento, análisis del umbral, probabilidad calibrada, roles, auditoría y landing.
- Publicado: la web en <https://aurora-biometrics.vercel.app> y la API en `https://auto-biometrics-api.onrender.com`.
- **La API publicada no responde** (2026-12-14: cuatro intentos, de hasta 110 segundos). La web abre, pero sin la API no se puede iniciar sesión.

## Pendiente

- **Recuperar la API publicada.** Revisar los registros en Render y si el proyecto de Supabase está pausado. La causa no está confirmada. Guía: [DESPLIEGUE.md](DESPLIEGUE.md), secciones 8 y 9.
- Calibrar umbrales y límites de calidad con datos reales; hoy son provisionales (D112, duda 59).
- Entrenar el modelo de probabilidad con intentos reales; no hay ninguno entrenado.
- Prueba con cámara real: [PRUEBA_MANUAL.md](PRUEBA_MANUAL.md) (duda 52).

## Decisiones del usuario

- Si se permite corregir nombre y correo de una persona registrada (duda 99).
- Plazo de conservación de los datos (duda 92).
- Revisión legal del consentimiento antes de usarlo con personas reales (duda 100).

## Para volver a usarlo en un equipo nuevo

Seguir "Puesta en marcha" del [README](../README.md): crea el `.env`, descarga los modelos (unos 327 MB), prepara la base y crea el administrador. La base local empieza vacía.
