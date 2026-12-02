---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# El RTE Runner en Go
{: .no_toc }

Un Runner en Go que ejecuta cada trabajo en un contenedor propio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué es el RTE Runner, en qué se diferencia del RTE de Node y dónde ejecutarlo.

| Página | Qué trata |
|---|---|
| [Docker y Podman](docker.html) | Ejecútalo en un host de contenedores, desde su imagen o como binario estático |
| [Kubernetes](kubernetes.html) | Ejecútalo en un clúster, cada trabajo en un pod propio, y el Role que necesita |
| [Ajustes](settings.html) | Cada variable de entorno que lee, y su valor por defecto |

---

## Qué es

El RTE Runner es un producto propio, [ansibleforms/runner](https://github.com/ansibleforms/runner): el RTE portado a Go.

Se une al controlador como un RTE y ejecuta los playbooks y workflows que el controlador le entrega. A diferencia del RTE de Node, no ejecuta
ningún playbook en su propio contenedor: cada trabajo se ejecuta en un contenedor nuevo y propio, en Docker, Podman o Kubernetes,
que se elimina cuando termina el trabajo.

Solo habla los modos socket: `outbound` e `inbound` (consulta [Modos](../modes.html)). El modo base de datos, obsoleto, sigue en el
RTE de Node hasta la 8.0. Un RTE aún en modo base de datos pasa antes a un modo socket, como muestra [Base de datos (obsoleto)](../modes.html#database-deprecated).

---

## Cómo funciona

El controlador entrega cada trabajo a uno de sus Runners, con los archivos del playbook y las credenciales del trabajo sellados para él.

1. **El contenedor del trabajo** : el Runner arranca un contenedor de [`RTE_IMAGE`](settings.html) para el trabajo, y escribe el
   trabajo en su stdin: sus archivos, extra vars y secretos
2. **La ejecución** : en ese contenedor, el propio binario del Runner ejecuta el playbook con el ansible-core de la imagen, con su
   inventario, credenciales, limit y extra vars
3. **La salida** : la salida, los eventos y el final del trabajo vuelven como líneas numeradas, que el Runner lee como los logs del
   contenedor y envía al controlador, con sus secretos enmascarados
4. **El final** : el contenedor se elimina cuando termina el trabajo. Un aborto detiene el contenedor

El Runner y sus trabajos no comparten nada en la red ni en un disco. Un Runner reiniciado encuentra los contenedores de sus trabajos y
sigue leyendo donde se detuvo, y lo que el controlador aún no había guardado se envía de nuevo tras una reconexión.

---

## Pausa y reanudación

Desde el Runner 7.10.0 un trabajo de playbook se puede pausar y reanudar en Docker, Podman y Kubernetes, como en el RTE de Node.

Una pausa deja que el playbook termine la tarea en curso y lo retiene antes de la siguiente, con su proceso vivo, hasta que una
reanudación lo deja seguir. El Runner conserva sus pausas tras un reinicio, y un playbook cuyo contenedor se perdió en un reinicio
se reanuda en su primera tarea no terminada.

Una pausa no llega a todos los trabajos:

- En Kubernetes, un trabajo arrancado antes de actualizar el Runner a 7.10.0 no se puede pausar
- Una pausa que no llega a un trabajo queda en el log del Runner, y el trabajo sigue

---

## Modos y motores

Dos ajustes dan forma a un Runner: cómo se encuentra con el controlador, y qué ejecuta los contenedores de sus trabajos.

| `RTE_MODE` | Cómo se une |
|---|---|
| `outbound` (por defecto) | Llama al controlador y mantiene un socket abierto: no hay puerto que abrir en el lado del Runner |
| `inbound` | El controlador lo llama: para un Runner al que el controlador llega, pero no al revés |

| `RTE_ENGINE` | Qué necesita el Runner |
|---|---|
| `docker` | El socket de Docker montado (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` cuando está en otro sitio) |
| `podman` | El socket de Podman montado (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` cuando está en otro sitio) |
| `kubernetes` | Un pod cuya service account tiene el [Role](kubernetes.html#the-role) que necesita |

Sin `RTE_ENGINE` elige `kubernetes` cuando se ejecuta en un pod, y si no `docker`.

Un Runner se une como un RTE: pide unirse y espera la aprobación de un admin, o un [token de unión](../../runners/registration.html#join-tokens)
lo aprueba enseguida (consulta [Registro de runners](../../runners/registration.html)).

---

## La imagen de los trabajos

Un trabajo se ejecuta en la imagen que nombra `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por defecto, salvo que su formulario nombre otra.

La imagen trae python y ansible-core, y las colecciones y bibliotecas que usan los playbooks. El Runner no trae ninguno de los dos: es
un único binario pequeño, sin Node.js ni Python. Otra de las [imágenes del RTE](../images.html), o una tuya con python y ansible-core,
también sirve: constrúyela como muestra [Construir tu propio RTE](../images.html#build-your-own-rte).

---

## Una imagen por trabajo

Desde la 7.9.0 un trabajo puede ejecutarse en otra imagen, que el controlador envía con el trabajo y el Runner descarga antes de arrancarlo.

La imagen es la que nombra su formulario con `executionEnvironment`, si no la **Imagen predeterminada** del runner en
[su página](../../runners/runner-page.html#an-rtes-settings), y si no `RTE_IMAGE`. El controlador solo ofrece sus imágenes permitidas:
un formulario nombra `rte-full`, `rte-core` o un entorno de ejecución del Diseñador con una construcción correcta (consulta
[Su entorno de ejecución](../../forms/ansible.html#its-runtime-environment)).

Dos ajustes del Runner eligen y limitan las imágenes en las que se ejecutan sus trabajos:

| Variable | Qué hace |
|---|---|
| `RTE_IMAGE` | La imagen de un trabajo que no nombra ninguna (la **Imagen predeterminada** de la página del runner tiene prioridad) |
| `RTE_IMAGES_ALLOWED` | Patrones de las imágenes que puede nombrar un trabajo, separados por comas, `*` para cualquier texto (`ghcr.io/myteam/*`); vacío: cualquiera |

El Runner confía al controlador los playbooks que ejecuta, así que por defecto acepta cualquier imagen que el controlador envíe.
`RTE_IMAGES_ALLOWED` añade una comprobación en el lado del Runner, para un controlador compartido o de menos confianza: un patrón
coincide con la imagen entera, barras incluidas, y el Runner rechaza un trabajo cuya imagen no coincide con ningún patrón, nombrando la imagen.

Una imagen privada se descarga con el inicio de sesión de su [registro](../../registries.html), enviado sellado con el trabajo, usado solo para
esa descarga y nunca entregado al trabajo. En Kubernetes los pods de los trabajos la descargan con los secretos que nombra `RTE_IMAGE_PULL_SECRETS`.

---

## Junto al RTE de Node

Para el controlador ambos son runners de tipo RTE, y un controlador puede tener algunos de cada uno.

| | RTE de Node | RTE Runner |
|---|---|---|
| Escrito en | Node.js, el servidor de AnsibleForms con `AF_ROLE=rte` | Go, un único binario estático |
| Modos | `outbound`, `inbound` y `database` (obsoleto) | `outbound` e `inbound` |
| Dónde se ejecuta un playbook | En el propio contenedor del RTE, como proceso hijo | En un contenedor nuevo por trabajo, de `RTE_IMAGE` |
| Qué necesita | python y ansible en su propia imagen | Un socket de Docker o Podman, o un Role en Kubernetes |
| Pausa y reanudación | Sí | Sí, desde la 7.10.0, en Docker, Podman y Kubernetes |
| Imagen | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Versiones

La versión del Runner sigue la de AnsibleForms: cada versión de la app tiene un Runner de la misma versión, desde la 7.8.0.

Cada versión publica la imagen `ghcr.io/ansibleforms/ansibleforms-rte-runner` para amd64 y arm64, y binarios estáticos de Linux para
amd64 y arm64 con sus `SHA256SUMS`, en las [releases](https://github.com/ansibleforms/runner/releases) de ansibleforms/runner.
Sus cambios están en su [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un Runner funciona con cualquier controlador del mismo contrato de socket, sea cual sea su versión.
