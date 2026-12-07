---
layout: default
title: "Ajustes de un runner"
parent: Runners
nav_order: 3
translated_from: ad871a50242485eae263cd826f1795ea67641e61
---

# Los ajustes de un runner
{: .no_toc }

Sus pestañas, los ajustes de un runner AnsibleForms, y Probar conexión
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pestañas

La página de un runner muestra los pasos de su diálogo como pestañas, más lo que se ejecuta en él:

| Pestaña | Qué contiene |
|---|---|
| Detalles | El nombre y la descripción, el interruptor **Predeterminado** y el interruptor **Activado**, iguales para todos los tipos de runner |
| Tipo | El producto, como en el diálogo. Para un runner AnsibleForms también su **Modo**: **Base de datos (obsoleto)**, **Entrante** o **Saliente**, el `RTE_MODE` con el que funciona (consulta [Modos](../rte/modes.html)) |
| Configuración | Solo de un runner AnsibleForms: su **Modo** en palabras y, en un modo de socket, su **Conexión**, sus ajustes (consulta [La pestaña Configuración](#the-settings-tab)), su **Imagen predeterminada** y su **Imagen** |
| Credenciales | La **Credencial** con la que inicia sesión, una credencial de Conexiones > Credenciales del tipo del runner, que contiene su token o su login y la dirección de su servidor. La de un runner AnsibleForms contiene su `RTE_TOKEN`, y su dirección salvo que sea saliente. **Proyecto** para Semaphore, Rundeck y Jenkins |
| Formularios | Los formularios que se ejecutan en él, y cómo: **Lo nombra** o **Como runner por defecto**. Una fila abre el formulario |
| Trabajos | Los últimos 100 trabajos que se ejecutaron en él, con su estado, inicio, final y duración. Una fila abre el trabajo |

Cada pestaña tiene su propia dirección, como `/settings/runners/<id>/rte` para Configuración, así que un enlace o un marcador la abre. Un runner sin esa pestaña se abre en Detalles.

Los dos interruptores de la pestaña Detalles son campos como los demás, que escribe **Guardar**. **Predeterminado** convierte el runner en el predeterminado de su tipo; se desactiva haciendo predeterminado a otro runner. **Activado** activa o desactiva el runner: desactivado, no le llega ningún trabajo, tampoco como predeterminado de su tipo (consulta [Predeterminado y Activado](list.html#default-and-enabled)).

Un runner que pidió unirse se abre con un recuadro amarillo, **Este runner ha pedido unirse**, con su huella y lo que dijo de sí mismo, y **Aprobar** y **Rechazar** (consulta [Aprobar un runner](list.html#approving-a-runner)). Un runner de la [semilla de configuración](../seed/) lo indica en la parte superior de su página, y es de solo lectura.

---

## La pestaña Configuración

La pestaña Configuración gestiona un runner AnsibleForms desde el controlador, sin editar su entorno allí donde se ejecuta. **Conexión.** Un runner en un modo de socket muestra una etiqueta: **Conectado** o **No conectado**. Al pasar el ratón, **Conectado** muestra el nodo del controlador que tiene su socket, la versión del runner y cuántos de sus trabajos se están ejecutando. **No conectado** significa que ningún nodo del controlador tiene un socket con él: comprueba que el runner se está ejecutando, su dirección o `CONTROLLER_URL`, y su token.

**Ajustes.** Un runner en modo saliente o entrante tiene cuatro ajustes, todos vacíos por defecto:

| Ajuste | Equivale a | Qué hace |
|---|---|---|
| Máximo de trabajos simultáneos | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Cuántos playbooks ejecuta a la vez, `10` por defecto; `0` no pone límite |
| Caché de archivos | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Cuánto de los archivos de los trabajos que le envió el controlador conserva, en MB, `1024` por defecto; `0` no conserva ninguno |
| Tiempo de espera al parar | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Cuánto espera un runner que se detiene a sus playbooks en ejecución, `25` segundos por defecto |
| Archivos de trabajo | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transferencia**: el controlador envía los archivos de un trabajo con el trabajo. **Local**: se ejecuta desde sus propias carpetas montadas |

**Qué valor prevalece.** Un valor en la página prevalece sobre la misma variable definida en el runner. Un campo vacío usa la variable propia del runner, o si no el valor predeterminado. Bajo cada campo la página indica cuál: **Sustituye a RTE_MAX_JOBS definida en el runner (3)**, o **Vacío: el runner usa su propia RTE_MAX_JOBS, 3**; el marcador de posición muestra el valor que representa un campo vacío.

**Cómo llegan al runner.** Los ajustes se guardan con el runner en la base de datos del controlador. El controlador los envía por el socket del runner cuando se conecta y cada vez que se guardan, y el runner los aplica al momento: una caché más pequeña se recorta, un nuevo límite cuenta a partir del siguiente trabajo. El runner los guarda solo en memoria y no escribe ningún archivo: tras un reinicio los vuelve a recibir al conectarse, antes de su primer trabajo.

Un runner de Node en modo base de datos (obsoleto) no tiene socket: lee estos ajustes de sus propias variables, y la pestaña lo indica.

**Imagen predeterminada.** Desde la 7.9.0 un [Runner](../rte/runner/) conectado, que ejecuta cada trabajo en un contenedor propio, tiene una **Imagen predeterminada** en esta pestaña: la imagen en la que se ejecutan sus trabajos cuando su formulario no nombra ninguna. Ofrece `rte-full`, `rte-core` y los entornos de ejecución del diseñador con una compilación correcta. Con **Su propia imagen (RTE_IMAGE)**, los trabajos se ejecutan en el `RTE_IMAGE` del Runner. Un formulario nombra la suya con `executionEnvironment` (consulta [Su entorno de ejecución](../forms/ansible.html#its-execution-environment)). Un runner de Node ejecuta cada trabajo en su propia imagen, así que su pestaña no tiene ese campo.

---

## Probar conexión

Los botones de arriba a la derecha actúan sobre el runner tal como está guardado. Junto a **Guardar** están **Probar conexión** y **Eliminar**, y en la pestaña Credenciales **Añadir credencial**, que crea una credencial del tipo del runner y la selecciona. Un token o una contraseña no se vuelven a mostrar una vez guardados: cámbialos en la credencial.

**Probar conexión** comprueba que el runner responde y acepta su token o su login, y lo indica en un mensaje: **La conexión con el runner es correcta**, o por qué ha fallado. No ejecuta ningún trabajo. Para un runner AnsibleForms comprueba también el contrato que habla el runner (consulta [El contrato](../rte/images.html#the-contract)):

| Modo | Qué lee la prueba | Cuándo falla |
|---|---|---|
| Saliente o Entrante | Quién tiene su socket, según lo registra cada nodo del controlador, y lo que dijo el runner al conectarse. No llama a nada | Ningún nodo del controlador tiene un socket con él: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, o para uno entrante, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. O el runner habla un contrato distinto de 3 |
| Base de datos (obsoleto) | El `/rte/v1/health` del runner, llamado con su token | El runner no responde en su dirección, rechaza el token, o habla un contrato distinto de 2 |

La etiqueta **Conexión** de la pestaña Configuración muestra el mismo estado del socket sin necesidad de una prueba.
