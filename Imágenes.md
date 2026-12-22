## Generar

Pide la imagen y describe lo que quieres: «Genera una imagen de un faro en la costa gallega al atardecer con el texto "NaN" pintado en la torre». El modelo de chat llama a `qwen-image-2.1`, que tarda alrededor de un minuto.

![Imagen generada en el chat](https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/chat-imagen.jpg)

- **Texto dentro de la imagen:** ponlo entre comillas.
- **Otra versión:** pídela en el mismo chat («más oscura», «sin texto»).
- **Tamaño:** sale cuadrada, de 1024 × 1024. Lo cambia el administrador.

En el selector seguirá el modelo de chat. Es normal: los de imagen son herramientas, no modelos de chat.

## Editar

Adjunta una imagen con el `+` y pide el cambio: «quita el fondo», «pon el texto en blanco». Usa `flux-2-klein` y tarda unos segundos.

## Los dos modelos

Mismo encargo, un cartel de cafetería con el texto «NaN Chat»:

| `qwen-image-2.1`, 68 s | `flux-2-klein`, 7 s |
| --- | --- |
| <img src="https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/ejemplos/cafe-qwen.jpg" width="320" alt="Cartel hecho con qwen-image-2.1"> | <img src="https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/ejemplos/cafe-flux.jpg" width="320" alt="Cartel hecho con flux-2-klein"> |

| | `qwen-image-2.1` | `flux-2-klein` |
| --- | --- | --- |
| Genera | Sí | Sí |
| Edita | No | Sí |
| Tamaño | 512-1280 px | 256-1536 px |

Las medidas van en múltiplos de 16.

## Límites

NaN pide la membresía `inference-tier` y da 100 peticiones al mes entre los dos modelos, con un máximo de 20 por minuto. Con una clave compartida, esa cuota es de todos.

## Para el administrador

En una instalación nueva mandan `IMAGE_GENERATION_MODEL`, `IMAGE_EDIT_MODEL` e `IMAGE_SIZE` del `.env`. Tras el primer arranque se cambia en *Ajustes > Imágenes y Vídeos*: [Configuración](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Configuraci%C3%B3n).
