---
layout: default
title: Runner de AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 858da0c23524425d32845356861b035336d071eb
---

# El runner de AnsibleForms
{: .no_toc }

El runner propio de AnsibleForms, en Go: cada trabajo en su contenedor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué es el runner propio de AnsibleForms, dónde se ejecuta y a qué puede acceder.

| Página | Qué trata |
|---|---|
| [Modos](../modes.html) | Saliente, entrante o base de datos: quién abre la conexión, el spool, los archivos del trabajo |
| [Ajustes](settings.html) | Cada variable de entorno que lee, y su valor por defecto |
| [Docker y Podman](docker.html) | Ejecútalo en un host de contenedores, desde su imagen o como binario estático |
| [Kubernetes](kubernetes.html) | Ejecútalo en un clúster, cada trabajo en un pod propio, y el Role que necesita |
| [Varios runners](../several.html) | Capacidad, varios runners, y qué pasa cuando uno se detiene o muere |
| [Otro centro de datos](../another-datacenter.html) | Una guía: añadir un runner en un segundo centro de datos, desde un host vacío hasta su primer trabajo |
| [El runner de Node](../run.html) | El primer runner, escrito en Node.js: obsoleto, y se elimina en la 8.0 |

---

## Qué es

AnsibleForms no ejecuta ningún playbook en el contenedor del controlador: el trabajo de un formulario `ansible` o de un workflow va a un [runner](../../runners.html) de tipo AnsibleForms. Ese runner es el Runner, un producto propio, [ansibleforms/runner](https://github.com/ansibleforms/runner), escrito en Go. Se une al controlador y ejecuta los playbooks y workflows que el controlador le entrega, cada uno en un contenedor nuevo y propio, en Docker, Podman o Kubernetes, que se elimina cuando termina el trabajo. El contenedor ejecuta la imagen de un [entorno de ejecución](../../runtime-environments.html).

Habla con el controlador por un único WebSocket y no tiene credenciales de base de datos ([`RTE_MODE`](settings.html#the-controller) `outbound` o `inbound`, consulta [Modos](../modes.html)). El modo base de datos, obsoleto, sigue en el [runner de Node](../run.html) hasta la 8.0: un runner aún en modo base de datos pasa antes a un modo socket, como muestra [Base de datos (obsoleto)](../modes.html#database-deprecated).

---

## Quién lo arranca

El runner es un contenedor o un servicio de larga duración que ejecutas tú, junto al controlador o en otra red.

| Cómo ejecutas AnsibleForms | Quién arranca el runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | El servicio `rte` de `docker-compose.yml`, junto a `app` y `mysqldb`. Su semilla de configuración lo declara como el runner predeterminado `rte`, entrante, en `http://rte:8000` |
| [Chart de Helm](../../installation/kubernetes.html) | Kubernetes, en el pod del controlador (`containers.rte`). El controlador lo llama en `127.0.0.1`, entrante, y la semilla del chart lo declara como runner predeterminado (consulta [Kubernetes](kubernetes.html#with-helm)) |
| [El instalador](../../installation/installer.html) | Docker Compose o el chart de Helm como arriba, o un runner propio en un servidor, que pide unirse y espera la aprobación de un admin |
| `docker run` o `podman run` | Tú, como muestra [Docker y Podman](docker.html), en cualquier host que llegue al controlador o al que el controlador llegue |

El motor de contenedores es tuyo: Docker o Podman en el host, o tu clúster de Kubernetes, instalado y mantenido al día por ti. El controlador nunca habla con él: solo lo hace el runner, por el socket del motor o la API de Kubernetes, para arrancar los contenedores de sus trabajos.

---

## Cómo funciona

El controlador entrega cada trabajo a uno de sus runners, con los archivos del playbook y las credenciales del trabajo sellados para él.

1. **El contenedor del trabajo** : el runner arranca un contenedor de la imagen del trabajo (consulta [Una imagen por trabajo](#an-image-per-job)), y escribe el trabajo en su stdin: sus archivos, extra vars y secretos
2. **La ejecución** : en ese contenedor, el propio binario del runner ejecuta el playbook con el ansible-core de la imagen, con su inventario, credenciales, limit y extra vars
3. **La salida** : la salida, los eventos y el final del trabajo vuelven como líneas numeradas, que el runner lee como los logs del contenedor y envía al controlador, con sus secretos enmascarados
4. **El final** : el contenedor se elimina cuando termina el trabajo. Un aborto detiene el contenedor

El runner y sus trabajos no comparten nada en la red ni en un disco. Un runner reiniciado encuentra los contenedores de sus trabajos y sigue leyendo donde se detuvo, y lo que el controlador aún no había guardado se envía de nuevo tras una reconexión.

---

## Pausa y reanudación

Desde el Runner 7.10.0 un trabajo de playbook se puede pausar y reanudar en Docker, Podman y Kubernetes, como en el runner de Node. Una pausa deja que el playbook termine la tarea en curso y lo retiene antes de la siguiente, con su proceso vivo, hasta que una reanudación lo deja seguir. El runner conserva sus pausas tras un reinicio, y un playbook cuyo contenedor se perdió en un reinicio se reanuda en su primera tarea no terminada.

Una pausa no llega a todos los trabajos:

- En Kubernetes, un trabajo arrancado antes de actualizar el runner a 7.10.0 no se puede pausar
- Una pausa que no llega a un trabajo queda en el log del runner, y el trabajo sigue

Quién puede pausar un trabajo, y qué hace una pausa en un workflow, se describe en [Pausar trabajos](../../jobs/pausing.html).

---

## Modos y motores

Dos ajustes dan forma a un runner: cómo se encuentra con el controlador, y qué ejecuta los contenedores de sus trabajos.

| `RTE_MODE` | Cómo se une |
|---|---|
| `outbound` (por defecto) | Llama al controlador y mantiene un socket abierto: no hay puerto que abrir en el lado del runner |
| `inbound` | El controlador lo llama: para un runner al que el controlador llega, pero no al revés |

| `RTE_ENGINE` | Qué necesita el runner |
|---|---|
| `docker` | El socket de Docker montado (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` cuando está en otro sitio) |
| `podman` | El socket de Podman montado (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` cuando está en otro sitio) |
| `kubernetes` | Un pod cuya service account tiene el [Role](kubernetes.html#the-role) que necesita |

Sin `RTE_ENGINE` elige `kubernetes` cuando se ejecuta en un pod, y si no `docker`.

Un runner pide unirse y espera la aprobación de un admin, o un [token de unión](../../runners/list.html#join-tokens) lo aprueba enseguida (consulta [Pedir unirse](../../runners/list.html#asking-to-join)).

---

## Una imagen por trabajo

Un trabajo se ejecuta en la imagen de un entorno de ejecución, `RTE_IMAGE` salvo que su formulario o la página del runner nombren otra. La imagen trae python, ansible-core y las colecciones; el propio runner es un único binario pequeño, sin Node.js ni Python. [Una imagen por trabajo](../job-image.html) describe cómo se elige la imagen, cómo `RTE_IMAGES_ALLOWED` limita las imágenes que acepta un runner, y cómo se descarga una privada.

---

## El límite de seguridad

El runner ejecuta código escrito por los autores de formularios, así que está hecho para contener lo mínimo posible:

* **Solo su token** : el runner no tiene credenciales de base de datos ni `ENCRYPTION_SECRET`. No acepta más llamada que el socket del controlador, con su token, y no tiene usuarios, ni inicio de sesión, ni páginas web. Por el socket solo puede ejecutar los trabajos que el controlador le envía, informar sobre ellos y pedir sus archivos: no puede crear un trabajo, leer otro trabajo ni repartir credenciales
* **Secretos sellados** : el runner nunca lee la tabla de credenciales ni un almacén de secretos. Recibe los secretos de los trabajos que ejecuta, sellados solo para su token y ese id de trabajo, de modo que un paquete destinado a otro runner o a otro trabajo no se abre, y un byte modificado se rechaza
* **Una conexión comprobada** : en modo saliente, el runner comprueba el certificado del controlador. En modo entrante sobre HTTPS, el controlador fija el certificado propio del runner cuando este se une, y solo le llama cuando presenta ese mismo (consulta [Modos](../modes.html#inbound)). Un runner entrante sobre HTTP sin cifrar debe estar en una red privada, como la del proyecto de Docker Compose
* **Ninguna plantilla de los usuarios** : {% raw %}un valor de formulario que contiene `{{`, `{%` o `{#` llega al playbook como una cadena unsafe{% endraw %} que ansible nunca procesa como plantilla, salvo que el formulario defina `allowJinjaInExtravars`, y ningún shell ejecuta nunca la línea de comandos
* **No es root** : el runner y sus trabajos se ejecutan como uid 1000, así que un playbook puede hacer lo que ese usuario puede en su contenedor, y nada más

Trata su contenedor, el socket del motor que tiene, sus imágenes y su entorno con el mismo cuidado que los del controlador.

---

## Junto al runner de Node

Para el controlador ambos son runners de tipo AnsibleForms, y un controlador puede tener algunos de cada uno.

| | Runner de Node | Runner |
|---|---|---|
| Escrito en | Node.js, el controlador con `AF_ROLE=rte` | Go, un único binario estático |
| Modos | `outbound`, `inbound` y `database` (obsoleto) | `outbound` e `inbound` |
| Dónde se ejecuta un playbook | En el propio contenedor del runner, como proceso hijo | En un contenedor nuevo por trabajo, de la imagen del trabajo |
| Qué necesita | python y ansible en su propia imagen | Un socket de Docker o Podman, o un Role en Kubernetes |
| Pausa y reanudación | Sí | Sí, desde la 7.10.0, en Docker, Podman y Kubernetes |
| Imagen | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

El runner de Node está obsoleto, y se elimina en la 8.0 junto con el modo base de datos: [El runner de Node](../run.html) lo describe hasta entonces.

---

## Versiones

La versión del runner sigue la de AnsibleForms: cada versión de la app tiene un runner de la misma versión, desde la 7.8.0. Cada versión publica la imagen `ghcr.io/ansibleforms/ansibleforms-rte-runner` para amd64 y arm64, y binarios estáticos de Linux para amd64 y arm64 con sus `SHA256SUMS`, en las [releases](https://github.com/ansibleforms/runner/releases) de ansibleforms/runner. Sus cambios están en su [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un runner funciona con cualquier controlador del mismo contrato de socket, sea cual sea su versión.
