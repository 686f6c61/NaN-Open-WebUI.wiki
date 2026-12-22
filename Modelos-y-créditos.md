## Qué modelo elegir

| Si quieres... | Usa |
| --- | --- |
| Uso general, documentos y encargos largos | `deepseek-v4-flash` (el de serie) |
| Analizar imágenes que adjuntas | `qwen3.8-flash` o `mimo-v2.6-flash` |
| No gastar créditos, o ya se han agotado | `qwen4-35b-a3b` |
| Respuestas cortas, también sin créditos | `gemma4` |

## Los siete del selector

Todos aceptan imágenes y usan herramientas. Datos de [la documentación de NaN](https://nan.builders/docs/models), consultada en diciembre de 2026.

| Modelo | Contexto | Gasta créditos | Razonamiento |
| --- | --- | --- | --- |
| `deepseek-v4-flash` | 1M | Sí | `none` lo apaga |
| `glm5.3-flash` | 1M | Sí | Siempre razona |
| `qwen3.8-flash` | 1M | Sí | `none` lo apaga |
| `mimo-v2.6-flash` | 1M | Sí | `none` lo apaga |
| `hy4-flash` | 1M | Sí | `none` lo apaga |
| `qwen4-35b-a3b` | 262K | **No**, con suscripción | `none` lo apaga |
| `gemma4` | 262K | **No** | `none` lo apaga |

Aparte, y sin salir en el selector: `qwen-image-2.1` y `flux-2-klein` (imágenes), `kokoro` (voz), `whisper` (dictado, opcional), `qwen3-embedding` y `rerank` (documentos).

El selector trae solo la gama ligera. Para añadir otro modelo de tu cuenta: *Ajustes > Conexiones*, o `OPENAI_API_CONFIGS` en una instalación nueva.

## Créditos

NaN cobra los modelos de una bolsa común por periodo: 14.000 créditos con Inference y 40.000 con Premium. Cuando se agota:

- Los modelos que gastan responden con un error `402`.
- `qwen4-35b-a3b` y `gemma4` siguen funcionando.
- Los títulos, las etiquetas, las sugerencias y el resumen de chats largos no se paran, porque usan `qwen4-35b-a3b`.

Para saber cuántos te quedan: [Consumo](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Consumo).

## Límites de NaN

Se aplican los dos límites de peticiones simultáneas a la vez, y cuenta todo lo que uses con esa clave, también fuera de aquí:

| Límite | Valor |
| --- | --- |
| Simultáneas por clave, sumando modelos | 7 (10 en Premium) |
| Simultáneas en `qwen4-35b-a3b`, `gemma4`, `mimo-v2.6-flash` y `qwen3.6` | 5 por modelo |
| Peticiones por minuto y clave | 60 |
| Imágenes | 100 peticiones al mes, entre los dos modelos |

Con mucha gente a la vez, repartid los modelos. Si salta un `429`, espera a que termine alguna respuesta.

## Ajustar el razonamiento

Valores de `reasoning_effort`, de menos a más: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. Más razonamiento es más espera y más tokens. Sin indicar nada, todos razonan.

| Para... | Dónde |
| --- | --- |
| Un chat | *Controles del modelo > Controles > Parámetros Avanzados > Esfuerzo del Razonamiento* |
| Todos | `DEFAULT_MODEL_PARAMS={"reasoning_effort":"low"}` en el `.env` |
