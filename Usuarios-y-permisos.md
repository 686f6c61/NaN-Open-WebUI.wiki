## Dar de alta a alguien

El registro viene cerrado. Las cuentas las crea el administrador en *Ajustes > Usuarios*, botón `+`.

La primera cuenta que se crea es la de administrador. Hazlo nada más arrancar: hasta entonces, cualquiera que llegue a la dirección podría crearla.

## Dejar que se registren solos

En el `.env`, `ENABLE_SIGNUP=true` y después `docker compose up -d`. Si la instalación ya tenía datos, enciende *Ajustes > Autenticación > Nuevos Registros*.

| `DEFAULT_USER_ROLE` | Qué pasa con cada registro |
| --- | --- |
| `pending` (de serie) | Espera a que lo apruebes |
| `user` | Entra directamente |

## Permisos

| Quiero... | Dónde |
| --- | --- |
| Reservar un modelo a un grupo | *Ajustes > Modelos*, con `BYPASS_MODEL_ACCESS_CONTROL=false` (de serie) |
| Dar el terminal a un grupo | *Ajustes > Integraciones > Máquinas*, editar Open Terminal, *Acceso* |
| Crear grupos | *Ajustes > Grupos* |

Piénsalo antes de dar el terminal: quien lo usa ejecuta órdenes en un contenedor compartido.

## Una sola clave para todos

Todo el consumo sale de tu cuenta de NaN, y también se comparten sus límites. *Ajustes > Analíticas* muestra los tokens de cada persona. Ya no se puede poner una clave por usuario desde la web: Open WebUI lo retiró en la 0.13.4.

## Más de 50 usuarios

La licencia de Open WebUI no permite cambiar su logo en instalaciones con más de 50 usuarios en 30 días sin permiso por escrito. En ese caso, pon `NAN_LOGO=false`.
