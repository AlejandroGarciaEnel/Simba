# GenAI Hub

Guía de configuración de la integración GenAI Hub usada por este repositorio. La aplicación obtiene un token OAuth y lo usa para inicializar el modelo LLM.

## Configuración

Selecciona el proveedor mediante `LLM_PROVIDER=genaihub`. Si se omite, el código usa `openai`.

Configura estas variables en `.env`:

| Variable | Requisito | Uso |
| --- | --- | --- |
| `LLM_PROVIDER` | Requerida para seleccionar GenAI Hub | Debe ser `genaihub`. |
| `GENAIHUB_TENANT_ID` | Requerida | Tenant usado para construir la URL de token predeterminada. |
| `GENAIHUB_CLIENT_ID` | Requerida | Client ID para OAuth. |
| `GENAIHUB_CLIENT_SECRET` | Requerida | Client secret para OAuth. |
| `GENAIHUB_MODEL` | Requerida* | ID del modelo. |
| `GENAIHUB_BASE_URL` | Requerida* | URL base del endpoint del modelo. |
| `GENAIHUB_TOKEN_URL` | Opcional | URL de token; por defecto se construye con el tenant y la ruta OAuth v2.0 de Microsoft. |
| `GENAIHUB_SCOPE` | Requerida para OAuth v2 | Scope enviado en la solicitud del token. |
| `SSL_VERIFY` | Opcional | Verificación TLS del cliente HTTP; su valor predeterminado en el código es `true`. |

\* También se aceptan `GENAI_MODEL_ID` como alternativa a `GENAIHUB_MODEL`, y `GENAIHUB_AWS_BASE_URL_DEV` como alternativa a `GENAIHUB_BASE_URL`.

El ejemplo `.env.example` incluye valores para tenant, URL de token, scope y modelo, deja las credenciales vacías y establece `SSL_VERIFY=false`. Ese valor desactiva la verificación TLS: no es el predeterminado del cliente, por lo que comprueba la configuración elegida para tu entorno.

## OAuth

La aplicación solicita el token con el flujo `client_credentials`, enviando `client_id` y `client_secret` y, si está configurado, `scope`. La URL predeterminada termina en `/oauth2/v2.0/token`; para esa URL `GENAIHUB_SCOPE` es obligatorio. Configura el scope correspondiente para tu integración; no se puede inferir de este repositorio.

## Puesta en marcha

1. En la raíz del proyecto, copia `.env.example` a `.env`.
2. Deja `LLM_PROVIDER=genaihub` y completa tenant, client ID, client secret, modelo, URL base y scope. Mantén `.env` fuera del repositorio.
3. Sigue la [instalación del `README.md`](../README.md): crea/activa el entorno virtual e instala dependencias con `pip install -r requirements.txt`.
4. Inicia la aplicación desde la raíz con `python main.py`.

## Diagnóstico

- Si el agente no se inicializa, comprueba `LLM_PROVIDER`, las credenciales OAuth, `GENAIHUB_SCOPE` (si usas OAuth v2), el ID del modelo y la URL base.
- Si falla la obtención del token, verifica `GENAIHUB_TENANT_ID`, `GENAIHUB_TOKEN_URL` y que las credenciales estén completas.
- Si hay problemas de conexión TLS, revisa `SSL_VERIFY`. El cliente HTTP verifica certificados por defecto (`true`); el `.env.example` lo cambia explícitamente a `false`.
- Consulta la salida de la consola para identificar el error de inicialización.
