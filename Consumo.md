## Quién gasta qué

*Ajustes > Analíticas* muestra mensajes y tokens por modelo y por usuario. Solo cuenta lo que pasa por esta web, y es una estimación.

![Panel de analíticas](https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/analiticas.jpg)

## Cuántos créditos te quedan

La herramienta `consumo_nan` pregunta a NaN por los créditos que quedan, cuándo se renuevan y cuánto ha gastado cada modelo. Incluye el uso de tu cuenta fuera de esta web.

1. Entra en *Espacio de Trabajo > Herramientas > Importar desde Enlace* y pega:

   ```text
   https://github.com/686f6c61/NaN-Open-WebUI/blob/main/herramientas/consumo_nan.py
   ```

2. En un chat, enciéndela en el menú `+`, *Herramientas*, y pregunta «¿cuántos créditos de NaN me quedan?».

Usa la clave que ya tienes puesta. Solo la ven los administradores.

Si instalaste la 1.0.0, sustituye su código: comparaba con unas cuotas por modelo que ya no existen.

## Gastar menos

- Usa `qwen4-35b-a3b` o `gemma4`, que no gastan créditos: [Modelos y créditos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Modelos-y-cr%C3%A9ditos).
- Abre un chat nuevo para cada tema.
- Baja el razonamiento en preguntas sencillas.
- Quita el terminal del chat si no lo necesitas. Las descripciones de sus 39 skills suman unos 21.500 caracteres en cada mensaje.

## Qué hace ya la configuración de serie

En cada mensaje, Open WebUI envía al modelo la descripción de sus herramientas. Medido en octubre de 2026 con Open WebUI 0.12.3 y sin terminal, en una pregunta de una línea:

| Configuración | Caracteres enviados |
| --- | --- |
| Open WebUI sin ajustar | 24.169 |
| La de este proyecto | 5.619 (77 % menos) |

Se consigue apagando herramientas poco usadas (calendario, automatizaciones, tareas, notas y canales) y enviando las largas solo por su nombre. Para recuperar alguna, cambia su valor en `DEFAULT_MODEL_METADATA`.
