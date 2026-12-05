---
layout: default
title: Runner AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# Il runner AnsibleForms
{: .no_toc }

Il runner proprio di AnsibleForms, in Go: ogni job in un container proprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cos'è il runner proprio di AnsibleForms, dove gira, e cosa può toccare.

| Pagina | Cosa tratta |
|---|---|
| [Modalità](../modes.html) | In uscita, in entrata o database: chi apre la connessione, lo spool, i file del job |
| [Impostazioni](settings.html) | Ogni variabile d'ambiente che legge, e il suo valore predefinito |
| [Docker e Podman](docker.html) | Eseguirlo su un host di container, dalla sua immagine o come binario statico |
| [Kubernetes](kubernetes.html) | Eseguirlo in un cluster, ogni job in un pod proprio, e il Role di cui ha bisogno |
| [Più runner](../several.html) | Capacità, più runner, e cosa succede quando uno si ferma o muore |
| [Un altro datacenter](../another-datacenter.html) | Un runbook: aggiungere un runner in un secondo datacenter, da un host vuoto al suo primo job |
| [Il runner Node](../run.html) | Il primo runner, scritto in Node.js: deprecato, e rimosso nella 8.0 |

---

## Cos'è

AnsibleForms non esegue nessun playbook nel container del controller: il job di un modulo `ansible` o di un workflow va a un [runner](../../runners.html) di tipo AnsibleForms. Quel runner è il Runner, un prodotto a sé, [ansibleforms/runner](https://github.com/ansibleforms/runner), scritto in Go. Si unisce al controller ed esegue i playbook e i workflow che il controller gli affida, ognuno in un container nuovo e proprio, su Docker, Podman o Kubernetes, rimosso alla fine del job. Il container esegue l'immagine di un [ambiente di esecuzione](../../runtime-environments.html).

Parla con il controller tramite un unico WebSocket e non contiene credenziali del database ([`RTE_MODE`](settings.html#the-controller) `outbound` o `inbound`, vedi [Modalità](../modes.html)). La modalità database deprecata resta sul [runner Node](../run.html) fino alla 8.0: un runner ancora in modalità database passa prima a una modalità socket, come mostra [Database (deprecata)](../modes.html#database-deprecated).

---

## Chi lo avvia

Il runner è un container o un servizio di lunga durata che esegui tu, accanto al controller o in un'altra rete.

| Come esegui AnsibleForms | Chi avvia il runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | Il servizio `rte` di `docker-compose.yml`, accanto ad `app` e `mysqldb`. Il suo config seed lo dichiara come runner predefinito `rte`, in entrata, su `http://rte:8000` |
| [Chart Helm](../../installation/kubernetes.html) | Kubernetes, nel pod del controller (`containers.rte`). Il controller lo contatta su `127.0.0.1`, in entrata, e il seed del chart lo dichiara come runner predefinito (vedi [Kubernetes](kubernetes.html#with-helm)) |
| [L'installer](../../installation/installer.html) | Docker Compose o il chart Helm come sopra, o un runner proprio su un server, che chiede di unirsi e attende l'approvazione di un admin |
| `docker run` o `podman run` | Tu, come mostra [Docker e Podman](docker.html), su qualsiasi host che raggiunge il controller, o che il controller raggiunge |

Il motore dei container è tuo: Docker o Podman sull'host, o il tuo cluster Kubernetes, installato e mantenuto aggiornato da te. Il controller non parla mai con esso: solo il runner lo fa, tramite il socket del motore o l'API di Kubernetes, per avviare i container dei suoi job.

---

## Come funziona

Il controller affida ogni job a uno dei suoi runner, con i file del playbook e le credenziali del job sigillati per esso.

1. **Il container del job** : il runner avvia un container dell'immagine del job (vedi [Un'immagine per job](#an-image-per-job)), e scrive il job sul suo stdin: i suoi file, le extra vars e i segreti
2. **L'esecuzione** : in quel container il binario stesso del runner esegue il playbook con l'ansible-core dell'immagine, con il suo inventario, le credenziali, il limit e le extra vars
3. **L'output** : l'output, gli eventi e la fine del job tornano come righe numerate, che il runner legge come log del container e invia al controller, con i segreti mascherati
4. **La fine** : il container viene rimosso alla fine del job. Un'interruzione ferma il container

Nulla è condiviso in rete o su disco tra il runner e i suoi job. Un runner riavviato ritrova i container dei suoi job e riprende a leggere da dove si era fermato, e ciò che il controller non aveva ancora salvato viene inviato di nuovo dopo una riconnessione.

---

## Pausa e ripresa

Dal Runner 7.10.0 un job di playbook può essere messo in pausa e ripreso su Docker, Podman e Kubernetes, come sul runner Node. Una pausa lascia che il playbook finisca il task in corso e lo trattiene prima del successivo, con il processo vivo, finché una ripresa lo lascia proseguire. Il runner conserva le pause attraverso un riavvio, e un playbook il cui container è andato perso in un riavvio riprende dal suo primo task non finito.

Una pausa non raggiunge ogni job:

- Su Kubernetes, un job avviato prima dell'aggiornamento del runner alla 7.10.0 non può essere messo in pausa
- Una pausa che non può raggiungere un job viene registrata nel log del runner, e il job prosegue

Chi può mettere in pausa un job, e cosa fa una pausa a un workflow, è descritto in [Mettere in pausa i job](../../jobs/pausing.html).

---

## Modalità e motori

Due impostazioni danno forma a un runner: come incontra il controller, e cosa esegue i container dei suoi job.

| `RTE_MODE` | Come si unisce |
|---|---|
| `outbound` (predefinito) | Chiama il controller e tiene aperto un socket: nessuna porta da aprire dal lato del runner |
| `inbound` | Il controller lo chiama: per un runner che il controller può raggiungere, ma non viceversa |

| `RTE_ENGINE` | Di cosa ha bisogno il runner |
|---|---|
| `docker` | Il socket di Docker montato (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` quando si trova altrove) |
| `podman` | Il socket di Podman montato (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` quando si trova altrove) |
| `kubernetes` | Un pod il cui service account ha il [Role](kubernetes.html#the-role) di cui ha bisogno |

Senza `RTE_ENGINE` sceglie `kubernetes` quando gira in un pod, altrimenti `docker`.

Un runner chiede di unirsi e attende l'approvazione di un admin, oppure un [join token](../../runners/list.html#join-tokens) lo approva subito (vedi [Chiedere di unirsi](../../runners/list.html#asking-to-join)).

---

## Un'immagine per job

Un job gira nell'immagine di un ambiente di esecuzione, `RTE_IMAGE` salvo che il suo modulo o la pagina del runner ne nomini un'altra. L'immagine porta python, ansible-core e le collection; il runner in sé è un piccolo binario, senza Node.js né Python. [Un'immagine per job](../job-image.html) descrive come viene scelta l'immagine, come `RTE_IMAGES_ALLOWED` limita le immagini che un runner accetta, e come viene scaricata un'immagine privata.

---

## Il confine di sicurezza

Il runner esegue codice scritto dagli autori dei moduli, quindi è costruito per contenere il meno possibile:

* **Solo il suo token** : il runner non contiene credenziali del database né `ENCRYPTION_SECRET`. Non accetta chiamate se non il socket del controller, con il suo token, e non ha utenti, accesso né pagine web. Tramite il socket può solo eseguire i job che il controller gli invia, riferire su di essi e chiederne i file: non può creare un job, leggere un altro job o distribuire credenziali
* **Segreti sigillati** : il runner non legge mai la tabella delle credenziali né un archivio di segreti. Riceve i segreti dei job che esegue, sigillati solo per il suo token e quell'id di job, così un pacchetto destinato a un altro runner o a un altro job non si apre, e un byte modificato viene rifiutato
* **Una connessione verificata** : in uscita, il runner verifica il certificato del controller. In entrata su HTTPS, il controller fissa il certificato proprio del runner quando si unisce, e lo contatta solo quando presenta quello (vedi [Modalità](../modes.html#inbound)). Un runner in entrata su HTTP semplice va su una rete privata, come quella del progetto Docker Compose
* **Nessun template dagli utenti** : {% raw %}un valore di un modulo che contiene `{{`, `{%` o `{#` arriva al playbook come stringa unsafe{% endraw %} che ansible non elabora mai come template, a meno che il modulo non imposti `allowJinjaInExtravars`, e nessuna shell esegue mai la riga di comando
* **Non root** : il runner e i suoi job girano come uid 1000, quindi un playbook può fare ciò che può quell'utente nel suo container, e niente di più

Tratta il suo container, il socket del motore che detiene, le sue immagini e il suo ambiente con la stessa cura di quelli del controller.

---

## Accanto al runner Node

Per il controller entrambi sono runner di tipo AnsibleForms, e un controller può averne alcuni di ciascuno.

| | Runner Node | Runner |
|---|---|---|
| Scritto in | Node.js, il controller con `AF_ROLE=rte` | Go, un unico binario statico |
| Modalità | `outbound`, `inbound` e `database` (deprecata) | `outbound` e `inbound` |
| Dove gira un playbook | Nel container stesso del runner, come processo figlio | In un container nuovo per job, dell'immagine del job |
| Di cosa ha bisogno | python e ansible nella propria immagine | Un socket Docker o Podman, o un Role su Kubernetes |
| Pausa e ripresa | Sì | Sì, dalla 7.10.0, su Docker, Podman e Kubernetes |
| Immagine | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

Il runner Node è deprecato, e rimosso nella 8.0 insieme alla modalità database: fino ad allora lo descrive [Il runner Node](../run.html).

---

## Release

La versione del runner segue quella di AnsibleForms: ogni release dell'app ha un runner della stessa versione, dalla 7.8.0 in poi. Ogni release pubblica l'immagine `ghcr.io/ansibleforms/ansibleforms-rte-runner` per amd64 e arm64, e binari Linux statici per amd64 e arm64 con i loro `SHA256SUMS`, nelle [release](https://github.com/ansibleforms/runner/releases) di ansibleforms/runner. Le sue modifiche sono nel suo [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un runner funziona con qualsiasi controller dello stesso contratto socket, qualunque sia la sua release.
