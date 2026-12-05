---
layout: default
title: Pausar trabajos
parent: Trabajos
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Pausar trabajos
{: .no_toc }

Detener un trabajo en ejecución entre dos pasos, y dejar que siga más tarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Desde 7.10.0 un trabajo se puede pausar y reanudar, y un playbook sobrevive al reinicio de su runner.

---

## Qué hace una pausa

Una pausa nunca detiene un trabajo a medias: lo que se ejecuta termina, y el trabajo espera antes del siguiente paso.

| Trabajo | Se pausa | Mientras está en pausa |
|---|---|---|
| Un playbook en un runner de AnsibleForms | Antes de su siguiente tarea | Su proceso espera, vivo, y ocupa un hueco de su runner |
| Un workflow | Cuando terminan sus nodos en ejecución, antes de su siguiente nodo | No se ejecuta nada; cualquier nodo controlador lo reanuda |

Un workflow se pausa entero: un nodo que ejecuta un playbook lo termina, y un nodo nunca se pausa por sí solo.

Los demás trabajos no se pueden pausar y solo ofrecen **Abortar**:

* los trabajos de AWX, AAP y Ascender, y los de Semaphore, Rundeck y Jenkins;
* un trabajo multistep (obsoleto).

La salida indica `Paused by` y `Resumed by` con el usuario, y la duración no cuenta el tiempo en pausa.

---

## Quién puede pausar un trabajo

Pausar y reanudar requieren los mismos permisos que abortar, sin una opción de rol propia:

| Usuario | Puede pausar y reanudar |
|---|---|
| El propietario del trabajo | Sus propios trabajos |
| Admin (rol `admin`), u opción de rol `manageAllJobs` | Cualquier trabajo |

`showAllJobLogs` muestra los trabajos de otros usuarios, pero no permite pausarlos.

---

## Pausar y reanudar

Un trabajo que se puede pausar tiene un botón naranja en su página, entre **En ejecución** y **Abortar**, y en el formulario:

* **Pausar tras la tarea actual**, para un playbook;
* **Pausar tras el paso actual**, para un workflow.

Una vez pedida, el botón dice **Pausa solicitada** hasta que el trabajo llega a su pausa. Pasa entonces a `paused`, su tiempo se detiene, y su página se abre al final de la salida, con **Reanudar** en naranja y la casilla **Hora de pausa**.

La línea de título de la página del trabajo ofrece también **Pausar trabajo** y **Reanudar trabajo**. En la API son `POST /api/v2/job/{id}/pause` y `POST /api/v2/job/{id}/resume`; una reanudación enviada antes de llegar a la pausa la retira.

---

## La lista En pausa

El menú **Trabajos** los lista bajo **Presente**, como **En pausa** (`/jobs/paused`), con el contador naranja si hay alguno. Los trabajos marcados se reanudan juntos con **Reanudar**, o se abortan juntos con **Abortar**, que pregunta antes. El menú de la fila (⋮) de un trabajo en pausa ofrece también **Reanudar** y **Abortar**, y un clic en la fila abre su página.

---

## El límite de tiempo de pausa

Un trabajo en pausa demasiado tiempo se aborta: un playbook en pausa ocupa un hueco del runner y memoria.

| Ajuste | Por defecto | Qué define |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Las horas que un trabajo puede estar en pausa; `0` nunca aborta ninguno |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Cuándo se ejecuta la comprobación |

La [tarea del sistema](system-tasks.html) **Abortar trabajos en pausa vencidos** revisa los trabajos en pausa cada 5 minutos y aborta los que superan el límite, como dice su salida. El límite se ajusta en **Configuración > Sistema > General**, pestaña **Trabajos**.

---

## Reanudar tras reiniciar el runner

Un playbook guarda puntos de control mientras se ejecuta, para que un reinicio del runner no lo abandone. Tras cada tarea, el runner registra los facts de cada host, los resultados registrados, los valores de `set_fact` e `include_vars` y la primera tarea sin terminar, cifrados en la base de datos hasta que el trabajo termina.

Cuando su runner se reinició sin él, el playbook queda en pausa en vez de abandonado, y su salida dice dónde se detuvo. **Reanudar** lo inicia de nuevo en su primera tarea sin terminar, con sus facts y variables, sin sus hosts fallidos.

Un playbook se reanuda bien cuando:

* cada tarea tiene un `name` sin Jinja, que ninguna otra tarea del playbook usa;
* usa `import_tasks` e `import_role`, ningún `include_tasks`, `include_role`, `add_host` ni `group_by`;
* sus tareas son idempotentes: la tarea en curso al detenerse el runner se repite, en cada host;
* sus plays se ejecutan con la estrategia `linear`, sin `serial` ni `vars_prompt`.

Una reanudación se rechaza donde nada se puede restaurar, como en un bloque con `rescue` o `always`, o mientras un handler notificado no se ha ejecutado. La página oculta entonces **Reanudar**, y la salida dice por qué.

---

## Qué runners pueden pausar

Pausar un playbook requiere un runner 7.10.0 o posterior, y sus puntos de control un runner en un modo de socket:

| Runner | Pausar y reanudar | Reanudar tras un reinicio |
|---|---|---|
| [Runner de Node](../rte/run.html), modo `outbound` o `inbound` | Sí | Sí |
| Runner de Node, modo `database` obsoleto | Sí | No: el trabajo termina como abandonado |
| [Runner](../rte/runner/#pause-and-resume) en Go | Sí, en Docker, Podman y Kubernetes | Sí |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | No | No |

En Kubernetes, un trabajo que el Runner inició antes de actualizarse a 7.10.0 no se puede pausar: registra la pausa y el trabajo sigue. Un playbook iniciado antes de 7.10.0 no tiene puntos de control.
