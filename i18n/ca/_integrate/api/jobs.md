---
layout: default
title: Tasques
parent: API REST
nav_order: 2
translated_from: b7a6dc8d6a58968b9bef710a1c005dd1e03e97f2
---

# Tasques
{: .no_toc }

Llançar un formulari, seguir la tasca, avortar-la, rellançar-la o aprovar-la
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Una tasca és una execució d'un formulari. Llança-la amb el nom del formulari i els seus valors, i després segueix-la pel seu ID.

---

## Llançar un formulari

Envia el nom del formulari i els seus valors a `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

La petició accepta aquestes propietats:

| Propietat | Significat |
|---|---|
| `formName` | El nom del formulari que es llança. Obligatori. |
| `extravars` | Les variables extra de la tasca. També s'accepta `payload` com a nom alternatiu. |
| `rawFormData` | Els valors dels camps del formulari, tal com els té el navegador. La [validació del llançament](../launch-validation/) els comprova i construeix les extravars a partir d'ells. |
| `credentials` | Credencials que es passen a la tasca, pel nom. |
| `files` | Els fitxers pujats als camps de fitxer del formulari (consulta [Pujada de fitxers](../launch-validation/file-uploads.html)). |

La resposta conté l'ID de la tasca nova:

```json
{ "id": 42 }
```

Per executar la tasca en mode detallat, afegeix `"__verbose__": true` a les extravars. Necessita l'opció de rol `allowVerboseMode`, o el llançament respon `403`.

---

## Pujar un fitxer

Un formulari amb un camp de fitxer necessita que primer es pugi el fitxer. Envia'l com a part multipart `file` a `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

La resposta descriu el fitxer desat:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Passa'l sense canvis al `files` del llançament, sota el nom del camp de fitxer: `"files": { "firmware": { ... } }`. El servidor el comprova amb el seu propi disc (consulta [Pujada de fitxers](../launch-validation/file-uploads.html)).

---

## Seguir la tasca

Llegeix la tasca pel seu ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

La tasca conté el seu `status`, les seves `extravars` (també com a `payload`, el mateix objecte), els seus `subjobs` i el seu `output`. La sortida és HTML amb els colors de la pàgina de la tasca; afegeix `?text=true` per obtenir text pla, més adequat per a un script o un registre:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

El seu `status` és `running` mentre s'executa, `approve` mentre espera una aprovació, i `paused` mentre és [en pausa](#pause-and-resume).

Una tasca acaba amb un d'aquests:

| Estat | Significat |
|---|---|
| `success` | La tasca ha acabat sense errors |
| `failed` | La tasca ha fallat |
| `warning` | Una tasca de diversos passos ha acabat, però un pas que té `continue` definit ha fallat pel camí |
| `aborted` | La tasca s'ha avortat |
| `rejected` | L'aprovació s'ha rebutjat, així que el que l'esperava no s'ha executat |
| `abandoned` | El procés que seguia la tasca s'ha aturat (un reinici, un contenidor substituït) i s'ha abandonat la tasca |

Una tasca que s'executava en un runner quan es va abandonar encara pot acabar amb el seu resultat real, si al final aquell runner l'acaba.

Des de 7.10.0 la tasca també inclou la seva pausa, que llegeix la pàgina de la tasca:

| Camp | Significat |
|---|---|
| `pause_requested` | `1` mentre s'ha demanat una pausa que encara no s'ha assolit, si no `0` |
| `paused_by` | L'usuari que ha demanat la pausa, fins que la tasca es reprèn |
| `paused_at` | Quan la tasca ha arribat a la pausa, `null` un cop represa |
| `paused_seconds` | Els segons de les seves pauses anteriors, que la durada no compta |
| `ran_before_pause` | Els segons que s'ha executat fins a la pausa, `null` mentre `paused_at` ho és |
| `resume_refused` | Només en una tasca `paused`: per què no pot continuar (només queda avortar-la), o `null` si pot |

Un registre de la llista de tasques també inclou `paused_at`, `paused_seconds` i `ran_before_pause`.

---

## Cercar tasques

`GET /api/v2/job` llista primer les tasques més noves, com a `{ "count": ..., "records": [ ... ] }`. Aquests paràmetres de consulta en restringeixen la llista:

| Paràmetre | Significat |
|---|---|
| `records` | Quantes tasques, com a màxim. El valor predeterminat és [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (1000), i 5000 el màxim tret que `JOBS_LIST_SIZE` sigui més alt. |
| `user`, `user_type` | Només les tasques d'aquest usuari. `user_type` és `local` quan s'omet (`ldap`, `azuread`, `oidc` per als altres). |
| `runner` | Només les tasques que s'han executat en aquest runner |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Un usuari veu les seves pròpies tasques i les tasques que esperen una aprovació que pot donar un dels seus rols. Un administrador, o un rol amb l'opció `showAllJobLogs` o `manageAllJobs`, veu totes les tasques. Un registre conté el resum de la tasca (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); llegeix la tasca mateixa per obtenir-ne les extravars i la sortida.

`GET /api/v2/job/approvals` respon amb un número: quantes tasques esperen una aprovació que l'usuari pot donar.

---

## Més informació sobre una tasca

Aquests endpoints llegeixen més dades d'una tasca:

| Crida | Què retorna |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Els valors dels camps amb què es va llançar la tasca, tal com els tenia el formulari. S'apliquen els mateixos permisos que en un rellançament: la teva pròpia tasca (o totes les tasques per a un administrador o un rol amb `manageAllJobs`), un formulari que permeti rellançar, i l'opció de rol `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Els esdeveniments estructurats d'una tasca de playbook (des de la 7.3.0, per a un playbook en un runner d'AnsibleForms de la 7.3.0 o posterior): cada play, tasca, resultat per host i el resum, amb els seus `order`, `type`, `play`, `task`, `host`, `duration` i `time` |
| `GET /api/v2/job/{id}/events/{order}` | Un d'aquests esdeveniments amb tot el seu `result`, tal com el mostra el diàleg **Resultat de la tasca**; `400` quan `order` no és un nombre enter, `404` quan la tasca no té aquest esdeveniment |
| `GET /api/v2/job/{id}/node/{nodeId}` | Un node d'una tasca de workflow: `{ "node", "job", "extravars", "artifacts" }`, on `job` és l'ID de la tasca pròpia del node, o `null` quan el node no s'ha executat. |
| `GET /api/v2/job/{id}/relaunch-options` | A partir de la 7.7.0, el que pot ser un rellançament a més del complet: `{ "failedHosts", "fromFailedNode" }` (vegeu més avall); `403` per a un usuari que no pot rellançar la tasca |

---

## Altres accions

Aquests endpoints actuen sobre una tasca existent:

| Crida | Acció |
|---|---|
| `POST /api/v2/job/{id}/abort` | Avorta una tasca en execució o en pausa |
| `POST /api/v2/job/{id}/pause` | Posa en pausa una tasca de playbook o de workflow en execució després del pas actual (vegeu [Posar en pausa i reprendre](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Reprèn una tasca en pausa, o retira una pausa que encara no s'ha assolit |
| `POST /api/v2/job/{id}/relaunch` | Rellança una tasca, tal com es va executar o amb canvis (consulta [Rellançar](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Aprova una tasca que espera aprovació; la teva pròpia tasca respon `403`, tret que la seva aprovació defineixi `allowSelf: true` o siguis administrador |
| `POST /api/v2/job/{id}/reject` | Rebutja una tasca que espera aprovació |
| `GET /api/v2/job/{id}/download` | Baixa la sortida de la tasca |
| `DELETE /api/v2/job/{id}` | Suprimeix una tasca |

Avortar, aprovar, rebutjar i suprimir responen amb un missatge, i un rellançament també amb l'ID de la tasca nova:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Afegeix `?verbose=true` a un rellançament per executar la tasca nova en mode detallat, amb l'opció de rol `allowVerboseMode`. Una tasca que és en un estat que no correspon a l'acció, per exemple avortar una tasca que ja ha acabat, respon `409`.

### Rellançar part d'una tasca

A partir de la 7.7.0 el cos d'un rellançament pot demanar només una part de la tasca, amb un de dos indicadors, mai tots dos:

| Cos | La tasca nova |
|---|---|
| `{ "failedHostsOnly": true }` | S'executa només en els hosts on ha fallat la tasca, com fa **En els hosts fallits** (vegeu [Rellançar en els hosts fallits](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Rellança una tasca de workflow fallida des del seu node fallit (vegeu [Rellançar des del node fallit](../workflows/running.html#relaunch-from-the-failed-node)) |

Qualsevol dels dos va amb `values` o sense. Una nova execució en els hosts fallits també respon amb els hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Una tasca sense hosts fallits per tornar a executar, o una que no es pot rellançar des del seu node fallit, respon `400` amb el motiu. Els dos indicadors junts també responen `400`.

Per saber per endavant quin indicador accepta una tasca, `GET /api/v2/job/{id}/relaunch-options` respon tal com ho llegeix la pàgina de la tasca:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` és `null` quan la tasca no ofereix una nova execució en els seus hosts fallits, també quan ha fallat en tots els hosts, i `fromFailedNode` és `true` per a una tasca de workflow fallida que es pot tornar a executar des del seu node fallit. `GET /api/v2/job/{id}` inclou la mateixa resposta com a `relaunchOptions` per a una tasca acabada, `null` per a un usuari que no la pot rellançar.

### Posar en pausa i reprendre

Des de 7.10.0 dues crides sense cos aturen una tasca entre dos passos i la deixen continuar (vegeu [Posar tasques en pausa](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Una pausa respon tan bon punt es demana: la tasca acaba la seva tasca Ansible (un playbook) o els nodes en execució (un workflow), i després el seu `status` és `paused`. Una represa enviada abans retira la pausa, i la resposta ho indica amb `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Totes dues requereixen els mateixos permisos que avortar: el propietari de la tasca, un admin, o un rol amb `manageAllJobs`, no només `showAllJobLogs`.

Es rebutgen amb aquestes respostes:

| Resposta | Quan |
|---|---|
| `403` | La tasca és d'un altre usuari, i no ets admin ni tens `manageAllJobs` |
| `404` | Cap tasca no té aquest ID |
| `409` en una pausa | La tasca no es pot posar en pausa, no s'està executant, o ja s'ha demanat una pausa o un avortament |
| `409` en una represa | La tasca no és en pausa, o no pot continuar: el missatge diu per què, i només queda avortar-la |

Només un playbook en un runner d'AnsibleForms i una tasca de workflow pròpia es poden posar en pausa. Una tasca d'AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins, un multistep i un workflow niat en un altre responen `409`: avorta-les en lloc d'això.
