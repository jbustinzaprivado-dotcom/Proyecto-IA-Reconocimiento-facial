# Aurora Biometrics: guía para Claude Code

Aplicación web de reconocimiento facial con consentimiento, análisis de fiabilidad, roles y auditoría. Trabajo académico (Actividad Nro. 05); Aurora Biometrics es una empresa ficticia. Responder en español, con explicaciones sencillas.

**Estado actual y pendientes: `docs/ESTADO.md`.** Leerlo al empezar; es corto. El resto, solo cuando haga falta.

## Reglas

- **Consultar antes de asumir.** Toda decisión ambigua (librerías, estructura, nombres, alcance) se pregunta primero, máximo 4 preguntas por ronda. Sin autorización explícita no se genera código.
- Etiquetar el origen: **[PDF §n]** si viene del enunciado, **[Añadido]** si se propone y necesita aprobación. El PDF está fuera del repositorio.
- **No tocar el backend del usuario:** puede estar abierto en el puerto 8000 con `backend/dev.db`. Para probar, usar el 8001 con otra `DATABASE_URL` y otro `MODELS_DIR`; `dev.db` solo se lee.
- **Datos biométricos:** se guardan vectores, nunca fotos, y los vectores no salen en ninguna respuesta. Para pruebas, no usar rostros de personas reales sin su consentimiento.
- Nunca subir ni mostrar `.env`, contraseñas, bases `.db` ni datos personales: el repositorio es público.
- **Commit y push solo cuando el usuario lo pida**, sin Co-Authored-By. Un push a `main` puede volver a publicar la web.
- Los textos que el usuario escribe a mano (respuestas, trabajos) se comentan, no se reescriben, salvo que lo pida.
- Lo que no se probó se dice; no se marca como hecho.

## Sesiones y gasto de tokens

- **Una sesión por tarea.** Al terminar, actualizar `docs/ESTADO.md` y cerrar. También cerrar si el contexto pasa de ~100 mil tokens, sin cortar una tarea a medias.
- **Buscar con Grep y leer solo esa fila o sección**, no documentos enteros:

| Para saber | Dónde | Cómo |
|---|---|---|
| Por qué se decidió algo | `docs/proceso/decisiones.md` (48 KB) | Grep `^\| D112 \|` |
| Dudas pendientes o resueltas | `docs/proceso/dudas.md` | Grep `^\| 99 \|` |
| Contrato de la API y plan | `docs/PROCESO.md` | Secciones 3 y 6 |
| Qué se hizo en una fase | `docs/proceso/fase-*.md` | Grep del tema; son historia |
| Backend, variables y pruebas | `backend/README.md` | Por sección |
| Frontend | `frontend/README.md` | Por sección |
| Publicar | `docs/DESPLIEGUE.md` | Por sección |
| Privacidad y consentimiento | `docs/PRIVACIDAD.md` | Por sección |
| Prueba con cámara real | `docs/PRUEBA_MANUAL.md` | Por sección |

- Una decisión nueva es una fila en `decisiones.md`; una duda nueva, una fila en `dudas.md`. Las dos siguen la numeración.
- No abrir `frontend/package-lock.json`.
- Durante el trabajo, correr solo las pruebas del archivo tocado; todas, una vez al final.

## Estructura

- `backend/app/`: FastAPI. `api` (rutas), `services` (reconocimiento, análisis, ML), `models` (tablas), `core` (seguridad y configuración). Migraciones en `backend/alembic/`.
- `frontend/src/`: React + TypeScript. `pages`, `components`, `services` (API real y datos simulados), `auth`. Cada prueba está junto a su archivo.

## Comandos (PowerShell)

| Para | Carpeta | Comando |
|---|---|---|
| Abrir la API | `backend` | `venv\Scripts\python -m uvicorn app.main:app --port 8000` |
| Abrir la web con la API | `frontend` | `npm run dev:api` |
| Abrir la web con datos simulados | `frontend` | `npm run dev` |
| Pruebas de la API | `backend` | `venv\Scripts\python -m pytest -q` |
| Una parte | `backend` | `venv\Scripts\python -m pytest tests\test_auth.py -q` |
| Revisar estilo | `backend` | `venv\Scripts\ruff check .` |
| Pruebas de la web | `frontend` | `npm test` |
| Una parte | `frontend` | `npx vitest run src/App.test.tsx` |
| Compilar la web | `frontend` | `$env:VITE_API_URL="http://localhost:8000"; npm run build` |

La primera instalación está en `README.md`, "Puesta en marcha".
