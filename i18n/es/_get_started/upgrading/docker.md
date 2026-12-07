---
layout: default
title: Docker
parent: Actualizar
nav_order: 1
translated_from: db153b891c61fb6cf5798319ee42aa5724c30274
---

# Docker
{: .no_toc }

Actualiza un contenedor independiente, sin docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Una instalación independiente se actualiza sustituyendo sus contenedores: descarga las nuevas imágenes, elimina los contenedores antiguos y arranca otros nuevos con los mismos comandos `run`. Desde la versión 7 hay dos, siempre en la misma release: AnsibleForms y el [Runner](../rte/runner/docker.html) que ejecuta los playbooks, cada trabajo en un contenedor propio. Tus archivos se guardan en la carpeta montada `/app/dist/persistent` y tus datos en MySQL, así que ambos se conservan.

---

## Antes de actualizar

Prepara la actualización para poder volver atrás si algo sale mal:

* **Haz una copia de seguridad** en **Configuración → Copias de seguridad**. La nueva release actualiza el esquema de la base de datos en su primer arranque.
* **Lee el [registro de cambios](../changelog)** de las releases entre tu versión y la nueva.
* **¿Pasas a una nueva versión mayor?** Sigue primero [Actualizar a la v7](../upgrade-7.html).
* **¿Vienes de la 6.5?** Las imágenes de la 7 se ejecutan con el uid 1000 en lugar de root: dale a ese usuario las carpetas que montas, una vez, por ejemplo `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh`.
* **¿Vienes de la 7.2?** El runner recibe un archivo propio y la aplicación lo llama: consulta primero [De la 7.2 a la 7.3](#from-72-to-73).
* **¿Usas el runner de Node?** Un contenedor `rte` de `ansibleforms-rte-full` pasa al Runner en el [paso 2](#2-replace-the-containers).

---

## De la 7.2 a la 7.3

Hasta la 7.2.0, el runner de Node leía el archivo de entorno de la aplicación, con los ajustes de la base de datos, y se añadía a sí mismo como runner a partir de `RTE_URL`. Eso es el modo database, obsoleto en la 7.3.0 y eliminado en la 8.0.0. Desde la 7.3.0, la aplicación llama al runner y mantiene abierto un WebSocket (`RTE_MODE=inbound`, consulta [Modos](../rte/modes.html)), y el runner no tiene ajustes de base de datos. Una vez, antes del paso 2:

1. Crea `/srv/apps/ansibleforms/rte.env` como hace la [instalación](../installation/docker.html#prepare-the-folders), con `RTE_MODE=inbound`, el mismo `RTE_TOKEN`, `RTE_FILES=local`, `PORT=8000`, `HTTPS=0`, `RTE_IMAGE` y `RTE_JOB_MOUNTS`. Sin `DB_*`, sin `ENCRYPTION_SECRET`, sin `RTE_URL`
2. Declara el runner en ese modo. O bien añade la [semilla de configuración](../seed/) de la instalación, `persistent/seed.yaml` con la credencial AnsibleForms (`url: http://rte:8000`, `password: ${RTE_TOKEN}`) y el runner `rte` (`rte_mode: inbound`), y añade `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` al archivo de entorno de la aplicación. O bien, sin semilla, abre el runner en **Conexiones → Runners**, pon su **Modo** en **Entrante** y elige una credencial AnsibleForms que contenga `http://rte:8000` y el token

Con la semilla, el archivo de entorno de la aplicación también contiene `RTE_TOKEN`, el mismo token, ya que la semilla lo lee de ahí.

---

## 1. Descarga las nuevas imágenes

Descarga las imágenes más recientes de la etiqueta que ejecutas: AnsibleForms, el Runner y el entorno de ejecución en el que se ejecutan sus trabajos (`RTE_IMAGE`). El Runner solo descarga este cuando el host no lo tiene, así que vuelve a descargarlo aquí:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. Sustituye los contenedores

Elimina los contenedores antiguos y arranca otros nuevos con los comandos `run` de la [instalación](../installation/docker.html). La aplicación lee la conexión a la base de datos de su archivo de entorno, con el usuario de base de datos de AnsibleForms (no root). El runner lee su propio `rte.env`, sin los ajustes de la base de datos, monta el socket del motor para arrancar los contenedores de los trabajos, y la aplicación lo llama a través de una red que comparten ambos contenedores:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

Un contenedor `rte` arrancado desde `ansibleforms-rte-full:7`, como mostraba antes esta página, es el [runner de Node](../rte/run.html), obsoleto y eliminado en la 8.0. Para pasarlo al Runner, añade `RTE_IMAGE` y `RTE_JOB_MOUNTS` a `rte.env` como muestra la [instalación](../installation/docker.html#prepare-the-folders), y arráncalo con el comando de arriba. Para conservar el runner de Node hasta entonces, arráncalo desde `ansibleforms-rte-full:7` como antes, sin el socket, con `--stop-timeout 30` para que sus playbooks puedan terminar al pararlo.

Si vienes de la 6.5, todavía no hay contenedor del runner: los comandos `stop` y `rm` solo encuentran la aplicación. Crea la red compartida una vez con `docker network create ansibleforms` (o `podman network create ansibleforms`). Como hace la [instalación](../installation/docker.html#prepare-the-folders), pon la conexión a la base de datos, `ENCRYPTION_SECRET`, un `RTE_TOKEN` de al menos 16 caracteres y `CONFIG_SEED_PATH` en el archivo de entorno de la aplicación, y crea `rte.env` y la semilla de configuración. Usa tus propias carpetas donde tu instalación 6.5 montaba otras. La semilla añade el runner en **Conexiones → Runners** como el runner predeterminado `rte`; consulta [Actualizar a la v7](../upgrade-7.html#playbooks-run-on-a-runner).

---

## 3. Comprueba la actualización

Sigue el log de AnsibleForms mientras arranca. El primer arranque de una nueva release actualiza el esquema de la base de datos:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

El runner escribe su propio log, que muestra `docker logs rte`. En AnsibleForms, **Ayuda → Acerca de** muestra la versión que se está ejecutando, y **Configuración → Estado** muestra el estado de la base de datos, del esquema y de los demás sistemas de los que depende AnsibleForms.

---

## Volver atrás

Para volver a la release que ejecutabas antes, la versión que mostraba **Ayuda → Acerca de** antes de la actualización, vuelve a ejecutar el paso 2 con su etiqueta exacta en lugar de `7`, en la imagen de AnsibleForms, en la del Runner y en la de los trabajos (`RTE_IMAGE`). Si esa release no arranca sobre la base de datos actualizada, restaura la copia de seguridad que hiciste en **Configuración → Copias de seguridad**.
