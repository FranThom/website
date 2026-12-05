---
layout: default
title: Il runner Node
parent: Runner AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# Il runner Node
{: .no_toc }

Il runner in Node.js: deprecato, rimosso nella 8.0 con la modalità database
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: il runner Node gira per tutta la 7.x, ma un nuovo runner è il [Runner](runner/) in Go, ogni job in un container.

---

## Cos'è

Il runner Node è il controller avviato con `AF_ROLE=rte`, accanto a python e ansible, senza interfaccia web. È il primo runner di AnsibleForms 7, e l'unico che parla la modalità database deprecata. La sua immagine è l'ambiente di esecuzione stesso: una delle [immagini pubblicate](images.html), `ansibleforms-rte-base`, `-core` o `-full`, o una costruita su di esse, e ogni playbook gira nel suo container come processo figlio. È deprecato, e viene rimosso nella 8.0 insieme alla modalità database.

---

## Come esegue un job

Il runner Node è un container che esegui tu, accanto al controller o in un'altra rete: AnsibleForms non ne crea mai uno. Qui si vede cosa condivide con il controller, e cosa succede al suo interno dal momento in cui si avvia un modulo fino a quando il processo del playbook non c'è più:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Come il runner Node esegue un playbook</title>
<desc id="afr-desc">Su un host di container o in un cluster Kubernetes, entrambi gestiti dall'operatore, il container del controller e uno o più container del runner Node mantengono ciascuno un WebSocket tra loro, aperto dal controller (in entrata) o dal runner (in uscita). Solo il controller parla con il database. 1: il browser avvia un modulo sul controller. 2: il controller salva il job nel database, sceglie il runner e sigilla per esso i segreti del job. 3: il controller invia il job tramite il socket. 4: il runner lo prende in carico e ottiene i file del job, dalla sua cache o dal controller. 5: il runner avvia ansible-playbook come processo figlio, uno per job, fino a RTE_MAX_JOBS. 6: il playbook raggiunge gli host gestiti. 7: il runner scrive l'output, gli eventi e la fine nel suo spool e li invia tramite il socket; il controller li salva nel database e ne conferma la ricezione. 8: il browser segue il job tramite il controller. Il volume del controller è montato nel runner solo con RTE_FILES=local.</desc>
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
<text class="afr-h" x="181" y="44">Host di container o cluster Kubernetes</text>
<text class="afr-s" x="181" y="61">gestito da te; un runner in uscita può stare in un'altra rete</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">moduli, pagina job</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runner</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">sigillano i segreti</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub dei runner</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">salva e conferma</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">File del job</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">in cache per hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">fino a RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">fino alla conferma</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">un</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Host gestiti</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volume dell'app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbook, inventari</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">solo RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">solo del controller</text>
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

Il diagramma mostra un socket per runner, qualunque sia il lato che lo ha aperto: il controller contatta un runner in entrata, un runner in uscita contatta il controller (vedi [Modalità](modes.html)). Una volta aperto, gli stessi messaggi viaggiano in entrambe le direzioni, e solo il controller legge e scrive nel database.

**Cosa c'è dentro.** Un solo container, con ciò che serve per eseguire un playbook e nient'altro:

* **Il server** : lo stesso server Node.js del controller, avviato con `AF_ROLE=rte` (impostato nell'immagine) sotto `tini`
* **Cosa è escluso** : l'interfaccia web, l'accesso, il pianificatore, il worker e ogni modulo del database, che questo ruolo non carica
* **Su cosa è in ascolto** : la sua `PORT` (`8000`): `/live` e `/ready` per le probe e `/metrics` per Prometheus, e in entrata il socket che il controller contatta, `/rte/v1/socket`. Un runner in uscita non accetta connessioni dal controller
* **Python e ansible** : portati dal livello dell'immagine che scegli (vedi [Le immagini RTE](images.html#the-rte-images))
* **L'utente** : il server e ogni playbook girano come `node` (uid 1000), mai come root

**Cosa condivide con il controller.** Il suo token, e con `RTE_FILES=local` i file del controller. Con `RTE_FILES=transfer`, il predefinito, i playbook e gli inventari arrivano con ogni job, e il runner non ha bisogno di un disco condiviso:

| Condiviso con il controller | Cosa ne fa il runner |
|---|---|
| `RTE_TOKEN` | Lo presenta quando contatta il controller (in uscita), o lo verifica quando il controller lo contatta (in entrata). Il controller conserva lo stesso valore nella credenziale AnsibleForms del runner, e i segreti del job vengono sigillati con esso |
| Il volume persistente, `/app/dist/persistent`, solo con `RTE_FILES=local` | La cartella dei playbook ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), o il repository dei playbook che il worker ha clonato sotto [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), gli inventari ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) e i repository degli inventari) e i caricamenti. Il runner scrive i file delle extravars del job nella cartella del playbook, quindi montala in lettura e scrittura |
| La cartella ssh, `/home/node/.ssh` | La chiave privata e il `known_hosts` usati dalle connessioni ssh del playbook: monta quella del controller, gestita nelle sue pagine delle impostazioni, o dai al runner una propria |

Il runner non clona nulla: un repository gli arriva nei file di un job, o sul volume che condivide con il controller. Collection, ruoli e `ansible.cfg` arrivano dall'immagine, dalle cartelle `/etc/ansible/collections`, `/etc/ansible/roles` e `/etc/ansible/ansible.cfg` quando le monti lì (il progetto Docker Compose lo fa), o da un `ansible.cfg` accanto ai playbook.

**La vita di un job.** I numeri qui sotto sono quelli del diagramma, per un modulo di playbook avviato dal browser o dall'API:

1. **Avvio** : il controller verifica il modulo e i suoi valori, costruisce le extravars e salva il job con stato `running`. Un modulo con un'[approvazione](../forms/approval.html) si ferma qui finché un approvatore non lo accetta, e prima di allora non raggiunge nessun runner
2. **Scelta del runner** : il controller prende il runner che il modulo indica con `runner: <name>`, altrimenti il runner AnsibleForms predefinito, e ne salva il nome sul job. Risolve le credenziali del job dal database o da un [archivio di segreti](../secret-stores/), il suo accesso ansible e la sua password vault, e le sigilla con AES-256-GCM con una chiave derivata dal token di quel runner e dall'id del job
3. **Consegna** : il nodo del controller che detiene il socket del runner gli invia il job: le extravars, le opzioni del modulo, i segreti sigillati e gli hash dei file del job. Qualsiasi nodo del controller può avviare il job; quello che detiene il socket lo invia entro due secondi. Un runner pieno, o non connesso, fa attendere il job, fino a [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Presa in carico** : il runner risponde `claimed`, o `refused` quando è pieno, si sta fermando, non riesce ad aprire i segreti, o il job arriva con un altro [contratto](images.html#the-contract) rispetto al suo. Con `RTE_FILES=transfer` prende i playbook e gli inventari dalla sua cache in base al loro hash, chiede al controller un hash che non ha, e li estrae in una cartella propria del job
5. **Partenza** : nella cartella del playbook (più il `playbookSubPath` del modulo, che deve esistere) scrive due file: `extravars_<id>.json` con i valori del modulo e le credenziali, e uno nascosto con l'accesso ansible. Poi avvia `ansible-playbook` come proprio processo figlio, senza shell, in un gruppo di processi proprio, con `-e @` quei file, un `-i` per inventario, e i tag, il limit, il check, il diff e la verbosità del modulo. La password vault entra da stdin, mai in un file o sulla riga di comando, e il processo gira come `node` con un ambiente filtrato (vedi sotto)
6. **Esecuzione** : il playbook si connette agli host gestiti dal container del runner, via ssh con la chiave e il `known_hosts` di `/home/node/.ssh`, con `sshpass` per un accesso con password, o tramite le API che chiamano i suoi moduli. È il runner, non il controller, che deve raggiungerli
7. **Output e fine** : il runner raggruppa stdout e stderr ogni mezzo secondo o 64 KB, con le credenziali mascherate, e numera ogni gruppo. Scrive ogni elemento nello spool del job sul suo disco prima di inviarlo: l'output, gli eventi, il log del job di `.joblogs/job_log_<id>.log` (ogni 2 secondi), l'inizio e la fine con lo stato finale (`success`, `failed` o `aborted`). Il controller salva ogni elemento una sola volta e ne conferma la ricezione, e il runner elimina lo spool una volta salvata la fine. Oltre [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) byte su un flusso (50 MB per impostazione predefinita) non invia altro, e il playbook continua. Il controller invia poi le [notifiche](../forms/notifications.html) del modulo
8. **Seguire** : il browser non parla mai con il runner: la pagina del modulo rilegge il job tramite il controller ogni 2 secondi, e la pagina Job lo segue in tempo reale man mano che il controller salva ogni elemento

**Un socket caduto.** Il playbook continua. Il runner ricontatta il controller (in uscita), o un nodo del controller lo ricontatta (in entrata), e reinvia ciò di cui il controller non aveva confermato la ricezione: il controller salta ciò che ha già salvato, quindi nessuna riga va persa o viene salvata due volte. Questo vale finché il socket torna entro [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 per impostazione predefinita: il controller scrive l'heartbeat del runner solo finché il suo socket è aperto, e una volta che quell'heartbeat è più vecchio di così il worker termina i job in esecuzione del runner come abbandonati, anche se i loro playbook stanno ancora girando, e mette in pausa quelli che hanno salvato dei [checkpoint](../jobs/pausing.html#resuming-after-a-runner-restart). Tieni lo spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) su un volume, così un runner riavviato invia ancora ciò che aveva conservato. Un playbook che era in esecuzione quando il suo runner si è riavviato non può continuare: il controller termina il suo job come abbandonato quando il runner torna senza di esso.

**Interruzione.** Un'interruzione imposta il flag di interruzione del job, e il nodo del controller che detiene il socket del runner invia `cancel` entro due secondi. Il runner invia `SIGTERM` al gruppo di processi del playbook, così `ansible-playbook` e ogni fork che ha avviato si fermano insieme, e il job termina `aborted`. Un cancel che arriva prima del suo job viene conservato per un minuto, e il job parte allora già interrotto.

**Pulizia.** Appena il processo termina, qualunque sia l'esito, il runner rimuove entrambi i file delle extravars (un modulo con `keepExtravars` conserva quello visibile, mai quello nascosto), il file degli artifact in `/tmp`, il file di log del job e la cartella dei file propria del job. La fine viene salvata una sola volta: un secondo scrittore, come il controller che fa fallire un job che il runner ha già terminato, non cambia nulla.

**Un processo per job, non un container per job.** AWX e AAP avviano un nuovo pod o container da un'immagine di execution environment per ogni job. Il runner Node non avvia nulla: il suo container è già in esecuzione, e ogni job è un processo figlio al suo interno. Un job parte senza scaricare un'immagine né pianificare un pod, e AnsibleForms non ha bisogno di diritti sul tuo motore dei container o sul tuo cluster. In cambio, i playbook che girano su un runner Node ne condividono CPU, memoria, `/tmp`, cartella home e python: dai al container risorse sufficienti per `RTE_MAX_JOBS` playbook con i loro fork. Per cambiare ciò che un playbook può usare, cambia l'immagine, non il job.

---

## Impostazioni

Ciò di cui ha bisogno un runner dipende dalla sua modalità (vedi [Modalità](modes.html)). Ogni runner legge queste:

| Variabile | Significato |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Dalla 7.3.0: `outbound` (contatta il controller), `inbound` (il controller lo contatta) o `database` (deprecata, la predefinita per tutta la 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Il token tra il controller e il runner, di almeno 16 caratteri; il runner si rifiuta di partire senza |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Quanti playbook esegue insieme, `10` per impostazione predefinita (`0` non imposta alcun limite). Un job per un runner pieno attende finché un playbook non termina |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | All'arresto, quanto attende i suoi playbook in esecuzione, `25` per impostazione predefinita; quelli ancora in esecuzione terminano allora come abbandonati |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Letta dai nodi del controller e dal worker, non dal runner: quanto attende un job per un runner pieno o in arresto, `60` per impostazione predefinita |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | La cartella dei playbook e il limite dell'output: le legge il runner, quindi impostale nel suo ambiente |
| `LISTEN_HOST` | Dalla 7.3.0: l'indirizzo su cui si mettono in ascolto i suoi listener, ogni interfaccia per impostazione predefinita; `127.0.0.1` quando nulla lo contatta dall'esterno (un runner in uscita) |

Un runner in una modalità socket, `outbound` o `inbound`, legge anche queste, e nessuna `DB_*` né `ENCRYPTION_SECRET`:

| Variabile | Significato |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | L'indirizzo del controller come lo aprono le persone, come `https://forms.example.com`. In uscita: l'indirizzo che contatta. In entrata: l'indirizzo della sua unica chiamata di registrazione |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (predefinito): il certificato del controller deve essere valido. `0` accetta qualsiasi certificato, solo all'interno di una rete fidata |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | Il nome del suo runner, che i moduli indicano con `runner:`. Se non è impostata: il suo id di nodo, `rte-<hostname>-<port>`, che cambia con il container: impostala in produzione |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Facoltativa, solo la prima volta: un join token, creato tramite l'API, che approva subito il suo runner invece di attendere un admin (vedi [Join token](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | In entrata, quando chiede di unirsi: l'indirizzo che il controller contatta, come `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (predefinito): il controller invia i playbook e gli inventari con il job. `local`: gira dalle proprie cartelle montate |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Dove l'output, gli eventi e la fine di ogni job attendono che il controller li abbia salvati, `<persistent>/rte-spool` per impostazione predefinita: tienilo su un volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Con `transfer`: dove si conservano le cartelle inviate dal controller, `<persistent>/rte-files` per impostazione predefinita |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Con `transfer`: quanto spazio possono occupare quelle cartelle, `1024` per impostazione predefinita; quelle usate meno di recente se ne vanno per prime, e `0` non ne conserva nessuna |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Letta dal controller, non dal runner: la cartella più grande che invia con `transfer`, `512` per impostazione predefinita |

`CONTROLLER_URL` e `CONTROLLER_TLS_VERIFY` sono nuove nella 7.8.0: un runner di una versione precedente legge `APP_URL` e `APP_TLS_VERIFY`. I vecchi nomi sono deprecati dalla 7.8.0 e rimossi nella 8.0. Un runner ne legge ancora uno quando il suo nuovo nome non è impostato, con un avviso all'avvio, e il nuovo nome vince quando sono impostati entrambi.

Su un runner in una modalità socket, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` e `RTE_CACHE_MB` si possono anche impostare nella sua pagina del runner, nella scheda Impostazioni: un valore lì vince sulla variabile, che allora compila solo un campo lasciato vuoto (vedi [La scheda Impostazioni](../runners/runner-page.html#the-settings-tab)). Un valore fuori intervallo viene riportato al suo limite, e il runner lo segnala all'avvio.

Un runner in modalità database (deprecata) legge invece le impostazioni del database, e si registra da solo:

| Variabile | Significato |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Gli stessi valori del controller: il runner legge i suoi job dal database e vi scrive il loro output |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | L'indirizzo su cui il controller chiama il runner, come `http://rte:8000`. Il runner prende il nome del suo host (`rte`), così i moduli possono usare `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Deprecata nella 7.3.0, insieme alla modalità database: un runner in modalità socket si unisce invece con un join token. `1` (predefinito): il runner si aggiunge da solo in **Connessioni > Runner** al suo avvio, e il primo diventa il runner predefinito. `0`: aggiungilo tu lì, o nel [config seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Lo stesso valore del controller, necessario solo per registrarsi da solo (il token del runner viene salvato cifrato); lascialo fuori con `RTE_REGISTER=0` |

In modalità database, senza `RTE_URL` il runner registra il suo indirizzo IP e la sua porta con il nome `rte-<hostname>-<port>`, che cambiano quando il container viene ricreato: imposta `RTE_URL` in produzione. Il worker rimuove un runner che si è registrato da solo 10 minuti dopo il suo ultimo heartbeat.

---

## Avviarlo

Il runner esegue i playbook, quindi ha bisogno della sua cartella ssh, con la chiave privata e il `known_hosts` usati dai playbook, e di una cartella persistente per il suo spool e i file che il controller invia. Scegli la modalità:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">In uscita</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">In entrata</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Database (deprecato)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Avvia il runner su qualsiasi host che raggiunge il controller, con il suo token e il nome con cui è elencato:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Contatta il controller e chiede di unirsi: **Connessioni > Runner** mostra il runner `rte-dmz` in attesa di approvazione, e il suo log mostra l'impronta del suo token. Verifica che la sua revisione mostri la stessa impronta, poi fai clic su **Approva** (vedi [Approvare un runner](../runners/list.html#approving-a-runner)): da quel momento riceve job, accedendo con il proprio `RTE_TOKEN`. Per un avvio non presidiato, aggiungi `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, che lo approva subito. Nulla deve raggiungere questo host: non pubblicare nessuna porta. Sulla sua `PORT` sono in ascolto solo `/live`, `/ready` e `/metrics`, per le probe.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Avvia il runner dove il controller lo raggiunge. Questo gira accanto al controller ed esegue i playbook dalle sue cartelle (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Poi dai al controller il suo runner: nel [config seed](../seed/), una credenziale AnsibleForms e un runner in entrata che accede con essa:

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

Oppure aggiungi gli stessi due a mano: la credenziale in **Connessioni > Credenziali**, tipo AnsibleForms, e il runner in **Connessioni > Runner**, tipo AnsibleForms, modalità **In entrata**, con quella credenziale. Per lasciare invece che il runner chieda di unirsi, avvialo con `CONTROLLER_URL` e `RTE_URL`, e approvalo in **Connessioni > Runner** (vedi [In entrata](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Deprecata dalla 7.3.0 e rimossa nella 8.0.0. Il runner esegue i playbook dal proprio disco, quindi monta su di esso anche il volume persistente del controller (playbook, repository, caricamenti) e la sua cartella ssh. Un esempio Docker, con il controller raggiungibile come `ansibleforms` sulla stessa rete:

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

Tieni un runner in entrata fuori dalla rete pubblica: il suo socket risponde a chiunque abbia il token. `docker stop` attende solo 10 secondi prima di uccidere un container, quindi dai al runner un timeout di arresto più lungo (`--stop-timeout`, o `stop_grace_period` in compose) o abbassa `RTE_DRAIN_SECONDS`. Kubernetes attende 30 secondi per impostazione predefinita.

L'[installer](../installation/installer.html) configura un runner su un server proprio, il [Runner](runner/) con Docker o Podman, o un runner Node [senza container](../installation/native.html), e stampa l'impronta con cui approvarlo. Per configurare a mano un runner in un altro datacenter, segui [Un altro datacenter](another-datacenter.html).

---

## Modalità database (deprecata)

Il runner Node dalla 7.0 alla 7.2, senza `RTE_MODE`, gira per tutta la 7.x e viene rimosso nella 8.0.0. Differisce dai passaggi qui sopra in quattro modi:

* **Contiene il database** : le sue impostazioni `DB_*`, e `ENCRYPTION_SECRET` quando si registra da solo ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **La consegna è una chiamata HTTP** : il controller chiama `POST <address>/rte/v1/jobs` con il token e i segreti sigillati, e il runner prende in carico il job scrivendo il suo nome su di esso nel database (passaggi 3 e 4)
* **Scrive l'output da solo** : nel database, a gruppi, senza spool (passaggio 7). Un'interruzione lo raggiunge tramite il flag di interruzione del job, che legge ogni 2 secondi, e una chiamata `/cancel`
* **Legge i file dal volume del controller** : ha bisogno dello stesso disco del controller, come con `RTE_FILES=local`

La sua pagina non ha nessuno dei campi della [scheda Impostazioni](../runners/runner-page.html#the-settings-tab): legge le proprie variabili. Per passarlo a una modalità socket, vedi [Modalità](modes.html#database-deprecated).
