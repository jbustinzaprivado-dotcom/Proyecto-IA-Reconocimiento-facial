### Informe Fase 5: Producción (demo)
**Estado:** hitos **F5-A (backend de seguridad), F5-B (frontend, landing y verificación) y F5-C (contenedor, despliegue, documentación y verificación contra PostgreSQL) completados**. Decisiones D138 a D153. Se consultaron 8 dudas (88 a 95) en dos rondas y una propuesta que aprobaste, más cuatro decisiones al final (nombre de la empresa, cómo entra la landing, su contenido y quién hace el GitHub) y dos sobre el despliegue (Vercel para el frontend y un contenedor genérico para el backend). **No se publicó nada**: no hay Docker ni cuentas de Render, Supabase o Vercel donde se desarrolló, así que eso queda para ti (duda 101).

**Qué hace ahora el sistema**
- **Sin sesión**, `/` muestra la página de **Aurora Biometrics** (empresa ficticia) y `/ingresar` pide iniciar sesión; cualquier otra dirección también.
- **Con sesión** hay tres roles. **Administrador:** nueve páginas (Dashboard, Registro facial, Reconocimiento, Personas, Probabilidades, Entrenamiento ML, Historial, Usuarios y Auditoría), crea usuarios, entrena el modelo, desactiva y elimina personas. **Operador:** siete páginas, registra y reconoce. **Consulta:** cuatro páginas de solo lectura.
- **Mi cuenta:** cambiar la contraseña termina las demás sesiones.
- **Personas:** desactivar (deja de ser reconocida), eliminar escribiendo el nombre (anonimiza el historial) y limpiar a quien nunca guardó un rostro.
- **Auditoría:** quién hizo qué y cuándo, con filtros y paginación, sin contraseñas, tokens ni nombres de personas.
- **Registro:** si una foto se rechaza, se pueden **cambiar las fotos y reintentar** con la misma persona (duda 61).
- **Modo evaluación:** solo ofrece a las personas activas que tienen rostros (duda 72). El nombre del resultado es un `h2` (duda 71).
- **Los CSV** se piden con la sesión y se guardan como archivo.

**Qué se creó o cambió**
- **Backend:** `core/security.py`, `rate_limit.py`, `network.py` y `middleware.py`; rutas `auth`, `users` y `audit`; servicios `auth_service`, `user_service` y `audit_service`; modelos `Usuario` y `Auditoria`; `schemas/fields.py`; el comando `app/scripts/create_admin.py`; dos migraciones (`3601eda36a2e` usuarios y auditoría, `bf41ea862b7e` seguridad por filas); `Dockerfile` y `.dockerignore`; y cambios en `deps.py`, `config.py`, `errors.py`, `main.py` y todas las rutas (roles y auditoría). `alembic/env.py` acepta una conexión ya abierta.
- **Frontend:** páginas `Landing`, `Login`, `Cuenta`, `Usuarios`, `Personas` y `Auditoria`; `auth/` (sesión, roles y envolturas de prueba); `services/session.ts` y `mockAuth.ts`; `utils/password.ts`, `download.ts` y `audit.ts`; componentes `RequireAccess` y `DemoAccounts`; `vercel.json`; y cambios en `App.tsx`, `api.ts`, `mockData.ts`, `RegistroFacial`, `EvaluationSelector`, `FaceResultCard`, `Probabilidades` y `EntrenamientoML`.
- **Raíz y documentos:** `docker-compose.yml`, `docs/DESPLIEGUE.md`, `docs/PRIVACIDAD.md`, la Parte C de `docs/PRUEBA_MANUAL.md`, y los tres README y los `.env.example` al día.
- **Dependencias:** `requirements.txt` pasa de 34 a **39 paquetes** (`argon2-cffi`, `argon2-cffi-bindings`, `cffi`, `pycparser` y `PyJWT`), todos con ruedas para Linux x86_64 con Python 3.13. `py-pglite` solo en el entorno de desarrollo.

**Verificación**
- **Backend:** 969 pruebas (SQLite), `ruff` y `alembic check` limpios. **Las mismas pruebas, 933 (todas las de la API y los servicios), pasan contra un PostgreSQL 17 real** (PGlite) con el esquema hecho por las migraciones. `test_migrations.py` compila las migraciones para PostgreSQL y comprueba el orden de las bajadas y la seguridad por filas.
- **Frontend:** 655 pruebas, `tsc`, `oxlint` y `prettier` limpios, y `npm run build` correcto. Comprobado también que **la compilación de producción no lleva ningún dato ni cuenta simulados**, y que se detiene si falta `VITE_API_URL`.
- **Mutaciones:** F5-A, 148 mutaciones (135 detectadas al principio; las 13 restantes se reforzaron con pruebas y ahora se detectan todas). F5-B, 161 mutaciones (152 al principio; 7 se reforzaron y **2 son equivalentes**: recortar el correo en un campo `type="email"`, que el navegador ya recorta). Landing, rutas, migración RLS y corrección del `PATCH`, 24 mutaciones (23 al principio, la restante reforzada). Los archivos se restauraron por hash.
- **Navegador, contra el backend real** (`:8001`, SFace real, base temporal): landing, inicio de sesión con contraseña mala y buena, creación de un operador y una cuenta de consulta, correo repetido, registro con 2 fotos (2 vectores guardados), foto rechazada y **cambio de fotos con reintento**, reconocimiento real (similitud 0.67 y 0.94 con el umbral 0.36), modo evaluación con acierto, rechazo correcto y falso positivo, personas sin rostros **fuera** de la lista de evaluación, historial, CSV del historial y del análisis, entrenamiento bloqueado por falta de datos, auditoría con sus filtros (incluida la fecha), desactivar y activar, limpiar sin rostros, **eliminar escribiendo el nombre y el historial que queda sin nombre**, el operador (siete páginas, «Sin permiso» y 403 del servidor a una llamada directa), la cuenta de consulta, el cambio de contraseña (el token viejo da 401), y una **sesión que termina a mitad de camino** (un administrador desactiva al operador y su pestaña vuelve al inicio de sesión con el aviso).
- **Accesibilidad (axe):** landing, inicio de sesión y las páginas nuevas sin infracciones, también a 375 px, y sin desplazamiento horizontal de la página. (Los «incompletos» de contraste de los gráficos SVG son una limitación de la herramienta, ya conocida.)
- **Las cabeceras de Vercel:** se sirvió `dist` con exactamente las cabeceras y la reescritura de `vercel.json` (solo se ajustó `connect-src` para permitir la API local por `http`). La sesión sobrevive a una recarga, un enlace directo funciona, los gráficos, las miniaturas de las fotos y la descarga de CSV funcionan, **no hubo ninguna violación de la política de contenido**, y un script de otro origen quedó **bloqueado**.
- **Memoria:** la API con SFace, tras unos 10 reconocimientos y con scikit-learn cargado, usó **215 MB** y un pico de **279 MB** (Windows). No se midió en Linux ni dentro de un contenedor.

**Hallazgos durante la Fase 5**
1. **Un cuerpo grande sin `Content-Length` daba 400 y no 413:** FastAPI convierte cualquier excepción al leer el cuerpo en su propio 400. El middleware ahora descarta esa respuesta y contesta 413. Lo encontró una prueba.
2. **La migración que Alembic autogeneró llevaba un booleano con valor por defecto `1`**, que PostgreSQL rechaza; se cambió a `true`. Tampoco dice nada la herramienta de esto (ya pasó en la Fase 1B).
3. **`PATCH /api/personas/{id}` devolvía `rostros: 0`** y la pantalla mostraba «Sin rostros» a alguien que los tiene. **Solo lo vio el navegador con el backend real**: las pruebas del frontend usaban una respuesta inventada. Ahora el `PATCH` devuelve el número real, con pruebas.
4. **Los datos y las cuentas simulados se colaban en los archivos de producción** aunque estuvieran apagados. Ahora se cargan con una importación dinámica que solo existe en desarrollo.
5. **Nombre accesible de los botones de fila:** un texto oculto al lector de pantalla se unía sin espacio («Desactivara Omar»). Se usa `aria-label`.
6. **axe:** las tablas que se desplazan a los lados no eran alcanzables con el teclado (Auditoría). Ahora son regiones con nombre.
7. **PostgreSQL:** `py-pglite` no instala sus paquetes en Windows (`npm.cmd`), acepta **una sola conexión** y se cae con una sentencia de miles de parámetros. Se resolvió con una carpeta de trabajo propia, una conexión compartida (Alembic acepta una conexión inyectada) y lotes de inserción pequeños en las pruebas.
8. **El orden alfabético de nombres con tildes depende de la base de datos** (SQLite pone las tildes al final; PostgreSQL, según su colación). Las pruebas no dependen de eso.
9. **Un servidor de desarrollo de Vite seguía vivo tras pararlo** y ocupaba el puerto; se cerró por su PID.

**Lo que la Fase 5 no cubre (todavía)**
- **Docker, Render, Supabase y Vercel sin probar** (duda 101), y **sin concurrencia** contra PostgreSQL.
- **Cerrar sesión no invalida el token** en el servidor, y el token vive en `sessionStorage` (duda 96). Sin refresco de sesión.
- **Los límites y el bloqueo viven en la memoria de un proceso** (dudas 97 y 98). Detrás de un proxy hay que comprobar `TRUST_FORWARDED_FOR`.
- **No se puede editar el nombre ni el correo de una persona** (duda 99).
- **Pendientes legales** (duda 100): consentimiento provisional, responsable, plazo y contacto, registro del banco de datos, transferencia internacional.
- **Sin detección de vida**, sin recuperación de contraseña por correo ni segundo factor, y sin medir si los modelos rinden distinto según el grupo (duda 102).
- **El modelo de probabilidad** sigue sin entrenarse con datos reales, y en un contenedor sin disco se pierde en cada despliegue (dudas 83 y 85).
- **La cámara real y el celular real** (duda 52, y el paso K1 de la Parte C de `PRUEBA_MANUAL.md`).

**Cosas que debes hacer tú**
1. **En tu backend local:** `alembic upgrade head` (hay dos migraciones nuevas), crear tu administrador con `python -m app.scripts.create_admin` y **reiniciar** el servidor de `:8000`, que sigue con el código anterior. `npm run dev:api` ahora pide iniciar sesión.
2. **Probar la Parte C** de `docs/PRUEBA_MANUAL.md` (unos 20 minutos).
3. **GitHub:** crear el repositorio vacío (privado mientras el consentimiento sea provisional) y hacer el `push` (`docs/DESPLIEGUE.md`, sección 3). Hay trabajo **sin commitear** desde el commit `e649c92`.
4. **Publicar** con `docs/DESPLIEGUE.md`: Supabase, el contenedor (Render u otro), el primer administrador y Vercel; después, poner el dominio de Vercel en `CORS_ORIGINS`, endurecer `connect-src` en `vercel.json` y hacer la lista de la sección 8. Si algo falla, pásame el registro.
5. **Revisión legal** del consentimiento y de `docs/PRIVACIDAD.md` antes de tocar datos de personas reales.

#### Archivos agregados sobre la estructura del PDF (Fase 5)
Backend: `app/core/{security,rate_limit,network,middleware}.py`, `app/api/routes/{auth,users,audit}.py`, `app/services/{auth,user,audit}_service.py`, `app/models/{usuario,audit}_model.py`, `app/schemas/{user,audit}_schema.py` y `fields.py`, `app/scripts/create_admin.py`, dos migraciones, `Dockerfile` y `.dockerignore`. Raíz: `docker-compose.yml`. Frontend: `src/auth/`, `src/pages/{Landing,Login,Cuenta,Usuarios,Personas,Auditoria}.tsx`, `src/services/{session,mockAuth}.ts`, `src/utils/{password,download,audit}.ts`, `src/components/{RequireAccess,DemoAccounts}.tsx` y `vercel.json`. Documentos: `docs/DESPLIEGUE.md` y `docs/PRIVACIDAD.md`. Son adiciones [Añadido] (el PDF pide seguridad y despliegue sin fijar estos archivos).

#### Cierre de la Fase 5 (D153)
| | |
|---|---|
| **Real** | Inicio de sesión, roles, auditoría, borrado con anonimización, límites, cabeceras, gestión de usuarios y personas, landing, descarga de CSV con sesión, seguridad por filas, y las pruebas del backend contra PostgreSQL 17; todo verificado en el navegador con el backend real |
| **Provisional** | Umbrales y calidad (D112), consentimiento (`v0-provisional`), plazos de conservación, la política de contenido (`connect-src https:`) hasta que se conozca la dirección de la API |
| **Sin cubrir** | Publicación (Docker, Render, Supabase, Vercel), concurrencia en PostgreSQL, invalidación de sesiones en el servidor, edición de datos de una persona, detección de vida, revisión legal, cámara real y celular real |

**Riesgo:** una demo pública con reconocimiento facial trata datos biométricos. Mientras el consentimiento sea provisional y falten las obligaciones legales, **no debe usarse con personas reales**; la propia landing y el pie de página lo dicen.
