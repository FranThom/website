---
layout: default
title: Posar tasques en pausa
parent: Tasques
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Posar tasques en pausa
{: .no_toc }

Aturar una tasca en execució entre dos passos, i deixar que continuï més tard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A partir de la 7.10.0 una tasca es pot posar en pausa i reprendre, i un playbook sobreviu al reinici del seu runner.

---

## Què fa una pausa

Una pausa mai atura una tasca a mitges: el que s'executa ara acaba, i la tasca espera abans del pas següent.

| Tasca | Es posa en pausa | Mentre és en pausa |
|---|---|---|
| Un playbook en un runner d'AnsibleForms | Abans de la seva tasca Ansible següent | El seu procés espera, viu, i ocupa un lloc del seu runner |
| Un workflow | Quan acaben els nodes en execució, abans del node següent | No s'executa res; qualsevol node controlador la reprèn |

Un workflow es posa en pausa sencer: un node que executa un playbook l'acaba, i cap node es posa en pausa sol.

Les altres tasques no es poden posar en pausa i només ofereixen **Avorta**:

* les tasques d'AWX, AAP i Ascender, i les de Semaphore, Rundeck i Jenkins;
* una tasca multistep (obsoleta).

La sortida indica `Paused by` i `Resumed by` amb l'usuari, i la durada no compta el temps que ha estat en pausa.

---

## Qui pot posar una tasca en pausa

Posar en pausa i reprendre requereixen els mateixos permisos que avortar, sense una opció de rol pròpia:

| Usuari | Pot posar en pausa i reprendre |
|---|---|
| El propietari de la tasca | Les seves pròpies tasques |
| Admin (rol `admin`), o opció de rol `manageAllJobs` | Qualsevol tasca |

`showAllJobLogs` mostra les tasques d'altres usuaris, però no et deixa posar-les en pausa.

---

## Posar en pausa i reprendre

Una tasca que es pot posar en pausa té un botó taronja a la pàgina, entre **En execució** i **Avorta**, i al formulari:

* **Pausa després de la tasca Ansible actual**, per a un playbook;
* **Pausa després del pas actual**, per a un workflow.

Un cop demanada, el botó diu **Pausa sol·licitada** fins que la tasca arriba a la pausa. Llavors passa a `paused`, el temps s'atura, i la pàgina s'obre al final de la sortida, amb **Reprèn** en taronja i la casella **Hora de pausa**.

La línia de títol de la pàgina de la tasca ofereix també **Posa la tasca en pausa** i **Reprèn la tasca**. A l'API són `POST /api/v2/job/{id}/pause` i `POST /api/v2/job/{id}/resume`; una represa enviada abans d'arribar a la pausa la retira.

---

## La llista En pausa

El menú **Tasques** les llista a **Present**, com **En pausa** (`/jobs/paused`), amb el comptador taronja si n'hi ha. Les tasques marcades es reprenen juntes amb **Reprèn**, o s'avorten juntes amb **Avorta**, que pregunta abans. El menú de la fila (⋮) d'una tasca en pausa ofereix també **Reprèn** i **Avorta**, i un clic a la fila obre la seva pàgina.

---

## El límit de temps de la pausa

Una tasca en pausa massa temps s'avorta: un playbook en pausa ocupa un lloc del runner, memòria i connexions.

| Opció | Per defecte | Què defineix |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Les hores que una tasca pot estar en pausa; `0` no n'avorta mai cap |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Quan s'executa la comprovació |

El [procés del sistema](system-tasks.html) **Avortar tasques en pausa vençudes** revisa les tasques en pausa cada 5 minuts i avorta les que passen del límit, com diu la seva sortida. El límit es defineix a **Configuració > Sistema > General**, pestanya **Tasques**.

---

## Reprendre després de reiniciar el runner

Un playbook desa punts de control mentre s'executa, perquè un reinici del seu runner no l'acabi com a abandonat. Després de cada tasca Ansible, el runner registra els facts de cada host, els resultats registrats, els valors de `set_fact` i `include_vars` i la primera tasca sense acabar, xifrats a la base de dades i suprimits al final.

Si el runner s'ha reiniciat sense ell, el playbook queda en pausa en lloc d'abandonat, i la sortida diu on s'ha aturat. **Reprèn** l'inicia de nou a la primera tasca sense acabar, amb els seus facts i variables, sense els hosts fallits.

Un playbook es reprèn bé quan:

* cada tasca té un `name` sense Jinja, que cap altra tasca del playbook fa servir;
* fa servir `import_tasks` i `import_role`, cap `include_tasks`, `include_role`, `add_host` ni `group_by`;
* les tasques són idempotents: la que corria en aturar-se el runner torna a córrer, a cada host;
* els seus plays s'executen amb l'estratègia `linear`, sense `serial` ni `vars_prompt`.

Una represa es rebutja on no es pot restaurar res, per exemple dins un bloc amb `rescue` o `always`, o mentre un handler notificat encara no s'ha executat. La pàgina amaga llavors **Reprèn**, la sortida diu per què, i només queda **Avorta**.

---

## Quins runners poden posar en pausa

Posar un playbook en pausa requereix un runner 7.10.0 o posterior, i els punts de control el mode de socket:

| Runner | Pausa i represa | Represa després d'un reinici |
|---|---|---|
| [Runner de Node](../rte/run.html), mode `outbound` o `inbound` | Sí | Sí |
| Runner de Node, mode `database` obsolet | Sí | No: la tasca acaba com a abandonada |
| [Runner](../rte/runner/#pause-and-resume), en Go | Sí, a Docker, Podman i Kubernetes | Sí |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | No | No |

A Kubernetes, una tasca que el Runner va iniciar abans d'actualitzar-se a la 7.10.0 no es pot posar en pausa: registra la pausa i la tasca continua. Un playbook iniciat abans de la 7.10.0 no té punts de control i no es pot reprendre després d'un reinici.
