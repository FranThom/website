---
layout: default
title: AnsibleForms-Runner
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 858da0c23524425d32845356861b035336d071eb
---

# Der AnsibleForms-Runner
{: .no_toc }

Der eigene Runner von AnsibleForms, in Go: jeder Job im eigenen Container
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was der eigene Runner von AnsibleForms ist, wo er läuft und worauf er zugreifen darf.

| Seite | Inhalt |
|---|---|
| [Modi](../modes.html) | Ausgehend, eingehend oder Datenbank: wer die Verbindung öffnet, der Spool, die Dateien des Jobs |
| [Einstellungen](settings.html) | Jede Umgebungsvariable, die er liest, und ihr Standardwert |
| [Docker und Podman](docker.html) | Ihn auf einem Container-Host betreiben, aus seinem Image oder als statische Binärdatei |
| [Kubernetes](kubernetes.html) | Ihn in einem Cluster betreiben, jeden Job in einem eigenen Pod, und die Role, die er braucht |
| [Mehrere Runner](../several.html) | Kapazität, mehrere Runner und was passiert, wenn einer anhält oder ausfällt |
| [Anderes Rechenzentrum](../another-datacenter.html) | Ein Runbook: einen Runner in einem zweiten Rechenzentrum hinzufügen, vom leeren Host bis zu seinem ersten Job |
| [Der Node-Runner](../run.html) | Der erste Runner, in Node.js geschrieben: veraltet und in 8.0 entfernt |

---

## Was er ist

AnsibleForms führt kein Playbook im Controller-Container aus: Der Job eines `ansible`-Formulars oder eines Workflows geht an einen [Runner](../../runners.html) vom Typ AnsibleForms. Dieser Runner ist der Runner, ein eigenes Produkt, [ansibleforms/runner](https://github.com/ansibleforms/runner), in Go geschrieben. Er tritt dem Controller bei und führt die Playbooks und Workflows aus, die der Controller ihm übergibt, jeden in einem neuen, eigenen Container auf Docker, Podman oder Kubernetes, der nach dem Ende des Jobs entfernt wird. Der Container führt das Image einer [Ausführungsumgebung](../../runtime-environments.html) aus.

Er spricht mit dem Controller über einen WebSocket und hält keine Datenbank-Anmeldedaten ([`RTE_MODE`](settings.html#the-controller) `outbound` oder `inbound`, siehe [Modi](../modes.html)). Der veraltete Datenbankmodus bleibt bis 8.0 beim [Node-Runner](../run.html): Ein Runner, der noch im Datenbankmodus läuft, wechselt zuerst in einen Socket-Modus, wie [Datenbank (veraltet)](../modes.html#database-deprecated) zeigt.

---

## Wer ihn startet

Der Runner ist ein langlebiger Container oder Dienst, den Sie selbst betreiben, neben dem Controller oder in einem anderen Netz.

| Wie Sie AnsibleForms betreiben | Wer den Runner startet |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | Der Dienst `rte` von `docker-compose.yml`, neben `app` und `mysqldb`. Sein Config-Seed deklariert ihn als Standard-Runner `rte`, eingehend, unter `http://rte:8000` |
| [Helm-Chart](../../installation/kubernetes.html) | Kubernetes, im Pod des Controllers (`containers.rte`). Der Controller wählt sich unter `127.0.0.1` ein, eingehend, und der Seed des Charts deklariert ihn als Standard-Runner (siehe [Kubernetes](kubernetes.html#with-helm)) |
| [Das Installationsprogramm](../../installation/installer.html) | Docker Compose oder das Helm-Chart wie oben, oder ein eigener Runner auf einem Server, der um Beitritt bittet und auf die Freigabe eines Admins wartet |
| `docker run` oder `podman run` | Sie, wie [Docker und Podman](docker.html) zeigt, auf einem beliebigen Host, der den Controller erreicht oder den der Controller erreicht |

Die Container-Engine gehört Ihnen: Docker oder Podman auf dem Host oder Ihr Kubernetes-Cluster, von Ihnen installiert und aktuell gehalten. Der Controller spricht nie mit ihr: Nur der Runner tut das, über den Socket der Engine oder die Kubernetes-API, um die Container seiner Jobs zu starten.

---

## Wie er arbeitet

Der Controller übergibt jeden Job einem seiner Runner, mit den Dateien des Playbooks und den Anmeldedaten des Jobs für ihn versiegelt.

1. **Der Container des Jobs** : Der Runner startet einen Container mit dem Image des Jobs (siehe [Ein Image pro Job](#an-image-per-job)) und schreibt den Job auf dessen stdin: seine Dateien, Extravars und Geheimnisse
2. **Der Lauf** : In diesem Container führt die eigene Binärdatei des Runners das Playbook mit dem ansible-core des Images aus, mit seinem Inventar, seinen Anmeldedaten, seinem Limit und seinen Extravars
3. **Die Ausgabe** : Die Ausgabe, die Ereignisse und das Ende des Jobs kommen als nummerierte Zeilen zurück, die der Runner als Logs des Containers liest und mit maskierten Geheimnissen an den Controller sendet
4. **Das Ende** : Der Container wird nach dem Ende des Jobs entfernt. Ein Abbruch stoppt den Container

Zwischen dem Runner und seinen Jobs wird nichts im Netz oder auf einer Platte geteilt. Ein neu gestarteter Runner findet die Container seiner Jobs und liest dort weiter, wo er aufgehört hat, und was der Controller noch nicht gespeichert hat, wird nach einer Neuverbindung erneut gesendet.

---

## Pausieren und fortsetzen

Ab Runner 7.10.0 lässt sich ein Playbook-Job auf Docker, Podman und Kubernetes pausieren und fortsetzen, wie beim Node-Runner. Eine Pause lässt das Playbook die laufende Aufgabe beenden und hält es vor der nächsten an, mit lebendem Prozess, bis ein Fortsetzen es weiterlaufen lässt. Der Runner behält seine Pausen über einen Neustart, und ein Playbook, dessen Container ein Neustart verloren hat, wird bei seiner ersten unvollendeten Aufgabe fortgesetzt.

Eine Pause erreicht nicht jeden Job:

- Auf Kubernetes kann ein Job, der vor dem Upgrade des Runners auf 7.10.0 gestartet wurde, nicht pausiert werden
- Eine Pause, die einen Job nicht erreicht, protokolliert der Runner, und der Job läuft weiter

Wer einen Job pausieren darf und was eine Pause mit einem Workflow macht, beschreibt [Jobs pausieren](../../jobs/pausing.html).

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

Ein Runner bittet um Beitritt und wartet auf die Freigabe eines Admins, oder ein [Beitrittstoken](../../runners/list.html#join-tokens) gibt ihn sofort frei (siehe [Um Beitritt bitten](../../runners/list.html#asking-to-join)).

---

## Ein Image pro Job

Ein Job läuft im Image einer Ausführungsumgebung, `RTE_IMAGE`, sofern sein Formular oder die Seite des Runners kein anderes nennt. Das Image bringt Python, ansible-core und die Collections mit; der Runner selbst ist eine kleine Binärdatei, ohne Node.js oder Python. [Ein Image pro Job](../job-image.html) beschreibt, wie das Image gewählt wird, wie `RTE_IMAGES_ALLOWED` die Images begrenzt, die ein Runner annimmt, und wie ein privates gezogen wird.

---

## Die Sicherheitsgrenze

Der Runner führt Code aus, den Formularautoren geschrieben haben, daher ist er so gebaut, dass er so wenig wie möglich enthält:

* **Nur sein Token** : Der Runner hält keine Datenbank-Anmeldedaten und kein `ENCRYPTION_SECRET`. Er nimmt keinen Aufruf an außer dem Socket des Controllers, mit seinem Token, und hat keine Benutzer, keine Anmeldung und keine Webseiten. Über den Socket kann er nur die Jobs ausführen, die der Controller ihm sendet, über sie berichten und nach ihren Dateien fragen: Er kann keinen Job anlegen, keinen anderen Job lesen und keine Anmeldedaten herausgeben
* **Versiegelte Geheimnisse** : Der Runner liest nie die Tabelle der Anmeldedaten oder einen Secret Store. Er erhält die Geheimnisse der Jobs, die er ausführt, versiegelt nur für sein Token und diese Job-ID, sodass sich ein Bündel für einen anderen Runner oder einen anderen Job nicht öffnen lässt, und ein geändertes Byte wird abgewiesen
* **Eine geprüfte Verbindung** : Ausgehend prüft der Runner das Zertifikat des Controllers. Eingehend über HTTPS pinnt der Controller beim Beitritt das eigene Zertifikat des Runners und wählt sich nur ein, wenn er dieses vorlegt (siehe [Modi](../modes.html#inbound)). Ein eingehender Runner über einfaches HTTP gehört in ein privates Netz, wie das des Docker Compose-Projekts
* **Keine Templates von Benutzern** : {% raw %}Ein Formularwert, der `{{`, `{%` oder `{#` enthält, erreicht das Playbook als unsicherer String,{% endraw %} den Ansible nie als Template auswertet, es sei denn, das Formular setzt `allowJinjaInExtravars`, und keine Shell führt je die Befehlszeile aus
* **Nicht root** : Der Runner und seine Jobs laufen als uid 1000, sodass ein Playbook tun kann, was dieser Benutzer in seinem Container kann, und nicht mehr

Behandeln Sie seinen Container, den Engine-Socket, den er hält, seine Images und seine Umgebung mit derselben Sorgfalt wie die des Controllers.

---

## Neben dem Node-Runner

Für den Controller sind beide Runner vom Typ AnsibleForms, und ein Controller kann von beiden welche haben.

| | Node-Runner | Runner |
|---|---|---|
| Geschrieben in | Node.js, der Controller mit `AF_ROLE=rte` | Go, eine statische Binärdatei |
| Modi | `outbound`, `inbound` und `database` (veraltet) | `outbound` und `inbound` |
| Wo ein Playbook läuft | Im eigenen Container des Runners, als Kindprozess | In einem neuen Container pro Job, mit dem Image des Jobs |
| Was er braucht | Python und Ansible im eigenen Image | Einen Docker- oder Podman-Socket, oder eine Role auf Kubernetes |
| Pausieren und fortsetzen | Ja | Ja, ab 7.10.0, auf Docker, Podman und Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` oder `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

Der Node-Runner ist veraltet und wird in 8.0 mit dem Datenbankmodus entfernt: [Der Node-Runner](../run.html) beschreibt ihn bis dahin.

---

## Releases

Die Version des Runners folgt der von AnsibleForms: Zu jedem Release der App gibt es ab 7.8.0 einen Runner derselben Version. Jedes Release veröffentlicht das Image `ghcr.io/ansibleforms/ansibleforms-rte-runner` für amd64 und arm64 sowie statische Linux-Binärdateien für amd64 und arm64 mit ihren `SHA256SUMS` unter den [Releases](https://github.com/ansibleforms/runner/releases) von ansibleforms/runner. Seine Änderungen stehen in seinem [Changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Ein Runner arbeitet mit jedem Controller desselben Socket-Vertrags zusammen, unabhängig von dessen Release.
