---
layout: default
title: Bereinigung
parent: Jobs
nav_order: 6
translated_from: 8b8e6b6c844bf00db3a39016dbfcc9d05f32e27e
---

# Bereinigung
{: .no_toc }

Durch einen Neustart abgeschnittene Jobs, und wie lange beendete Jobs aufbewahrt werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Verwaiste Jobs

Ein laufender Job wird von dem AnsibleForms-Prozess verfolgt, der ihn gestartet hat. Endet diese Verfolgung, wird der Job als `abandoned` markiert:

* **Beim Start** werden die Jobs, die dieser Prozess vor seinem Neustart verfolgt hat, und die Jobs aus der Zeit vor 7, die kein Prozess verfolgt, als verwaist markiert, wenn sie noch `running` sind oder abgebrochen werden; das Protokoll zeigt `Abandoned <n> jobs`. Ein Job, der auf einem AnsibleForms-Runner läuft, bleibt unberührt: Er läuft ohne den Prozess, der ihn gestartet hat, weiter.
* **Jede Minute** markiert die [Systemaufgabe](system-tasks.html) **Gestoppte Knoten freigeben** die Jobs als verwaist, die ein anderer AnsibleForms-Prozess oder ein Runner im Datenbankmodus verfolgt, der seit 2 Minuten nicht mehr antwortet; das Protokoll zeigt `Abandoned <n> jobs followed by a node that stopped answering`. Ein Runner in einem Socket-Modus hat [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (standardmäßig 60), um zurückzukommen, und ein Job, ohne den er zurückkommt, wird sofort verwaist. Ein Playbook, das [Checkpoints](pausing.html#resuming-after-a-runner-restart) hinterlegt hat, wird stattdessen pausiert.
* **Jede Stunde** markiert die Systemaufgabe **Verwaiste Jobs beenden** die Jobs als verwaist, die vor mehr als einem Tag gestartet wurden, noch `running` sind und seit einem Tag keine Ausgabe geschrieben haben. Ein Job, der auf einem AnsibleForms-Runner läuft, bleibt auch hier unberührt: Dieser Runner regelt seine eigenen Jobs, wenn er neu startet.

Ab 7.3.0 wird ein Vorlagen-Job auf AWX, AAP oder Ascender, den ein Neustart oder ein gestoppter Knoten verwaist hat, wieder aufgenommen, wenn er innerhalb der letzten 24 Stunden gestartet wurde: Ein AnsibleForms-Prozess übernimmt ihn, verfolgt ihn wieder auf dem Runner, und der Job endet mit dem, was dort tatsächlich passiert ist. Jobs auf den anderen Runnern, Playbooks, Workflows und Multistep-Jobs bleiben verwaist.

Ein verwaistes Playbook ist möglicherweise teilweise gelaufen. Prüfen Sie die verwalteten Hosts, bevor Sie es neu starten; siehe [Ein Job zeigt den Status abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned).

---

## Aufbewahrung von Jobs

Beendete Jobs werden so viele Tage aufbewahrt, wie der Administrator in [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) setzt. Die nächtliche Systemaufgabe **Alte Jobs entfernen** (um 2:30) löscht die beendeten Jobs, mit ihrer Ausgabe und ihren Schritten, die vor mehr als so vielen Tagen geendet haben. Sie entfernt nur Jobs mit Status `success`, `failed`, `warning`, `aborted`, `rejected` oder `abandoned`, sodass laufende Jobs und Jobs, die auf eine Genehmigung warten, unabhängig von ihrem Alter erhalten bleiben. Der Standard ist `90` seit 7.6.0 (`0` davor), und `0` bewahrt jeden Job auf.

Diese Zeiten sind die Standards: Ab 7.8.0 ändert ein Administrator sie auf der Seite der Aufgabe, unter **Jobs > System**, und sieht dort jeden ihrer Läufe (siehe [Systemaufgaben](system-tasks.html)).
