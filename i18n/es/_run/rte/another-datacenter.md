---
layout: default
title: Otro centro de datos
parent: Runner de AnsibleForms
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Un runner en otro centro de datos
{: .no_toc }

Una guía: de un host vacío en otro centro de datos a su primer trabajo
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Para administradores: cuando a los hosts gestionados de un segundo centro de datos se debe llegar desde un runner de ese centro de datos, no desde el primero.

{: .note }
> **El camino fácil.** El [instalador](../installation/installer.html#a-runner) hace todos los pasos de abajo en el host del runner con un solo comando:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Añade `--join afj_...` para que se apruebe al momento. Esta guía hace lo mismo a mano con Docker o Podman, para que puedas ver cada parte y adaptarla a tu centro de datos.

---

## Qué tendrás al final

El controlador, su worker y su base de datos se quedan donde están, en el centro de datos 1. El centro de datos 2 recibe un host que ejecuta el [runner de AnsibleForms](runner/) en modo saliente (`RTE_MODE=outbound`, consulta [Modos](modes.html#outbound)): llama al controlador por HTTPS, mantiene un WebSocket abierto, se une como un runner propio, y ejecuta cada trabajo de los formularios que lo nombran en un contenedor nuevo propio, contra los hosts gestionados del centro de datos 2.

| Dónde | Qué se ejecuta allí | Habla con |
|---|---|---|
| Centro de datos 1 | Los nodos del controlador, el worker, la base de datos (como hasta ahora) | Nada nuevo: recibe el socket del runner en su dirección HTTPS habitual |
| Centro de datos 2, el host del runner | Docker o Podman, y el contenedor del runner | El controlador en `CONTROLLER_URL` por HTTPS, y el socket del motor en este host |
| Centro de datos 2, el contenedor de un trabajo | Uno por trabajo, de la imagen de un [entorno de ejecución](../runtime-environments.html), eliminado al terminar | Los hosts gestionados del centro de datos 2 |

El runner no guarda credenciales de la base de datos ni `ENCRYPTION_SECRET`, solo un token propio. Nada se conecta a él, así que no necesita ningún puerto abierto, ni nombre DNS, ni certificado. El controlador envía los playbooks, los inventories y las credenciales del trabajo, sellados, con cada trabajo (`RTE_FILES=transfer`, el valor predeterminado), así que el host no necesita una copia de ellos ni un disco compartido.

Todos los comandos de abajo se ejecutan en el host del runner como un usuario con `sudo`, salvo que se indique lo contrario. Lleva unos 20 minutos.

---

## 0. Antes de empezar

Reúne esto:

| Qué | De dónde sale |
|---|---|
| La dirección del controlador | `CONTROLLER_URL`: la dirección que la gente abre en el navegador, como `https://forms.example.com`, con su ruta base si la tiene |
| El certificado del controlador | Firmado por una CA pública, por una CA privada (necesitas su certificado, paso 5) o autofirmado |
| Un proxy | El `HTTPS_PROXY` que usa este centro de datos para llegar al centro de datos 1, si lo hay |
| El nombre del runner | Su nombre en **Conexiones > Runners**, con el que lo nombran los formularios en `runner:`, como `rte-dc2`: letras, dígitos y `_ . : @ -` |
| Un token de unión | Opcional: un [token de unión](../runners/list.html#join-tokens) (`afj_...`) aprueba el runner al momento. Sin él, lo aprueba un administrador (paso 8) |
| El acceso ssh | Una credencial SSH en **Conexiones > Credenciales** con la clave con la que inician sesión los playbooks (paso 3) |
| Las imágenes | De dónde las obtiene este host: `ghcr.io`, un registro propio o archivos traídos de otro host (paso 4) |

Usa un controlador con la 7.9.0 o posterior: desde esa versión elige la imagen de cada trabajo (consulta [Una imagen por trabajo](job-image.html)). Para crear un token de unión para este runner, un administrador llama una vez a la API (consulta [Tokens de unión](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Preparar el host

El runner arranca un contenedor por trabajo a través del socket del motor, así que el host necesita un motor de contenedores y nada más.

| Requisito | Por qué |
|---|---|
| Linux en **x86_64** (amd64) o **aarch64** (arm64) | La imagen del runner y las imágenes del RTE se publican para ambas |
| 2 CPU y 4 GB de memoria, o más | Se ejecutan a la vez hasta [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) trabajos (10), cada uno un contenedor con sus forks: dimensiónalo para ellos |
| 20 GB de disco libre | La imagen `-rte-full` ocupa unos 3,3 GB, más otra durante las actualizaciones, los archivos de trabajos que envía el controlador y los contenedores de los trabajos |
| Docker, o Podman con su socket | El runner arranca a través de él los contenedores de los trabajos |
| La hora sincronizada por NTP | Las horas de los trabajos se comparan con las del controlador |

No hace falta python ni ansible en el host: están en la imagen del entorno de ejecución, y el runner es un único binario de Go.

**Docker**, en Ubuntu o Debian (otras distribuciones: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, en RHEL, Rocky o Alma Linux, con el socket con el que habla el runner:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Con Podman, escribe `sudo podman` en lugar de `docker` y `sudo podman-compose` en lugar de `docker compose` en todos los comandos de abajo: el runner usa el Podman de root a través de `/run/podman/podman.sock`, y por tanto las imágenes que tiene el Podman de root. El paso 6 muestra qué más cambia.

---

## 2. Red y cortafuegos

El runner y sus trabajos abren ellos mismos todas las conexiones. Nada llega al host desde fuera:

| Desde | Hacia | Puerto | Por qué |
|---|---|---|---|
| El contenedor del runner | El controlador, en `CONTROLLER_URL` (a través de `HTTPS_PROXY` si está definido) | El puerto del controlador, `443` detrás de la mayoría de los proxies | El socket por el que pasan los trabajos, sus archivos y su salida |
| Los contenedores de los trabajos, a través del host | Los hosts gestionados del centro de datos 2 | ssh (`22`), WinRM, sus APIs | Los playbooks se ejecutan desde aquí |
| Docker o Podman en el host | `ghcr.io`, o tu propio registro | `443` | Para descargar las imágenes, salvo que vengan de un archivo (paso 4) |

No abras ningún puerto de entrada para el runner. Su `PORT` (`8000`) solo sirve `/live` y `/ready`, para las sondas de este host. Las descargas son del motor, no del runner: un proxy para ellas se define en Docker o Podman, no en los ajustes del runner.

El runner llama a `CONTROLLER_URL` con `/api/v2/rte/socket` añadido, como WebSocket. Un proxy inverso delante del controlador debe dejar pasar el upgrade para esa ruta (consulta [WebSockets de los runners](../production/reverse-proxy.html#runner-websockets)). Comprueba desde aquí que el controlador responde:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Carpetas

Todo vive en `/opt/af-rte`. El runner se ejecuta como el usuario `node` (uid 1000), así que sus datos pertenecen a ese uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Carpeta | En el runner | Contiene |
|---|---|---|
| `data/` | `/app/dist/persistent` | El spool (`rte-spool`: la salida y el final de cada trabajo hasta que el controlador los guarda), los archivos de trabajos que envió el controlador (`rte-files`), una CA privada |
| `data/ssh/` | `/home/node/.ssh` en cada trabajo | El `known_hosts` de los playbooks, y un archivo de clave si usan uno |
| `data/ansible/` | `/etc/ansible/roles` y `/etc/ansible/collections` en cada trabajo | Roles y colecciones propios, montados en lugar de incluidos en la imagen |

Mantén `data/` en el host: un runner reiniciado sigue enviando lo que el controlador no había guardado, y conserva su caché de archivos de trabajos. Los trabajos reciben las carpetas `ssh` y `ansible` a través de [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), definido en el paso 5.

**Clave ssh.** El contenedor de un trabajo arranca vacío, así que la clave llega con el trabajo: una credencial SSH que inicia sesión con una **Clave privada**, nombrada en el `ansibleCredentials` del formulario, llega solo al playbook de ese trabajo (consulta [La clave privada de una credencial SSH](../credentials/types.html#an-ssh-credentials-private-key)). Entrega su mitad pública a los hosts gestionados, y guarda aquí sus claves de host, para que ssh confíe en ellos:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Una clave guardada como archivo, como la tenía un runner de Node, también va en `data/ssh/`, y cada trabajo la encuentra en `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Después entrégalo todo al uid 1000, con la clave legible solo por su propietario:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Las imágenes

El host necesita dos imágenes: la del propio runner, y el entorno de ejecución en el que corren sus trabajos.

| Imagen | Qué es |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | El runner: un único binario de Go sobre Alpine, sin python ni ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Un entorno de ejecución: python, ansible-core y las colecciones que usan los playbooks (consulta [Qué contiene](images.html)) |

Antes de cada trabajo, el runner hace que el motor descargue la imagen del trabajo, solo cuando el host no la tiene: una imagen que ya está en el host se usa tal cual. La imagen de un trabajo es la que nombra su formulario, si no la **Imagen predeterminada** de la página de su runner, y si no el `RTE_IMAGE` del runner (paso 5).

### Opción A: las imágenes publicadas
{: .no_toc }

Las dos están en el GitHub Container Registry, son públicas y no requieren inicio de sesión. Usa el mismo entorno de ejecución que en el centro de datos 1. `:7` sigue la última versión 7, igual que el `:7` del controlador:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Un host sin acceso a internet obtiene las dos de otro que las tenga, en un solo archivo:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Carga también cada imagen que nombran los formularios del centro de datos 2: el `rte-core` de un formulario es `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, y un trabajo cuya imagen no tiene el host falla cuando el motor no puede descargarla. O sube las imágenes una vez a tu propio registro con `docker tag` y `docker push`, y usa esos nombres en los pasos siguientes.

### Opción B: tu propio entorno de ejecución
{: .no_toc }

Cuando los playbooks del centro de datos 2 necesitan colecciones o librerías de python que les faltan a las imágenes publicadas (las de VMware para el vCenter de este centro de datos, por ejemplo), construye un entorno de ejecución y súbelo a un registro al que llegue este host. Hay dos maneras:

| Manera | Cómo | Cómo lo obtiene un trabajo |
|---|---|---|
| En el Diseñador | Descríbelo en **Entornos de ejecución**; un [builder](builder.html) lo construye y lo sube a un [registro](../registries.html) | Un formulario lo nombra con `executionEnvironment`, o lo hace la **Imagen predeterminada** de la página del runner. El runner lo descarga con el inicio de sesión del registro, enviado sellado con el trabajo |
| Un Dockerfile | Construye sobre `ansibleforms-rte-core:7`, como abajo, y súbelo a tu propio registro | Su nombre como `RTE_IMAGE` (paso 5), para cada trabajo de este runner cuyo formulario no nombra ninguna imagen |

Un Dockerfile con las colecciones y las librerías de python de este centro de datos:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

El runner descarga `RTE_IMAGE` sin un inicio de sesión propio: desde un registro privado, haz `docker login` y `docker pull` en este host una vez, y de nuevo tras cada reconstrucción. Sin conexión, usa `docker save` y `docker load` como en la opción A. Consulta [En el Diseñador](designer.html) e [Imágenes privadas](job-image.html#private-images) para el resto.

---

## 5. Ajustes

Un [`RTE_TOKEN`](runner/settings.html#the-controller) nuevo y propio, de al menos 16 caracteres. Es la contraseña de este runner: el controlador lo guarda en la credencial AnsibleForms del runner, y sella con él los secretos de cada trabajo.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| Variable | Significado |
|---|---|
| `RTE_MODE` | `outbound`, el valor predeterminado: el runner llama al controlador |
| `CONTROLLER_URL` | La dirección del controlador, `http://` o `https://`, con su ruta base si la tiene |
| `RTE_NAME` | El nombre de su runner. Sin definir: `rte-<hostname>-<port>`, que cambia con el contenedor |
| `RTE_TOKEN` | Su propio token, de al menos 16 caracteres. Guárdalo: el runner inicia sesión con él a partir de ahora |
| `RTE_JOIN_TOKEN` | Opcional: un token de unión, que solo se usa mientras su runner aún no existe o espera aprobación |
| `RTE_IMAGE` | La imagen de un trabajo cuyo formulario y página del runner no nombran ninguna. Sin definir: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Patrones de las imágenes que puede nombrar un trabajo, separados por comas. Vacío: cualquier imagen que envíe el controlador |
| `RTE_JOB_MOUNTS` | Carpetas que recibe cada trabajo, `runner path:job path`, de solo lectura salvo con `:rw`. El runner encuentra la carpeta del host tras su propia ruta |

Añade estas cuando la red lo requiera:

| Variable | Cuándo |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | El runner llega al controlador a través de un proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. A un host que figure en `NO_PROXY` (separados por comas, `.example.com` para un dominio) se le llama directamente |
| `NODE_EXTRA_CA_CERTS` | El certificado del controlador procede de una CA privada: pon el certificado de la CA en `/opt/af-rte/data/certificates/ca.pem` y define `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` acepta cualquier certificado del controlador, incluido uno autofirmado. Solo dentro de una red de confianza: es preferible `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` por defecto, `debug` mientras buscas un problema, `warning` o `error` para menos |

Todos los ajustes que lee el runner están en [Ajustes](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` y `RTE_FILES` también se pueden definir después en la página de su runner, igual que su **Imagen predeterminada**: un valor allí prevalece sobre la variable (consulta [La pestaña Configuración](../runners/runner-page.html#the-settings-tab)).

---

## 6. Arrancarlo

Un archivo compose guarda toda la definición junto a los ajustes. El runner recibe el socket de Docker, y su grupo para abrirlo:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

Docker lo vuelve a arrancar tras un reinicio del host (`unless-stopped`), y la imagen se comprueba a sí misma con `ansibleforms-rte-runner health`. El socket da al runner los derechos de Docker en este host: trata el contenedor del runner con el mismo cuidado que el del controlador.

Con Podman, el mismo archivo con estos cambios (consulta [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` en `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` en lugar del socket de Docker
- `DOCKER_GID` a partir de `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman no tiene un demonio que lo arranque tras un reinicio
- Con SELinux en modo enforcing: `:Z` en `./data`, y `security_opt: [label=disable]` para el socket

Sin compose, el mismo contenedor en un solo comando:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Comprobarlo en el host

El estado del contenedor, su log y su disponibilidad indican si el runner ha llegado al controlador:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

El log muestra cómo el runner arranca, llama al controlador y se conecta, cada línea tras su hora:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Sin token de unión, una línea más indica que está esperando, con la huella de su token. Anota esa huella: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` responde `503` con `not connected to the controller` hasta que el socket está abierto. El healthcheck solo indica que el proceso escucha.

---

## 8. Aprobarlo

Sin token de unión, el runner ha pedido unirse: **Conexiones > Runners** muestra un aviso naranja sobre la lista, **1 Runner espera aprobación**. Ábrelo, comprueba que la **Huella** es la del log del runner y que el **Modo** dice Saliente, y después pulsa **Aprobar** (consulta [Aprobar un runner](../runners/list.html#approving-a-runner)). Una solicitud que nadie atiende en 24 horas se elimina, y el runner vuelve a pedirlo la próxima vez que llame al controlador.

Con un token de unión, el runner se aprueba al momento y su descripción nombra el token de unión. En ambos casos el controlador guarda el token del runner en una credencial AnsibleForms nueva, `rte-dc2-rte`, y a partir de ahí el runner inicia sesión con su propio `RTE_TOKEN`: `RTE_JOIN_TOKEN` ya no se usa, y puedes quitarlo de `runner.env`.

---

## 9. Comprobarlo en AnsibleForms

La entrada del runner en **Conexiones > Runners** muestra si está conectado y en qué imágenes corren sus trabajos:

1. **Conexiones > Runners** lista el runner `rte-dc2`, de tipo AnsibleForms. Activa **Columnas > Conexión** para ver **Conectado** en la lista
2. Ábrelo. Su pestaña **Configuración** muestra **Modo** Saliente y el distintivo **Conexión** en **Conectado**; al pasar el ratón nombra el nodo del controlador que tiene el socket, la versión del runner y cuántos de sus trabajos se están ejecutando
3. En la misma pestaña, **Imagen predeterminada** se queda en **Su propia imagen (RTE_IMAGE)**, o nombra otra imagen para los trabajos de este runner
4. Pulsa **Probar conexión**: dice **La conexión con el runner es correcta**. No llama a nada: lee qué nodo del controlador tiene el socket del runner (`runner_leases`) y comprueba el contrato que habló el runner al conectarse
5. Dale una descripción, como *Centro de datos 2*
6. Deja **Predeterminado** en el runner del centro de datos 1, salvo que todos los formularios de playbook sin `runner:` deban ejecutarse en el centro de datos 2

La página **Estado** lista el nuevo runner con su versión, junto a los demás.

---

## 10. Un primer trabajo

Prueba todo el recorrido con un playbook que no cambia nada. Añade `ping-dc2.yaml` a los playbooks del controlador, como en el centro de datos 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Después añade en el diseñador un formulario que nombre el nuevo runner, y la credencial SSH del paso 3:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

Lánzalo. La salida empieza con `ok: [Running on runner rte-dc2 (outbound)]`, muestra `pong` para cada host, y el trabajo termina con éxito; su página muestra la **Imagen** en la que corrió. Mientras se ejecuta, `docker ps --filter label=ansibleforms.job` en el host lista el contenedor del trabajo, y el runner elimina ese contenedor cuando el trabajo ha terminado.

El controlador envía la carpeta de playbooks y el inventory con el trabajo, y el runner los guarda por su hash, así que una carpeta sin cambios nunca se envía dos veces. Una carpeta mayor que [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 por defecto) no se envía: el trabajo falla e indica el motivo.

---

## 11. Enviarle los formularios

Un formulario se ejecuta en el runner que nombra, así que añade la misma línea a cada formulario del centro de datos 2, y su entorno de ejecución si lo necesita:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Consulta [Runners](../runners.html) para el runner predeterminado y los demás tipos de runner.

---

## Cuando algo falla

El runner escribe en `docker logs` a partir de `notice`, incluida una llamada fallida con su causa, repetida cada 5 minutos mientras dura. Para ver más, define `LOG_LEVEL=debug` en `runner.env` y vuelve a ejecutar `docker compose up -d`.

| Qué ves | Dónde | Qué hacer |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` falta o es demasiado corto en `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Define `CONTROLLER_URL` en `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` empieza por `https://` (o `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Cada entrada de `RTE_JOB_MOUNTS` es `runner path:job path`, con un `:ro` o `:rw` opcional |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | La red del paso 2: haz `curl` al controlador desde este host, revisa su nombre DNS y el proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Indica la CA privada con `NODE_EXTRA_CA_CERTS` (paso 5) |
| `no runner socket at this address (HTTP 404 ...)`, o `the socket was not let through (HTTP 400 ...)` | `docker logs` | Un proxy inverso no deja pasar el WebSocket en `/api/v2/rte/socket`, o a `CONTROLLER_URL` le falta la ruta base del controlador |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Indícalas en `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Ya existe un runner `rte-dc2` con otro token: dale al runner ese token (la contraseña de su credencial), o elimina el runner para que pida unirse. O el token de unión es desconocido, está revocado, caducado o agotado: crea uno nuevo, o quita `RTE_JOIN_TOKEN` y aprueba el runner (paso 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | El runner `rte-dc2` existe y está aprobado, y un token de unión no puede darle un token nuevo: usa el token de su credencial, o pide a un administrador que lo cambie |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Sigue a un rechazo. Corrige su causa y ejecuta `docker restart af-runner-dc2` en lugar de esperar |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Apruébalo (paso 8). Está conectado, pero no acepta trabajos hasta entonces |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | El controlador y el runner ejecutan versiones de otro [contrato](images.html#the-contract): actualiza el runner a la versión del controlador (consulta Actualizarlo) |
| **No conectado**, o **Probar conexión** dice *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | El controlador | Ningún nodo del controlador tiene su socket: el runner está detenido, o no llega al controlador. Lee sus `docker logs` |
| Un trabajo espera y después falla con *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | La salida del trabajo | El runner no estaba conectado mientras el trabajo esperaba |
| `[ERROR]: the job's container could not start: ... permission denied` | La salida del trabajo | El runner no puede abrir el socket del motor: dale el grupo del socket (`DOCKER_GID`, paso 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | La salida del trabajo | El motor no llega al registro: carga la imagen en el host (paso 4), define el proxy del motor o inicia sesión en el registro |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | La salida del trabajo | Añade un patrón para esa imagen a `RTE_IMAGES_ALLOWED`, o nombra una imagen que permita |
| `[ERROR]: Failed to get ansible credentials` | La salida del trabajo | El `ansibleCredentials` del formulario nombra una credencial que no existe, o que el usuario no puede usar |
| `UNREACHABLE` para los hosts gestionados | La salida del trabajo | ssh desde este host: la clave de la credencial en los hosts, `known_hosts` en `data/ssh` (paso 3), el cortafuegos hacia los hosts |

En el lado del controlador, un runner rechazado aparece en el log del controlador como `Refused a runner socket from <address>: <why>`.

---

## Actualizarlo

Cuando el controlador pase a una versión nueva, síguela también en este host. Un runner del mismo contrato sigue funcionando mientras tanto; cuando una versión cambia el contrato, sus notas de versión lo indican (consulta [El contrato](images.html#the-contract)). Con `:7` en `compose.yml` y en `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Un trabajo en ejecución sigue en su contenedor mientras tanto: el nuevo contenedor del runner, con el mismo nombre de host, lo encuentra y vuelve a seguirlo (`job <n>'s container is still there: following it again`). Sin conexión, haz `docker load` de las nuevas imágenes (paso 4) antes de `docker compose up -d`. Reconstruye también en cada versión un entorno de ejecución propio: **Recompilarlos** en el Diseñador, o de nuevo `docker build` y `docker push`.

---

## Revertirlo

Detén el runner, y elimina los contenedores que hayan dejado sus trabajos, si los hay:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

El socket se cierra, y el runner muestra **No conectado** al momento: ningún nodo del controlador tiene ya su socket (`runner_leases`). Un host que desaparece sin cerrarlo muestra **No conectado** en cerca de un minuto, cuando el nodo del controlador deja de recibir nada por el socket. El runner se queda: un runner que se unió por un socket nunca se elimina solo. Elimínalo en **Conexiones > Runners**, y su credencial `rte-dc2-rte` en **Conexiones > Credenciales**. Quita antes la línea `runner:` de los formularios que lo nombraban: hasta entonces sus trabajos esperan al runner, hasta `RTE_QUEUE_MINUTES`, y fallan.

---

## Más capacidad en el centro de datos 2

Repite los pasos 1 a 9 en más hosts del centro de datos 2, cada uno con su propio `RTE_NAME` y `RTE_TOKEN`, como `rte-dc2-b`: cada uno se une como un runner propio y ejecuta hasta [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) trabajos en su propio motor. Un formulario elige uno con `runner:`. Dos runners con el mismo `RTE_NAME` no se reparten el trabajo: el segundo le quita el socket al primero (consulta [Varios runners](several.html#several-runners)).

---

## Todavía en el runner de Node

Antes del runner de AnsibleForms, esta guía montaba un runner de Node: la propia imagen `ansibleforms-rte-full:7`, arrancada con `rte.env`, con sus playbooks ejecutándose dentro de ese contenedor. Funciona durante toda la 7.x y se elimina en la 8.0: [El runner de Node](run.html) lo describe.

Para pasar un host así, espera a que no se ejecute ningún playbook en él, detenlo con `docker compose down` en `/opt/af-rte`, y sigue los pasos 4 a 7 en la misma carpeta, con el `RTE_NAME` y el `RTE_TOKEN` de su `rte.env`: el runner conserva su entrada y no necesita una nueva aprobación. Un runner de Node todavía en modo base de datos pasa antes a saliente, como muestra [Base de datos (obsoleto)](modes.html#database-deprecated).
