---
layout: default
title: Builder
parent: Entornos de ejecución
nav_order: 3
translated_from: 31fa3cec73747c3f3771eee1f028a7b19d96faf7
---

# El builder RTE
{: .no_toc }

Ejecuta el builder que construye los entornos de ejecución del Diseñador
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué es

El builder RTE es un pequeño producto propio, [ansibleforms/builder](https://github.com/ansibleforms/builder), publicado con cada versión de AnsibleForms y con el mismo número. Se añade como un runner, en **Configuración > Conexiones > Builders**, y llama al controlador con su nombre y su token. Cuando alguien construye un entorno de ejecución, el controlador escribe su Dockerfile y entrega la construcción a un builder conectado, con el inicio de sesión del registro y la clave de firma sellados para ese builder. El builder construye su imagen con BuildKit, la sube, la firma si se le pide, y envía el log de la construcción como un trabajo en la página **Trabajos**.

Sube la imagen al registro que nombra el entorno de ejecución, uno de [Conexiones > Registros](../registries.html), con la dirección de ese registro y el inicio de sesión de su credencial. Con la **Comprobación TLS** del registro desactivada, sube y firma sin comprobar el certificado del registro, para uno autofirmado.

Un builder necesita un controlador con entornos de ejecución, AnsibleForms 7.9.0 o posterior. Nunca lee la base de datos del controlador ni sus repositorios, y no ejecuta ningún playbook.

---

## Instalarlo

Un builder llama al controlador y a los registros a los que sube; nada necesita llegar hasta él. Instálalo de una de estas tres formas:

| Cómo | Dónde se describe |
|---|---|
| El instalador | [Un Builder](../installation/installer.html#a-builder): `--role builder`, en Docker, Podman, Kubernetes o directamente en el servidor, con BuildKit como servicio root |
| El chart de Helm | [Un Builder en Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): el modo builder del chart, `builder.enabled` |
| A mano | [Docker](#docker), [Docker Compose](#docker-compose) o [Podman](#podman) más abajo |

El instalador y el chart dan al builder un token propio y lo dejan pedir unirse, o unirse con un token de unión: consulta [Unirse al controlador](#joining-the-controller).

---

## Unirse al controlador

El controlador admite un builder de una de estas tres formas, igual que a un [Runner](../runners/list.html#asking-to-join).

| Forma | Cómo |
|---|---|
| Añadido primero | Abre **Configuración > Conexiones > Builders** y haz clic en **Nuevo**: dale un nombre y una credencial de token RTE (**Añadir credencial** bajo la lista crea una, con un token de al menos 16 caracteres). Arranca el builder con ese nombre como `RTE_NAME` y el token de la credencial como `RTE_TOKEN`: se conecta enseguida |
| Aprobado por un admin | Arrancado con un nombre y un token propios, el builder pide unirse y espera. Un admin lo aprueba en el aviso sobre la lista en **Builders**, tras comprobar que la huella mostrada es la que imprimió el instalador |
| Con un token de unión | Un [token de unión](../runners/list.html#join-tokens), creado con `POST /api/v2/runner/jointoken` (`maxUses: 1` para un solo builder), pasado como `RTE_JOIN_TOKEN`: aprueba el builder la primera vez. Después inicia sesión con su propio `RTE_TOKEN` |

Una vez aprobado, el builder inicia sesión con su propio `RTE_TOKEN`, que el controlador guarda en su credencial: conserva ese token junto al builder.

---

## Docker

El builder ejecuta su propio BuildKit rootless, que necesita dos opciones de seguridad para crear sus espacios de nombres de usuario.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Para un builder que pide unirse, dale como `RTE_TOKEN` un token propio de al menos 16 caracteres, y `RTE_JOIN_TOKEN` para que se apruebe enseguida. El [README](https://github.com/ansibleforms/builder#readme) del builder contiene el mismo comando.

---

## Docker Compose

Lo mismo como servicio, con su carpeta de trabajo en un volumen para que la caché de BuildKit sobreviva a un reinicio.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman como root ejecuta el builder con el mismo comando que Docker, `podman run` en lugar de `docker run`. Podman rootless necesita dos opciones más: `--user 0` y `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un contenedor rootless ya vive en un espacio de nombres de usuario, donde rootlesskit no puede volver a mapear los ids subordinados de la imagen. Por eso el builder se ejecuta como el root del contenedor y arranca su buildkitd directamente. Ese root es el id sin privilegios del propio usuario del host, y `--privileged` concede capacidades solo dentro del espacio de nombres de ese usuario: el contenedor no obtiene en el host más de lo que ya tiene el usuario que lo ejecuta. Su buildkitd usa entonces el snapshotter `overlayfs` en el volumen de trabajo; `BUILDKIT_SNAPSHOTTER` nombra otro (`native` funciona en cualquier sitio pero es lento, `fuse-overlayfs` necesita `--device /dev/fuse`). El [instalador](../installation/installer.html#a-builder) escribe estas opciones él mismo con Podman rootless.

---

## amd64 y arm64

El `arch` de un entorno de ejecución dice para qué se construye: `all` (por defecto) crea una imagen para amd64 y arm64. El builder construye de forma nativa la arquitectura de su host; la otra se emula con QEMU, que el host necesita registrar una vez:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Vuelve a ejecutarlo tras reiniciar el host, o arráncalo con el host. Las construcciones emuladas son más lentas, a menudo varias veces, cuando pip compila un paquete que no tiene wheel para esa arquitectura. Sin QEMU, una construcción que lo necesita se detiene y lo dice: pon el `arch` del entorno de ejecución al del propio host, o registra QEMU. En Kubernetes, regístralo en los nodos donde se ejecuta el builder. Un [Builder nativo](../installation/installer.html#a-native-builder) no necesita nada de esto: su BuildKit trae sus propios emuladores QEMU.

---

## Kubernetes

El modo builder del chart de Helm ejecuta un builder por release: consulta [Un Builder en Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Su pod necesita un namespace con el nivel de Pod Security **privileged**, por sus espacios de nombres de usuario. Donde eso no se permite, ejecuta BuildKit como servicio propio (el chart de Helm o los manifiestos del proyecto BuildKit) y apunta el builder a él con `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): el builder ya no necesita ninguna opción especial, y su pod se ejecuta como pide el nivel **restricted**.

---

## Ajustes

Cada ajuste es una variable de entorno del contenedor del builder; solo las tres primeras son obligatorias.

| Variable | Qué ajusta |
|---|---|
| `CONTROLLER_URL` | La dirección del controlador, tal como la abren los usuarios |
| `RTE_NAME` | Su nombre en **Builders** (por defecto `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | El token de su credencial, de al menos 16 caracteres |
| `RTE_JOIN_TOKEN` | Solo para un builder no añadido con **Nuevo**: un token de unión que lo aprueba la primera vez |
| `CONTROLLER_TLS_VERIFY` | `0` acepta el certificado autofirmado del controlador, solo en una red de confianza |
| `BUILDKIT_HOST` | Otro BuildKit con el que construir; vacío, su propio BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Solo con Podman rootless: el snapshotter de su buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Su spool, los archivos de sus construcciones y la caché de BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | El proxy a través del cual llama al controlador |
| `PORT` | Su `/live` y su `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (por defecto), `warning` o `error` |

---

## Solución de problemas

El log del builder dice por qué no puede arrancar o unirse; los errores propios de una construcción están en el log de su trabajo.

| Qué ves | Qué comprobar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Ejecútalo con las dos opciones de seguridad, o define `BUILDKIT_HOST`. Con Podman rootless, añade `--user 0 --privileged` |
| `violates PodSecurity`, no arranca ningún pod | Su namespace no está en el nivel **privileged**: etiquétalo, o define `builder.buildkitHost` |
| Una llamada rechazada con 401 | Su `RTE_NAME` o `RTE_TOKEN` no son el nombre del builder y el token de su credencial, o el token de unión está agotado, caducado o revocado |
| Una llamada rechazada con 409 | Un runner, no un builder, tiene su nombre: define otro `RTE_NAME` |
| `waiting for an admin to approve it` | Apruébalo en **Configuración > Conexiones > Builders** |
| Una subida dice `unauthorized` | El usuario, la contraseña o el token de la credencial del registro: **Probar conexión** en el registro los comprueba |
| Una subida dice `x509: certificate signed by unknown authority` | El registro tiene un certificado autofirmado: desactiva su **Comprobación TLS** |
| `server gave HTTP response to HTTPS client` | El registro responde en http plano: a un registro solo se llega por https |
| **Compilar** dice `The registry '<name>' is disabled` | El registro está desactivado: actívalo en **Conexiones > Registros** |
| La firma falla con `decrypt` | La contraseña de la credencial de la clave de firma no es la de la clave; la imagen se sube sin firmar |
