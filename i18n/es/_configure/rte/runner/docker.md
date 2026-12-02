---
layout: default
title: Docker y Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# El RTE Runner en Docker y Podman
{: .no_toc }

Ejecuta el Runner en un host de contenedores, con sus trabajos en contenedores a su lado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Antes de empezar

El Runner arranca un contenedor por trabajo a través de la API del motor, así que necesita el socket del motor y nada más del host.

1. Elige un token para él, de al menos 16 caracteres, como `RTE_TOKEN`: el controlador se lo guarda una vez que se une.
2. Opcionalmente, ten un [token de unión](../../runners/registration.html#join-tokens) (`afj_...`) como `RTE_JOIN_TOKEN`: aprueba el
   Runner enseguida, la primera vez. Sin uno, un admin lo aprueba en **Conexiones > Runners** (consulta
   [Aprobar un RTE](../../runners/registration.html#approving-an-rte)).
3. Dale un nombre con `RTE_NAME`: sin uno se llama `rte-<hostname>-<port>`, que cambia con el contenedor.

El contenedor de cada trabajo ejecuta la imagen que nombra `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por defecto:
el host la descarga cuando no la tiene.

---

## Docker

Monta el socket de Docker, y da al usuario del Runner (uid 1000) el grupo del socket para que pueda abrirlo.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El volumen en `/app/dist/persistent` guarda su spool y su caché de archivos: consérvalo, para que un Runner reiniciado siga leyendo donde se
detuvo. Nada necesita llegar a un Runner saliente: no publiques ningún puerto.

---

## Docker Compose

Lo mismo como servicio, con su estado en un volumen con nombre.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Define `RTE_ENGINE=podman` y monta el socket de Podman donde el Runner lo busca, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

El Runner se ejecuta como uid 1000, así que ese usuario debe poder abrir el socket. El socket de un Podman rootless está en
`$XDG_RUNTIME_DIR/podman/podman.sock`: monta ese en su lugar. Un socket montado en otro sitio se nombra con `RTE_ENGINE_SOCKET`.

---

## Entrante

Un Runner entrante escucha en su `PORT`, y el controlador lo llama allí.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Con `CONTROLLER_URL` pide unirse, y `RTE_URL` es la dirección a la que llama el controlador. Sin `CONTROLLER_URL` no hace ninguna
llamada: añade su runner en **Conexiones > Runners**, tipo RTE, modo **Entrante**, como muestra [Entrante](../modes.html#inbound).

---

## Carpetas del host en los trabajos

Desde la 7.9.0, como los "Paths to expose to isolated jobs" de AWX, `RTE_JOB_MOUNTS` da al contenedor de cada trabajo carpetas o archivos del host.

Es una lista separada por comas de `host:container[:ro|rw]`, ambas rutas absolutas y de solo lectura salvo `rw`, para un `ansible.cfg`,
roles, colecciones o paquetes de python guardados en el host. Un Runner con una entrada errónea no arranca, y dice cuál es:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

La primera ruta es la del propio Runner. En un contenedor del mismo motor, encuentra sus propios montajes en el primer trabajo y da al
trabajo la carpeta del host que hay tras el montaje bajo el que está esa ruta: arriba, las carpetas del volumen `af-runner`. Ejecutado
directamente en un host, como [el binario](#the-binary), las rutas del Runner son las del host.

`PYTHONPATH`, cuando está definido en el Runner, también llega a cada trabajo, para paquetes de python montados así. En Kubernetes el
mismo ajuste monta en su lugar volúmenes del pod del Runner (consulta [Los volúmenes del Runner en los trabajos](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## El binario

Cada versión de [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) tiene binarios estáticos de Linux para amd64 y arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Lee los mismos [ajustes](settings.html) de su entorno y sigue ejecutando cada trabajo en un contenedor, así que el host necesita Docker
o Podman, y el usuario del binario necesita acceso al socket. Se copia a sí mismo en el contenedor de cada trabajo. Su spool y su caché
de archivos usan por defecto carpetas bajo `/app/dist/persistent`: en un host, apunta `RTE_SPOOL_PATH` y `RTE_CACHE_PATH` a carpetas tuyas.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` imprime su versión, y `ansibleforms-rte-runner health` comprueba que uno en marcha escucha en su `PORT`.
