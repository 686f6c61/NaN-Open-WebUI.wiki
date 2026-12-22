## Hacer una copia

```bash
./backup.sh                     # en ./backups
./backup.sh /var/backups/nan    # en otra carpeta
```

Para la web unos segundos, guarda cuentas, chats, ajustes y documentos en un `.tar.gz` que solo tú puedes leer, y la vuelve a arrancar aunque algo falle.

No copia los modelos descargados en la caché, que se bajan solos otra vez, ni el `.env`. Guarda el `.env` aparte.

## Los ficheros del terminal

Van en otro volumen:

```bash
VOLUME=nan-open-terminal-data SERVICE=open-terminal ./backup.sh /var/backups/nan-terminal
```

## Copia automática

Cada día a las 4:00, borrando las de más de 14 días:

```cron
0 4 * * * cd /opt/NaN-Open-WebUI && KEEP_DAYS=14 ./backup.sh /var/backups/nan >> /var/log/nan-backup.log 2>&1
```

Lleva las copias a otra máquina: si pierdes el servidor, pierdes también las que estén en él.

## Restaurar

```bash
./restore.sh backups/nan-AAAA-MM-DD_HHMMSS.tar.gz
```

**Sustituye todos los datos actuales.** Comprueba antes que la copia es válida, te pide escribir `restaurar` y guarda el estado actual en `backups/antes-de-restaurar/`, por si quieres deshacerlo.

Para los ficheros del terminal:

```bash
VOLUME=nan-open-terminal-data SERVICE=open-terminal CHECK_FILE= ./restore.sh /var/backups/nan-terminal/nan-....tar.gz
```

Prueba a restaurar una vez antes de necesitarlo.
