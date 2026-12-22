Viene encendida y no necesita ninguna clave. Usa [SearXNG](https://github.com/searxng/searxng), un buscador que corre en tu propia instalación y consulta Bing, Google, Yahoo, Yep y DuckDuckGo a la vez.

El modelo decide cuándo buscar, abre las páginas y cita las fuentes. Para forzarlo, pídelo: «Busca en internet...».

![Respuesta con búsqueda y fuente](https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/manual/busqueda.png)

## Apagarla

- **En un chat:** menú `+`, interruptor *Búsqueda Web*.
- **Para todos:** `ENABLE_WEB_SEARCH=false` en el `.env`. Si la instalación ya tenía datos, hazlo en *Ajustes > Búsqueda Web*: [Configuración](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Configuraci%C3%B3n).

## Páginas muy largas

Cada página que abre el modelo entra entera en la conversación; se midió una de 79.585 caracteres. Para recortarlas: `WEB_FETCH_MAX_CONTENT_LENGTH=20000`.

## Si devuelve pocos resultados

Los buscadores públicos bloquean a ratos. Mira cuáles fallan:

```bash
docker exec nan-open-webui curl -s "http://searxng:8080/search?q=test&format=json" | jq '.unresponsive_engines'
```

Puedes activar o quitar buscadores en `searxng/settings.yml` y aplicar con `docker compose restart searxng`.
