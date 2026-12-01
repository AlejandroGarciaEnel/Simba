# SIMBA · Interfaz web

Interfaz web ligera (HTML, CSS y JavaScript sin framework) y API REST FastAPI para el monitor Oracle.
La aplicación se sirve desde `interface/frontend`; el backend y sus integraciones están en
`interface/backend`. La configuración general, instalación y proveedores LLM se describen en el
[README principal](../README.md); la guía corporativa independiente de GenAI Hub está en
[`docs/GenAIHub.md`](../docs/GenAIHub.md).

## Inicio

Desde la raíz del repositorio, instala las dependencias Python y configura `.env` siguiendo
`.env.example`. Crea el primer administrador (la contraseña se solicita de forma interactiva):

```powershell
python -m interface.backend.auth crear-usuario admin --rol administrador
```

Inicia el servidor desde la raíz:

```powershell
python -m uvicorn interface.backend.main:app --reload --host 127.0.0.1 --port 8000
```

Abre <http://127.0.0.1:8000> e inicia sesión. El servidor intenta inicializar Oracle y el LLM por
separado; un fallo en cualquiera de ellos se muestra en el estado del sistema. Algunas vistas de
diagnóstico determinista pueden funcionar sin el LLM. No se recomienda exponer el servidor a una red
compartida sin una revisión de seguridad.

## Funcionalidad y permisos

Los roles son acumulativos:

| Rol | Acceso |
|---|---|
| `consulta` | Estado e histórico, sesiones, consultas/recomendaciones, asignarse una SQL, ver comentarios, descargar informes y usar el asistente |
| `dba` | Además: forzar revisión, detalle técnico, listado de sesiones inactivas y bloqueantes, reiniciar componentes, cargar AWR, analizar SQL y editar el tablero |
| `administrador` | Además: gestionar usuarios y consultar snapshots/generar/descargar informes semanales AWR |

La pestaña **Estado** presenta una revisión determinista sin LLM: CPU, bloqueos, límites, espacio,
sesiones inactivas, problemas Oracle, esperas y operaciones largas. Reutiliza una caché configurable
(`SIMBA_HEALTH_CACHE_MINUTES`; por defecto 10 minutos), registra las revisiones y las solicitudes en
JSON Lines (por defecto `data/health/`, configurable con `SIMBA_HEALTH_DIR`). Los datos técnicos están
restringidos a DBA.

**Sesiones** muestra tendencias y bloqueos; el listado completo y exportable de sesiones inactivas
está en `/inactivas` y requiere DBA. La API aplica una caché de 60 segundos al listado inactivo y de
15 segundos a los bloqueos.

**Queries** combina recomendaciones deterministas a partir de los Excel semanales y del fichero de
seguimiento configurados en `SIMBA_QUERY_REPORTS_DIR` y `SIMBA_QUERY_TRACKING_FILE`. Incluye vistas
Tablero, Lista y Recomendaciones. Los cambios del tablero (estado, prioridad, persona y nota), hilos de
comentarios y notificaciones se guardan en JSON local aparte de los Excel
(`SIMBA_QUERY_BOARD_FILE`, `SIMBA_QUERY_NOTIF_FILE`). DBA puede editar y comentar; cualquier usuario
puede asignarse una SQL que no esté asignada a otra persona. El análisis técnico de SQL para DBA es
determinista, de solo lectura y puede consultar cursores, planes AWR (30 días), tendencia (14 días),
estadísticas, índices y SQL hijas de PL/SQL.

La pestaña **AWR**, solo para administrador, presenta el estado de snapshots AWR y los informes
semanales. El informe semanal se genera automáticamente según `SIMBA_WEEKLY_ENABLED`,
`SIMBA_WEEKLY_DAY` y `SIMBA_WEEKLY_HOUR`, o se puede solicitar manualmente. El horario de snapshots
se configura con `SIMBA_AWR_WORK_START` y `SIMBA_AWR_WORK_END`; salida con `SIMBA_WEEKLY_OUTPUT_DIR`
o `SIMBA_QUERY_REPORTS_DIR` (por defecto `data/informes_semanales/`).

El asistente LLM es opcional desde el panel lateral y también está disponible como chat. Para cargar
informes AWR, el rol DBA puede arrastrar un `.html`/`.htm` al chat o usar el selector. Se valida la
extensión, la firma AWR y el tamaño (`SIMBA_AWR_MAX_MB`, 20 MB por defecto); se renombran en el
servidor y se rotan hasta `SIMBA_AWR_MAX_FILES` (50 por defecto). El resumen no requiere LLM; el
contraste en vivo requiere BD y puede desactivarse para las subidas web con
`SIMBA_AWR_FOLLOWUP=false`.

El **modo presentación** transforma nombres y valores sensibles en el navegador para mostrar o
capturar las vistas. Es una ayuda visual, no un mecanismo de anonimización del tráfico o de
almacenamiento.

## API

Las rutas funcionales requieren la cookie `simba_session`; `POST /api/auth/login` y
`POST /api/auth/logout` son las excepciones. Las operaciones de escritura con una sesión válida
requieren el token CSRF de sesión (`X-CSRF-Token`). El historial de chat
se mantiene en memoria del servidor, aislado por `X-Session-Id`, caduca tras 30 minutos de inactividad
y conserva hasta 200 mensajes por sesión.

El flujo SSE de `GET /api/events` publica estado y notificaciones cada 15 segundos y se cierra a los
300 segundos para que el navegador se reconecte; ambos valores se pueden ajustar con
`SIMBA_SSE_INTERVAL` y `SIMBA_SSE_MAX_SECONDS`.

Rutas principales (los permisos se aplican además de la sesión):

| Rutas | Uso / rol mínimo |
|---|---|
| `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me` | Autenticación |
| `GET /api/health`, `GET /api/events` | Estado y eventos SSE / consulta |
| `POST /api/health-check`, `GET /api/health-history` | Revisión e histórico / consulta; solo DBA puede forzar |
| `GET /api/health-check/{id}/detail` | Datos sin procesar / DBA |
| `POST /api/chat`, `GET /api/chat-history`, `POST /api/clear-history` | Chat / consulta |
| `POST /api/reset-connection`, `POST /api/awr/upload` | Reinicio y subida AWR / DBA |
| `GET /api/inactive-sessions`, `GET /api/blocking-sessions` | Detalles de sesiones / DBA |
| `GET /api/query-improvements`, `GET /api/query-board`, `POST /api/query-board/{sql_id}/assign-me` | Queries / consulta |
| `PUT /api/query-board/{sql_id}`, rutas `.../comments` | Editar y comentar / DBA (un autor o admin puede borrar su comentario) |
| `GET /api/notifications`, `POST /api/notifications/read` | Notificaciones / consulta |
| `GET /api/sql-analysis/{sql_id}` | Análisis de SQL / DBA |
| `GET /api/awr/snapshots`, `GET /api/awr/weekly`, `POST /api/awr/weekly/generate`, `GET /api/awr/weekly/download` | Administración AWR / administrador |
| `GET /api/download-report/{filename}` | Descargar informe HTML / consulta |
| `GET/POST /api/users`, `PATCH/DELETE /api/users/{username}` | Gestión de usuarios / administrador |

`GET /api/events` usa Server-Sent Events y no se incluye en el esquema OpenAPI. La documentación de
cada respuesta y los modelos se mantienen en `interface/backend/main.py`.

## Usuarios y configuración web

Los usuarios se guardan por defecto en `data/users.json`; las contraseñas usan PBKDF2-SHA256. La
política exige al menos 10 caracteres y, para contraseñas menores de 16, combinación de tres tipos de
carácter; también rechaza contraseñas comunes y el nombre de usuario. Cinco intentos erróneos bloquean
el usuario durante cinco minutos. Las sesiones de autenticación son en memoria y se pierden al
reiniciar el servidor.

Variables específicas: `SIMBA_USERS_FILE`, `SIMBA_SESSION_HOURS` (8), `SIMBA_COOKIE_SECURE` (activar
con HTTPS), `SIMBA_CORS_ALLOWED_ORIGINS` (por defecto `*` para uso local), `SIMBA_HOST` (127.0.0.1),
`SIMBA_PORT` (8000), `SIMBA_DB_QUERY_TIMEOUT_MS` (5000 ms), `SIMBA_HEALTH_CACHE_MINUTES`, variables
de `SIMBA_AWR_*` y `SIMBA_WEEKLY_*`. La lista completa y los valores de proveedores LLM están en
`.env.example` y en el README principal.

## Desarrollo y validación

Los scripts del frontend son JavaScript clásico; su orden de carga en las páginas forma parte de la
integración. Al añadir clases Tailwind, regenera los CSS versionados desde la raíz con
`npm run build:css`. Los tests de helpers del frontend se ejecutan con Node 20 o superior:

```powershell
npm install
npm test
```

Para validar backend y frontend, consulta las instrucciones de pruebas del README principal. Los
tests usan dobles/mocks; no requieren una base Oracle real ni un proveedor LLM real.
