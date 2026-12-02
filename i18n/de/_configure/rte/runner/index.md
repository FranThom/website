---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# Der RTE Runner in Go
{: .no_toc }

Ein Runner in Go, der jeden Job in einem eigenen Container ausführt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was der RTE Runner ist, wie er sich von der Node-RTE unterscheidet und wo man ihn betreibt.

| Seite | Inhalt |
|---|---|
| [Docker und Podman](docker.html) | Ihn auf einem Container-Host betreiben, aus seinem Image oder als statische Binärdatei |
| [Kubernetes](kubernetes.html) | Ihn in einem Cluster betreiben, jeden Job in einem eigenen Pod, und die Role, die er braucht |
| [Einstellungen](settings.html) | Jede Umgebungsvariable, die er liest, und ihr Standardwert |

---

## Was er ist

Der RTE Runner ist ein eigenes Produkt, [ansibleforms/runner](https://github.com/ansibleforms/runner): die RTE, nach Go portiert.

Er tritt dem Controller bei wie eine RTE und führt die Playbooks und Workflows aus, die der Controller ihm übergibt. Anders als die Node-RTE
führt er kein Playbook im eigenen Container aus: Jeder Job läuft in einem neuen, eigenen Container auf Docker, Podman oder Kubernetes, der
nach dem Ende des Jobs entfernt wird.

Er spricht nur die Socket-Modi: `outbound` und `inbound` (siehe [Modi](../modes.html)). Der veraltete Datenbankmodus bleibt bis 8.0 bei der
Node-RTE. Eine RTE, die noch im Datenbankmodus läuft, wechselt zuerst in einen Socket-Modus, wie [Datenbank (veraltet)](../modes.html#database-deprecated) zeigt.

---

## Wie er arbeitet

Der Controller übergibt jeden Job einem seiner Runner, mit den Dateien des Playbooks und den Anmeldedaten des Jobs für ihn versiegelt.

1. **Der Container des Jobs** : Der Runner startet für den Job einen Container von [`RTE_IMAGE`](settings.html) und schreibt den Job auf
   dessen stdin: seine Dateien, Extravars und Geheimnisse
2. **Der Lauf** : In diesem Container führt die eigene Binärdatei des Runners das Playbook mit dem ansible-core des Images aus, mit seinem
   Inventar, seinen Anmeldedaten, seinem Limit und seinen Extravars
3. **Die Ausgabe** : Die Ausgabe, die Ereignisse und das Ende des Jobs kommen als nummerierte Zeilen zurück, die der Runner als Logs des
   Containers liest und mit maskierten Geheimnissen an den Controller sendet
4. **Das Ende** : Der Container wird nach dem Ende des Jobs entfernt. Ein Abbruch stoppt den Container

Zwischen dem Runner und seinen Jobs wird nichts im Netz oder auf einer Platte geteilt. Ein neu gestarteter Runner findet die Container seiner
Jobs und liest dort weiter, wo er aufgehört hat, und was der Controller noch nicht gespeichert hat, wird nach einer Neuverbindung erneut gesendet.

---

## Pausieren und fortsetzen

Ab Runner 7.10.0 lässt sich ein Playbook-Job auf Docker, Podman und Kubernetes pausieren und fortsetzen, wie bei der Node-RTE.

Eine Pause lässt das Playbook die laufende Aufgabe beenden und hält es vor der nächsten an, mit lebendem Prozess, bis ein Fortsetzen es
weiterlaufen lässt. Der Runner behält seine Pausen über einen Neustart, und ein Playbook, dessen Container ein Neustart verloren hat,
wird bei seiner ersten unvollendeten Aufgabe fortgesetzt.

Eine Pause erreicht nicht jeden Job:

- Auf Kubernetes kann ein Job, der vor dem Upgrade des Runners auf 7.10.0 gestartet wurde, nicht pausiert werden
- Eine Pause, die einen Job nicht erreicht, protokolliert der Runner, und der Job läuft weiter

---

## Modi und Engines

Zwei Einstellungen prägen einen Runner: wie er den Controller trifft und was die Container seiner Jobs ausführt.

| `RTE_MODE` | Wie er beitritt |
|---|---|
| `outbound` (Standard) | Er verbindet sich zum Controller und hält einen Socket offen: Auf der Seite des Runners muss kein Port offen sein |
| `inbound` | Der Controller verbindet sich zu ihm: für einen Runner, den der Controller erreicht, aber nicht umgekehrt |

| `RTE_ENGINE` | Was der Runner braucht |
|---|---|
| `docker` | Den eingehängten Docker-Socket (`RTE_ENGINE_SOCKET` oder `DOCKER_HOST`, wenn er woanders liegt) |
| `podman` | Den eingehängten Podman-Socket (`RTE_ENGINE_SOCKET` oder `CONTAINER_HOST`, wenn er woanders liegt) |
| `kubernetes` | Einen Pod, dessen Service-Account die nötige [Role](kubernetes.html#the-role) hat |

Ohne `RTE_ENGINE` wählt er `kubernetes`, wenn er in einem Pod läuft, sonst `docker`.

Ein Runner tritt bei wie eine RTE: Er bittet um Beitritt und wartet auf die Freigabe eines Admins, oder ein [Beitrittstoken](../../runners/registration.html#join-tokens)
gibt ihn sofort frei (siehe [Registrierung](../../runners/registration.html)).

---

## Das Image der Jobs

Ein Job läuft in dem Image, das `RTE_IMAGE` nennt, standardmäßig `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, sofern sein Formular kein anderes nennt.

Das Image bringt Python und ansible-core mit, dazu die Collections und Bibliotheken, die die Playbooks verwenden. Der Runner selbst bringt
nichts davon mit: Er ist eine kleine Binärdatei, ohne Node.js oder Python. Ein anderes der [RTE-Images](../images.html) oder ein eigenes mit
Python und ansible-core funktioniert ebenso: Bauen Sie es, wie [Eine eigene RTE bauen](../images.html#build-your-own-rte) zeigt.

---

## Ein Image pro Job

Ab 7.9.0 kann ein Job in einem anderen Image laufen, das der Controller mit dem Job sendet und das der Runner vor dem Start des Jobs zieht.

Das Image ist das, das sein Formular mit `executionEnvironment` nennt, sonst das **Standard-Image** des Runners auf
[seiner Seite](../../runners/runner-page.html#an-rtes-settings), sonst `RTE_IMAGE`. Der Controller bietet nur seine erlaubten Images an: Ein Formular
nennt `rte-full`, `rte-core` oder eine Laufzeitumgebung des Designers mit erfolgreichem Build (siehe
[Seine Laufzeitumgebung](../../forms/ansible.html#its-runtime-environment)).

Zwei Einstellungen des Runners wählen und begrenzen die Images, in denen seine Jobs laufen:

| Variable | Was sie bewirkt |
|---|---|
| `RTE_IMAGE` | Das Image eines Jobs, der keines nennt (das **Standard-Image** der Runner-Seite hat Vorrang) |
| `RTE_IMAGES_ALLOWED` | Muster der Images, die ein Job nennen darf, durch Kommas getrennt, `*` für beliebigen Text (`ghcr.io/myteam/*`); leer: alle |

Der Runner vertraut dem Controller die Playbooks an, die er ausführt, daher nimmt er standardmäßig jedes Image, das der Controller sendet.
`RTE_IMAGES_ALLOWED` fügt eine Prüfung auf der Seite des Runners hinzu, für einen geteilten oder weniger vertrauenswürdigen Controller: Ein Muster
passt auf das ganze Image, Schrägstriche eingeschlossen, und der Runner lehnt einen Job ab, dessen Image kein Muster trifft, und nennt das Image.

Ein privates Image wird mit dem Login seiner [Registry](../../registries.html) gezogen, versiegelt mit dem Job gesendet, nur für diesen einen
Pull verwendet und nie an den Job weitergegeben. Auf Kubernetes ziehen die Pods der Jobs stattdessen mit den Secrets, die `RTE_IMAGE_PULL_SECRETS` nennt.

---

## Neben der Node-RTE

Für den Controller sind beide Runner vom Typ RTE, und ein Controller kann von beiden welche haben.

| | Node-RTE | RTE Runner |
|---|---|---|
| Geschrieben in | Node.js, der AnsibleForms-Server mit `AF_ROLE=rte` | Go, eine statische Binärdatei |
| Modi | `outbound`, `inbound` und `database` (veraltet) | `outbound` und `inbound` |
| Wo ein Playbook läuft | Im eigenen Container der RTE, als Kindprozess | In einem neuen Container pro Job, von `RTE_IMAGE` |
| Was er braucht | Python und Ansible im eigenen Image | Einen Docker- oder Podman-Socket, oder eine Role auf Kubernetes |
| Pausieren und fortsetzen | Ja | Ja, ab 7.10.0, auf Docker, Podman und Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` oder `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Releases

Die Version des Runners folgt der von AnsibleForms: Zu jedem Release der App gibt es ab 7.8.0 einen Runner derselben Version.

Jedes Release veröffentlicht das Image `ghcr.io/ansibleforms/ansibleforms-rte-runner` für amd64 und arm64 sowie statische Linux-Binärdateien
für amd64 und arm64 mit ihren `SHA256SUMS` unter den [Releases](https://github.com/ansibleforms/runner/releases) von ansibleforms/runner.
Seine Änderungen stehen in seinem [Changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Ein Runner arbeitet mit jedem Controller desselben Socket-Vertrags zusammen, unabhängig von dessen Release.
