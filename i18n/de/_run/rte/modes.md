---
layout: default
title: Modi
parent: AnsibleForms-Runner
nav_order: 1
translated_from: 12955b73e5cb5b84186bf7e0f8723c44d19fb898
---

# Wie ein Runner mit dem Controller spricht
{: .no_toc }

Ausgehend, eingehend oder Datenbank: wer wen anwählt und was darüber läuft
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Seit 7.3.0 spricht ein Runner über einen WebSocket mit dem Controller und hält keine Datenbank-Anmeldedaten. Wählen Sie den Modus, der zum Netz zwischen beiden passt: wer zu wem eine Verbindung öffnen darf und durch welche Proxys und Firewalls sie läuft.

---

## Die drei Modi

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) auf dem Runner sagt, wie er den Controller erreicht; sein Eintrag unter **Verbindungen > Runner** hat denselben **Modus**:

| Modus | Wer die Verbindung öffnet | Was der Runner hält | Für |
|---|---|---|---|
| `outbound` | Der Runner wählt sich unter [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) beim Controller ein und hält einen WebSocket offen | Sein `RTE_TOKEN`, keine Datenbank-Anmeldedaten | Eine DMZ, NAT oder eine Zone, die keine eingehenden Verbindungen erlaubt: Von außen erreicht nichts den Runner |
| `inbound` | Der Controller wählt sich unter der Adresse seiner Anmeldedaten beim Runner ein und hält einen WebSocket offen | Sein `RTE_TOKEN`, keine Datenbank-Anmeldedaten | Ein Netz, in dem die zentrale Seite jede Verbindung öffnet, ein Compose-Projekt, ein Pod |
| `database` (veraltet) | Der Controller ruft die API des Runners über HTTP auf, und der Runner liest und schreibt selbst die Datenbank des Controllers | Die Anmeldedaten der Datenbank (`DB_*`) und `ENCRYPTION_SECRET` | Das Verhalten von 7.0 bis 7.2, in 8.0.0 entfernt |

Ein Runner ohne `RTE_MODE` läuft die ganze Reihe 7.x hindurch im Datenbankmodus und protokolliert bei seinem Start die Warnung `[DEPRECATED] This runner runs in database mode`. Ein vor 7.3.0 hinzugefügter Runner hat den Modus **Datenbank (veraltet)**; setzen Sie ihn auf den Modus, in dem der Runner läuft, wenn Sie ihn umstellen.

---

## Ausgehend

Der Runner öffnet die Verbindung, daher funktioniert er aus einem Netz, das überhaupt keine eingehende Verbindung annimmt:

* **Der Socket** : Der Runner wählt `CONTROLLER_URL` mit angehängtem `/api/v2/rte/socket` an, über `wss://` (`ws://` bei einer `http://`-Adresse), mit seinem `RTE_TOKEN` und dem Namen seines Runners, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Er wählt sich erneut ein, wenn der Socket abreißt
* **Beim ersten Mal** : Er bittet um Beitritt, und sein Runner wartet unter **Verbindungen > Runner** auf die Freigabe eines Admins, verbunden, aber ohne Jobs (siehe [Um Beitritt bitten](../runners/list.html#asking-to-join)). Ein Beitrittstoken, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), gibt ihn sofort frei. Danach meldet er sich mit seinem eigenen Token an
* **Das Netz** : nur von der Zone des Runners zum Controller, auf dem Port des Controllers, über einen Proxy, wenn `HTTPS_PROXY` das sagt. Ein Reverse Proxy vor dem Controller muss den WebSocket auf diesem Pfad durchlassen (siehe [Runner-WebSockets](../production/reverse-proxy.html#runner-websockets))
* **Das Zertifikat** : Das Zertifikat des Controllers wird geprüft. Nennen Sie eine private CA mit `NODE_EXTRA_CA_CERTS` oder schalten Sie die Prüfung, nur innerhalb eines vertrauenswürdigen Netzes, mit [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) ab
* **Der Runner** : Er braucht keine Adresse, daher enthalten seine AnsibleForms-Anmeldedaten nur das Token
* **Bereit** : `/ready` antwortet mit `503`, bis der Socket zum Controller offen ist

Mit mehreren Controller-Knoten hinter einem Load Balancer hält der Knoten, den der Runner erreicht, seinen Socket. Jeder Knoten kann einen Job starten: Der Knoten, der den Socket hält, sendet ihn an den Runner, innerhalb von zwei Sekunden, wenn der Job auf einem anderen Knoten gestartet wurde.

---

## Eingehend

Der Runner lauscht auf seinem `PORT`, und der Controller wählt sich unter der Adresse seiner Anmeldedaten bei ihm ein, mit angehängtem `/rte/v1/socket` und dem Token des Runners. Bei mehreren Controller-Knoten hält jeweils einer den Socket jedes eingehenden Runners; hält dieser Knoten an, übernimmt ein anderer und wählt sich erneut ein. Der Controller braucht den Eintrag des Runners unter **Verbindungen > Runner**, bevor er sich einwählen kann: Typ AnsibleForms, Modus **Eingehend** und AnsibleForms-Anmeldedaten mit der Adresse des Runners und seinem `RTE_TOKEN`. Er entsteht auf einem von zwei Wegen:

| Wie | Was zu setzen ist |
|---|---|
| Der Runner bittet um Beitritt | `CONTROLLER_URL` und [`RTE_URL`](../customization/server.html#env_RTE_URL) (die Adresse, unter der sich der Controller einwählt). Der Runner macht einen Aufruf, `POST /api/v2/rte/register`, und wartet auf die Freigabe eines Admins: Der Controller wählt sich ein, sobald er freigegeben ist (siehe [Um Beitritt bitten](../runners/list.html#asking-to-join)). Mit `RTE_JOIN_TOKEN` wird er sofort freigegeben. Ein eingehender Runner mit `CONTROLLER_URL`, aber ohne `RTE_URL` verweigert den Start |
| Sie fügen den Runner hinzu | Kein `CONTROLLER_URL`: Fügen Sie den Runner unter **Verbindungen > Runner** oder im [Config-Seed](../seed/) hinzu, wie in [Der Node-Runner](run.html#start-it) |

Das Docker Compose-Projekt, das Helm-Chart und der Controller des Installationsprogramms betreiben ihren eigenen Runner auf diese Weise, eingehend, vom Seed deklariert.

**Über HTTPS.** Mit [`HTTPS=1`](../customization/server.html#env_HTTPS) stellt der Runner seinen Socket über TLS bereit, mit Schlüssel und Zertifikat aus [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) und [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (standardmäßig `key.pem` und `cert.pem` in seinem Ordner `certificates`). Ein Runner mit einer `https://`-`RTE_URL` sendet dieses Zertifikat, wenn er um Beitritt bittet, und der Controller pinnt es: Er wählt sich nur beim Runner ein, wenn dieser dasselbe Zertifikat vorlegt, daher funktioniert ein selbstsigniertes ohne CA. Der Runner protokolliert beim Start den Fingerabdruck des Zertifikats (die ersten 8 Hexadezimalziffern des SHA-256 seiner DER-Bytes, als `abcd-ef12`), und der Freigabedialog zeigt den, den der Controller erhalten hat: Prüfen Sie, dass sie übereinstimmen, bevor Sie freigeben. Das [Installationsprogramm](../installation/installer.html#a-runner) richtet seine eingehenden Runner so ein, mit einem Zertifikat für ihre eigene Adresse.

---

## Datenbank (veraltet)

Der Runner von 7.0 bis 7.2: Der Controller ruft seine API über HTTP auf, und der Runner übernimmt den Job in der Datenbank, schreibt die Ausgabe dort und hält seine eigene Runner-Zeile aktuell, mit [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Datenbankmodus](run.html#database-mode-deprecated) beschreibt, wie sich seine Schritte unterscheiden. Er funktioniert in 7.x weiterhin, mit einer Warnung bei jedem Start, und wird in 8.0.0 entfernt. Um einen solchen Runner in einen Socket-Modus zu überführen, behalten Sie seinen Eintrag unter **Verbindungen > Runner** und sein Token:

1. Ein Runner des [Config-Seeds](../seed/): Setzen Sie zuerst im Seed `rte_mode: outbound` oder `rte_mode: inbound` für ihn (eingehend: mit der Adresse, unter der sich der Controller einwählt, in der `url` seiner Anmeldedaten). Der Runner kann einen Eintrag aus dem Seed nicht selbst ändern
2. Setzen Sie auf dem Runner `RTE_MODE=outbound` mit `CONTROLLER_URL` oder `RTE_MODE=inbound` (mit `CONTROLLER_URL` und `RTE_URL`, damit er seinen einen Registrierungsaufruf macht), und setzen Sie [`RTE_NAME`](../customization/server.html#env_RTE_NAME) auf den Namen, den sein Runner unter **Verbindungen > Runner** hat. Behalten Sie sein `RTE_TOKEN`
3. Entfernen Sie `DB_*` und `ENCRYPTION_SECRET` aus seiner Umgebung sowie `RTE_REGISTER`, das nur der Datenbankmodus liest, und starten Sie ihn dann neu

Meldet sich der aktualisierte Runner mit dem Namen und dem Token seines Eintrags an, stellt der Controller diesen Eintrag sofort auf den Modus des Runners um, ohne Freigabe, und protokolliert *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. Der Eintrag ist dann keine Zeile mehr, die der Runner registriert hat, daher entfernt ihn der Worker nie, wenn der alte Container nicht mehr antwortet. Ein Runner des Config-Seeds, der noch im Datenbankmodus ist, wird stattdessen abgewiesen, mit *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. Verwenden Sie dafür kein Beitrittstoken: Ein Beitrittstoken wird für einen bereits freigegebenen Runner abgewiesen. Ein eingehender Runner ohne `CONTROLLER_URL` macht keinen Aufruf: Setzen Sie stattdessen seinen **Modus** unter **Verbindungen > Runner** auf **Eingehend**, und der Controller wählt sich bei ihm ein. Das [Installationsprogramm](../installation/installer.html#a-72-runner) aktualisiert einen Runner aus 7.2 auf diese Weise.

---

## Was über den Socket läuft

In beiden Socket-Modi sendet der Controller dem Runner jeden Job mit allem, was der Runner früher in der Datenbank las, und speichert, was zurückkommt, die Ausgabe, die Ereignisse, das Job-Protokoll und das Ende, genau einmal. Der Controller sendet auch die Benachrichtigungen zum Ende. **Der Spool.** Jedes Ausgabebündel, Ereignisbündel, Protokoll, jeder Start und jedes Ende wird nummeriert und in die Spool-Datei des Jobs ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) geschrieben, bevor es gesendet wird, und aufbewahrt, bis der Controller meldet, dass er es gespeichert hat. Nach einer Neuverbindung, zum selben Controller-Knoten oder zu einem anderen, sendet der Runner erneut, was nicht bestätigt wurde, und der Controller überspringt, was er bereits gespeichert hat: Nichts geht verloren, und nichts wird doppelt gespeichert. Halten Sie den Spool auf einem Volume, damit ein neu gestarteter Runner noch sendet, was er nicht ausgeliefert hatte. Ein Playbook, das lief, als der Runner neu startete, kann nicht weiterlaufen: Sein Job endet als verwaist.

**Kapazität.** Der Runner führt bis zu [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) Playbooks gleichzeitig aus, oder den Wert, der auf seiner [Runner-Seite](../runners/runner-page.html#the-settings-tab) gesetzt ist, und meldet dem Controller alle 20 Sekunden, wie viele laufen. Ein Job für einen vollen Runner wartet, wie unter [Mehrere Runner](several.html#several-jobs-on-one-runner) beschrieben.

**Die Dateien des Jobs.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES) oder die Einstellung **Jobdateien** auf seiner Runner-Seite sagt, woher der Runner die Playbooks und Inventare bezieht:

| `RTE_FILES` | Woher die Dateien kommen |
|---|---|
| `transfer` (Standard) | Der Controller sendet den Playbook-Ordner und die Inventare mit dem Job, jeweils gepackt und nach einem Hash ihres Inhalts benannt. Der Runner bewahrt sie gepackt unter [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) auf, die zuletzt verwendeten bis zu [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (standardmäßig 1024 MB), und fragt nur nach einem Hash, den er nicht hat: Ein unveränderter Ordner wird nie zweimal gesendet. Der Runner braucht keine gemeinsame Festplatte und keinen Zugriff auf die Repositories |
| `local` | Der Runner arbeitet aus seinen eigenen Ordnern, wie ein Runner im Datenbankmodus: Hängen Sie die Playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) und die Repositories ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) bei ihm ein |

Mit `transfer` entpackt jeder Job seine Dateien in einen eigenen privaten Ordner, der beim Ende des Jobs entfernt wird: Kein Job sieht, was ein anderer geschrieben hat, und keine Inventar- oder Extravars-Datei bleibt entpackt auf der Festplatte des Runners. Runner können sich ein `RTE_CACHE_PATH` teilen; jeder hält seine Jobs in einem eigenen Ordner, und der Ordner eines Runners, der angehalten hat (mitten im Job beendet oder mit einem anderen Hostnamen neu erstellt), wird von den anderen nach 10 Minuten entfernt. Ein Ordner, der größer ist als [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (standardmäßig 512, vom Controller gelesen, ohne Neustart angewendet), wird nicht gesendet: Der Job schlägt fehl und sagt, dass der Ordner stattdessen beim Runner eingehängt werden soll. Der ssh-Ordner wird nie gesendet: Der Runner behält seinen eigenen privaten Schlüssel und seine `known_hosts` in `/home/node/.ssh`.

**Hosts und Tasks.** Seit 7.3.0 erfasst ein Runner in jedem Modus die strukturierten Ereignisse eines Playbooks neben seiner Textausgabe: jedes Play, jeden Task und jedes Host-Ergebnis sowie die Zusammenfassung, geschrieben von seinem Callback-Plugin `af_events`. Die Jobseite zeigt sie unter **Hosts und Tasks** (siehe [Einen Job verfolgen](../jobs/following.html#hosts-and-tasks)).

---

## Netzwerk

Was zwischen dem Controller, dem Runner und den verwalteten Hosts zu öffnen ist, pro Modus:

| Modus | Von | Nach | Port |
|---|---|---|---|
| Ausgehend | Der Runner | Der Controller, unter `CONTROLLER_URL` | Der Port des Controllers (`443` hinter den meisten Proxys) |
| Eingehend | Die Controller-Knoten | Der Runner, unter der Adresse seiner Anmeldedaten | Der `PORT` des Runners (`8000`) |
| Datenbank (veraltet) | Der Runner sowie die Controller-Knoten und der Worker | Die Datenbank und der Runner | `3306` und der `PORT` des Runners |
| Jeder Modus | Der Runner | Die verwalteten Hosts | ssh (`22`), WinRM, ihre APIs |

In einem Socket-Modus verbindet sich der Runner nie mit der Datenbank. Seine API beantwortet nur den Socket und die Probes: `/live`, `/ready`, `/metrics`.
