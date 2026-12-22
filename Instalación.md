Para quien ya usa Docker. Si no es tu caso, sigue la [Guía paso a paso](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Gu%C3%ADa-paso-a-paso).

## Con Docker Compose (recomendado)

```bash
git clone https://github.com/686f6c61/NaN-Open-WebUI.git
cd NaN-Open-WebUI
./setup.sh              # crea el .env y genera los secretos
nano .env               # pon tu clave en NAN_API_KEY
docker compose up -d
```

Abre `http://localhost:3000` y crea tu cuenta enseguida: **la primera cuenta es la de administrador**. Después nadie puede registrarse por su cuenta.

Arrancan tres contenedores:

| Contenedor | Para qué | Puerto |
| --- | --- | --- |
| `nan-open-webui` | La web | `127.0.0.1:3000` |
| `nan-searxng` | El buscador | Ninguno, solo red interna |
| `nan-open-terminal` | El terminal del modelo | Ninguno, solo red interna |

### Sin `setup.sh` (Windows)

Copia `.env.example` a `.env`, pon tu `NAN_API_KEY` y genera tres secretos de 64 caracteres con `openssl rand -hex 32`:

- `WEBUI_SECRET_KEY`
- `SEARXNG_SECRET`
- `OPEN_TERMINAL_API_KEY`, que va también en la línea `TERMINAL_SERVER_CONNECTIONS`, en lugar de `PON_AQUI_OPEN_TERMINAL_API_KEY`

La [Guía paso a paso](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Gu%C3%ADa-paso-a-paso) trae una orden de PowerShell para generarlos.

## Solo la imagen, sin clonar

La imagen de GHCR ya trae la configuración de NaN y no contiene ningún secreto. Este modo no tiene búsqueda web ni terminal, que necesitan los otros dos contenedores.

```bash
NAN_API_KEY=sk-tu-key-de-nan
docker run -d --name nan-open-webui -p 127.0.0.1:3000:8080 \
  -e OPENAI_API_KEY=$NAN_API_KEY \
  -e RAG_OPENAI_API_KEY=$NAN_API_KEY \
  -e RAG_EXTERNAL_RERANKER_API_KEY=$NAN_API_KEY -e ENABLE_RAG_HYBRID_SEARCH=true \
  -e AUDIO_TTS_OPENAI_API_KEY=$NAN_API_KEY \
  -e IMAGES_OPENAI_API_KEY=$NAN_API_KEY -e IMAGES_EDIT_OPENAI_API_KEY=$NAN_API_KEY \
  -e WEBUI_SECRET_KEY=$(openssl rand -hex 32) \
  -e ENABLE_WEB_SEARCH=false \
  -e "CORS_ALLOW_ORIGIN=http://localhost:3000;http://127.0.0.1:3000" \
  -v nan-open-webui-data:/app/backend/data \
  ghcr.io/686f6c61/nan-open-webui:v1.1.0
```

Cada servicio necesita la clave en su propia variable: Open WebUI no reutiliza `OPENAI_API_KEY` para embeddings, voz o imágenes.

### Etiquetas de la imagen

| Etiqueta | Qué es |
| --- | --- |
| `vX.Y.Z` | Una versión concreta. **Usa esta** |
| `latest` | La última versión publicada. Puede traer migraciones de datos sin avisar |
| `main`, `sha-...` | Pruebas de desarrollo |

Hay imagen para `linux/amd64` y `linux/arm64`.

## Órdenes de cada día

```bash
docker compose up -d        # arrancar o aplicar cambios del .env
docker compose logs -f      # ver los registros
docker compose down         # parar; conserva los datos
./backup.sh                 # copia de seguridad
```

Siguiente paso: [Primeros pasos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Primeros-pasos).
