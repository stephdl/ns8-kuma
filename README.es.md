# ns8-kuma

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

[Uptime Kuma](https://github.com/louislam/uptime-kuma) para NethServer 8: una herramienta de
monitorización autoalojada para sitios web, puertos, servidores de correo y certificados.

Este módulo nació como un fork de [mrmarkuz/ns8-uptime-kuma](https://github.com/mrmarkuz/ns8-uptime-kuma).
Tiene su propio nombre, `kuma`, para que ambos módulos se puedan instalar en el mismo clúster.

## Instalación

    add-module ghcr.io/stephdl/kuma:latest 1

La salida muestra el nombre de la instancia, por ejemplo `kuma1`.

## Configuración

Abra la página Ajustes de la aplicación en la administración del clúster y defina:

- el nombre de host (FQDN) de la interfaz web, con un certificado Let's Encrypt opcional
- el nombre de usuario y la contraseña del administrador de Uptime Kuma, que solo se piden la
  primera vez
- en Avanzado, las alertas por correo enviadas a través del smarthost del clúster

Los mismos ajustes desde la línea de comandos:

    api-cli run module/kuma1/configure-module --data '{
      "host": "kuma.example.org",
      "lets_encrypt": false,
      "admin_username": "admin",
      "admin_password": "Example,Pass1",
      "smtp_enabled": true,
      "notification_emails": ["admin@example.org", "ops@example.org"]
    }'

`host` es obligatorio. `admin_username` y `admin_password` van juntos. Los demás campos conservan su
valor actual cuando se omiten. HTTP siempre se redirige a HTTPS.

### Base de datos

Uptime Kuma guarda sus datos en un contenedor MariaDB 11.4 LTS gestionado por el módulo.
El módulo pasa los ajustes de la base de datos a Uptime Kuma, por lo que su primer arranque no
pide ninguna base de datos.
SQLite y la MariaDB integrada de Uptime Kuma no son compatibles.

### Administrador

El módulo crea el administrador mediante la API de instalación de Uptime Kuma en la primera
configuración.
La página Ajustes pide al menos 8 caracteres con minúscula, mayúscula, número y símbolo.
La API solo rechaza lo que Uptime Kuma considera demasiado débil: menos de 6 caracteres, o un
único tipo de carácter.
Una vez que el administrador existe, la página Ajustes muestra su nombre en modo de solo lectura.
Cambie el nombre de usuario o la contraseña desde la página web de Uptime Kuma.

### Alertas por correo

Cuando el clúster tiene un smarthost (Configuración > Notificaciones de correo electrónico), se puede
activar el interruptor "Enviar alertas a través del smarthost del clúster", con uno o varios
destinatarios. El interruptor no se puede activar mientras el clúster no tenga un smarthost. Los
destinatarios se escriben uno por línea. También se aceptan comas y espacios.

El módulo mantiene entonces en Uptime Kuma una notificación llamada "NethServer smarthost":

- es la notificación predeterminada, asociada a todos los monitores existentes en el momento de
  su creación
- sus ajustes SMTP siguen al smarthost del clúster, y cambian cuando cambia el smarthost
- se elimina cuando se desactiva el interruptor o el smarthost del clúster, y se vuelve a
  crear cuando el smarthost vuelve a estar disponible
- las alertas se envían desde `kuma@<domain>`, donde el dominio es el nombre de host sin su primera
  etiqueta (`kuma.example.org` envía desde `kuma@example.org`), por lo que el smarthost debe aceptar
  ese remitente

Edite el smarthost en NethServer, no esta notificación en Uptime Kuma: la siguiente sincronización
la sobrescribe. Las demás notificaciones, por ejemplo Telegram, se añaden desde la página web de
Uptime Kuma y nunca se tocan.

### CrowdSec

CrowdSec puede bloquear las direcciones que intentan adivinar una contraseña de Uptime Kuma. No está
activo de forma predeterminada.

Instale el módulo CrowdSec en el mismo nodo, abra su página Collections y active
`timokoessler/uptime-kuma` (botón "Enable"). CrowdSec ignora las direcciones privadas de forma
predeterminada, por lo que una prueba desde la red local no provoca ningún bloqueo.

CrowdSec necesita la dirección real del cliente en los registros. Por eso el módulo activa el ajuste
"Proxy de Confianza" de Uptime Kuma en cada arranque. No lo desactive.

## Copia de seguridad, restauración y clonación

La copia de seguridad guarda `state/database.env`, el volumen `kuma-data` y un `mariadb-dump` de la
base de datos (`state/kuma.sql`, generado por `module-dump-state` y eliminado después de la copia de
seguridad). El volumen `mariadb-data` en sí no se guarda. La copia de seguridad falla con un mensaje
claro cuando el contenedor MariaDB no está en ejecución.

Una restauración carga el volcado en un nuevo volumen MariaDB y después reconfigura el módulo con
el nombre de host y los ajustes de correo guardados. El administrador vuelve con la base de datos. Una
restauración falla si la copia de seguridad no tiene volcado.

Una clonación copia el estado y los volúmenes, y después reconfigura el módulo del mismo modo. El
clon conserva el nombre de host del origen: cámbielo antes de usar ambas instancias.

Let's Encrypt queda siempre desactivado después de una clonación, un traslado o una restauración,
porque el DNS puede seguir apuntando al otro nodo. Vuelva a activarlo en la página Ajustes.

## Actualización

`update-module` instala la nueva imagen y reinicia los tres servicios. Los datos permanecen en los volúmenes `mariadb-data` y `kuma-data`.

Renovate mantiene MariaDB en la rama 11.4 LTS: pasar a otra versión mayor requiere un volcado y
una restauración.

## Servicios

| Unidad | Contenedor | Función |
| --- | --- | --- |
| `kuma.service` | pod `kuma` | Pod de Podman, publica Uptime Kuma en el puerto TCP del módulo |
| `kuma-mariadb.service` | `kuma-mariadb` | MariaDB 11.4, volumen `mariadb-data` |
| `kuma-app.service` | `kuma-app` | Uptime Kuma 2.x, volumen `kuma-data` |

Cada vez que pulsa Guardar en la página Ajustes se reinician los tres servicios.

Comandos útiles:

    runagent -m kuma1 systemctl --user status kuma-app.service
    api-cli run module/kuma1/get-configuration

## Desinstalación

    remove-module --no-preserve kuma1

## Pruebas

La suite de [Robot Framework](https://robotframework.org/) de `tests/` se ejecuta en la CI QEMU de
NethServer después de cada publicación de imagen, en Rocky Linux 9 y Debian 13. Instala y configura
una instancia, comprueba el administrador, MariaDB, HTTPS, los ajustes de correo, el volcado de la
copia de seguridad y un clon, hace capturas de pantalla de la interfaz y después elimina la
instancia. El escenario de actualización está desactivado hasta que el módulo se publique en un
repositorio.

Para ejecutarla contra un nodo de pruebas, use el ejecutor compartido de ns8-github-actions:

    curl -sSL https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh -o /tmp/test-module.sh
    SSH_KEYFILE=~/.ssh/id_rsa RUN_UI_TESTS=false bash /tmp/test-module.sh <NODE_ADDR> ghcr.io/stephdl/kuma:latest

## Desarrollo de la interfaz

La interfaz se construye con Vue 2, ns8-ui-lib 2 y yarn 4 (fijado en `ui/package.json`, activado
con corepack). `build-images.sh` la construye en un contenedor `node:26-slim`, con corepack
instalado desde npm.

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués y euskera, en
`ui/public/i18n/<lang>/translation.json`. Este README está traducido al francés, español, italiano
y alemán, en `README.<lang>.md`.
