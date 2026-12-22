El modelo tiene un terminal propio, [Open Terminal](https://github.com/open-webui/open-terminal), en un contenedor aparte. Con él crea ficheros de verdad. Viene encendido y no hay que instalar nada.

![Word creado con el terminal, abierto en una pestaña](https://raw.githubusercontent.com/686f6c61/NaN-Open-WebUI/main/assets/terminal-word.jpg)

## Qué puedes pedir

Las **skills** son instrucciones expertas para cada tipo de encargo. Hay 39 y el modelo carga la que necesita.

| Para conseguir... | Pide algo como | Skill |
| --- | --- | --- |
| Un Word | «Hazme un informe en Word de una página sobre...» | `minimax-docx` |
| Un PowerPoint | «Hazme una presentación de 6 diapositivas que explique...» | `pptx-generator` |
| Un Excel con fórmulas | «Hazme un Excel para controlar el consumo mensual» | `minimax-xlsx` |
| Un PDF con diseño | «Hazme una guía rápida en PDF» | `minimax-pdf` |
| Una web | «Crea una landing para presentar...» | `design-taste-frontend` |
| Una presentación web | «Hazme una presentación en HTML para una charla» | `frontend-slides` |
| Un cartel | «Diseña un cartel vertical en PNG» | `canvas-design` |
| Un tema visual | «Aplica una paleta y unas tipografías a esta página» | `theme-factory` |
| Un diagrama de arquitectura | «Haz un diagrama de cómo se conectan...» | `archify` |
| Un organigrama editable | «Hazme en draw.io el organigrama» | `drawio` |
| Un vídeo | «Crea un vídeo de 15 segundos, horizontal y sin voz» | `hyperframes` y 20 más |
| Textos comerciales | «Escribe el texto de una página que invite a...» | `copywriting` |
| Corregir un texto | «Corrige este texto sin cambiar los datos» | `copy-editing` |
| Un texto menos artificial | «Haz que suene natural» | `humanizer` |
| Publicaciones | «Escribe 3 publicaciones para LinkedIn» | `social` |
| Correos | «Escribe 3 correos de bienvenida» | `emails` |
| Un plan de contenidos | «Hazme un plan de un mes» | `content-strategy` |
| Un acta | «Haz el acta con estas notas: ...» | `meeting-notes` |
| Español cuidado | Se aplica a los textos | `escritura-es` |

El origen, la licencia y las pruebas de cada una están en [skills/README.md](https://github.com/686f6c61/NaN-Open-WebUI/blob/main/skills/README.md).

## Cuánto tarda

| Encargo de prueba | Modelo | Tiempo |
| --- | --- | --- |
| Informe breve en Word | `qwen4-35b-a3b` | 75 s |
| Presentación de 6 diapositivas | `qwen3.8-flash` | unos 11 min |
| Excel de presupuesto, 303 fórmulas | `qwen3.8-flash` | unos 15 min |
| Vídeo de 15 segundos | `deepseek-v4-flash` | 17 min |
| Web de una panadería | `qwen3.8-flash` | unos 70 min |

Para encargos largos usa `deepseek-v4-flash`: en las pruebas fue más rápido y no inventó datos. El Word breve es de diciembre de 2026; el resto, de octubre.

## Descargar lo creado

El fichero se abre en una pestaña junto al chat, con la descarga arriba a la derecha. Para verlos todos: `+` de la barra de pestañas, *Archivos*.

- **Un fichero:** menú `⋯`, *Descargar*.
- **Una carpeta:** entra en ella y usa *Acciones > Descargar*. Sale un ZIP.

## Qué se conserva

| | Al recrear el contenedor |
| --- | --- |
| Ficheros en `/home/user` | Se conservan |
| Lo instalado con `pip` | Se conserva |
| Lo instalado con `apt` | Se pierde |

Para paquetes fijos: `OPEN_TERMINAL_PACKAGES`, `OPEN_TERMINAL_PIP_PACKAGES` y `OPEN_TERMINAL_NPM_PACKAGES`. Al cambiar los dos con valor de serie (`PACKAGES` y `NPM_PACKAGES`), conserva lo que ya traen, porque lo usan las skills.

## Quién puede usarlo

Solo los administradores, salvo que des permiso a un grupo: [Usuarios y permisos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Usuarios-y-permisos). Es una shell real, con `sudo` dentro de su contenedor y salida a internet: [Seguridad](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Seguridad).

## Apagarlo

1. Comenta en el `.env` las líneas `COMPOSE_PROFILES=terminal` y `TERMINAL_SERVER_CONNECTIONS=...`.
2. Para el contenedor, porque comentar la línea no lo detiene. Los ficheros se conservan:

   ```bash
   docker compose --profile terminal rm -sf open-terminal
   docker compose up -d
   ```

3. Si la instalación ya tenía datos, quita también la conexión en *Ajustes > Integraciones > Máquinas*.
