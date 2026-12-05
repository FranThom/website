---
layout: default
title: Mehrere Runner
parent: AnsibleForms-Runner
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Mehrere Runner
{: .no_toc }

Jobs pro Runner, weitere Runner, und wenn einer anhält oder ausfällt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Mehrere Jobs auf einem Runner

Ein Runner führt bis zu [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) Playbooks nebeneinander aus, standardmäßig 10 (`0` setzt keine Grenze). Ein Job für einen vollen Runner wird nicht übernommen. In einem Socket-Modus sendet der Controller ihn nicht, solange der letzte Zustandsbericht des Runners keinen freien Platz zeigt, und ein Runner, der voll ist oder anhält, antwortet `refused` als ausgelastet; im Datenbankmodus antwortet der Runner mit `503`. In beiden Fällen schreibt der Controller einmal `Waiting for a free slot on runner <name>` in die Ausgabe und bietet den Job alle 10 Sekunden erneut an, höchstens [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) lang (standardmäßig 60). Dann schlägt der Job fehl mit *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Ein Job, der während des Wartens abgebrochen wird, endet `aborted`, ohne je den Runner zu erreichen.

---

## Mehrere Runner

Der Controller verteilt Jobs nicht selbst auf Runner: Jeder Job geht an einen Runner, den, den das Formular nennt, oder den Standard-Runner. Mehr Runner-Container helfen auf zwei Arten:

* **Als eigene Runner** : Jeder hat seinen eigenen `RTE_NAME` und seinen eigenen Eintrag unter **Verbindungen > Runner**: Er bittet um Beitritt und ein Admin gibt ihn frei, oder er legt ein Beitrittstoken vor (siehe [Um Beitritt bitten](../runners/list.html#asking-to-join)). Ein Formular wählt einen mit `runner: <name>`, zum Beispiel einen Runner mit den VMware-Collections oder einen in einer anderen Netzwerkzone; die anderen laufen auf dem Standard-Runner
* **Als Replikate hinter einer Adresse** (nur Datenbankmodus) : Mehrere Runner-Container mit derselben `RTE_URL` und demselben `RTE_TOKEN`, etwa die Pods hinter einem Kubernetes-Service, teilen sich einen Runner, und die Adresse verteilt die Aufrufe auf sie. Ein volles Replikat antwortet mit `503`, und der nächste Versuch landet vielleicht bei einem anderen. Der Controller verfolgt einen Job über die Datenbank, daher spielt es keine Rolle, welches Replikat ihre Statusaufrufe beantwortet

In einem Socket-Modus (siehe [Modi](modes.html)) hält ein Eintrag unter **Verbindungen > Runner** einen Socket, zu einem Runner: Ein zweiter Runner, der sich mit demselben `RTE_NAME` anmeldet, übernimmt den Socket vom ersten. Geben Sie jedem Runner einen eigenen Namen, und lassen Sie Formulare mit `runner:` zwischen ihnen wählen.

Jeder Runner im Datenbankmodus schreibt alle 10 Sekunden einen Heartbeat in die Datenbank, und einer, der sich selbst registriert, prüft seine Runner-Zeile alle 30 Sekunden. Für einen Runner in einem Socket-Modus schreibt der Controller-Knoten, der seinen Socket hält, alle 20 Sekunden den Heartbeat für ihn, solange der Socket offen ist. Die Seite **Status** listet jeden Runner mit seiner Version auf. Der Worker entfernt den Eintrag, den ein Runner im Datenbankmodus selbst registriert hat, sobald dieser Runner 10 Minuten lang keinen Heartbeat geschrieben hat, und wenn der Standard ein solcher Eintrag ist, dessen Runner angehalten hat, übernimmt der nächste Runner, der prüft, den Standard. Ein Runner aus dem Config-Seed, von Hand hinzugefügt oder über einen Socket beigetreten, wird auf diese Weise nie entfernt.

---

## Wenn ein Runner anhält oder ausfällt

**Wenn ein Runner anhält.** Bei `SIGTERM` (`docker stop`, ein Rolling Update, ein Herunterskalieren) nimmt der Runner keine Jobs mehr an: `/ready` antwortet mit `503`, und ein neuer Job wird als ausgelastet abgewiesen (`503` im Datenbankmodus), sodass der Controller wartet oder im Datenbankmodus die Adresse ihn an ein anderes Replikat sendet. Die laufenden Playbooks erhalten [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS), um fertig zu werden, standardmäßig 25, dann beendet sich der Runner. **Wenn ein Runner ausfällt.** Ein beendeter Node-Runner (Speicher erschöpft, ein verlorener Knoten, das Ende des Stop-Timeouts) nimmt seine Playbooks mit: Nichts verschiebt sie auf einen anderen Runner, und nichts führt sie erneut aus. Ihre Jobs werden als `abandoned` beendet, vom Runner selbst oder vom Controller, wenn er unter derselben ID zurückkommt, die ein neu gestarteter Container behält (`rte-<hostname>-<port>`), oder vom Worker, sobald der Heartbeat des Runners im Datenbankmodus zwei Minuten alt ist, oder in einem Socket-Modus [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) alt (standardmäßig 60). Ein Playbook, das [Checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) aufbewahrt hat, wird stattdessen pausiert. Prüfen Sie auf den verwalteten Hosts, was das Playbook getan hat, bevor Sie es erneut starten.

Ein [Runner](runner/) in Go führt seine Jobs in eigenen Containern aus, die ohne ihn weiterlaufen: Neu gestartet findet er sie und liest dort weiter, wo er aufgehört hat. Ein Container eines Jobs, der beendet wird, beendet seinen Job auf dieselbe Weise als `abandoned`.

**Solange ein Runner ausgefallen ist.** In einem Socket-Modus wartet ein neuer Job für ihn auf seinen Socket, bis zu `RTE_QUEUE_MINUTES` und eine weitere Minute, und schlägt dann fehl mit *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. Im Datenbankmodus schlägt er sofort fehl mit *the runner at ... is unreachable*, es sei denn, ein anderes Replikat antwortet unter seiner Adresse.
