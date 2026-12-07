---
layout: default
title: Hoe het werkt
nav_order: 2
translated_from: 5ee77cccddbf3298e6520c784fd776d01685cef3
---

# Hoe het werkt
{: .no_toc }

De onderdelen van een installatie, wat er bij een start gebeurt, en waar gegevens worden bewaard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architectuur

De controller is een Node.js-server die de webapplicatie en een REST API aanbiedt, ondersteund door een MySQL-database. Hij leest formulieren uit YAML-bestanden en voert zelf niets uit: hij geeft elke job aan een [runner](runners.html). Een playbook gaat naar een [AnsibleForms-runner](rte/runner/), die `ansible-playbook` voor elke job in een eigen container uitvoert, vanuit het image van een [uitvoeringsomgeving](runtime-environments.html), en een template of job gaat naar AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architectuur van AnsibleForms</title>
<desc id="afd-desc">De browser en een optionele MCP-client praten met de controller. De controller slaat zijn gegevens op in MySQL en in de persistente map, en maakt verbinding met gegevensbronnen, secret stores, git-repositories, aanmeldproviders, meldingskanalen, syslogservers en een optionele modelprovider. Hij geeft elke job aan een runner: een playbook aan een van een of meer AnsibleForms-runners, elk over een eigen WebSocket, die ansible-playbook in een container per job uitvoeren en de uitvoer terugsturen, de container vanuit het image van een uitvoeringsomgeving, en een template of job aan AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins.</desc>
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
<text class="afd-s" x="105" y="112" text-anchor="middle">formulieren, designer,</text>
<text class="afd-s" x="105" y="127" text-anchor="middle">jobs, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP-client</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optioneel</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Webapp en REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formulieren, expressies</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, planningen</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP-server (optioneel)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Gegevensbronnen</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">databases, API's, bestanden</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Secret stores</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git-repositories</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formulieren, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Aanmeldproviders</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Meldingskanalen</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslogservers</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">het log, het audittrail</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Modelprovider</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optioneel, chat-assistent</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Persistente map</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">config, formulieren, playbooks</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="441" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="458" text-anchor="middle">jobs, gebruikers,</text>
<text class="afd-s" x="285" y="472" text-anchor="middle">referenties</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">AnsibleForms-runner</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">een of meer</text>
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
<text class="afd-t" x="470" y="590" text-anchor="middle">Jobcontainer</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">uit een EE-image</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">een container per job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">jobs, uitvoer</text>
<text class="afd-s" x="448" y="364">playbooks over een WebSocket</text>
</svg>
</div>

De onderdelen in het diagram hebben elk een eigen rol:

| Onderdeel | Rol |
|---|---|
| **Browser** | De Vue-webapplicatie: de formulieren, de [Designer](gui/designer-and-git.html), de jobgeschiedenis en de instellingen |
| **Controller** | Evalueert de formulieren, legt de jobs vast, voert de workflows en de planningen uit, geeft elke job aan zijn runner en volgt hem, en biedt de [REST API](api/) aan |
| **Runners** | Waar jobs draaien, toegevoegd onder **Verbindingen > Runners**: een formulier noemt er een met `runner: <name>`, of gebruikt de standaardrunner van zijn type (zie [Runners](runners.html)) |
| **AnsibleForms-runner** | Een of meer [AnsibleForms-runners](rte/runner/): elk draait [ansible-formulieren](forms/ansible.html) in een container per job, vanuit het image van een [uitvoeringsomgeving](runtime-environments.html) met zijn python-bibliotheken en collections, en stuurt de uitvoer en de eindstatus terug naar de controller over één WebSocket, zonder database-inloggegevens (zie [Hoe een job draait](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runners voor templates en jobs: [AWX-formulieren](forms/awx.html) starten een job- of workflowtemplate, formulieren voor [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) en [Jenkins](forms/jenkins.html) starten een van hun jobs, en de controller volgt de uitvoer |
| **MySQL / MariaDB** | Bevat de jobs en hun uitvoer, de gebruikers, de referenties en de verbindingen; alleen de controller leest en schrijft erin |
| **Persistente map** | Bewaart de rollen, categorieën en constanten die geen repository bevat, de formulierbestanden, de playbooks, de logs en de back-ups |
| **Gegevensbronnen** | Vullen de velden: [databasequery's](formfields/enum.html), [REST API's](expressions/rest-apis.html), bestanden en [andere functies](expressions/remote.html) |
| **Secret stores** | Leveren de gebruiker en het wachtwoord van een referentie op het moment van gebruik, zie [Secret stores](secret-stores/) |
| **Git-repositories** | Houden de formulieren, de playbooks en de instellingen van de app onder versiebeheer |
| **Aanmeldproviders** | Melden de gebruikers aan: [LDAP, Entra ID en OIDC](authentication/), naast de lokale gebruikers |
| **Meldingskanalen** | Brengen de [meldingen](forms/notifications.html) en de goedkeuringsverzoeken over: [mail, Slack, Microsoft Teams, Telegram of een webhook](notification-channels.html) |
| **Syslogservers** | Ontvangen het log en het audittrail terwijl ze worden geschreven, zie [Syslog](production/logs.html#syslog) |
| **MCP-client, chat** | Optioneel, beide standaard uit: de [MCP-server](mcp/) en de [chat-assistent](chat/), die een modelprovider nodig heeft |

Standaard draait één container de controller, met de webapp en het achtergrondwerk, naast één AnsibleForms-runner. Voor meerdere app-nodes achter een load balancer en een worker die het achtergrondwerk uitvoert, zie [Schalen](production/scaling.html), en voor meer runners [Meerdere runners](rte/several.html).

### Gebouwd met

Elk deel is gebouwd op deze onderdelen:

| Deel | Technologie |
|---|---|
| **Controller** | Node.js en Express |
| **Database** | MySQL of MariaDB |
| **Webinterface** | Vue 3, met Bootstrap 5 en Font Awesome |
| **AnsibleForms-runner** | Go, voert elke job uit met Docker, Podman of Kubernetes |

---

## Wat er gebeurt als je een formulier start

Een start doorloopt dezelfde stappen, of hij nu uit de browser komt of uit de [REST API](api/jobs.html):

1. **Laden** : de controller stuurt alleen de formulieren die de [rollen](repositories/roles.html) van de gebruiker toestaan, en evalueert de serverexpressies
2. **Verzenden** : de browser zet de veldwaarden om in extravars en post ze naar `POST /api/v2/job`
3. **Controleren** : de controller laadt het formulier opnieuw voor de rollen van de gebruiker en controleert, met [startvalidatie](launch-validation/) aan, de waarden
4. **Vastleggen** : de job wordt opgeslagen met status `running`, en wat AnsibleForms het playbook over de job vertelt (het id, het formulier, de gebruiker, de versie) wordt aan de extravars toegevoegd als `__ansibleforms__`
5. **Goedkeuren** : een formulier met een [`approval`](forms/approval.html)-punt wacht tot een goedkeurder de job accepteert
6. **Referenties** : voor een playbook leest de controller (nooit de runner) de referenties van het formulier uit de database of een [secret store](secret-stores/)
7. **Uitvoeren** : de job gaat naar zijn runner, de runner die het formulier met `runner:` noemt of de standaard van zijn type. Voor een playbook stuurt de controller de job naar zijn AnsibleForms-runner over de WebSocket van de runner, met de referenties voor hem verzegeld, en de runner voert `ansible-playbook` uit in een nieuwe container (zie [Hoe een job draait](run/)), en AWX, AAP, Ascender, Semaphore, Rundeck of Jenkins voert een template of een job uit. Een [workflow](workflows/) voert zijn nodes uit, elk als een eigen job op een eigen runner
8. **Volgen** : de controller slaat de uitvoer in de database op zodra die binnenkomt, voor een playbook door de runner over zijn socket gestuurd, of gelezen van de andere runners. De formulierpagina leest de job elke twee seconden opnieuw, en de pagina Taken volgt hem live terwijl de controller elke wijziging aankondigt
9. **Einde** : de job krijgt zijn eindstatus, en zijn [`notifications`](forms/notifications.html) gaan per mail en naar zijn [meldingskanalen](notification-channels.html) als het formulier daarom vraagt

---

## Waar alles wordt opgeslagen

AnsibleForms bewaart zijn toestand op twee plaatsen: de MySQL-database en de persistente map. Maak van beide een back-up.

### In de database
{: .no_toc }

De database, `AnsibleForms`, wordt bij de eerste start aangemaakt (tenzij `ALLOW_SCHEMA_CREATION` `0` is) en bevat:

* de jobs, hun extravars en hun uitvoer, de planningen en de opgeslagen jobs
* de lokale gebruikers, de groepen en de API-tokens
* de referenties, versleuteld met `ENCRYPTION_SECRET`, en de verbindingen met secret stores
* de runners, de meldingskanalen (mail inbegrepen), de syslogservers, en de instellingen voor LDAP, SSO, repositories en de chat-assistent
* het auditlogboek

### In de persistente map
{: .no_toc }

Dat is `/app/dist/persistent` in de image en `server/persistent` vanuit de broncode; elk pad heeft een eigen [variabele](customization/paths.html):

| Standaardpad | Variabele | Inhoud |
|---|---|---|
| Basisconfiguratie | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | De rollen die geen repository bevat (zie [Rollen](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | De categorieën die geen repository bevat (zie [Categorieën](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | De constanten die geen repository bevat (zie [Constanten](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | De formulierbestanden, `.yaml` of `.yml`, desgewenst in submappen |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | De playbooks van `ansible`-formulieren, en hun werkmap |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | De clones van de git-repositories |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | De kopieën die de Designer maakt voordat hij opslaat |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | De databaseback-ups |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | De bestanden die via `file`-velden zijn geüpload |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` en `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Het certificaat en de sleutel, als `HTTPS` `1` is |
| `.env` | | De omgevingsvariabelen die vanuit de instellingenpagina's zijn opgeslagen (tenzij `ALLOW_ENV_EDIT` `0` is) |

De gegenereerde SSH-sleutel staat in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), standaard buiten de persistente map.
