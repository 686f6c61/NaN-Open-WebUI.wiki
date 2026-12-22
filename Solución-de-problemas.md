Primero mira los registros: `docker compose logs --tail 100 nan-open-webui`.

## Al arrancar

| Lo que ves | Causa y solución |
| --- | --- |
| `Falta NAN_API_KEY` | No hay `.env` o está vacío. Ejecuta `./setup.sh` y pon tu clave |
| `Falta SEARXNG_SECRET` | `.env` antiguo. Ejecuta `./setup.sh`: completa lo que falta y respeta lo demás |
| `port is already allocated` | El puerto 3000 está ocupado. Cambia `WEBUI_PORT` |
| Se queda esperando a SearXNG | Mira `docker compose logs searxng` |
| La web no carga (Windows o Mac) | Abre Docker Desktop y espera a que termine de arrancar |

## Modelos

| Lo que ves | Causa y solución |
| --- | --- |
| No aparece ningún modelo | Clave incorrecta. Pruébala con la orden de abajo |
| `402 You have used this period's credits` | Créditos agotados. Usa `qwen4-35b-a3b` o `gemma4` |
| `429 ... simultaneous requests` | Demasiadas a la vez con tu clave o en ese modelo: [Modelos y créditos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Modelos-y-cr%C3%A9ditos) |
| `401 ... does not have access` | Tu suscripción no incluye ese modelo. Quítalo en *Ajustes > Conexiones* |
| Error `524` en chats largos | NaN corta las respuestas que tardan demasiado. Abre un chat nuevo y pide que continúe |
| Cambio el `.env` y no pasa nada | El panel manda sobre el `.env`: [Configuración](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Configuraci%C3%B3n) |

```bash
curl https://api.nan.builders/v1/models -H "Authorization: Bearer TU_KEY"
```

## Acceso

| Lo que ves | Causa y solución |
| --- | --- |
| No entro desde otro equipo | `WEBUI_BIND=0.0.0.0` y `CORS_ALLOW_ORIGIN=http://IP-DEL-EQUIPO:3000` |
| Las respuestas no salen hasta recargar | Entras por una dirección que falta en `CORS_ALLOW_ORIGIN` |
| El micrófono no funciona | El navegador lo exige con HTTPS o en `localhost` |

## Imágenes, búsqueda y documentos

| Lo que ves | Causa y solución |
| --- | --- |
| Pido una imagen y responde texto | Enciende *Imagen* en el menú `+` y pide «genera una imagen de...» |
| Falla al generar | Revisa la membresía `inference-tier`, la cuota mensual y el tamaño: [Imágenes](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Im%C3%A1genes) |
| «No soporta imágenes» al adjuntar | Activa *Visión* para ese modelo en *Ajustes > Modelos* |
| La búsqueda da pocos resultados | Algún buscador está bloqueando: [Búsqueda web](https://github.com/686f6c61/NaN-Open-WebUI/wiki/B%C3%BAsqueda-web) |
| `403` al buscar, en Coolify | Falta `searxng/settings.yml`: [Servidor con dominio](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Servidor-con-dominio) |
| `429` en `/v1/embeddings` | Pon el tamaño de lote en 32 en *Ajustes > Documentos* |

## Terminal

| Lo que ves | Causa y solución |
| --- | --- |
| No aparece *Open Terminal* | Solo lo ven los administradores, salvo permiso: [Usuarios y permisos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Usuarios-y-permisos) |
| No aparece y soy administrador | Añádelo en *Ajustes > Integraciones > Máquinas*: `http://open-terminal:8000` y la clave `OPEN_TERMINAL_API_KEY` |
| `Could not fetch tool server spec` justo al arrancar | El terminal aún está arrancando. Se resuelve solo |

## ¿Sigue sin funcionar?

Abre una [incidencia](https://github.com/686f6c61/NaN-Open-WebUI/issues) con el mensaje exacto y tu versión. **Quita antes las claves** de lo que pegues.
