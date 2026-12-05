---
layout: default
title: Come funziona
nav_order: 2
translated_from: afe682d33f3cbbc1748917c8a035793e1b6e74fe
---

# Come funziona
{: .no_toc }

Le parti di un'installazione, cosa succede a un avvio, e dove vengono conservati i dati
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architettura

Il controller è un server Node.js che serve l'applicazione web e un'API REST, appoggiandosi a un database MySQL. Legge i moduli da file YAML e non esegue nulla da sé: passa ogni job a un [runner](runners.html). Un playbook va a un [runner AnsibleForms](rte/runner/), che esegue `ansible-playbook` in un container proprio per ogni job, dall'immagine di un [ambiente di esecuzione](runtime-environments.html), e un template o un job va ad AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Architettura di AnsibleForms</title>
<desc id="afd-desc">Il browser e un client MCP facoltativo comunicano con il controller. Il controller salva i suoi dati in MySQL e nella cartella persistente, e si collega a origini dati, archivi di segreti, repository git, provider di accesso, canali di notifica, server syslog e un fornitore di modelli facoltativo. Passa ogni job a un runner: un playbook a uno di uno o più runner AnsibleForms, ciascuno tramite un WebSocket, che eseguono ansible-playbook in un container per job e rimandano l'output, il container dall'immagine di un ambiente di esecuzione, e un template o un job ad AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins.</desc>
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
<text class="afd-t" x="105" y="99" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">moduli, designer, job, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Client MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">facoltativo</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">App web e API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Moduli, espressioni</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflow, pianificazioni</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Server MCP (facoltativo)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Origini dati</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">database, API REST, file</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Archivi di segreti</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repository git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">moduli, playbook, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Provider di accesso</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Canali di notifica</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhook</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Server syslog</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">il log, la traccia di audit</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Fornitore di modelli</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">facoltativo, assistente chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Cartella persistente</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">config, moduli, playbook</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="441" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="458" text-anchor="middle">job, utenti,</text>
<text class="afd-s" x="285" y="472" text-anchor="middle">credenziali</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runner</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">uno o più</text>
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
<text class="afd-t" x="470" y="590" text-anchor="middle">Container del job</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">da un'immagine RTE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un container per job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">job, output</text>
<text class="afd-s" x="448" y="364">playbook tramite un WebSocket</text>
</svg>
</div>

I componenti del diagramma hanno ognuno un ruolo proprio:

| Componente | Ruolo |
|---|---|
| **Browser** | L'applicazione web Vue: i moduli, il [Designer](gui/designer-and-git.html), la cronologia dei job e le impostazioni |
| **Controller** | Valuta i moduli, registra i job, esegue i workflow e le pianificazioni, passa ogni job al suo runner e lo segue, e serve l'[API REST](api/) |
| **Runner** | Dove girano i job, aggiunti in **Connessioni > Runner**: un modulo ne nomina uno con `runner: <name>`, o usa il runner predefinito del suo tipo (vedi [Runner](runners.html)) |
| **Runner AnsibleForms** | Uno o più [runner AnsibleForms](rte/runner/): ognuno esegue i [moduli ansible](forms/ansible.html) in un container per job, dall'immagine di un [ambiente di esecuzione](runtime-environments.html) con le sue librerie python e collection, e rimanda l'output e lo stato finale al controller tramite un WebSocket, senza credenziali del database (vedi [Come gira un job](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runner per template e job: i [moduli AWX](forms/awx.html) avviano un job template o un workflow template, i moduli [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) e [Jenkins](forms/jenkins.html) avviano uno dei loro job, e il controller ne segue l'output |
| **MySQL / MariaDB** | Contiene i job e il loro output, gli utenti, le credenziali e le connessioni; solo il controller lo legge e lo scrive |
| **Cartella persistente** | Conserva i ruoli, le categorie e le costanti che nessun repository contiene, i file dei moduli, i playbook, i log e i backup |
| **Origini dati** | Riempiono i campi: [query su database](formfields/enum.html), [API REST](expressions/rest-apis.html), file e [altre funzioni](expressions/remote.html) |
| **Archivi di segreti** | Forniscono l'utente e la password di una credenziale al momento dell'uso, vedi [Archivi di segreti](secret-stores/) |
| **Repository git** | Tengono i moduli, i playbook e le impostazioni dell'app sotto controllo di versione |
| **Provider di accesso** | Fanno accedere gli utenti: [LDAP, Entra ID e OIDC](authentication/), accanto agli utenti locali |
| **Canali di notifica** | Portano le [notifiche](forms/notifications.html) e le richieste di approvazione: [mail, Slack, Microsoft Teams, Telegram o un webhook](notification-channels.html) |
| **Server syslog** | Ricevono il log e la traccia di audit man mano che vengono scritti, vedi [Syslog](production/logs.html#syslog) |
| **Client MCP, chat** | Facoltativi, entrambi disattivati per impostazione predefinita: il [server MCP](mcp/) e l'[assistente chat](chat/), che ha bisogno di un fornitore di modelli |

Per impostazione predefinita un solo container esegue il controller, con l'app web e il lavoro in background, accanto a un runner AnsibleForms. Per più nodi dell'app dietro un load balancer e un worker che esegue il lavoro in background, vedi [Scalabilità](production/scaling.html), e per più runner [Più runner](rte/several.html).

### Costruito con

Ogni parte è costruita su questi componenti:

| Parte | Tecnologia |
|---|---|
| **Controller** | Node.js ed Express |
| **Database** | MySQL o MariaDB |
| **Interfaccia web** | Vue 3, con Bootstrap 5 e Font Awesome |
| **Runner AnsibleForms** | Go, esegue ogni job con Docker, Podman o Kubernetes |

---

## Cosa succede quando avvii un modulo

Un avvio passa per gli stessi passi sia che arrivi dal browser sia dall'[API REST](api/jobs.html):

1. **Caricamento** : il controller invia solo i moduli consentiti dai [ruoli](repositories/roles.html) dell'utente, e valuta le espressioni lato server
2. **Invio** : il browser trasforma i valori dei campi in extravars e le invia a `POST /api/v2/job`
3. **Controllo** : il controller ricarica il modulo per i ruoli dell'utente e, con la [validazione all'avvio](launch-validation/) attiva, controlla i valori
4. **Registrazione** : il job viene salvato con stato `running`, e ciò che AnsibleForms dice al playbook sul job (il suo id, il form, l'utente, la versione) viene aggiunto alle extravars come `__ansibleforms__`
5. **Approvazione** : un modulo con un punto di [`approval`](forms/approval.html) aspetta finché un approvatore non accetta il job
6. **Credenziali** : per un playbook, il controller (mai il runner) legge le credenziali del modulo dal database o da un [archivio di segreti](secret-stores/)
7. **Esecuzione** : il job va al suo runner, quello che il modulo nomina con `runner:` o il predefinito del suo tipo. Per un playbook, il controller invia il job al suo runner AnsibleForms tramite il WebSocket del runner, con le credenziali sigillate per esso, e il runner esegue `ansible-playbook` in un nuovo container (vedi [Come gira un job](run/)), e AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins esegue un template o un job. Un [workflow](workflows/) esegue i suoi nodi, ognuno come job a sé sul proprio runner
8. **Monitoraggio** : il controller salva l'output nel database man mano che arriva, inviato dal runner tramite il suo socket per un playbook, o letto dagli altri runner. La pagina del modulo rilegge il job ogni due secondi, e la pagina Job lo segue in tempo reale man mano che il controller annuncia ogni cambiamento
9. **Fine** : il job riceve il suo stato finale, e le sue [`notifications`](forms/notifications.html) partono via mail e verso i suoi [canali di notifica](notification-channels.html) quando il modulo le richiede

---

## Dove vengono conservate le cose

AnsibleForms conserva il suo stato in due posti: il database MySQL e la cartella persistente. Fai il backup di entrambi.

### Nel database
{: .no_toc }

Il database, `AnsibleForms`, viene creato al primo avvio (a meno che `ALLOW_SCHEMA_CREATION` non sia `0`) e contiene:

* i job, le loro extravars e il loro output, le pianificazioni e i job salvati
* gli utenti locali, i gruppi e i token API
* le credenziali, cifrate con `ENCRYPTION_SECRET`, e le connessioni agli archivi di segreti
* i runner, i canali di notifica (mail compresa), i server syslog, e le impostazioni di LDAP, SSO, repository e assistente chat
* il registro di audit

### Nella cartella persistente
{: .no_toc }

È `/app/dist/persistent` nell'immagine e `server/persistent` dai sorgenti; ogni percorso ha la sua [variabile](customization/paths.html):

| Percorso predefinito | Variabile | Contenuto |
|---|---|---|
| Configurazione di base | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | I ruoli che nessun repository contiene (vedi [Ruoli](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | Le categorie che nessun repository contiene (vedi [Categorie](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | Le costanti che nessun repository contiene (vedi [Costanti](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | I file dei moduli, `.yaml` o `.yml`, in sottocartelle se vuoi |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | I playbook dei moduli `ansible`, e la loro directory di lavoro |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | I cloni dei repository git |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Le copie che il Designer fa prima di salvare |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | I backup del database |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | I file caricati tramite i campi `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` e `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | Il certificato e la chiave, quando `HTTPS` è `1` |
| `.env` | | Le variabili d'ambiente salvate dalle pagine delle impostazioni (a meno che `ALLOW_ENV_EDIT` non sia `0`) |

La chiave SSH generata si trova in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), per impostazione predefinita fuori dalla cartella persistente.
