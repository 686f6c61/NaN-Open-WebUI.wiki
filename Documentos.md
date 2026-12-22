## En un chat

Adjunta PDF, Word, Excel o texto con el botón `+` y pregunta. El modelo cita de dónde sale cada dato y avisa si falta algo o si las fuentes se contradicen.

Los `.doc` y `.ppt` antiguos no se leen: guárdalos como `.docx` y `.pptx`.

## Tenerlos siempre a mano

1. Entra en *Espacio de Trabajo > Conocimiento* y crea una colección.
2. Sube los documentos.
3. En cualquier chat, escribe `#` y elige la colección.

## PDF escaneados

Se leen con reconocimiento de texto. Hace más lenta la subida de los PDF grandes; se apaga con `PDF_EXTRACT_IMAGES=false`.

## Cómo busca

Combina palabras exactas y significado (`qwen3-embedding`), y ordena los resultados con `rerank`, los dos de NaN. Los textos se envían a NaN para procesarlos; los ficheros se guardan en tu volumen de datos.

Si subir un documento grande falla con `429` en `/v1/embeddings`, revisa que *Ajustes > Documentos* tenga el tamaño de lote en 32.
