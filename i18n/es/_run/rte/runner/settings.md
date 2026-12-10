---
layout: default
title: Ajustes
parent: Runner de AnsibleForms
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# Los ajustes del runner
{: .no_toc }

Cada variable de entorno que lee el Runner, y su valor por defecto
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El controlador

Estas dicen cómo se encuentra el Runner con el controlador; solo `RTE_TOKEN` es siempre obligatoria.

| Variable | Qué ajusta |
|---|---|
| `RTE_MODE` | `outbound` (por defecto): llama al controlador. `inbound`: el controlador lo llama |
| `CONTROLLER_URL` | La dirección del controlador tal como la abren los usuarios: a la que llama (saliente) o con la que se registra (entrante) |
| `CONTROLLER_TLS_VERIFY` | `1` (por defecto) comprueba el certificado del controlador. `0` acepta uno autofirmado, solo en una red de confianza |
| `RTE_TOKEN` | Su propio token, de al menos 16 caracteres: el controlador se lo guarda una vez que se une |
| `RTE_JOIN_TOKEN` | Un [token de unión](../../runners/list.html#join-tokens) (`afj_...`) que lo aprueba enseguida, la primera vez; si no, lo aprueba un admin |
| `RTE_NAME` | Su nombre en los runners del controlador (por defecto `rte-<hostname>-<port>`) |
| `RTE_URL` | Entrante: su propia dirección, a la que llama el controlador |

Un Runner saliente necesita `CONTROLLER_URL`. Uno entrante con `CONTROLLER_URL` pide unirse y necesita también `RTE_URL`; sin `CONTROLLER_URL` espera a que el controlador lo llame.

---

## Los trabajos

Estas dicen dónde y cómo se ejecutan sus trabajos.

| Variable | Qué ajusta |
|---|---|
| `RTE_MAX_JOBS` | Cuántos trabajos ejecuta a la vez, `10` por defecto (`0`: sin límite) |
| `RTE_FILES` | `transfer` (por defecto): el controlador envía los archivos de cada trabajo. `local`: están montados en el Runner |
| `RTE_CACHE_MB` | Lo máximo que ocupa en disco su caché de archivos de trabajos, en MB, `1024` por defecto (`0`: sin caché) |
| `RTE_DRAIN_SECONDS` | `25` por defecto. Se acepta porque la página del runner lo define, y no se usa: el contenedor de un trabajo sigue tras un reinicio |
| `RTE_IMAGE` | La imagen que ejecuta el contenedor de cada trabajo, con python y ansible-core (por defecto `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` o `kubernetes`: qué ejecuta los contenedores de los trabajos (por defecto `kubernetes` en un pod, si no `docker`) |
| `RTE_ENGINE_SOCKET` | El socket del motor (por defecto `DOCKER_HOST` o `CONTAINER_HOST`, si no `/var/run/docker.sock` o `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Las imágenes que puede nombrar un trabajo, patrones separados por comas, `*` para cualquier texto (vacío: cualquiera que envíe el controlador; consulta [Una imagen por trabajo](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Carpetas o archivos que recibe el contenedor de cada trabajo, `source:container[:ro\|rw]` separados por comas, de solo lectura salvo `rw`. El origen es la ruta propia del Runner: consulta [Carpetas del host en los trabajos](docker.html#host-folders-in-the-jobs), y en Kubernetes [Los volúmenes del Runner en los trabajos](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Definida en el Runner, también llega a cada trabajo: para bibliotecas de python montadas con `RTE_JOB_MOUNTS` |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` y `RTE_DRAIN_SECONDS` también se pueden definir en la página del runner, en la pestaña Configuración, como para el runner de Node: un valor allí tiene prioridad sobre la variable (consulta [La pestaña Configuración](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Estas solo se leen con el motor `kubernetes`.

| Variable | Qué ajusta |
|---|---|
| `RTE_NAMESPACE` | El namespace de los pods de los trabajos (por defecto: el del propio Runner) |
| `RTE_RUNNER_IMAGE` | La propia imagen del Runner, cuyo binario se copia en el pod de cada trabajo (por defecto: la imagen de su versión) |
| `RTE_IMAGE_PULL_SECRETS` | Los image pull secrets de los pods de los trabajos, separados por comas |
| `POD_NAME` | El propio pod del Runner, cuyos volúmenes lee `RTE_JOB_MOUNTS`, definido desde la downward API (por defecto: su nombre de host) |
| `RTE_JOB_NODE_SELECTOR` | El `nodeSelector` de los pods de los trabajos, un objeto JSON de cadenas (consulta [Ubicar los pods de los trabajos](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | Las `tolerations` de los pods de los trabajos, un array JSON de objetos |
| `RTE_JOB_AFFINITY` | La `affinity` de los pods de los trabajos, un objeto JSON; un claim ReadWriteOnce de `RTE_JOB_MOUNTS` los sigue fijando al nodo del Runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | La priority class de los pods de los trabajos |
| `RTE_JOB_RESOURCES` | Los `resources` del contenedor de un trabajo y de su init container `agent`, un objeto JSON de `requests` y `limits` (por defecto: ninguno, así que un LimitRange les da sus valores predeterminados) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Cuánto tiempo se vuelve a intentar el attach del pod de un trabajo mientras la API responde con un 5xx, como en un nodo recién añadido (ver [Un trabajo en un nodo recién añadido](kubernetes.html#a-job-on-a-node-just-added)), en segundos enteros de 0 a 3600, 0 para no volver a intentarlo (por defecto: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | La espera más larga entre dos intentos de ese attach, en segundos enteros de 1 a 60 (por defecto: 2) |

---

## El propio Runner

Estas definen sus carpetas, su puerto y su log.

| Variable | Qué ajusta |
|---|---|
| `RTE_SPOOL_PATH` | Donde esperan las líneas de cada trabajo hasta que el controlador las guarda (por defecto `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Donde se guardan los archivos que envió el controlador (por defecto `/app/dist/persistent/rte-files`) |
| `PORT` | Su `/live` y su `/ready`, y el socket del controlador en modo entrante (por defecto `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (por defecto), `warning` o `error` |

El [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) del Runner lista estos ajustes con un valor de ejemplo.
