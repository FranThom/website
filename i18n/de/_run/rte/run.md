---
layout: default
title: Der Node-Runner
parent: AnsibleForms-Runner
nav_order: 7
translated_from: 39e9885f5278f9f8bceb69c734b8b26cad757e5d
---

# Der Node-Runner
{: .no_toc }

Der Runner in Node.js: veraltet, in 8.0 mit dem Datenbankmodus entfernt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Der Node-Runner läuft die ganze Reihe 7.x hindurch, aber ein neuer Runner ist der [Runner](runner/) in Go, jeder Job in einem Container.

---

## Was er ist

Der Node-Runner ist der Controller, gestartet mit `AF_ROLE=rte`, neben Python und Ansible, ohne Weboberfläche. Er ist der erste Runner von AnsibleForms 7 und der einzige, der den veralteten Datenbankmodus spricht. Sein Image ist die Ausführungsumgebung selbst: eines der [veröffentlichten Images](images.html), `ansibleforms-rte-base`, `-core` oder `-full`, oder eines, das darauf aufbaut, und jedes Playbook läuft in seinem Container als Kindprozess. Er ist veraltet und wird in 8.0 zusammen mit dem Datenbankmodus entfernt.

---

## Wie er einen Job ausführt

Der Node-Runner ist ein Container, den Sie selbst betreiben, neben dem Controller oder in einem anderen Netz: AnsibleForms erzeugt nie einen. Dieser Abschnitt geht durch, was er mit dem Controller teilt und was in ihm geschieht, vom Start eines Formulars an bis der Prozess des Playbooks beendet ist:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Wie der Node-Runner ein Playbook ausführt</title>
<desc id="afr-desc">Auf einem Container-Host oder in einem Kubernetes-Cluster, beide vom Betreiber betrieben, halten der Controller-Container und ein oder mehrere Node-Runner-Container jeweils einen WebSocket zwischen sich, geöffnet vom Controller (eingehend) oder vom Runner (ausgehend). Nur der Controller spricht mit der Datenbank. 1: Der Browser startet ein Formular im Controller. 2: Der Controller speichert den Job in der Datenbank, wählt den Runner und versiegelt die Geheimnisse des Jobs für ihn. 3: Der Controller sendet den Job über den Socket. 4: Der Runner übernimmt ihn und holt die Dateien des Jobs aus seinem Cache oder vom Controller. 5: Der Runner startet ansible-playbook als Kindprozess, einen pro Job, bis zu RTE_MAX_JOBS. 6: Das Playbook erreicht die verwalteten Hosts. 7: Der Runner schreibt die Ausgabe, die Ereignisse und das Ende in seinen Spool und sendet sie über den Socket; der Controller speichert sie in der Datenbank und bestätigt sie. 8: Der Browser verfolgt den Job über den Controller. Das Volume des Controllers wird nur mit RTE_FILES=local in den Runner eingehängt.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Container-Host oder Kubernetes-Cluster</text>
<text class="afr-s" x="181" y="61">von Ihnen betrieben; ein ausgehender Runner auch in anderem Netz</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">Formulare, Jobseite</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">Web-App, API, Worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">siegeln Geheimnisse</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Runner-Hub</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">speichert, bestätigt</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Node-Runner</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Job-Dateien</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">nach Hash im Cache</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">bis zu RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">bis zur Bestätigung</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">ein</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Verwaltete Hosts</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volume der App</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">Playbooks, Inventare</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">nur RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">nur die des Controllers</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

Das Diagramm zeigt einen Socket pro Runner, egal welche Seite ihn geöffnet hat: Der Controller wählt sich bei einem eingehenden Runner ein, ein ausgehender Runner wählt sich beim Controller ein (siehe [Modi](modes.html)). Sobald er offen ist, gehen dieselben Nachrichten in beide Richtungen, und nur der Controller liest und schreibt die Datenbank.

**Was drin ist.** Ein Container, mit dem, was zum Ausführen eines Playbooks nötig ist, und nichts weiter:

* **Der Server** : derselbe Node.js-Server wie der Controller, gestartet mit `AF_ROLE=rte` (im Image gesetzt) unter `tini`
* **Weggelassen** : die Weboberfläche, die Anmeldung, der Zeitplaner, der Worker und jedes Datenbankmodul, die diese Rolle nicht lädt
* **Worauf er lauscht** : seinen `PORT` (`8000`): `/live` und `/ready` für Probes und `/metrics` für Prometheus, und eingehend den Socket, bei dem sich der Controller einwählt, `/rte/v1/socket`. Ein ausgehender Runner nimmt keine Verbindung vom Controller an
* **Python und Ansible** : mitgebracht von der gewählten Image-Schicht (siehe [Die EE-Images](images.html#the-ee-images))
* **Der Benutzer** : Der Server und jedes Playbook laufen als `node` (uid 1000), nie als root

**Was er mit dem Controller teilt.** Sein Token und mit `RTE_FILES=local` die Dateien des Controllers. Mit `RTE_FILES=transfer`, dem Standard, kommen die Playbooks und Inventare mit jedem Job, und der Runner braucht keine gemeinsame Festplatte:

| Mit dem Controller geteilt | Was der Runner damit tut |
|---|---|
| `RTE_TOKEN` | Legt es vor, wenn er sich beim Controller einwählt (ausgehend), oder prüft es, wenn der Controller sich bei ihm einwählt (eingehend). Der Controller hält denselben Wert in den AnsibleForms-Anmeldedaten des Runners, und die Geheimnisse des Jobs werden damit versiegelt |
| Das persistente Volume, `/app/dist/persistent`, nur mit `RTE_FILES=local` | Der Playbook-Ordner ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) oder das Playbook-Repository, das der Worker unter [`REPO_PATH`](../customization/paths.html#env_REPO_PATH) geklont hat, die Inventare ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) und die Inventar-Repositories) und die Uploads. Der Runner schreibt die Extravars-Dateien des Jobs in den Playbook-Ordner, hängen Sie ihn also mit Schreibzugriff ein |
| Der ssh-Ordner, `/home/node/.ssh` | Der private Schlüssel und die `known_hosts`, die die SSH-Verbindungen des Playbooks verwenden: Hängen Sie den des Controllers ein, der auf seinen Einstellungsseiten verwaltet wird, oder geben Sie dem Runner einen eigenen |

Der Runner klont nichts: Ein Repository erreicht ihn in den Dateien eines Jobs oder auf dem Volume, das er mit dem Controller teilt. Collections, Rollen und `ansible.cfg` kommen aus dem Image, aus den Ordnern `/etc/ansible/collections`, `/etc/ansible/roles` und `/etc/ansible/ansible.cfg`, wenn Sie sie dort einhängen (das Docker Compose-Projekt tut das), oder aus einer `ansible.cfg` neben den Playbooks.

**Das Leben eines Jobs.** Die Nummern unten sind die Nummern im Diagramm, für ein Playbook-Formular, das aus dem Browser oder über die API gestartet wird:

1. **Start** : Der Controller prüft das Formular und seine Werte, baut die Extravars und speichert den Job mit dem Status `running`. Ein Formular mit einer [Genehmigung](../forms/approval.html) hält hier an, bis ein Genehmiger es akzeptiert, und erreicht vorher keinen Runner
2. **Den Runner wählen** : Der Controller nimmt den Runner, den das Formular mit `runner: <name>` nennt, sonst den Standard-Runner vom Typ AnsibleForms, und speichert seinen Namen am Job. Er löst die Anmeldedaten des Jobs aus der Datenbank oder einem [Secret Store](../secret-stores/) auf, seine Ansible-Anmeldung und sein Vault-Passwort, und versiegelt sie mit AES-256-GCM unter einem Schlüssel, der aus dem Token dieses Runners und der Job-ID abgeleitet ist
3. **Übergabe** : Der Controller-Knoten, der den Socket des Runners hält, sendet ihm den Job: die Extravars, die Optionen des Formulars, die versiegelten Geheimnisse und die Hashes der Dateien des Jobs. Jeder Controller-Knoten kann den Job starten; der Knoten mit dem Socket sendet ihn innerhalb von zwei Sekunden. Ein voller Runner oder ein nicht verbundener lässt den Job warten, bis zu [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Übernahme** : Der Runner antwortet `claimed` oder `refused`, wenn er voll ist, anhält, die Geheimnisse nicht öffnen kann oder der Job mit einem anderen [Vertrag](images.html#the-contract) als seinem eigenen kommt. Mit `RTE_FILES=transfer` nimmt er die Playbooks und Inventare anhand ihres Hashs aus seinem Cache, fragt den Controller nach einem Hash, den er nicht hat, und entpackt sie in einen eigenen Ordner des Jobs
5. **Start des Prozesses** : Im Playbook-Ordner (plus dem `playbookSubPath` des Formulars, der existieren muss) schreibt er zwei Dateien: `extravars_<id>.json` mit den Werten des Formulars und den Anmeldedaten sowie eine versteckte mit der Ansible-Anmeldung. Dann startet er `ansible-playbook` als eigenen Kindprozess, ohne Shell, in einer eigenen Prozessgruppe, mit `-e @` auf diese Dateien, einem `-i` pro Inventar sowie Tags, Limit, Check, Diff und Ausführlichkeit des Formulars. Das Vault-Passwort geht über stdin hinein, nie in eine Datei oder auf die Befehlszeile, und der Prozess läuft als `node` mit gefilterter Umgebung (siehe unten)
6. **Ausführung** : Das Playbook verbindet sich vom Container des Runners aus mit den verwalteten Hosts, über SSH mit dem Schlüssel und den `known_hosts` aus `/home/node/.ssh`, mit `sshpass` für eine Passwortanmeldung, oder über die APIs, die seine Module aufrufen. Der Runner, nicht der Controller, muss sie erreichen
7. **Ausgabe und Ende** : Der Runner bündelt stdout und stderr jede halbe Sekunde oder alle 64 KB, mit maskierten Anmeldedaten, und nummeriert jedes Bündel. Er schreibt jedes Element in den Spool des Jobs auf seiner Festplatte, bevor er es sendet: die Ausgabe, die Ereignisse, das Job-Protokoll aus `.joblogs/job_log_<id>.log` (alle 2 Sekunden), den Start und das Ende mit dem Endstatus (`success`, `failed` oder `aborted`). Der Controller speichert jedes Element einmal und bestätigt es, und der Runner verwirft den Spool, sobald das Ende gespeichert ist. Jenseits von [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) Bytes auf einem Stream (standardmäßig 50 MB) sendet er nichts mehr, und das Playbook läuft weiter. Der Controller sendet dann die [Benachrichtigungen](../forms/notifications.html) des Formulars
8. **Verfolgen** : Der Browser spricht nie mit dem Runner: Die Formularseite liest den Job alle 2 Sekunden über den Controller neu, und die Seite Jobs verfolgt ihn live, während der Controller jedes Element speichert

**Ein abgerissener Socket.** Das Playbook läuft weiter. Der Runner wählt sich erneut ein (ausgehend), oder ein Controller-Knoten wählt sich erneut bei ihm ein (eingehend), und er sendet erneut, was der Controller noch nicht bestätigt hatte: Der Controller überspringt, was er bereits gespeichert hat, sodass keine Zeile verloren geht oder doppelt gespeichert wird. Das gilt, solange der Socket innerhalb von [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) zurück ist, standardmäßig 60: Der Controller schreibt den Heartbeat des Runners nur, solange sein Socket offen ist, und sobald dieser Heartbeat älter als diese Zeit ist, beendet der Worker die laufenden Jobs des Runners als verwaist, auch wenn ihre Playbooks noch laufen, und pausiert die, die [Checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) aufbewahrt haben. Halten Sie den Spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) auf einem Volume, damit ein neu gestarteter Runner noch sendet, was er aufbewahrt hatte. Ein Playbook, das lief, als sein Runner neu startete, kann nicht weiterlaufen: Der Controller beendet seinen Job als verwaist, wenn der Runner ohne ihn zurückkommt.

**Abbruch.** Ein Abbruch setzt das Abbruch-Flag des Jobs, und der Controller-Knoten, der den Socket des Runners hält, sendet innerhalb von zwei Sekunden `cancel`. Der Runner sendet `SIGTERM` an die Prozessgruppe des Playbooks, sodass `ansible-playbook` und jeder von ihm gestartete Fork gemeinsam anhalten, und der Job endet `aborted`. Ein Abbruch, der vor seinem Job eintrifft, wird eine Minute aufbewahrt, und der Job startet dann abgebrochen.

**Aufräumen.** Sobald der Prozess endet, unabhängig vom Ergebnis, entfernt der Runner beide Extravars-Dateien (ein Formular mit `keepExtravars` behält die sichtbare, nie die versteckte), die Artefaktdatei in `/tmp`, die Job-Protokolldatei und den eigenen Dateiordner des Jobs. Das Ende wird einmal gespeichert: Ein zweiter Schreiber, etwa der Controller, der einen Job fehlschlagen lässt, den der Runner bereits beendet hat, ändert nichts.

**Ein Prozess pro Job, nicht ein Container pro Job.** AWX und AAP starten für jeden Job einen neuen Pod oder Container aus einem Execution-Environment-Image. Der Node-Runner startet nichts: Sein Container läuft bereits, und jeder Job ist ein Kindprozess darin. Ein Job startet, ohne ein Image zu ziehen oder einen Pod einzuplanen, und AnsibleForms braucht keine Rechte auf Ihrer Container-Engine oder Ihrem Cluster. Im Gegenzug teilen sich die Playbooks, die auf einem Node-Runner laufen, dessen CPU, Speicher, `/tmp`, Home-Ordner und Python: Geben Sie dem Container genug Ressourcen für `RTE_MAX_JOBS` Playbooks mit ihren Forks. Um zu ändern, was ein Playbook verwenden kann, ändern Sie das Image, nicht den Job.

---

## Einstellungen

Was ein Runner braucht, hängt von seinem Modus ab (siehe [Modi](modes.html)). Jeder Runner liest diese:

| Variable | Bedeutung |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Seit 7.3.0: `outbound` (er wählt sich beim Controller ein), `inbound` (der Controller wählt sich bei ihm ein) oder `database` (veraltet, der Standard in ganz 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Das Token zwischen dem Controller und dem Runner, mindestens 16 Zeichen; ohne es verweigert der Runner den Start |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Wie viele Playbooks er gleichzeitig ausführt, standardmäßig `10` (`0` setzt keine Grenze). Ein Job für einen vollen Runner wartet, bis ein Playbook endet |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Wie lange er beim Anhalten auf seine laufenden Playbooks wartet, standardmäßig `25`; die dann noch laufenden enden als verwaist |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Von den Controller-Knoten und dem Worker gelesen, nicht vom Runner: wie lange ein Job auf einen vollen oder anhaltenden Runner wartet, standardmäßig `60` |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | Der Playbook-Ordner und die Ausgabegrenze: vom Runner gelesen, setzen Sie sie also in seiner Umgebung |
| `LISTEN_HOST` | Seit 7.3.0: die Adresse, an die sich seine Listener binden, standardmäßig jede Schnittstelle; `127.0.0.1`, wenn sich niemand von außen bei ihm einwählt (ein ausgehender Runner) |

Ein Runner in einem Socket-Modus, `outbound` oder `inbound`, liest außerdem diese, und kein `DB_*` und kein `ENCRYPTION_SECRET`:

| Variable | Bedeutung |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | Die Adresse des Controllers, wie Benutzer sie öffnen, etwa `https://forms.example.com`. Ausgehend: die Adresse, bei der er sich einwählt. Eingehend: die Adresse seines einen Registrierungsaufrufs |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (Standard): Das Zertifikat des Controllers muss gültig sein. `0` akzeptiert jedes, nur innerhalb eines vertrauenswürdigen Netzes |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | Der Name seines Runners, den Formulare mit `runner:` nennen. Nicht gesetzt: seine Knoten-ID, `rte-<hostname>-<port>`, die sich mit dem Container ändert: Setzen Sie ihn in Produktion |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Optional, nur beim ersten Mal: ein über die API erstelltes Beitrittstoken, das seinen Runner sofort freigibt, statt auf einen Admin zu warten (siehe [Beitrittstoken](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Eingehend, wenn er um Beitritt bittet: die Adresse, unter der sich der Controller einwählt, etwa `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (Standard): Der Controller sendet die Playbooks und Inventare mit dem Job. `local`: Er arbeitet aus seinen eigenen eingehängten Ordnern |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Wo Ausgabe, Ereignisse und Ende jedes Jobs warten, bis der Controller sie gespeichert hat, standardmäßig `<persistent>/rte-spool`: Halten Sie es auf einem Volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Mit `transfer`: wo die vom Controller gesendeten Ordner aufbewahrt werden, standardmäßig `<persistent>/rte-files` |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Mit `transfer`: wie viel Platz diese Ordner belegen dürfen, standardmäßig `1024`; die am längsten nicht verwendeten gehen zuerst, und `0` behält keine |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Vom Controller gelesen, nicht vom Runner: der größte Ordner, den er mit `transfer` sendet, standardmäßig `512` |

`CONTROLLER_URL` und `CONTROLLER_TLS_VERIFY` sind neu in 7.8.0: Ein Runner eines älteren Release liest `APP_URL` und `APP_TLS_VERIFY`. Die alten Namen sind seit 7.8.0 veraltet und werden in 8.0 entfernt. Ein Runner liest einen davon weiterhin, wenn sein neuer Name nicht gesetzt ist, mit einer Warnung bei seinem Start, und der neue Name gewinnt, wenn beide gesetzt sind.

Bei einem Runner in einem Socket-Modus lassen sich `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` und `RTE_CACHE_MB` auch auf seiner Runner-Seite setzen, im Tab Einstellungen: Ein Wert dort gewinnt über die Variable, die dann nur ein leer gelassenes Feld füllt (siehe [Der Tab Einstellungen](../runners/runner-page.html#the-settings-tab)). Ein Wert außerhalb des Bereichs wird auf seine Grenze gesetzt, und der Runner meldet das beim Start.

Ein Runner im Datenbankmodus (veraltet) liest stattdessen die Datenbankeinstellungen und registriert sich selbst:

| Variable | Bedeutung |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Die eigenen Werte des Controllers: Der Runner liest seine Jobs aus der Datenbank und schreibt deren Ausgabe dorthin |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Die Adresse, unter der der Controller den Runner aufruft, etwa `http://rte:8000`. Der Runner wird nach seinem Host benannt (`rte`), sodass Formulare `runner: rte` verwenden können |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | In 7.3.0 veraltet, zusammen mit dem Datenbankmodus: Ein Runner im Socket-Modus tritt stattdessen mit einem Beitrittstoken bei. `1` (Standard): Der Runner fügt sich bei seinem Start selbst unter **Verbindungen > Runner** hinzu, und der erste wird zum Standard-Runner. `0`: Fügen Sie ihn dort selbst hinzu oder im [Config-Seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Der eigene Wert des Controllers, nur zum Selbstregistrieren nötig (das Token des Runners wird verschlüsselt gespeichert); lassen Sie es mit `RTE_REGISTER=0` weg |

Im Datenbankmodus registriert der Runner ohne `RTE_URL` seine IP-Adresse und seinen Port unter dem Namen `rte-<hostname>-<port>`, die sich ändern, wenn der Container neu erstellt wird: Setzen Sie `RTE_URL` in Produktion. Der Worker entfernt einen Runner, der sich selbst registriert hat, 10 Minuten nach seinem letzten Heartbeat.

---

## Starten

Der Runner führt die Playbooks aus, daher braucht er seinen ssh-Ordner mit dem privaten Schlüssel und den `known_hosts`, die die Playbooks verwenden, sowie einen persistenten Ordner für seinen Spool und die Dateien, die der Controller sendet. Wählen Sie den Modus:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Ausgehend</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Eingehend</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Datenbank (veraltet)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Starten Sie den Runner auf einem beliebigen Host, der den Controller erreicht, mit seinem eigenen Token und dem Namen, unter dem er aufgeführt wird:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Er wählt sich beim Controller ein und bittet um Beitritt: **Verbindungen > Runner** zeigt den Runner `rte-dmz` als wartend auf Freigabe, und sein Protokoll zeigt den Fingerabdruck seines Tokens. Prüfen Sie, dass seine Prüfansicht denselben Fingerabdruck zeigt, und geben Sie ihn dann mit **Freigeben** frei (siehe [Einen Runner freigeben](../runners/list.html#approving-a-runner)): Ab dann erhält er Jobs und meldet sich mit seinem eigenen `RTE_TOKEN` an. Für einen unbeaufsichtigten Start fügen Sie `-e RTE_JOIN_TOKEN=<a join token, afj_...>` hinzu, das ihn sofort freigibt. Nichts muss diesen Host erreichen: Veröffentlichen Sie keinen Port. Auf seinem `PORT` lauschen nur `/live`, `/ready` und `/metrics`, für die Probes.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Starten Sie den Runner dort, wo der Controller ihn erreicht. Dieser läuft neben dem Controller und führt die Playbooks aus dessen Ordnern aus (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Geben Sie dem Controller dann seinen Runner: im [Config-Seed](../seed/) AnsibleForms-Anmeldedaten und einen eingehenden Runner, der sich damit anmeldet:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Oder fügen Sie dieselben beiden von Hand hinzu: die Anmeldedaten unter **Verbindungen > Anmeldedaten**, Typ AnsibleForms, und den Runner unter **Verbindungen > Runner**, Typ AnsibleForms, Modus **Eingehend**, mit diesen Anmeldedaten. Damit der Runner stattdessen um Beitritt bittet, starten Sie ihn mit `CONTROLLER_URL` und `RTE_URL` und geben ihn unter **Verbindungen > Runner** frei (siehe [Eingehend](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Seit 7.3.0 veraltet und in 8.0.0 entfernt. Der Runner führt die Playbooks von seiner eigenen Festplatte aus, hängen Sie daher das persistente Volume des Controllers (Playbooks, Repositories, Uploads) und seinen ssh-Ordner ebenfalls bei ihm ein. Ein Docker-Beispiel, mit dem Controller erreichbar als `ansibleforms` im selben Netz:

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Halten Sie einen eingehenden Runner aus dem öffentlichen Netz heraus: Sein Socket antwortet jedem Aufrufer, der das Token hat. `docker stop` wartet nur 10 Sekunden, bevor es einen Container beendet, geben Sie dem Runner daher ein längeres Stop-Timeout (`--stop-timeout` oder `stop_grace_period` in Compose) oder senken Sie `RTE_DRAIN_SECONDS`. Kubernetes wartet standardmäßig 30 Sekunden.

Das [Installationsprogramm](../installation/installer.html) richtet einen Runner auf einem eigenen Server ein, den [Runner](runner/) mit Docker oder Podman oder einen Node-Runner [ohne Container](../installation/native.html), und gibt den Fingerabdruck aus, anhand dessen Sie ihn freigeben. Um einen Runner in einem anderen Rechenzentrum von Hand einzurichten, folgen Sie [Anderes Rechenzentrum](another-datacenter.html).

---

## Datenbankmodus (veraltet)

Der Node-Runner von 7.0 bis 7.2, ohne `RTE_MODE`, läuft die ganze Reihe 7.x hindurch und wird in 8.0.0 entfernt. Er unterscheidet sich in vier Punkten von den obigen Schritten:

* **Er hält die Datenbank** : seine `DB_*`-Einstellungen und `ENCRYPTION_SECRET`, wenn er sich selbst registriert ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **Die Übergabe ist ein HTTP-Aufruf** : Der Controller ruft `POST <address>/rte/v1/jobs` mit dem Token und den versiegelten Geheimnissen auf, und der Runner übernimmt den Job, indem er seinen Namen in der Datenbank daran schreibt (Schritte 3 und 4)
* **Er schreibt die Ausgabe selbst** : in die Datenbank, gebündelt, ohne Spool (Schritt 7). Ein Abbruch erreicht ihn über das Abbruch-Flag des Jobs, das er alle 2 Sekunden liest, und einen Aufruf `/cancel`
* **Er liest die Dateien vom Volume des Controllers** : Er braucht dieselbe Festplatte wie der Controller, wie bei `RTE_FILES=local`

Seine Seite hat keines der Felder des [Tabs Einstellungen](../runners/runner-page.html#the-settings-tab): Er liest seine eigenen Variablen. Um ihn in einen Socket-Modus zu überführen, siehe [Modi](modes.html#database-deprecated).
