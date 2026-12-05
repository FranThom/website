---
layout: default
title: Jobs
parent: REST-API
nav_order: 2
translated_from: b7a6dc8d6a58968b9bef710a1c005dd1e03e97f2
---

# Jobs
{: .no_toc }

Ein Formular starten, den Job verfolgen, abbrechen, erneut starten oder genehmigen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ein Job ist ein Lauf eines Formulars. Starten Sie ihn mit dem Namen und den Werten des Formulars und verfolgen Sie ihn dann über seine ID.

---

## Ein Formular starten

Senden Sie den Formularnamen und seine Werte an `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

Die Anfrage nimmt diese Eigenschaften:

| Eigenschaft | Bedeutung |
|---|---|
| `formName` | Der Name des zu startenden Formulars. Pflichtangabe. |
| `extravars` | Die Extra-Variablen für den Job. `payload` wird als anderer Name dafür akzeptiert. |
| `rawFormData` | Die Werte der Formularfelder, wie der Browser sie hält. Die [Startvalidierung](../launch-validation/) prüft diese und baut daraus die Extravars auf. |
| `credentials` | Anmeldedaten, die dem Job übergeben werden, nach Namen. |
| `files` | Die Uploads der Dateifelder des Formulars (siehe [Datei-Uploads](../launch-validation/file-uploads.html)). |

Die Antwort enthält die ID des neuen Jobs:

```json
{ "id": 42 }
```

Um den Job im ausführlichen Modus laufen zu lassen, fügen Sie den Extravars `"__verbose__": true` hinzu. Das braucht die Rollenoption `allowVerboseMode`, sonst antwortet der Start `403`.

---

## Eine Datei hochladen

Ein Formular mit einem Dateifeld braucht zuerst die hochgeladene Datei. Senden Sie sie als Multipart-Teil `file` an `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

Die Antwort beschreibt den gespeicherten Upload:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Übergeben Sie sie unverändert in den `files` des Starts, unter dem Namen des Dateifelds: `"files": { "firmware": { ... } }`. Der Server prüft sie gegen seine eigene Festplatte (siehe [Datei-Uploads](../launch-validation/file-uploads.html)).

---

## Den Job verfolgen

Lesen Sie den Job über seine ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

Der Job enthält seinen `status`, seine `extravars` (auch als `payload`, dasselbe Objekt), seine `subjobs` und seinen `output`. Die Ausgabe ist HTML mit den Farben der Job-Seite; fügen Sie `?text=true` für reinen Text hinzu, was zu einem Skript oder einem Protokoll passt:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

Sein `status` ist `running`, solange er läuft, `approve`, solange er auf eine Genehmigung wartet, und `paused`, solange er [pausiert](#pause-and-resume) ist.

Ein Job endet mit einem dieser Werte:

| Status | Bedeutung |
|---|---|
| `success` | Der Job wurde ohne Fehler beendet |
| `failed` | Der Job ist fehlgeschlagen |
| `warning` | Ein Multistep-Job wurde beendet, aber ein Schritt mit gesetztem `continue` ist unterwegs fehlgeschlagen |
| `aborted` | Der Job wurde abgebrochen |
| `rejected` | Die Genehmigung wurde verweigert, daher lief nicht, was darauf wartete |
| `abandoned` | Der Prozess, der den Job verfolgte, wurde gestoppt (ein Neustart, ein ersetzter Container), und der Job wurde aufgegeben |

Ein Job, der auf einem Runner lief, als er aufgegeben wurde, kann dennoch mit seinem tatsächlichen Ergebnis enden, wenn dieser Runner ihn doch noch zu Ende bringt.

Ab 7.10.0 enthält der Job auch seine Pause, die die Seite des Jobs liest:

| Feld | Bedeutung |
|---|---|
| `pause_requested` | `1`, solange eine Pause angefordert und noch nicht erreicht ist, sonst `0` |
| `paused_by` | Der Benutzer, der die Pause anforderte, bis der Job fortgesetzt wird |
| `paused_at` | Wann der Job seine Pause erreichte, `null`, sobald er fortgesetzt wurde |
| `paused_seconds` | Die Sekunden seiner früheren Pausen, die seine Dauer auslässt |
| `ran_before_pause` | Die Sekunden, die er bis zu seiner Pause lief, `null`, solange `paused_at` es ist |
| `resume_refused` | Nur bei einem Job mit `paused`: warum er nicht weiterlaufen kann (nur Abbrechen bleibt), oder `null`, wenn er es kann |

Ein Eintrag der Jobliste enthält ebenfalls `paused_at`, `paused_seconds` und `ran_before_pause`.

---

## Jobs finden

`GET /api/v2/job` listet die neuesten Jobs zuerst auf, als `{ "count": ..., "records": [ ... ] }`. Diese Query-Parameter grenzen die Liste ein:

| Parameter | Bedeutung |
|---|---|
| `records` | Wie viele Jobs höchstens. Der Standard ist [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (1000), und 5000 das Maximum, sofern `JOBS_LIST_SIZE` nicht höher ist. |
| `user`, `user_type` | Nur die Jobs dieses Benutzers. `user_type` ist `local`, wenn es weggelassen wird (`ldap`, `azuread`, `oidc` für die anderen). |
| `runner` | Nur die Jobs, die auf diesem Runner liefen |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Ein Benutzer sieht seine eigenen Jobs und die Jobs, die auf eine Genehmigung warten, die eine seiner Rollen erteilen darf. Ein Admin oder eine Rolle mit der Option `showAllJobLogs` oder `manageAllJobs` sieht jeden Job. Ein Datensatz enthält die Zusammenfassung des Jobs (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); lesen Sie den Job selbst für seine Extravars und seine Ausgabe.

`GET /api/v2/job/approvals` antwortet mit einer Zahl: wie viele Jobs auf eine Genehmigung warten, die der Benutzer erteilen darf.

---

## Mehr über einen Job

Diese Endpunkte lesen mehr von einem Job:

| Aufruf | Was er zurückgibt |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Die Feldwerte, mit denen der Job gestartet wurde, wie das Formular sie hielt. Es gelten dieselben Berechtigungen wie für einen erneuten Start: Ihr eigener Job (oder jeder Job für einen Admin oder eine Rolle mit `manageAllJobs`), ein Formular, das den erneuten Start erlaubt, und die Rollenoption `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Die strukturierten Ereignisse eines Playbook-Jobs (ab 7.3.0, für ein Playbook auf einem AnsibleForms-Runner ab 7.3.0): jedes Play, jeder Task, jedes Host-Ergebnis und die Zusammenfassung, mit ihren `order`, `type`, `play`, `task`, `host`, `duration` und `time` |
| `GET /api/v2/job/{id}/events/{order}` | Eines dieser Ereignisse mit seinem ganzen `result`, wie der Dialog **Ergebnis der Aufgabe** es zeigt; `400`, wenn `order` keine ganze Zahl ist, `404`, wenn der Job kein solches Ereignis hat |
| `GET /api/v2/job/{id}/node/{nodeId}` | Ein Knoten eines Workflow-Jobs: `{ "node", "job", "extravars", "artifacts" }`, wobei `job` die ID des eigenen Jobs des Knotens ist, oder `null`, wenn der Knoten nicht lief. |
| `GET /api/v2/job/{id}/relaunch-options` | Ab 7.7.0, was ein Neustart neben dem vollständigen sein kann: `{ "failedHosts", "fromFailedNode" }` (siehe unten); `403` für einen Benutzer, der den Job nicht neu starten darf |

---

## Weitere Aktionen

Diese Endpunkte wirken auf einen bestehenden Job:

| Aufruf | Aktion |
|---|---|
| `POST /api/v2/job/{id}/abort` | Einen laufenden oder pausierten Job abbrechen |
| `POST /api/v2/job/{id}/pause` | Einen laufenden Playbook- oder Workflow-Job nach seinem aktuellen Schritt pausieren (siehe [Pausieren und fortsetzen](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Einen pausierten Job fortsetzen, oder eine noch nicht erreichte Pause zurücknehmen |
| `POST /api/v2/job/{id}/relaunch` | Einen Job erneut starten, wie er lief oder mit Änderungen (siehe [Erneut starten](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Einen Job genehmigen, der auf Genehmigung wartet; Ihr eigener Job antwortet `403`, sofern seine Genehmigung nicht `allowSelf: true` setzt oder Sie Admin sind |
| `POST /api/v2/job/{id}/reject` | Einen Job ablehnen, der auf Genehmigung wartet |
| `GET /api/v2/job/{id}/download` | Die Ausgabe des Jobs herunterladen |
| `DELETE /api/v2/job/{id}` | Einen Job löschen |

Abbrechen, Genehmigen, Ablehnen und Löschen antworten mit einer Meldung, ein erneuter Start zusätzlich mit der ID des neuen Jobs:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Fügen Sie einem erneuten Start `?verbose=true` hinzu, um den neuen Job im ausführlichen Modus laufen zu lassen, mit der Rollenoption `allowVerboseMode`. Ein Job, der sich im falschen Zustand für die Aktion befindet, zum Beispiel beim Abbrechen eines bereits beendeten Jobs, antwortet `409`.

### Einen Teil eines Jobs neu starten

Ab 7.7.0 kann der Body eines Neustarts nur einen Teil des Jobs verlangen, mit einem von zwei Flags, nie beiden:

| Body | Der neue Job |
|---|---|
| `{ "failedHostsOnly": true }` | Läuft nur auf den Hosts, auf denen der Job fehlschlug, wie **Auf fehlgeschlagenen Hosts** (siehe [Auf den fehlgeschlagenen Hosts neu starten](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Startet einen fehlgeschlagenen Workflow-Job ab seinem fehlgeschlagenen Knoten neu (siehe [Ab dem fehlgeschlagenen Knoten neu starten](../workflows/running.html#relaunch-from-the-failed-node)) |

Jedes Flag geht mit oder ohne `values`. Ein Neustart auf den fehlgeschlagenen Hosts antwortet auch mit den Hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Ein Job ohne fehlgeschlagene Hosts zum Neustarten, oder einer, der nicht ab seinem fehlgeschlagenen Knoten neu gestartet werden kann, antwortet `400` mit dem Grund. Beide Flags zusammen antworten ebenfalls `400`.

Um vorher zu wissen, welches Flag ein Job annimmt, antwortet `GET /api/v2/job/{id}/relaunch-options` so, wie die Seite des Jobs es liest:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` ist `null`, wenn der Job keinen Neustart auf seinen fehlgeschlagenen Hosts bietet, auch wenn er auf jedem Host fehlschlug, und `fromFailedNode` ist `true` für einen fehlgeschlagenen Workflow-Job, der ab seinem fehlgeschlagenen Knoten erneut laufen kann. `GET /api/v2/job/{id}` enthält dieselbe Antwort als `relaunchOptions` für einen beendeten Job, `null` für einen Benutzer, der ihn nicht neu starten darf.

### Pausieren und fortsetzen

Ab 7.10.0 halten zwei Aufrufe ohne Body einen Job zwischen zwei Schritten an und lassen ihn weiterlaufen (siehe [Jobs pausieren](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Eine Pause antwortet, sobald sie angefordert ist: Der Job beendet seinen Task (ein Playbook) oder seine laufenden Knoten (ein Workflow), dann lautet sein `status` `paused`. Ein Fortsetzen davor nimmt die Pause zurück, und seine Antwort sagt es mit `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Beide erfordern dieselben Rechte wie das Abbrechen: der Besitzer des Jobs, ein Admin oder eine Rolle mit `manageAllJobs`, nicht nur `showAllJobLogs`.

Sie lehnen mit diesen Antworten ab:

| Antwort | Wann |
|---|---|
| `403` | Der Job gehört einem anderen Benutzer, und Sie sind kein Admin und haben kein `manageAllJobs` |
| `404` | Kein Job hat diese ID |
| `409` bei einer Pause | Der Job kann nicht pausieren, läuft nicht, oder eine Pause oder ein Abbruch ist bereits angefordert |
| `409` bei einem Fortsetzen | Der Job ist nicht pausiert oder kann nicht weiterlaufen: Die Meldung sagt warum, und nur Abbrechen bleibt |

Nur ein Playbook auf einem AnsibleForms-Runner und ein eigenständiger Workflow-Job können pausieren. Ein Job von AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins, ein Multistep und ein in einen anderen verschachtelter Workflow antworten `409`: Brechen Sie sie stattdessen ab.
