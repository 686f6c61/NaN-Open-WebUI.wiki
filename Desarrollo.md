## Probar un cambio

```bash
docker build -t nan-open-webui:ci .
python3 -m unittest discover -s .github/scripts/tests    # pruebas del actualizador
.github/scripts/smoke-test.sh nan-open-webui:ci          # levanta todo y lo comprueba
```

La prueba de humo usa una clave ficticia, no llama a NaN y no toca tu instalación: crea su propio proyecto, volúmenes y puerto, y los borra al acabar.

## Qué hace GitHub

| Cuándo | Resultado |
| --- | --- |
| Pull request | Construye y prueba. No publica |
| Cambio en `main` | Publica las etiquetas `main` y `sha-...` |
| Etiqueta `vX.Y.Z` | Publica la versión y `latest`, y crea la release |

Si las pruebas fallan, no se publica nada.

## Publicar una versión

1. Actualiza `VERSION`, `OPENWEBUI_IMAGE` en los compose y en `.env.example`, y la documentación.
2. Añade al `CHANGELOG.md` una sección con esta cabecera exacta, de la que sale el texto de la release:

   ```text
   ## vX.Y.Z - AAAA-MM-DD - Título
   ```

3. Abre una pull request y fusiónala con las pruebas en verde.
4. Crea y sube la etiqueta: `git tag -a vX.Y.Z -m vX.Y.Z && git push origin vX.Y.Z`.

## Subir las aplicaciones de base

El flujo [Actualizar apps upstream](https://github.com/686f6c61/NaN-Open-WebUI/actions/workflows/update-apps.yml) busca versiones nuevas de Open WebUI, SearXNG y Open Terminal, y abre una pull request por cada una. Se lanza a mano y tiene un modo de solo comprobar.

Para verlo en tu equipo sin cambiar nada:

```bash
DRY_RUN=1 .github/scripts/update-app.sh openwebui    # o searxng, o terminal
```

HyperFrames va aparte: hay que subir a la vez sus skills y `hyperframes@...` en los compose.

## Secretos

Nunca en el repositorio ni en la imagen. Revisa el diff antes de cada subida: [AGENTS.md](https://github.com/686f6c61/NaN-Open-WebUI/blob/main/AGENTS.md).

## Esta wiki

Las capturas se cargan desde `assets/` del repositorio. Al cambiar una función, actualiza a la vez el repositorio y la página de aquí.
