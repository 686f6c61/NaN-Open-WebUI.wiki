La versión va fijada en el `.env`: nada se actualiza solo. Lee antes el apartado «Cómo actualizar» de la [release](https://github.com/686f6c61/NaN-Open-WebUI/releases/latest).

## Pasos

```bash
./backup.sh                              # 1. copia de seguridad
git pull                                 # 2. ficheros nuevos
nano .env                                # 3. OPENWEBUI_IMAGE=ghcr.io/686f6c61/nan-open-webui:v1.1.0
docker compose up -d                     # 4. aplicar
docker compose logs -f nan-open-webui    # 5. mirar que arranca
```

Si tienes definidas `SEARXNG_IMAGE`, `OPEN_TERMINAL_IMAGE`, `OPEN_TERMINAL_PACKAGES` o las `SUBAGENTS_*`, compáralas con `.env.example` y `docker-compose.yml`.

## De la 1.0.x a la 1.1.0

- **Haz la copia.** La base de datos cambia y no se puede volver atrás sin restaurarla.
- **Todos tendrán que entrar de nuevo.**
- **Si no entras por `localhost`**, define `CORS_ALLOW_ORIGIN`.
- **Los ajustes guardados no cambian solos.** Ponlos en el panel:

| En *Ajustes* | Qué poner |
| --- | --- |
| *Conexiones* | Añadir `hy4-flash` y `qwen4-35b-a3b` |
| *Modelo del Sistema* | `qwen4-35b-a3b` |
| *Subagentes* | 4 a la vez y 4 en segundo plano |

- **Memorias en carpetas compartidas:** ahora las ven todos los que tienen acceso a la carpeta. Borra antes las que no quieras compartir.
- **Herramienta `consumo_nan`:** sustituye su código por el nuevo: [Consumo](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Consumo).

## Volver atrás

1. Pon la versión anterior en `OPENWEBUI_IMAGE`.
2. Restaura la copia que hiciste antes: `./restore.sh backups/nan-....tar.gz`.

No arranques la versión anterior con los datos ya migrados.
