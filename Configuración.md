Todo se configura en el fichero `.env`. Tras cambiarlo, ejecuta `docker compose up -d`.

## Antes de nada: el panel manda sobre el `.env`

Open WebUI guarda casi toda su configuración en su base de datos la primera vez que arranca. Desde entonces **cambiar el `.env` no tiene efecto** en modelos, claves de conexión, imágenes, voz, registro y otros ajustes.

| Situación | Qué hacer |
| --- | --- |
| Instalación nueva | Cambia el `.env` antes del primer arranque |
| Instalación con datos | Cámbialo en *Ajustes* |
| Quiero que mande siempre el `.env` | `ENABLE_PERSISTENT_CONFIG=false`. Lo que cambies en el panel se pierde al reiniciar |

Las variables de Docker (imagen, puerto, terminal) y las de arranque (`WEBUI_SECRET_KEY`, `CORS_ALLOW_ORIGIN`, `NAN_LOGO`, `NAN_AVATAR`) se aplican siempre.

## Obligatorias

| Variable | Qué es |
| --- | --- |
| `NAN_API_KEY` | Tu clave de NaN |
| `WEBUI_SECRET_KEY` | Firma las sesiones. La genera `setup.sh` |
| `SEARXNG_SECRET` | Secreto del buscador. Lo genera `setup.sh` |

## Acceso y red

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `OPENWEBUI_IMAGE` | La versión actual | Imagen que se usa |
| `WEBUI_BIND` | `127.0.0.1` | `0.0.0.0` abre la web a tu red |
| `WEBUI_PORT` | `3000` | Puerto local |
| `WEBUI_URL` | Vacía | Dirección pública, si tienes dominio |
| `CORS_ALLOW_ORIGIN` | Automático | Direcciones permitidas, separadas por `;`. Con `WEBUI_BIND=0.0.0.0` queda en `*`: ponle la tuya |
| `ENABLE_SIGNUP` | `false` | Registro abierto |
| `DEFAULT_USER_ROLE` | `pending` | Rol de los registros nuevos |
| `BYPASS_MODEL_ACCESS_CONTROL` | `false` | `true` ignora los permisos de modelos |

## Aspecto

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `WEBUI_NAME` | `NaN Chat` | Nombre en la interfaz |
| `NAN_LOGO` | `true` | Logo de la comunidad NaN |
| `NAN_AVATAR` | `true` | Icono de NaN para quien no tiene foto |

## Modelos

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `OPENAI_API_BASE_URL` | `https://api.nan.builders/v1` | Otro proveedor compatible con OpenAI |
| `OPENAI_API_CONFIGS` | Los siete modelos | Lista del selector |
| `MODEL_ORDER_LIST` | Los siete modelos | Su orden |
| `DEFAULT_MODELS` | `deepseek-v4-flash` | Modelo de los chats nuevos |
| `DEFAULT_MODEL_PARAMS` | `{}` | Parámetros de todos, como `reasoning_effort` |
| `TASK_MODEL_EXTERNAL` | `qwen4-35b-a3b` | Modelo de títulos, etiquetas y sugerencias |
| `ENABLE_CONTEXT_COMPACTION` | `true` | Resume lo antiguo al pasar de 80.000 tokens |
| `CONTEXT_COMPACTION_MODEL` | `qwen4-35b-a3b` | Quién hace ese resumen |

## Herramientas

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `ENABLE_WEB_SEARCH` | `true` | Búsqueda web |
| `WEB_FETCH_MAX_CONTENT_LENGTH` | Sin límite | Recorta las páginas que lee |
| `ENABLE_TOOL_SEARCH` | `true` | Ahorra tokens: [Consumo](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Consumo) |
| `ENABLE_TOOL_PERMISSIONS` | `true` | «Acceso completo» o «Solicitar aprobación» |
| `ENABLE_SUBAGENTS` | `true` | El modelo reparte trabajo en otros chats |
| `SUBAGENTS_MAX_CONCURRENT` | `4` | Cuántos a la vez |

## Imágenes, voz y documentos

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `ENABLE_IMAGE_GENERATION` | `true` | Generar imágenes |
| `ENABLE_IMAGE_EDIT` | `true` | Editar imágenes |
| `IMAGE_GENERATION_MODEL` | `qwen-image-2.1` | Modelo para generar |
| `IMAGE_EDIT_MODEL` | `flux-2-klein` | Modelo para editar |
| `IMAGE_SIZE` | `1024x1024` | Tamaño |
| `AUDIO_TTS_VOICE` | `ef_dora` | Voz de lectura |
| `AUDIO_STT_ENGINE` | Vacía | Vacía, dictado local; `openai`, con NaN |
| `ENABLE_RAG_HYBRID_SEARCH` | `true` | Búsqueda por palabras y significado |
| `PDF_EXTRACT_IMAGES` | `true` | Lee PDF escaneados |
| `RAG_TEMPLATE` | La de NaN | Instrucciones para responder con documentos |

## Terminal

| Variable | De serie | Qué hace |
| --- | --- | --- |
| `COMPOSE_PROFILES` | `terminal` | Arranca el terminal |
| `OPEN_TERMINAL_API_KEY` | La genera `setup.sh` | Su clave. Va también en `TERMINAL_SERVER_CONNECTIONS` |
| `OPEN_TERMINAL_PIP_PACKAGES` | Vacía | Paquetes de Python en cada arranque |

La lista completa y comentada está en [`.env.example`](https://github.com/686f6c61/NaN-Open-WebUI/blob/main/.env.example) y en [`docker-compose.yml`](https://github.com/686f6c61/NaN-Open-WebUI/blob/main/docker-compose.yml).
