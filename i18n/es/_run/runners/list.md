---
layout: default
title: Añadir un runner
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Añadir un runner
{: .no_toc }

Quién puede añadir un runner, la lista, y aprobar uno que pide unirse
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quién puede añadir uno

Un runner recibe las credenciales de cada trabajo que ejecuta, así que solo el rol **admin** gestiona los runners. Un admin añade, cambia, activa o desactiva y elimina runners, y aprueba o rechaza un runner que pidió unirse. Los usuarios con acceso a los ajustes los ven y pueden probarlos, pero no cambiarlos. Un runner declarado en la [semilla de configuración](../seed/) es de solo lectura en su página: cámbialo en el archivo de la semilla.

---

## La lista

La página de **Conexiones > Runners** lista cada runner con estas columnas:

| Columna | Significado |
|---|---|
| Activado | Si recibe trabajos. Un runner desactivado no recibe ningún trabajo, aunque sea el predeterminado de su tipo. |
| Nombre | Cómo se refieren a él los formularios, con `runner: <name>`. |
| Tipo | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck o Jenkins. El runner predeterminado de su tipo lleva detrás una etiqueta **Predeterminado**. |
| Descripción | Para qué sirve. |

**Columnas** añade dos más, ocultas por defecto: **Modo**, el modo de un runner AnsibleForms (Saliente, Entrante o Base de datos (obsoleto), consulta [Modos](../rte/modes.html)), y **Conexión**, si un nodo del controlador tiene un socket con un runner en modo de socket: **Conectado** o **No conectado**.

Desde 7.3.0 los runners pendientes de aprobación no aparecen en la lista sino en un aviso encima de ella, consulta [Aprobar un runner](#approving-a-runner). **Añadir Runner** abre un diálogo por pasos: **Runner** (nombre y descripción), **Tipo** y **Credenciales**. Un runner AnsibleForms tiene dos más después de **Tipo**: **Modo** (Saliente, el predeterminado para uno nuevo, Entrante o Base de datos (obsoleto)) e **Imagen**, la imagen que ejecuta su contenedor, para arrancarlo. En el paso **Tipo** cada producto tiene una indicación: la de AnsibleForms dice *El runner propio de AnsibleForms, para playbooks y workflows*. Una fila abre la página propia del runner, y su menú ofrece:

| Acción | Qué hace |
|---|---|
| Editar | Abre su página |
| Probar conexión | Comprueba que responde y acepta su credencial, consulta [Probar conexión](runner-page.html#test-connection) |
| Activar, Desactivar | Lo activa o lo desactiva, según cuál no esté |
| Cambiar credenciales | Abre la pestaña Credenciales de su página |
| Eliminar | Lo elimina |

---

## Predeterminado y Activado

El predeterminado de cada tipo es donde se ejecutan los formularios de ese tipo cuando no nombran ningún runner:

| Predeterminado para | Dónde se ejecutan estos formularios cuando no nombran ningún runner |
|---|---|
| Formularios de playbook y workflows | Los formularios `ansible` y los workflows, en un runner AnsibleForms |
| Formularios AWX, AAP y Ascender | Los formularios `awx`, `aap` y `ascender`, en un runner AWX |
| Formularios Semaphore | Los formularios `semaphore` |
| Formularios Rundeck | Los formularios `rundeck` |
| Formularios Jenkins | Los formularios `jenkins` |

El primer runner de un tipo se convierte en su predeterminado, así que un único runner por tipo no necesita ningún paso más. Para que otro runner sea el predeterminado, activa el interruptor **Predeterminado** en su página (consulta [Ajustes de un runner](runner-page.html)).

Un runner desactivado sigue en la lista con sus ajustes, pero no le llega ningún trabajo, tampoco como predeterminado de su tipo. Un trabajo para él falla con *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Actívalo o desactívalo con **Activar** o **Desactivar** en el menú de su fila, o con el interruptor **Activado** en su página. Un runner nuevo está activado, y los runners que existían antes de 7.3.0 están activados tras la actualización. La [semilla de configuración](../seed/example.html) puede desactivar uno con `enabled: false`.

---

## Pedir unirse

Desde 7.3.0, un runner AnsibleForms en un modo de socket (`outbound` o `inbound`) que el controlador aún no conoce pide unirse. Se presenta con su propio `RTE_TOKEN` y su `RTE_NAME`: un runner saliente cuando llama por primera vez al controlador, uno entrante en su única llamada de registro. Sin token de unión, el controlador entonces:

1. Guarda el `RTE_TOKEN` del runner en una nueva credencial de tipo AnsibleForms llamada `<name>-rte` (con un número añadido si ese nombre está ocupado), y para un runner entrante su dirección, `RTE_URL`
2. Añade un runner con el nombre de `RTE_NAME`, tipo AnsibleForms, en su modo, que inicia sesión con esa credencial, marcado como **Pendiente de aprobación** y desactivado. Su descripción indica el host desde el que lo pidió

Un runner saliente sigue conectado mientras espera, pero no recibe ningún trabajo. El controlador no llama a uno entrante hasta que está aprobado. Ambos escriben en el log que esperan a que un admin los apruebe en **Conexiones > Runners**, con la huella de su token.

Un runner entrante con un `RTE_URL` `https://` envía además su certificado cuando pide unirse, y el controlador lo fija: a partir de ahí el controlador solo llama a ese runner cuando presenta el mismo certificado, así que uno autofirmado funciona sin CA (consulta [Entrante](../rte/modes.html#inbound)).

Como mucho 20 runners pueden esperar aprobación a la vez: los siguientes se rechazan hasta que se aprueben o rechacen algunos. Una solicitud que nadie atiende en 24 horas la elimina el worker, junto con su credencial.

Un runner con el nombre de uno que el controlador ya conoce, pero con otro token, se rechaza y no pide unirse. Dale el token de ese runner, o elimina el runner para que pida unirse. Un [token de unión](#join-tokens) solo sirve mientras ese runner sigue pendiente de aprobación.

---

## Aprobar un runner

Los runners pendientes de aprobación salen de la lista de **Conexiones > Runners** y pasan a un aviso naranja encima de ella, como **2 Runners esperan aprobación**, con una línea por runner: su nombre, host, dirección IP, modo, dirección y huella. La campana de la cabecera los cuenta, para los usuarios que pueden ver los runners (consulta [la campana](../jobs/#the-jobs-page)). Un clic en el aviso abre el diálogo **Revisar aprobación** para cada runner por turnos; un clic en un nombre abre solo ese. Su página muestra los mismos datos en un recuadro amarillo, **Este runner ha pedido unirse**. Comprueba que es uno que arrancaste tú antes de aprobarlo:

| Campo | Qué muestra |
|---|---|
| Huella | Los primeros 8 dígitos hexadecimales del SHA-256 de su `RTE_TOKEN`, como `abcd-ef12`. El runner la escribe en el log al arrancar, y el [instalador](../installation/installer.html#a-runner) la muestra al final. Debe ser la misma |
| Huella del certificado | En el diálogo, para un runner entrante sobre HTTPS: los primeros 8 dígitos hexadecimales del SHA-256 del certificado que fija el controlador (sus bytes DER), como `abcd-ef12`. El runner la escribe en el log al arrancar y el [instalador](../installation/installer.html#a-runner) la muestra al final. Debe ser la misma |
| Host | El host en el que se ejecuta |
| Dirección IP | La dirección desde la que llamó al controlador |
| Modo | Saliente o Entrante |
| Uri | La dirección de un runner entrante, donde el controlador le llama |
| Versión | Su versión |
| Solicitado el | Cuándo pidió unirse |

**Aprobar** y **Rechazar**, en el diálogo o en el recuadro de su página, deciden:

| Acción | Qué ocurre |
|---|---|
| Aprobar | El runner se activa y recibe trabajos a partir de ahora. Se convierte en el predeterminado de su tipo si no hay ninguno |
| Rechazar | El runner se elimina con su credencial, y su socket se cierra. Puede volver a pedir unirse; entonces vuelve a esperar aprobación |

Solo un admin aprueba o rechaza un runner.

---

## Tokens de unión

Un token de unión aprueba un runner al momento, para instalaciones desatendidas: un runner arrancado con [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), o instalado con la opción `--join` del instalador, lo presenta una vez y se añade activado, sin esperar. Los tokens de unión no tienen página en la interfaz: un admin los crea a través de la [API REST](../api/), en `/api/v2/runner`:

| Llamada | Qué hace |
|---|---|
| `POST /api/v2/runner/jointoken` | Crea un token de unión. El cuerpo lleva su `name`, y opcionalmente `expiresInHours` (sin él: no caduca nunca) y `maxUses` (sin él: cualquier número de runners) |
| `GET /api/v2/runner/jointoken` | Lista los tokens de unión, del más nuevo al más antiguo, con sus usos y si aún se pueden usar; nunca los tokens en sí |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Lo revoca: ya no añade ningún runner, y sigue en la lista |
| `DELETE /api/v2/runner/jointoken/<id>` | Lo elimina |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

La respuesta contiene el token, que empieza por `afj_`, solo esta vez: únicamente se guarda su SHA-256. Un runner que lo presenta recibe la misma credencial y la misma entrada que uno que [pide unirse](#asking-to-join), activado, y su descripción nombra el token de unión. A partir de ahí el runner inicia sesión con su propio token, así que el token de unión puede caducar o revocarse sin afectarle. Revocar o eliminar un token de unión no toca los runners que añadió.

Un token de unión nunca da un token nuevo a un runner aprobado. Cuando ya existe un runner AnsibleForms con ese nombre:

| El runner | Qué ocurre |
|---|---|
| Espera aprobación | Recibe el token nuevo en su credencial, y sigue esperando la aprobación de un admin |
| Está aprobado | Se rechaza con `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. El token de unión no se consume |
| Viene de la [semilla de configuración](../seed/) | Se rechaza: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Por eso un runner instalado de nuevo con un token nuevo inicia sesión con el token de su credencial, o un admin cambia ese token en **Conexiones > Credenciales**, o elimina el runner para que se una como nuevo.

---

## Registro en modo base de datos

Un runner de Node en modo base de datos, obsoleto desde 7.3.0, se registra a sí mismo por defecto, en su `RTE_URL` o si no en su propia dirección y puerto. El worker elimina ese runner cuando lleva 10 minutos sin escribir ningún heartbeat. Un runner añadido a mano, por la semilla de configuración o por un runner en modo de socket nunca se elimina de esa forma. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), que activa o desactiva este registro, está obsoleta en 7.3.0 junto con el modo base de datos: un runner en modo de socket pide unirse, o se une con un token de unión. Para gestionar tú esos runners mientras tanto, arranca el runner con `RTE_REGISTER=0` y añádelo aquí con tipo AnsibleForms, modo **Base de datos (obsoleto)**, y una credencial AnsibleForms con su dirección y el mismo token. Para pasarlo a un modo de socket, consulta [Modos](../rte/modes.html#database-deprecated).
