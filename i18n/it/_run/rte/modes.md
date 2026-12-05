---
layout: default
title: Modalità
parent: Runner AnsibleForms
nav_order: 1
translated_from: 12955b73e5cb5b84186bf7e0f8723c44d19fb898
---

# Come un runner comunica con il controller
{: .no_toc }

In uscita, in entrata o database: chi contatta chi, e cosa vi passa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dalla 7.3.0 un runner comunica con il controller tramite un unico WebSocket e non contiene credenziali del database. Scegli la modalità adatta alla rete tra di loro: chi può aprire una connessione verso chi, e attraverso quali proxy e firewall passa.

---

## Le tre modalità

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) sul runner dice come raggiunge il controller; la sua voce in **Connessioni > Runner** ha la stessa **Modalità**:

| Modalità | Chi apre la connessione | Cosa contiene il runner | Per |
|---|---|---|---|
| `outbound` | Il runner contatta il controller in [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) e tiene aperto un WebSocket | Il suo `RTE_TOKEN`, nessuna credenziale del database | Una DMZ, un NAT, o una zona che non ammette connessioni in entrata: nulla raggiunge il runner dall'esterno |
| `inbound` | Il controller contatta il runner all'indirizzo della sua credenziale e tiene aperto un WebSocket | Il suo `RTE_TOKEN`, nessuna credenziale del database | Una rete in cui il lato centrale apre ogni connessione, un progetto compose, un pod |
| `database` (deprecata) | Il controller chiama l'API del runner via HTTP, e il runner legge e scrive da solo nel database del controller | Le credenziali del database (`DB_*`) ed `ENCRYPTION_SECRET` | Il comportamento dalla 7.0 alla 7.2, rimosso nella 8.0.0 |

Un runner senza `RTE_MODE` gira in modalità database per tutta la 7.x, e registra un avviso `[DEPRECATED] This runner runs in database mode` al suo avvio. Un runner aggiunto prima della 7.3.0 ha la modalità **Database (deprecato)**; impostala sulla modalità in cui gira il runner quando lo migri.

---

## In uscita

Il runner apre la connessione, quindi funziona da una rete che non accetta alcuna connessione in entrata:

* **Il socket** : il runner contatta `CONTROLLER_URL` con aggiunto `/api/v2/rte/socket`, su `wss://` (`ws://` per un indirizzo `http://`), con il suo `RTE_TOKEN` e il nome del suo runner, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Ricontatta quando il socket cade
* **La prima volta** : chiede di unirsi, e il suo runner attende l'approvazione di un admin in **Connessioni > Runner**, connesso ma senza job (vedi [Chiedere di unirsi](../runners/list.html#asking-to-join)). Un join token, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), lo approva subito. Da quel momento accede con il proprio token
* **La rete** : solo dalla zona del runner verso il controller, sulla porta del controller, attraverso un proxy quando `HTTPS_PROXY` lo indica. Un reverse proxy davanti al controller deve far passare il WebSocket su quel percorso (vedi [WebSocket dei runner](../production/reverse-proxy.html#runner-websockets))
* **Il certificato** : il certificato del controller viene verificato. Indica una CA privata con `NODE_EXTRA_CA_CERTS`, o, solo all'interno di una rete fidata, disattiva la verifica con [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **Il runner** : non ha bisogno di un indirizzo, quindi la sua credenziale AnsibleForms contiene solo il token
* **Pronto** : `/ready` risponde `503` finché il socket verso il controller non è aperto

Con più nodi del controller dietro un load balancer, il nodo che il runner raggiunge detiene il suo socket. Qualsiasi nodo può avviare un job: il nodo che detiene il socket lo invia al runner, entro due secondi quando il job è stato avviato su un altro nodo.

---

## In entrata

Il runner è in ascolto sulla sua `PORT`, e il controller lo contatta all'indirizzo della sua credenziale, con aggiunto `/rte/v1/socket` e il token del runner. Con più nodi del controller, uno alla volta detiene il socket di ogni runner in entrata; quando quel nodo si ferma, un altro subentra e lo ricontatta. Il controller ha bisogno della voce del runner in **Connessioni > Runner** prima di poterlo contattare: tipo AnsibleForms, modalità **In entrata**, e una credenziale AnsibleForms con l'indirizzo del runner e il suo `RTE_TOKEN`. Ci arriva in uno di due modi:

| Come | Cosa impostare |
|---|---|
| Il runner chiede di unirsi | `CONTROLLER_URL` e [`RTE_URL`](../customization/server.html#env_RTE_URL) (l'indirizzo che il controller contatta). Il runner fa una sola chiamata, `POST /api/v2/rte/register`, e attende l'approvazione di un admin: il controller lo contatta una volta approvato (vedi [Chiedere di unirsi](../runners/list.html#asking-to-join)). Con `RTE_JOIN_TOKEN` viene approvato subito. Un runner in entrata con `CONTROLLER_URL` ma senza `RTE_URL` si rifiuta di partire |
| Aggiungi tu il runner | Nessun `CONTROLLER_URL`: aggiungi il runner in **Connessioni > Runner**, o nel [config seed](../seed/), come in [Il runner Node](run.html#start-it) |

Il progetto Docker Compose, il chart Helm e il controller dell'installer eseguono il proprio runner in questo modo, in entrata, dichiarato dal seed.

**Su HTTPS.** Con [`HTTPS=1`](../customization/server.html#env_HTTPS) il runner serve il suo socket su TLS, con la chiave e il certificato di [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) e [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (`key.pem` e `cert.pem` nella sua cartella `certificates` per impostazione predefinita). Un runner con un `RTE_URL` `https://` invia quel certificato quando chiede di unirsi, e il controller lo fissa: contatta il runner solo quando presenta lo stesso certificato, quindi uno autofirmato funziona senza una CA. Il runner registra l'impronta del certificato al suo avvio (le prime 8 cifre esadecimali dello SHA-256 dei suoi byte DER, come `abcd-ef12`), e la finestra di approvazione mostra quella ricevuta dal controller: verifica che coincidano prima di approvarlo. L'[installer](../installation/installer.html#a-runner) configura i suoi Runner in entrata in questo modo, con un certificato del loro indirizzo.

---

## Database (deprecata)

Il runner dalla 7.0 alla 7.2: il controller chiama la sua API via HTTP, e il runner prende in carico il job nel database, vi scrive l'output e mantiene aggiornata la propria riga di runner, con [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Modalità database](run.html#database-mode-deprecated) spiega in cosa differiscono i suoi passaggi. Funziona ancora nella 7.x, con un avviso a ogni avvio, e verrà rimossa nella 8.0.0. Per passare un runner del genere a una modalità socket, mantieni la sua voce in **Connessioni > Runner** e il suo token:

1. Un runner del [config seed](../seed/): imposta prima `rte_mode: outbound` o `rte_mode: inbound` per esso nel seed (in entrata: con l'indirizzo che il controller contatta nell'`url` della sua credenziale). Il runner non può cambiare da solo una voce del seed
2. Sul runner, imposta `RTE_MODE=outbound` con `CONTROLLER_URL`, o `RTE_MODE=inbound` (con `CONTROLLER_URL` e `RTE_URL` per fare la sua unica chiamata di registrazione), e imposta [`RTE_NAME`](../customization/server.html#env_RTE_NAME) con il nome che ha il suo runner in **Connessioni > Runner**. Mantieni il suo `RTE_TOKEN`
3. Rimuovi `DB_*` ed `ENCRYPTION_SECRET` dal suo ambiente, e `RTE_REGISTER`, che legge solo la modalità database, poi riavvialo

Quando il runner aggiornato accede con il nome e il token della sua voce, il controller sposta subito quella voce nella modalità del runner, senza approvazione, e registra *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. La voce non è più una riga registrata dal runner, quindi il worker non la rimuove mai quando il vecchio container smette di rispondere. Un runner del config seed ancora in modalità database viene invece rifiutato, con *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. Non usare un join token per questo: un join token viene rifiutato per un runner già approvato. Un runner in entrata senza `CONTROLLER_URL` non fa alcuna chiamata: imposta invece la sua **Modalità** su **In entrata** in **Connessioni > Runner**, e il controller lo contatta. L'[installer](../installation/installer.html#a-72-runner) aggiorna un Runner della 7.2 in questo modo.

---

## Cosa passa sul socket

In entrambe le modalità socket, il controller invia al runner ogni job con tutto ciò che il runner leggeva prima nel database, e salva ciò che torna indietro, l'output, gli eventi, il log del job e la fine, esattamente una volta. Il controller invia anche le notifiche di fine. **Lo spool.** Ogni gruppo di output, gruppo di eventi, log, inizio e fine viene numerato e scritto nel file di spool del job ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) prima di essere inviato, e conservato finché il controller non dice di averlo salvato. Dopo una riconnessione, allo stesso nodo del controller o a un altro, il runner reinvia ciò che non è stato confermato, e il controller salta ciò che ha già salvato: nulla va perso, e nulla viene salvato due volte. Tieni lo spool su un volume, così un runner che si riavvia invia ancora ciò che non aveva consegnato. Un playbook che era in esecuzione quando il runner si è riavviato non può continuare: il suo job termina come abbandonato.

**Capacità.** Il runner esegue fino a [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbook insieme, o il valore impostato nella sua [pagina del runner](../runners/runner-page.html#the-settings-tab), e dice al controller ogni 20 secondi quanti ne girano. Un job per un runner pieno attende, come descritto in [Più runner](several.html#several-jobs-on-one-runner).

**I file del job.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES), o l'impostazione **File dei job** della sua pagina del runner, dice da dove il runner prende i playbook e gli inventari:

| `RTE_FILES` | Da dove arrivano i file |
|---|---|
| `transfer` (predefinito) | Il controller invia la cartella dei playbook e gli inventari con il job, ognuno impacchettato e identificato da un hash del suo contenuto. Il runner li conserva impacchettati sotto [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), gli ultimi usati fino a [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (1024 MB per impostazione predefinita), e chiede solo un hash che non ha: una cartella invariata non viene mai inviata due volte. Il runner non ha bisogno di un disco condiviso né dell'accesso ai repository |
| `local` | Il runner gira dalle proprie cartelle, come un runner in modalità database: monta su di esso i playbook ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) e i repository ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) |

Con `transfer`, ogni job estrae i suoi file in una cartella privata propria, rimossa quando il job termina: nessun job vede ciò che un altro ha scritto, e nessun file di inventario o di extravars resta estratto sul disco del runner. I runner possono condividere un `RTE_CACHE_PATH`; ognuno tiene i suoi job in una cartella propria, e la cartella di un runner che si è fermato (ucciso durante un job, o ricreato con un altro hostname) viene rimossa dagli altri dopo 10 minuti. Una cartella più grande di [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 per impostazione predefinita, letta dal controller, applicata senza riavvio) non viene inviata: il job fallisce e dice di montare invece la cartella sul runner. La cartella ssh non viene mai inviata: il runner tiene la propria chiave privata e il `known_hosts` in `/home/node/.ssh`.

**Host e task.** Dalla 7.3.0, un runner in qualsiasi modalità registra gli eventi strutturati di un playbook accanto al suo output testuale: ogni play, task e risultato per host, e il riepilogo, scritti dal suo plugin di callback `af_events`. La pagina del job li mostra in **Host e task** (vedi [Seguire un job](../jobs/following.html#hosts-and-tasks)).

---

## Rete

Cosa aprire tra il controller, il runner e gli host gestiti, per modalità:

| Modalità | Da | A | Porta |
|---|---|---|---|
| In uscita | Il runner | Il controller, in `CONTROLLER_URL` | La porta del controller (`443` dietro la maggior parte dei proxy) |
| In entrata | I nodi del controller | Il runner, all'indirizzo della sua credenziale | La `PORT` del runner (`8000`) |
| Database (deprecata) | Il runner, e i nodi del controller e il worker | Il database, e il runner | `3306`, e la `PORT` del runner |
| Ogni modalità | Il runner | Gli host gestiti | ssh (`22`), WinRM, le loro API |

In una modalità socket il runner non si connette mai al database. La sua API risponde solo al socket e alle probe: `/live`, `/ready`, `/metrics`.
