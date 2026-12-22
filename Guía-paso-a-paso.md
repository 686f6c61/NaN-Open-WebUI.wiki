Para instalarlo sin saber nada de Docker. Cuenta con unos 15 minutos.

## 1. Instala Docker

**Windows o Mac:** descarga [Docker Desktop](https://www.docker.com/products/docker-desktop/), instálalo y déjalo abierto. Tiene que estar abierto siempre que uses el chat.

**Linux (Ubuntu o Debian):**

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Después cierra la sesión del equipo y vuelve a entrar.

## 2. Consigue tu clave de NaN

En [cloud.nan.builders](https://cloud.nan.builders), entra en *Settings > API Keys* y crea una. Empieza por `sk-`. Es privada: no la compartas.

## 3. Descarga el proyecto

[Descarga el ZIP](https://github.com/686f6c61/NaN-Open-WebUI/archive/refs/heads/main.zip) y descomprímelo en un sitio fácil de encontrar.

## 4. Pon tu clave

### En Mac o Linux

Abre un terminal dentro de la carpeta y ejecuta:

```bash
./setup.sh
```

Se crea un fichero `.env`. Ábrelo con un editor de texto, pon tu clave en `NAN_API_KEY=` y guarda. Los ficheros que empiezan por punto están ocultos: en Mac se ven con `Cmd + Mayús + .` y en la mayoría de Linux con `Ctrl + H`.

### En Windows

1. Haz una copia de `.env.example` y llámala `.env`, sin nada delante ni `.txt` detrás.
2. Ábrela con el Bloc de notas y pon tu clave en `NAN_API_KEY=`.
3. Abre PowerShell y ejecuta esta línea **tres veces**. Cada vez sale un secreto distinto:

   ```powershell
   $b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); ($b | ForEach-Object { $_.ToString("x2") }) -join ""
   ```

4. Pega cada uno en su sitio:

   | Secreto | Dónde |
   | --- | --- |
   | Primero | `WEBUI_SECRET_KEY=` |
   | Segundo | `SEARXNG_SECRET=` |
   | Tercero | `OPEN_TERMINAL_API_KEY=` y también en `TERMINAL_SERVER_CONNECTIONS`, en lugar de `PON_AQUI_OPEN_TERMINAL_API_KEY` |

5. Guarda.

En el `.env` no pongas comillas ni espacios alrededor de la clave: `NAN_API_KEY=sk-tu-clave`.

## 5. Arranca

Abre un terminal dentro de la carpeta. En Windows 11: clic derecho, *Abrir en Terminal*. Ejecuta:

```bash
docker compose up -d
```

La primera vez tarda unos minutos, porque descarga las aplicaciones.

## 6. Entra

Abre **http://localhost:3000** y crea tu cuenta. La primera es la de administrador.

Ya puedes chatear: [Primeros pasos](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Primeros-pasos).

## Apagar y encender

```bash
docker compose down     # apagar; no borra nada
docker compose up -d    # encender
```

Encender no actualiza: para eso, [Actualizar](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Actualizar).

Si algo falla, mira la [Solución de problemas](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Soluci%C3%B3n-de-problemas).
