---
layout: default
title: Escalado
parent: En producción
nav_order: 4
translated_from: 0e20314a45328f50a54861741bd05c614de0fda0
---

# Escalado
{: .no_toc }

Varios nodos del controlador y un worker, junto a uno o varios runners
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Roles

Todos los contenedores de AnsibleForms ejecutan el mismo código de servidor, y [`AF_ROLE`](../customization/server.html#env_AF_ROLE) decide qué hace cada uno:

| `AF_ROLE` | Imagen | Ejecuta | Cuántos |
|---|---|---|---|
| `all` (sin definir) | `ansibleforms` | La interfaz web y la API del controlador, y el worker, en un solo proceso: lo predeterminado | 1 |
| `controller` | `ansibleforms` | La interfaz web y la API | Tantos como quieras, detrás de un balanceador de carga |
| `worker` | `ansibleforms` | El trabajo en segundo plano: el esquema de la base de datos y sus actualizaciones, la semilla de configuración, las programaciones, la copia nocturna, las sincronizaciones de repositorios y las limpiezas | Uno trabajando; los demás esperan y toman el relevo |
| `rte` | `ansibleforms-rte-full` (o `-rte-core`, `-rte-base`) | El [runner de Node](../rte/run.html), obsoleto: los playbooks, en su propio contenedor | Tantos como quieras |

La instalación más pequeña es un contenedor sin `AF_ROLE` junto a un runner: es lo que ejecutan el [proyecto Docker Compose](../installation/docker-compose.html) y el [chart de Helm](../installation/kubernetes.html). Cualquier otro valor de `AF_ROLE` detiene el proceso al arrancar.

Hasta la 7.7, el rol `controller` se llamaba `app`. Desde la 7.8.0 `AF_ROLE=app` está obsoleto y se elimina en la 8.0: sigue funcionando como `controller`, con un aviso en el log al arrancar, y el nodo conserva su nombre `app-`, así que vuelve a encontrar sus propios trabajos tras la actualización.

---

## El runner

El runner que ejecuta los playbooks tiene su propia sección: [Runner de AnsibleForms](../rte/runner/). El runner propio de AnsibleForms es el Runner, en Go, un producto aparte con su propia imagen (`ansibleforms-rte-runner`), no un rol de este servidor. Arranca cada trabajo en un contenedor propio, un pod en Kubernetes, de la imagen de un [entorno de ejecución](../runtime-environments.html), así que la CPU y la memoria de los trabajos se consumen en su host de contenedores o su clúster, no en el contenedor del runner. La sección trata [sus modos](../rte/modes.html), [varios runners](../rte/several.html), [otro centro de datos](../rte/another-datacenter.html) y [el runner de Node](../rte/run.html), el rol `rte` obsoleto de arriba, que ejecuta cada playbook dentro de su propio contenedor.

---

## Varios nodos del controlador

Para atender a más usuarios, o para sobrevivir a la pérdida de un nodo, divídelo en nodos `controller` detrás de un balanceador de carga y un `worker`.

### Qué comparten los nodos
{: .no_toc }

Los nodos se coordinan entre sí a través de la base de datos y de un volumen compartido:

* **La base de datos** : los trabajos, el bloqueo del worker, el bloqueo del diseñador, la lista de nodos, los leases de los runners (qué nodo del controlador tiene el socket de cada runner) y los avisos de cambio que mantienen al día las cachés de cada nodo. Una credencial, un runner o una programación editados en un nodo están en vigor en todos en menos de 5 segundos
* **El volumen persistente** (`/app/dist/persistent`) : formularios, la configuración, repositorios, archivos subidos, copias de seguridad y el `.env` gestionado. Todos los nodos del controlador y el worker montan el mismo, en lectura y escritura
* **La carpeta ssh** (`/home/node/.ssh`) : la clave y los hosts conocidos para git sobre ssh; el worker crea la clave en su primer arranque
* **[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET)** : el mismo en todos los nodos del controlador, o un token firmado por un nodo lo rechaza el siguiente. Un nodo del controlador se niega a arrancar sin él
* **[`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET)** : el mismo en todos los nodos del controlador y en el worker, o una credencial guardada por uno no la puede leer otro. Un runner en un modo socket nunca lo lee; solo lo necesita un runner de Node en el modo base de datos, obsoleto, que se registra a sí mismo

Da también a todos los contenedores el mismo usuario de base de datos: un worker en espera solo puede terminar la sesión de uno caído cuando es la suya.

### El bloqueo del worker
{: .no_toc }

Solo trabaja un worker a la vez. Tiene el bloqueo de base de datos `ansibleforms_worker`; cuando se detiene, la base de datos libera el bloqueo y un worker en espera lo toma en menos de 10 segundos. Cuando el host del worker cae sin despedirse, la base de datos podría mantener el bloqueo durante horas, así que un worker en espera termina esa sesión cuando ningún worker ha escrito un latido durante dos minutos, y toma el relevo.

Un worker que pierde el bloqueo frente a otro se detiene, y su contenedor se reinicia como el que espera. Un worker cuyo arranque falla también se detiene, para no quedarse con el bloqueo sin hacer nada. Galera y la replicación de grupo no comparten el bloqueo entre los nodos de la base de datos: apunta todos los workers al mismo nodo de base de datos.

### Trabajos y nodos
{: .no_toc }

Cada contenedor se nombra a sí mismo `<role>-<hostname>-<port>`, sin nada que configurar, y la página **Estado** los lista todos con su rol y su versión, cuál es el worker, y un aviso cuando ejecutan versiones distintas.

Un trabajo que se ejecuta en un runner de AnsibleForms pertenece a ese runner, y continúa aunque desaparezca el nodo del controlador que lo lanzó. Cualquier otro trabajo (un trabajo de plantilla en AWX u otro runner, un trabajo de workflow, o los pasos de un formulario de varios pasos obsoleto) pertenece al nodo del controlador que lo lanzó. Un contenedor que se reinicia termina sus propios trabajos sin acabar, y el worker termina los trabajos de un contenedor que lleva dos minutos sin responder, como un pod sustituido.

Un `SIGHUP` enviado a cualquier nodo vuelve a aplicar la [semilla de configuración](../seed/): un nodo del controlador le pide al worker que lo haga.

### Actualizar
{: .no_toc }

Actualiza **primero el worker** y después los nodos del controlador. El worker parchea el esquema, y un nodo del controlador de la versión nueva espera hasta que el esquema esté parcheado y escribe en el log a qué espera. Los nodos del controlador actualizados primero siguen sin estar listos hasta que el worker los sigue, mientras los antiguos siguen atendiendo. Los runners pueden seguirlos en cualquier momento, siempre que hablen el mismo contrato.

### Limitaciones
{: .no_toc }

Algunas cosas se quedan en un solo nodo:

* **El asistente de chat** guarda sus conversaciones en la memoria de un nodo del controlador: usa sesiones persistentes en el balanceador de carga (nginx `ip_hash`), o un único nodo del controlador
* **Los logs** se quedan en cada contenedor. Pon [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) fuera del volumen compartido, porque varios procesos rotando un mismo archivo pierden líneas. El visor de logs muestra el log del nodo que responde, así que centraliza la recogida de logs
* **Los ajustes** cambiados en las páginas de configuración se escriben en el `.env` gestionado del volumen compartido y se aplican en todos los nodos; los que requieren un reinicio lo requieren en todos los nodos

---

## Ejemplo de despliegue

El repositorio docker incluye un punto de partida completo en [scale](https://github.com/ansibleforms/docker/tree/main/scale):

| Servicio | Imagen | Rol |
|---|---|---|
| `db` | `mariadb:11` | La base de datos, con un usuario que solo tiene permisos sobre el esquema `AnsibleForms` |
| `controller1`, `controller2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=controller`, detrás del balanceador de carga |
| `worker1`, `worker2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=worker`: el segundo espera y toma el relevo |
| `rte` | `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | El [runner de Node](../rte/run.html), `RTE_MODE=inbound` y `RTE_FILES=local`: el controlador lo llama |
| `lb` | `nginx:stable` | Termina HTTPS en el puerto 8443 y reparte los navegadores entre los nodos del controlador con `ip_hash` |

El runner `rte` y la credencial con la que inicia sesión (su dirección `http://rte:8000` y `RTE_TOKEN`) se declaran en la [semilla de configuración](../seed/) `seed.yaml`, que el worker aplica en cada arranque; el runner no define `RTE_URL` y no se publica en el host.

Los nodos del controlador y los workers comparten un `.env`, con el usuario de la base de datos, `ENCRYPTION_SECRET`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, `CONFIG_SEED_PATH`, `HTTPS=0` detrás del balanceador de carga y un `LOG_PATH` fuera del volumen compartido. El runner no tiene `env_file`: solo recibe `RTE_TOKEN` desde `compose.yaml`, así que no guarda ninguna contraseña de la base de datos. Los nodos del controlador, los workers y el runner montan los mismos volúmenes persistente y ssh:

```bash
cp .env.example .env   # and fill in the secrets
docker compose up -d   # then https://localhost:8443
```

El servicio `rte` del ejemplo sigue siendo el runner de Node, obsoleto. Para ejecutar en su lugar el Runner en Go, dale la imagen `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` y el socket del motor de contenedores, como muestra [Docker y Podman](../rte/runner/docker.html#docker-compose).
