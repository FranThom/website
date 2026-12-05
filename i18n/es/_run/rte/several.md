---
layout: default
title: Varios runners
parent: Runner de AnsibleForms
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Varios runners
{: .no_toc }

Cuántos trabajos ejecuta un runner, más runners, y si uno para o muere
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Varios trabajos en un runner

Un runner ejecuta hasta [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks en paralelo, 10 por defecto (`0` no pone límite). Un trabajo para un runner lleno no se reclama. En un modo de socket el controlador no lo envía mientras el último informe de salud del runner no muestre ningún hueco libre, y un runner que está lleno o deteniéndose responde `refused` por estar ocupado; en modo base de datos el runner responde `503`. En ambos casos el controlador escribe `Waiting for a free slot on runner <name>` una vez en la salida y vuelve a ofrecer el trabajo cada 10 segundos, durante [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) como máximo (60 por defecto). Después el trabajo falla con *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Un trabajo abortado mientras espera termina `aborted` sin llegar nunca al runner.

---

## Varios runners

El controlador no reparte los trabajos entre runners por sí sola: cada trabajo va a un runner, el que nombra el formulario o el predeterminado. Más contenedores de runner ayudan de dos formas:

* **Como runners propios** : cada uno tiene su propio `RTE_NAME` y su propia entrada en **Conexiones > Runners**: pide unirse y un admin lo aprueba, o presenta un token de unión (consulta [Pedir unirse](../runners/list.html#asking-to-join)). Un formulario elige uno con `runner: <name>`, por ejemplo un runner con las colecciones de VMware, o uno en otra zona de red; los demás se ejecutan en el runner predeterminado
* **Como réplicas tras una misma dirección** (solo en modo base de datos) : varios contenedores de runner con el mismo `RTE_URL` y el mismo `RTE_TOKEN`, como los pods tras un Service de Kubernetes, comparten un runner, y la dirección reparte las llamadas entre ellos. Una réplica llena responde `503`, y el siguiente intento puede caer en otra. El controlador sigue un trabajo a través de la base de datos, así que da igual qué réplica responda a sus llamadas de estado

En un modo de socket (consulta [Modos](modes.html)) una entrada en **Conexiones > Runners** tiene un socket, con un único runner: un segundo runner que inicia sesión con el mismo `RTE_NAME` le quita el socket al primero. Dale a cada runner un nombre propio, y deja que los formularios elijan entre ellos con `runner:`.

Todo runner en modo base de datos escribe un heartbeat en la base de datos cada 10 segundos, y uno que se registra a sí mismo comprueba su fila de runner cada 30 segundos. Para un runner en modo de socket, el nodo del controlador que tiene su socket escribe el heartbeat por él cada 20 segundos, mientras el socket está abierto. La página **Estado** lista cada runner con su versión. El worker elimina la entrada que un runner en modo base de datos registró él mismo cuando ese runner lleva 10 minutos sin escribir ningún heartbeat, y cuando el predeterminado es una de esas entradas cuyo runner se detuvo, el siguiente runner que hace la comprobación toma el predeterminado. Un runner de la semilla de configuración, añadido a mano o unido por un socket nunca se elimina de esa forma.

---

## Cuando un runner se detiene o muere

**Cuando un runner se detiene.** Con `SIGTERM` (`docker stop`, una actualización progresiva, una reducción de escala) el runner deja de aceptar trabajos: `/ready` responde `503`, y un trabajo nuevo se rechaza por estar ocupado (`503` en modo base de datos), así que el controlador espera, o en modo base de datos la dirección lo envía a otra réplica. Los playbooks en ejecución tienen [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) para terminar, 25 por defecto, y luego el runner sale. **Cuando un runner muere.** Un runner de Node matado (sin memoria, un nodo perdido, el fin del tiempo de parada) se lleva sus playbooks con él: nada los mueve a otro runner, y nada los vuelve a ejecutar. Sus trabajos se dan por `abandoned`, por el propio runner o por el controlador cuando vuelve con el mismo id, que un contenedor reiniciado conserva (`rte-<hostname>-<port>`), o por el worker, cuando el heartbeat del runner tiene dos minutos de antigüedad en modo base de datos, o [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) en un modo de socket (60 por defecto). Un playbook que guardó [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) se pausa en su lugar. Comprueba en los hosts gestionados qué hizo el playbook antes de volver a lanzarlo.

Un [Runner](runner/) en Go ejecuta sus trabajos en contenedores propios, que siguen sin él: al reiniciarse, los encuentra y sigue leyendo donde se detuvo. El contenedor de un trabajo que se mata termina su trabajo como `abandoned` de la misma forma.

**Mientras un runner está caído.** En un modo de socket un trabajo nuevo para él espera a su socket, hasta `RTE_QUEUE_MINUTES` y un minuto más, y luego falla con *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. En modo base de datos falla al momento con *the runner at ... is unreachable*, salvo que otra réplica responda en su dirección.
