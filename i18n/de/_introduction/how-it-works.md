---
layout: default
title: Wie es funktioniert
nav_order: 2
translated_from: 5ee77cccddbf3298e6520c784fd776d01685cef3
---

# Wie es funktioniert
{: .no_toc }

Die Teile einer Installation, was bei einem Start passiert und wo Daten aufbewahrt werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architektur

Der Controller ist ein Node.js-Server, der die Webanwendung und eine REST-API bereitstellt, gestützt auf eine MySQL-Datenbank. Er liest Formulare aus YAML-Dateien und führt selbst nichts aus: er übergibt jeden Job an einen [Runner](runners.html). Ein Playbook geht an einen [AnsibleForms-Runner](rte/runner/), der `ansible-playbook` für jeden Job in einem eigenen Container ausführt, aus dem Image einer [Ausführungsumgebung](runtime-environments.html), und eine Vorlage oder ein Job geht an AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architektur von AnsibleForms</title>
<desc id="afd-desc">Der Browser und ein optionaler MCP-Client sprechen mit dem Controller. Der Controller speichert seine Daten in MySQL und im persistenten Ordner und verbindet sich mit Datenquellen, Secret Stores, Git-Repositories, Anmeldeanbietern, Benachrichtigungskanälen, Syslog-Servern und einem optionalen Modellanbieter. Er übergibt jeden Job an einen Runner: ein Playbook an einen von einem oder mehreren AnsibleForms-Runnern, jeweils über einen WebSocket, die ansible-playbook in einem Container pro Job ausführen und die Ausgabe zurücksenden, den Container aus dem Image einer Ausführungsumgebung, und eine Vorlage oder einen Job an AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="94" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="112" text-anchor="middle">Formulare, Designer,</text>
<text class="afd-s" x="105" y="127" text-anchor="middle">Jobs, Chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP-Client</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web-App und REST-API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formulare, Ausdrücke</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, Zeitpläne</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP-Server (optional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Datenquellen</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">Datenbanken, APIs, Dateien</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Secret Stores</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git-Repositories</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">Formulare, Playbooks, Config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Anmeldeanbieter</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Benachrichtigungen</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">Mail, Slack, Teams, Webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog-Server</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">Protokoll, Audit-Trail</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Modellanbieter</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optional, Chat-Assistent</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Persistenter Ordner</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">Config, Formulare, Playbooks</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="441" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="458" text-anchor="middle">Jobs, Benutzer,</text>
<text class="afd-s" x="285" y="472" text-anchor="middle">Anmeldedaten</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runner</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">AnsibleForms-Runner</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">einer oder mehrere</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Job-Container</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">aus einem EE-Image</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">ein Container pro Job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">Jobs, Ausgabe</text>
<text class="afd-s" x="448" y="364">Playbooks über einen WebSocket</text>
</svg>
</div>

Die Komponenten im Diagramm haben jeweils eine eigene Rolle:

| Komponente | Rolle |
|---|---|
| **Browser** | Die Vue-Webanwendung: die Formulare, der [Designer](gui/designer-and-git.html), die Job-Historie und die Einstellungen |
| **Controller** | Wertet die Formulare aus, zeichnet die Jobs auf, führt die Workflows und die Zeitpläne aus, übergibt jeden Job an seinen Runner und verfolgt ihn, und stellt die [REST-API](api/) bereit |
| **Runner** | Wo Jobs laufen, hinzugefügt unter **Verbindungen > Runner**: ein Formular nennt einen mit `runner: <name>` oder verwendet den Standard-Runner seines Typs (siehe [Runner](runners.html)) |
| **AnsibleForms-Runner** | Ein oder mehrere [AnsibleForms-Runner](rte/runner/): jeder führt [Ansible-Formulare](forms/ansible.html) in einem Container pro Job aus, aus dem Image einer [Ausführungsumgebung](runtime-environments.html) mit seinen Python-Bibliotheken und Collections, und sendet die Ausgabe und den Endstatus über einen WebSocket an den Controller zurück, ohne Datenbank-Anmeldedaten (siehe [Wie ein Job läuft](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runner für Vorlagen und Jobs: [AWX-Formulare](forms/awx.html) starten eine Job- oder Workflow-Vorlage, Formulare für [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) und [Jenkins](forms/jenkins.html) starten einen ihrer Jobs, und der Controller verfolgt seine Ausgabe |
| **MySQL / MariaDB** | Enthält die Jobs und ihre Ausgabe, die Benutzer, die Anmeldedaten und die Verbindungen; nur der Controller liest und schreibt sie |
| **Persistenter Ordner** | Enthält die Rollen, Kategorien und Konstanten, die kein Repository hält, die Formulardateien, die Playbooks, die Protokolle und die Backups |
| **Datenquellen** | Füllen die Felder: [Datenbankabfragen](formfields/enum.html), [REST-APIs](expressions/rest-apis.html), Dateien und [andere Funktionen](expressions/remote.html) |
| **Secret Stores** | Liefern Benutzer und Passwort von Anmeldedaten zum Zeitpunkt der Verwendung, siehe [Secret Stores](secret-stores/) |
| **Git-Repositories** | Halten die Formulare, die Playbooks und die Einstellungen der App unter Versionskontrolle |
| **Anmeldeanbieter** | Melden die Benutzer an: [LDAP, Entra ID und OIDC](authentication/), neben den lokalen Benutzern |
| **Benachrichtigungskanäle** | Transportieren die [Benachrichtigungen](forms/notifications.html) und die Genehmigungsanfragen: [Mail, Slack, Microsoft Teams, Telegram oder ein Webhook](notification-channels.html) |
| **Syslog-Server** | Empfangen das Protokoll und den Audit-Trail, während sie geschrieben werden, siehe [Syslog](production/logs.html#syslog) |
| **MCP-Client, Chat** | Optional, beide standardmäßig aus: der [MCP-Server](mcp/) und der [Chat-Assistent](chat/), der einen Modellanbieter braucht |

Standardmäßig betreibt ein Container den Controller, mit der Web-App und der Hintergrundarbeit, neben einem AnsibleForms-Runner. Für mehrere App-Knoten hinter einem Load Balancer und einen Worker für die Hintergrundarbeit siehe [Skalierung](production/scaling.html), und für mehr Runner [Mehrere Runner](rte/several.html).

### Gebaut mit

Jeder Teil baut auf diesen Komponenten auf:

| Teil | Technologie |
|---|---|
| **Controller** | Node.js und Express |
| **Datenbank** | MySQL oder MariaDB |
| **Weboberfläche** | Vue 3, mit Bootstrap 5 und Font Awesome |
| **AnsibleForms-Runner** | Go, führt jeden Job mit Docker, Podman oder Kubernetes aus |

---

## Was passiert, wenn Sie ein Formular starten

Ein Start durchläuft dieselben Schritte, ob er aus dem Browser oder über die [REST-API](api/jobs.html) kommt:

1. **Laden** : der Controller sendet nur die Formulare, die die [Rollen](repositories/roles.html) des Benutzers erlauben, und wertet Server-Ausdrücke aus
2. **Übermitteln** : der Browser macht aus den Feldwerten Extravars und sendet sie an `POST /api/v2/job`
3. **Prüfen** : der Controller lädt das Formular für die Rollen des Benutzers neu und prüft, bei eingeschalteter [Startvalidierung](launch-validation/), die Werte
4. **Aufzeichnen** : der Job wird mit dem Status `running` gespeichert, und was AnsibleForms dem Playbook über den Job mitteilt (seine ID, das Formular, der Benutzer, die Version), wird den Extravars als `__ansibleforms__` hinzugefügt
5. **Genehmigen** : ein Formular mit einem [`approval`](forms/approval.html)-Punkt wartet, bis ein Genehmiger den Job annimmt
6. **Anmeldedaten** : für ein Playbook liest der Controller (nie der Runner) die Anmeldedaten des Formulars aus der Datenbank oder einem [Secret Store](secret-stores/)
7. **Ausführen** : der Job geht an seinen Runner, den, den das Formular mit `runner:` nennt, oder den Standard seines Typs. Für ein Playbook sendet der Controller den Job über den WebSocket des Runners an seinen AnsibleForms-Runner, mit den für ihn versiegelten Anmeldedaten, und der Runner führt `ansible-playbook` in einem neuen Container aus (siehe [Wie ein Job läuft](run/)), und AWX, AAP, Ascender, Semaphore, Rundeck oder Jenkins führt eine Vorlage oder einen Job aus. Ein [Workflow](workflows/) führt seine Knoten aus, jeden als eigenen Job auf seinem eigenen Runner
8. **Verfolgen** : der Controller speichert die Ausgabe in der Datenbank, sobald sie ankommt, bei einem Playbook vom Runner über seinen Socket gesendet, oder von den anderen Runnern gelesen. Die Formularseite liest den Job alle zwei Sekunden neu, und die Seite Jobs verfolgt ihn live, während der Controller jede Änderung ankündigt
9. **Beenden** : der Job erhält seinen Endstatus, und seine [`notifications`](forms/notifications.html) gehen per Mail und an seine [Benachrichtigungskanäle](notification-channels.html) hinaus, wenn das Formular sie anfordert

---

## Wo was gespeichert wird

AnsibleForms hält seinen Zustand an zwei Orten: in der MySQL-Datenbank und im persistenten Ordner. Sichern Sie beide.

### In der Datenbank
{: .no_toc }

Die Datenbank, `AnsibleForms`, wird beim ersten Start angelegt (sofern `ALLOW_SCHEMA_CREATION` nicht `0` ist) und enthält:

* die Jobs, ihre Extravars und ihre Ausgabe, die Zeitpläne und die gespeicherten Jobs
* die lokalen Benutzer, die Gruppen und die API-Tokens
* die Anmeldedaten, verschlüsselt mit `ENCRYPTION_SECRET`, und die Verbindungen zu Secret Stores
* die Runner, die Benachrichtigungskanäle (Mail eingeschlossen), die Syslog-Server sowie die Einstellungen für LDAP, SSO, Repositories und den Chat-Assistenten
* das Audit-Protokoll

### Im persistenten Ordner
{: .no_toc }

Er ist `/app/dist/persistent` im Image und `server/persistent` aus dem Quellcode; jeder Pfad hat seine eigene [Variable](customization/paths.html):

| Standardpfad | Variable | Inhalt |
|---|---|---|
| Basiskonfiguration | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | Die Rollen, die kein Repository hält (siehe [Rollen](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | Die Kategorien, die kein Repository hält (siehe [Kategorien](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | Die Konstanten, die kein Repository hält (siehe [Konstanten](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Die Formulardateien, `.yaml` oder `.yml`, nach Belieben in Unterordnern |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Die Playbooks der `ansible`-Formulare und ihr Arbeitsverzeichnis |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Die Klone der Git-Repositories |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Die Kopien, die der Designer vor dem Speichern anlegt |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Die Datenbank-Backups |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Die über `file`-Felder hochgeladenen Dateien |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` und `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Das Zertifikat und der Schlüssel, wenn `HTTPS` `1` ist |
| `.env` | | Die von den Einstellungsseiten gespeicherten Umgebungsvariablen (sofern `ALLOW_ENV_EDIT` nicht `0` ist) |

Der erzeugte SSH-Schlüssel liegt in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), standardmäßig außerhalb des persistenten Ordners.
