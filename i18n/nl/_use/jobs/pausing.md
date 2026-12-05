---
layout: default
title: Jobs pauzeren
parent: Jobs
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Jobs pauzeren
{: .no_toc }

Een lopende job tussen twee stappen stilzetten, en hem later verder laten gaan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vanaf 7.10.0 kan een job gepauzeerd en hervat worden, en overleeft een playbook een herstart van zijn runner.

---

## Wat een pauze doet

Een pauze stopt een job nooit halverwege: wat nu draait, maakt het af, en de job wacht vóór zijn volgende stap.

| Job | Pauzeert | Tijdens de pauze |
|---|---|---|
| Een playbook op een AnsibleForms-runner | Vóór zijn volgende taak | Zijn proces wacht, levend, en houdt een plek van zijn runner bezet |
| Een workflow | Zodra zijn lopende knooppunten klaar zijn, vóór het volgende | Er draait niets; elk controllerknooppunt hervat hem |

Een workflow pauzeert als geheel: een knooppunt met een playbook maakt het af, en geen knooppunt pauzeert alleen.

Andere jobs kunnen niet pauzeren en bieden alleen **Afbreken**:

* de jobs van AWX, AAP en Ascender, en die van Semaphore, Rundeck en Jenkins;
* een multistep-job (verouderd).

De uitvoer meldt `Paused by` en `Resumed by` met de gebruiker, en de duur laat de tijd weg dat de job gepauzeerd was.

---

## Wie een job mag pauzeren

Pauzeren en hervatten vragen dezelfde rechten als afbreken, zonder een eigen roloptie:

| Gebruiker | Mag pauzeren en hervatten |
|---|---|
| De eigenaar van de job | Zijn eigen jobs |
| Admin (rol `admin`), of roloptie `manageAllJobs` | Elke job |

`showAllJobLogs` toont de jobs van andere gebruikers, maar laat je ze niet pauzeren.

---

## Pauzeren en hervatten

Een job die kan pauzeren, toont een oranje knop op zijn pagina, tussen **Actief** en **Afbreken**, en op zijn formulier:

* **Pauzeren na de huidige taak**, voor een playbook;
* **Pauzeren na de huidige stap**, voor een workflow.

Eenmaal gevraagd, zegt de knop **Pauze aangevraagd** tot de job zijn pauze bereikt. Hij heeft dan status `paused`, zijn tijd staat stil, en zijn pagina opent aan het einde van de uitvoer, met **Hervatten** in oranje.

De titelregel van de pagina van de job biedt ook **Job pauzeren** en **Job hervatten**. Via de API zijn dat `POST /api/v2/job/{id}/pause` en `POST /api/v2/job/{id}/resume`; een hervatting vóór de pauze bereikt is, trekt hem in.

---

## De lijst Gepauzeerd

Het menu **Jobs** toont ze onder **Heden**, als **Gepauzeerd** (`/jobs/paused`), het aantal oranje zolang er een wacht. Aangevinkte jobs worden samen hervat met **Hervatten**, of samen afgebroken met **Afbreken**, dat eerst vraagt. Het menu van de rij (⋮) van een gepauzeerde job biedt ook **Hervatten** en **Afbreken**.

---

## De tijdslimiet van een pauze

Een job die te lang gepauzeerd blijft, wordt afgebroken: een gepauzeerd playbook houdt runnerplek en geheugen bezet.

| Instelling | Standaard | Wat ze instelt |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | De uren dat een job gepauzeerd mag blijven; `0` breekt er nooit een af |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Wanneer de controle draait |

De [systeemtaak](system-tasks.html) **Verlopen gepauzeerde jobs afbreken** controleert elke 5 minuten de gepauzeerde jobs en breekt af wat de limiet overschrijdt. De limiet staat onder **Instellingen > Systeem > Algemeen**, tabblad **Jobs**.

---

## Hervatten na een herstart van de runner

Een playbook houdt checkpoints bij, zodat een herstart van zijn runner het niet als verlaten beëindigt. Na elke taak legt de runner de facts van elke host vast, de geregistreerde resultaten, de waarden van `set_fact` en `include_vars` en de eerste onafgemaakte taak, versleuteld in de database tot de job eindigt.

Kwam zijn runner terug zonder het playbook, dan wordt het gepauzeerd in plaats van verlaten, en de uitvoer zegt waar het stopte. **Hervatten** start het bij de eerste onafgemaakte taak, met facts en variabelen, zonder mislukte hosts.

Een playbook hervat goed als:

* elke taak een `name` zonder Jinja heeft, die geen andere taak van het playbook draagt;
* het `import_tasks` en `import_role` gebruikt, geen `include_tasks`, `include_role`, `add_host` of `group_by`;
* zijn taken idempotent zijn: de taak die liep toen de runner stopte, draait opnieuw, op elke host;
* zijn plays draaien met de strategie `linear`, zonder `serial` of `vars_prompt`.

Een hervatting wordt geweigerd waar niets te herstellen is, zoals in een blok met `rescue` of `always`, of zolang een gemelde handler niet gedraaid heeft. De pagina verbergt dan **Hervatten**, en de uitvoer zegt waarom.

---

## Welke runners kunnen pauzeren

Een playbook pauzeren vraagt een runner vanaf 7.10.0, en zijn checkpoints een runner in een socketmodus:

| Runner | Pauzeren en hervatten | Hervatten na een herstart |
|---|---|---|
| [Node-runner](../rte/run.html), modus `outbound` of `inbound` | Ja | Ja |
| Node-runner, verouderde modus `database` | Ja | Nee: de job eindigt als verlaten |
| [Runner](../rte/runner/#pause-and-resume) in Go | Ja, op Docker, Podman en Kubernetes | Ja |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Nee | Nee |

Op Kubernetes kan een job die de Runner vóór zijn upgrade naar 7.10.0 startte, niet pauzeren: hij logt de pauze en de job draait door. Een playbook dat vóór 7.10.0 startte, hield geen checkpoints bij en kan na een herstart niet hervatten.
