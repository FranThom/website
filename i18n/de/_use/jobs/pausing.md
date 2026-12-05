---
layout: default
title: Jobs pausieren
parent: Jobs
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Jobs pausieren
{: .no_toc }

Einen laufenden Job zwischen zwei Schritten anhalten und später fortsetzen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ab 7.10.0 lassen sich Jobs pausieren und fortsetzen, und ein Playbook übersteht den Neustart seines Runners.

---

## Was eine Pause bewirkt

Eine Pause hält einen Job nie mittendrin an: Was läuft, endet, und der Job wartet vor seinem nächsten Schritt.

| Job | Pausiert | Während der Pause |
|---|---|---|
| Ein Playbook auf einem AnsibleForms-Runner | Vor seinem nächsten Task | Sein Prozess wartet weiter und belegt einen Platz seines Runners |
| Ein Workflow | Sobald seine laufenden Knoten enden, vor dem nächsten Knoten | Nichts läuft; jeder Controller-Knoten setzt ihn fort |

Ein Workflow pausiert als Ganzes: Ein Knoten mit einem Playbook beendet es, und kein Knoten pausiert allein.

Andere Jobs können nicht pausieren und bieten nur **Abbrechen**:

* die Jobs von AWX, AAP und Ascender sowie die von Semaphore, Rundeck und Jenkins;
* ein Multistep-Job (veraltet).

Die Ausgabe nennt mit `Paused by` und `Resumed by` den Benutzer, und die Dauer lässt die Zeit der Pause aus.

---

## Wer einen Job pausieren darf

Pausieren und Fortsetzen erfordern dieselben Rechte wie das Abbrechen, ohne eigene Rollenoption:

| Benutzer | Darf pausieren und fortsetzen |
|---|---|
| Der Besitzer des Jobs | Seine eigenen Jobs |
| Admin (Rolle `admin`) oder Rollenoption `manageAllJobs` | Jeden Job |

`showAllJobLogs` zeigt die Jobs anderer Benutzer, erlaubt aber nicht, sie zu pausieren.

---

## Pausieren und fortsetzen

Ein pausierbarer Job zeigt eine orange Schaltfläche zwischen **Läuft** und **Abbrechen**, auch im Formular:

* **Nach dem aktuellen Task pausieren** bei einem Playbook;
* **Nach dem aktuellen Schritt pausieren** bei einem Workflow.

Danach zeigt die Schaltfläche **Pause angefordert**, bis der Job seine Pause erreicht. Er hat dann den Status `paused`, seine Zeit steht still, und seine Seite öffnet sich am Ende der Ausgabe, mit **Fortsetzen** in Orange.

Die Titelzeile der Seite des Jobs bietet auch **Job pausieren** und **Job fortsetzen**. Über die API sind es `POST /api/v2/job/{id}/pause` und `POST /api/v2/job/{id}/resume`; ein Fortsetzen vor Erreichen der Pause nimmt sie zurück.

---

## Die Liste Pausiert

Das Menü **Jobs** listet sie unter **Gegenwart** als **Pausiert** (`/jobs/paused`), die Anzahl orange, solange einer wartet. Angehakte Jobs werden gemeinsam mit **Fortsetzen** fortgesetzt oder mit **Abbrechen** abgebrochen, nach einer Rückfrage. Das Zeilenmenü (⋮) eines pausierten Jobs bietet auch **Fortsetzen** und **Abbrechen**.

---

## Das Zeitlimit der Pause

Ein zu lange pausierter Job wird abgebrochen, denn ein pausiertes Playbook belegt Platz und Speicher seines Runners.

| Einstellung | Standard | Was sie festlegt |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Die Stunden, die ein Job pausiert bleiben darf; `0` bricht nie ab |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Wann die Prüfung läuft |

Die [Systemaufgabe](system-tasks.html) **Abgelaufene Pausen-Jobs abbrechen** prüft alle 5 Minuten die pausierten Jobs und bricht die über dem Limit ab, was ihre Ausgabe sagt. Das Limit steht unter **Einstellungen > System > Allgemein**, Tab **Jobs**.

---

## Fortsetzen nach einem Neustart des Runners

Ein Playbook legt beim Laufen Checkpoints an, damit ein Neustart seines Runners es nicht als verwaist beendet. Nach jedem Task speichert der Runner die Facts jedes Hosts, die registrierten Ergebnisse, die Werte von `set_fact` und `include_vars` und den ersten unfertigen Task, verschlüsselt in der Datenbank, bis zum Ende des Jobs.

Kam der Runner ohne das Playbook wieder, wird es pausiert statt verwaist, und die Ausgabe sagt, wo es stehen blieb. **Fortsetzen** startet es bei seinem ersten unfertigen Task, mit Facts und Variablen, ohne fehlgeschlagene Hosts.

Ein Playbook lässt sich gut fortsetzen, wenn:

* jeder Task einen `name` ohne Jinja hat, den kein anderer Task des Playbooks trägt;
* es `import_tasks` und `import_role` nutzt, kein `include_tasks`, `include_role`, `add_host` oder `group_by`;
* seine Tasks idempotent sind: Der beim Stopp laufende Task läuft auf jedem Host erneut;
* seine Plays mit der Strategie `linear` laufen, ohne `serial` oder `vars_prompt`.

Ein Fortsetzen wird abgelehnt, wo nichts wiederherzustellen ist, etwa in einem Block mit `rescue` oder `always` oder solange ein Handler aussteht. Die Seite verbirgt dann **Fortsetzen**, die Ausgabe sagt warum, und nur **Abbrechen** bleibt.

---

## Welche Runner pausieren können

Das Pausieren erfordert einen Runner ab 7.10.0, die Checkpoints einen Runner in einem Socket-Modus:

| Runner | Pausieren und fortsetzen | Fortsetzen nach einem Neustart |
|---|---|---|
| [Node-Runner](../rte/run.html), Modus `outbound` oder `inbound` | Ja | Ja |
| Node-Runner, veralteter Modus `database` | Ja | Nein: Der Job endet als verwaist |
| [Runner](../rte/runner/#pause-and-resume), in Go | Ja, auf Docker, Podman und Kubernetes | Ja |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Nein | Nein |

Auf Kubernetes lässt sich ein Job, den der Runner vor seinem Upgrade auf 7.10.0 startete, nicht pausieren: Er protokolliert die Pause, der Job läuft weiter. Ein Playbook von vor 7.10.0 hat keine Checkpoints.
