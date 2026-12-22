```mermaid
flowchart LR
  N[Navegador] --> W[Open WebUI]
  W --> S[SearXNG]
  W --> T[Open Terminal]
  W --> A[API de NaN]
  S --> B[Buscadores públicos]
```

| Pieza | Papel | Datos |
| --- | --- | --- |
| Open WebUI | Web, cuentas, chats y documentos | Volumen `nan-open-webui-data` |
| SearXNG | Búsqueda web | Ninguno |
| Open Terminal | Donde el modelo ejecuta órdenes | Volumen `nan-open-terminal-data` |
| API de NaN | Modelos de chat, imagen, voz y documentos | Fuera de tu equipo |

Open Terminal tiene también salida a internet.

## Qué añade este proyecto a Open WebUI

- La conexión con NaN y los valores elegidos para sus límites.
- La marca de la comunidad: insignia en la entrada y logo, que se quita con `NAN_LOGO=false`.
- CORS limitado a tu propia dirección en local.
- Una plantilla para responder con documentos: copia cifras exactas, cita y avisa si faltan datos.
- Las 39 skills y las instrucciones de entrega del terminal.
- Copias, restauración y pruebas automáticas.

El código de Open WebUI no se modifica: la imagen parte de la oficial, fijada por versión y por huella (*digest*).

## Ficheros del repositorio

| Ruta | Qué es |
| --- | --- |
| `docker-compose.yml` | Instalación normal |
| `docker-compose.coolify.yml` | Variante para Coolify |
| `Dockerfile` | La imagen que se publica |
| `branding/` | Marca, arranque y plantilla de documentos |
| `searxng/settings.yml` | Buscadores activos |
| `skills/` | Las 39 skills |
| `terminal/` | Instrucciones y Chromium del terminal |
| `herramientas/` | `consumo_nan` |
| `setup.sh`, `backup.sh`, `restore.sh` | Preparar, copiar y restaurar |
