| Quiero... | Cómo |
| --- | --- |
| Dictar | Micrófono de la caja del chat |
| Conversar de viva voz | Icono de ondas, *Modo de Voz* |
| Oír una respuesta | Altavoz bajo el mensaje |

## Cambiar la voz

Lee `kokoro`, de NaN, con la voz `ef_dora`. En español también está `em_alex`. Se cambia con `AUDIO_TTS_VOICE` en una instalación nueva, o en *Ajustes > Audio*.

## Dónde se transcribe el dictado

- **De serie:** en tu propia instalación. El audio no sale de ella.
- **Con NaN:** `AUDIO_STT_ENGINE=openai` usa `whisper` large-v3, más preciso con ruido. Admite hasta 25 MB por audio.

El navegador solo deja usar el micrófono en `localhost` o con HTTPS. Si entras desde otro equipo por `http://`, no funcionará: [Servidor con dominio](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Servidor-con-dominio).
