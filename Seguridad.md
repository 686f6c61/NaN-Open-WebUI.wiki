## Dónde están tus datos

| Dato | Dónde |
| --- | --- |
| Cuentas, chats, ajustes y documentos | Volumen `nan-open-webui-data` de tu Docker |
| Ficheros creados por el modelo | Volumen `nan-open-terminal-data` |
| Clave de NaN | Tu `.env` y, tras el primer arranque, la base de datos de Open WebUI |
| Lo que escribes al modelo | Se envía a NaN para responder |

La imagen publicada no contiene ningún secreto. Las [Copias de seguridad](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Copias-de-seguridad) sí: guárdalas en un sitio privado.

## Qué viene protegido de serie

- La web solo escucha en tu equipo (`127.0.0.1`).
- El registro está cerrado.
- Otras webs abiertas en tu navegador no pueden leer tus chats: CORS se limita a tu propia dirección.
- El buscador y el terminal no publican puertos.
- El terminal exige su clave y solo lo usan los administradores.
- `setup.sh` deja el `.env` legible solo para ti.

## Lo que depende de ti

- **Si abres la web a tu red** (`WEBUI_BIND=0.0.0.0`), define `CORS_ALLOW_ORIGIN` con la dirección que escribe la gente. Si no, queda en `*`.
- **Si la publicas en internet**, ponle HTTPS: [Servidor con dominio](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Servidor-con-dominio).
- **No compartas el `.env`** ni lo subas a git.
- **No montes el socket de Docker** en el contenedor del terminal: daría control sobre todo el servidor.
- **Mantén la versión al día**: [Actualizar](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Actualizar).

## Limitar la salida del terminal

`OPEN_TERMINAL_ALLOWED_DOMAINS` restringe los dominios a los que llega. No viene en el compose: hay que añadir la variable y la capacidad `NET_ADMIN` al servicio `open-terminal`.

## Si se filtra la clave de NaN

1. Revócala en [cloud.nan.builders](https://cloud.nan.builders) y crea otra.
2. Ponla en `NAN_API_KEY` del `.env` y ejecuta `docker compose up -d`.
3. Cámbiala también en el panel, porque manda sobre el `.env`: *Ajustes > Conexiones*, *Imágenes y Vídeos*, *Documentos* y *Audio*.
4. Comprueba que el chat, las imágenes y la voz responden.
