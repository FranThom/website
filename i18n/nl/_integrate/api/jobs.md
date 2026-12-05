---
layout: default
title: Jobs
parent: REST API
nav_order: 2
translated_from: b7a6dc8d6a58968b9bef710a1c005dd1e03e97f2
---

# Jobs
{: .no_toc }

Start een formulier, volg de job, breek hem af, start hem opnieuw of keur hem goed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Een job is één run van een formulier. Start hem met de naam en de waarden van het formulier, en volg hem daarna via zijn ID.

---

## Een formulier starten

Stuur de naam van het formulier en de waarden ervan naar `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

Het verzoek neemt deze eigenschappen:

| Eigenschap | Betekenis |
|---|---|
| `formName` | De naam van het formulier om te starten. Verplicht. |
| `extravars` | De extra variabelen voor de job. `payload` wordt geaccepteerd als andere naam ervoor. |
| `rawFormData` | De waarden van de velden van het formulier, zoals de browser ze bijhoudt. [Startvalidatie](../launch-validation/) controleert deze, en bouwt er de extravars uit op. |
| `credentials` | Referenties om aan de job door te geven, op naam. |
| `files` | De uploads van de bestandsvelden van het formulier (zie [Bestandsuploads](../launch-validation/file-uploads.html)). |

Het antwoord bevat het ID van de nieuwe job:

```json
{ "id": 42 }
```

Om de job in verbose-modus te draaien, voeg je `"__verbose__": true` toe aan de extravars. Daarvoor is de rol-optie `allowVerboseMode` nodig, anders antwoordt de start `403`.

---

## Een bestand uploaden

Een formulier met een bestandsveld heeft eerst het geüploade bestand nodig. Stuur het als multipart-deel `file` naar `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

Het antwoord beschrijft de opgeslagen upload:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Geef het ongewijzigd mee in de `files` van de start, onder de naam van het bestandsveld: `"files": { "firmware": { ... } }`. De server controleert het tegen zijn eigen schijf (zie [Bestandsuploads](../launch-validation/file-uploads.html)).

---

## De job volgen

Lees de job via zijn ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

De job bevat zijn `status`, zijn `extravars` (ook als `payload`, hetzelfde object), zijn `subjobs` en zijn `output`. De uitvoer is HTML met de kleuren van de jobpagina; voeg `?text=true` toe voor platte tekst, wat beter past bij een script of een log:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

De `status` is `running` terwijl hij draait, `approve` terwijl hij op goedkeuring wacht, en `paused` terwijl hij [gepauzeerd](#pause-and-resume) is.

Een job eindigt met een van deze:

| Status | Betekenis |
|---|---|
| `success` | De job is zonder fouten voltooid |
| `failed` | De job is mislukt |
| `warning` | Een multistep-job is voltooid, maar onderweg is een stap met `continue` mislukt |
| `aborted` | De job is afgebroken |
| `rejected` | De goedkeuring is geweigerd, dus wat erop wachtte is niet uitgevoerd |
| `abandoned` | Het proces dat de job volgde is gestopt (een herstart, een vervangen container) en de job is opgegeven |

Een job die op een runner draaide toen hij werd opgegeven, kan alsnog eindigen met zijn echte uitkomst, als die runner hem toch afmaakt.

Vanaf 7.10.0 bevat de job ook zijn pauze, die de pagina van de job leest:

| Veld | Betekenis |
|---|---|
| `pause_requested` | `1` zolang een pauze is gevraagd en nog niet bereikt, anders `0` |
| `paused_by` | De gebruiker die de pauze vroeg, tot de job hervat wordt |
| `paused_at` | Wanneer de job zijn pauze bereikte, `null` zodra hij hervat is |
| `paused_seconds` | De seconden van zijn eerdere pauzes, die zijn duur weglaat |
| `ran_before_pause` | De seconden dat hij draaide tot zijn pauze, `null` zolang `paused_at` dat is |
| `resume_refused` | Alleen bij een `paused` job: waarom hij niet verder kan (alleen afbreken blijft over), of `null` als hij dat wel kan |

Een record van de jobslijst bevat ook `paused_at`, `paused_seconds` en `ran_before_pause`.

---

## Jobs zoeken

`GET /api/v2/job` toont de nieuwste jobs eerst, als `{ "count": ..., "records": [ ... ] }`. Deze queryparameters beperken de lijst:

| Parameter | Betekenis |
|---|---|
| `records` | Hoeveel jobs, hooguit. De standaard is [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (1000), en 5000 het maximum tenzij `JOBS_LIST_SIZE` hoger is. |
| `user`, `user_type` | Alleen de jobs van deze gebruiker. `user_type` is `local` als je het weglaat (`ldap`, `azuread`, `oidc` voor de andere). |
| `runner` | Alleen de jobs die op deze runner draaiden |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Een gebruiker ziet zijn eigen jobs en de jobs die wachten op een goedkeuring die een van zijn rollen mag geven. Een beheerder, of een rol met de optie `showAllJobLogs` of `manageAllJobs`, ziet elke job. Een record bevat de samenvatting van de job (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); lees de job zelf voor de extravars en de uitvoer.

`GET /api/v2/job/approvals` antwoordt met een getal: hoeveel jobs wachten op een goedkeuring die de gebruiker mag geven.

---

## Meer over een job

Deze endpoints lezen meer van één job:

| Aanroep | Wat hij teruggeeft |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | De veldwaarden waarmee de job is gestart, zoals het formulier ze bijhield. Dezelfde rechten als bij opnieuw starten gelden: je eigen job (of elke job voor een beheerder of een rol met `manageAllJobs`), een formulier dat opnieuw starten toestaat, en de rol-optie `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | De gestructureerde events van een playbookjob (vanaf 7.3.0, voor een playbook op een AnsibleForms-runner van 7.3.0 of later): elke play, taak, hostresultaat en de recap, met hun `order`, `type`, `play`, `task`, `host`, `duration` en `time` |
| `GET /api/v2/job/{id}/events/{order}` | Een van die events met zijn volledige `result`, zoals het venster **Resultaat van de taak** het toont; `400` als `order` geen geheel getal is, `404` als de job zo'n event niet heeft |
| `GET /api/v2/job/{id}/node/{nodeId}` | Eén node van een workflowjob: `{ "node", "job", "extravars", "artifacts" }`, waarbij `job` het ID is van de eigen job van de node, of `null` als de node niet is uitgevoerd. |
| `GET /api/v2/job/{id}/relaunch-options` | Vanaf 7.7.0, wat een herstart naast de volledige kan zijn: `{ "failedHosts", "fromFailedNode" }` (zie hieronder); `403` voor een gebruiker die de job niet mag herstarten |

---

## Andere acties

Deze endpoints werken op een bestaande job:

| Aanroep | Actie |
|---|---|
| `POST /api/v2/job/{id}/abort` | Een lopende of gepauzeerde job afbreken |
| `POST /api/v2/job/{id}/pause` | Een lopende playbook- of workflowjob pauzeren na zijn huidige stap (zie [Pauzeren en hervatten](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Een gepauzeerde job hervatten, of een nog niet bereikte pauze intrekken |
| `POST /api/v2/job/{id}/relaunch` | Een job opnieuw starten, zoals hij draaide of met wijzigingen (zie [Opnieuw starten](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Een job goedkeuren die op goedkeuring wacht; je eigen job antwoordt `403`, tenzij de goedkeuring ervan `allowSelf: true` zet of je beheerder bent |
| `POST /api/v2/job/{id}/reject` | Een job afwijzen die op goedkeuring wacht |
| `GET /api/v2/job/{id}/download` | De uitvoer van de job downloaden |
| `DELETE /api/v2/job/{id}` | Een job verwijderen |

Afbreken, goedkeuren, afwijzen en verwijderen antwoorden met een bericht, en opnieuw starten ook met het ID van de nieuwe job:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Voeg `?verbose=true` toe aan het opnieuw starten om de nieuwe job in verbose-modus te draaien, met de rol-optie `allowVerboseMode`. Een job die in de verkeerde toestand is voor de actie, bijvoorbeeld bij het afbreken van een job die al is geëindigd, antwoordt `409`.

### Een deel van een job herstarten

Vanaf 7.7.0 kan de body van een herstart om een deel van de job vragen, met een van twee flags, nooit beide:

| Body | De nieuwe job |
|---|---|
| `{ "failedHostsOnly": true }` | Draait alleen op de hosts waarop de job mislukte, zoals **Op mislukte hosts** (zie [Herstarten op de mislukte hosts](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Herstart een mislukte workflowjob vanaf zijn mislukte node (zie [Herstarten vanaf het mislukte knooppunt](../workflows/running.html#relaunch-from-the-failed-node)) |

Elke flag werkt met of zonder `values`. Een herstart op de mislukte hosts antwoordt ook met de hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Een job zonder mislukte hosts om te herstarten, of een die niet vanaf zijn mislukte node kan worden herstart, antwoordt `400` met de reden. Beide flags samen antwoorden ook `400`.

Om vooraf te weten welke flag een job aanneemt, antwoordt `GET /api/v2/job/{id}/relaunch-options` zoals de pagina van de job het leest:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` is `null` als de job geen herstart op zijn mislukte hosts biedt, ook als hij op elke host mislukte, en `fromFailedNode` is `true` voor een mislukte workflowjob die opnieuw kan draaien vanaf zijn mislukte node. `GET /api/v2/job/{id}` bevat hetzelfde antwoord als `relaunchOptions` voor een geëindigde job, `null` voor een gebruiker die hem niet mag herstarten.

### Pauzeren en hervatten

Vanaf 7.10.0 houden twee aanroepen zonder body een job tussen twee stappen vast en laten hem verder gaan (zie [Jobs pauzeren](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Een pauze antwoordt zodra ze is gevraagd: de job maakt zijn taak (een playbook) of zijn lopende knooppunten (een workflow) af, daarna is zijn `status` `paused`. Een hervatting die eerder komt, trekt de pauze in, en het antwoord meldt dat met `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Beide vragen dezelfde rechten als afbreken: de eigenaar van de job, een admin, of een rol met `manageAllJobs`, niet `showAllJobLogs` alleen.

Ze weigeren met deze antwoorden:

| Antwoord | Wanneer |
|---|---|
| `403` | De job is van een andere gebruiker, en je bent geen admin en hebt geen `manageAllJobs` |
| `404` | Geen job heeft dit ID |
| `409` bij een pauze | De job kan niet pauzeren, draait niet, of er is al een pauze of afbreking gevraagd |
| `409` bij een hervatting | De job is niet gepauzeerd, of kan niet verder: het bericht zegt waarom, en alleen afbreken blijft over |

Alleen een playbook op een AnsibleForms-runner en een eigen workflowjob kunnen pauzeren. Een job van AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins, een multistep en een workflow binnen een andere antwoorden `409`: breek ze in plaats daarvan af.
