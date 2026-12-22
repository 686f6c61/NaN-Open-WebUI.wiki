Cómo publicarlo con tu dominio y HTTPS. Los ejemplos usan `chat.tudominio.com`.

```text
internet --> proxy con HTTPS --> 127.0.0.1:3000 (nan-open-webui)
                                      |-- searxng         (red interna)
                                      |-- open-terminal   (red interna)
```

## 1. Prepara el servidor

- Instala Docker y entra por SSH con llave.
- Abre solo los puertos 22, 80 y 443.
- Apunta el DNS del dominio al servidor.

## 2. Instala

```bash
git clone https://github.com/686f6c61/NaN-Open-WebUI.git
cd NaN-Open-WebUI
./setup.sh
```

En el `.env`:

```ini
NAN_API_KEY=sk-tu-key-de-nan
WEBUI_BIND=127.0.0.1
WEBUI_URL=https://chat.tudominio.com
CORS_ALLOW_ORIGIN=https://chat.tudominio.com
```

Y arranca con `docker compose up -d`.

## 3. Pon HTTPS delante

**Con Caddy**, que saca los certificados solo:

```text
chat.tudominio.com {
    reverse_proxy 127.0.0.1:3000
}
```

**Con Nginx** y certbot:

```nginx
server {
    server_name chat.tudominio.com;
    client_max_body_size 50m;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

No quites `X-Forwarded-Proto`: las sesiones por HTTPS dependen de esa cabecera. Caddy la envía solo.

## 4. Crea tu cuenta

Entra en `https://chat.tudominio.com` **nada más arrancar** y crea la cuenta de administrador.

## Con Coolify

Despliega `docker-compose.coolify.yml`. No publica puertos y toma la configuración de las variables del panel; `WEBUI_URL` es obligatoria.

Coolify no conserva los ficheros del repositorio, así que copia una vez `searxng/settings.yml` a la carpeta de la aplicación (`/data/coolify/applications/<uuid>/searxng/settings.yml`). Sin él, la búsqueda web falla con `403`.

## Antes de darlo por terminado

- [ ] `docker ps` muestra `127.0.0.1:3000->8080`
- [ ] HTTPS funciona y el puerto 80 redirige al 443
- [ ] `WEBUI_URL` y `CORS_ALLOW_ORIGIN` llevan tu dominio
- [ ] El registro está cerrado o con aprobación
- [ ] La imagen va fijada a una versión, no a `latest`
- [ ] Hay copias automáticas y has restaurado una: [Copias de seguridad](https://github.com/686f6c61/NaN-Open-WebUI/wiki/Copias-de-seguridad)
- [ ] El `.env` tiene permisos `600`
