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

# L'RTE Runner in Go
{: .no_toc }

Un Runner in Go che esegue ogni job in un container proprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cos'è l'RTE Runner, in cosa differisce dall'RTE Node, e dove eseguirlo.

| Pagina | Cosa tratta |
|---|---|
| [Docker e Podman](docker.html) | Eseguirlo su un host di container, dalla sua immagine o come binario statico |
| [Kubernetes](kubernetes.html) | Eseguirlo in un cluster, ogni job in un pod proprio, e il Role di cui ha bisogno |
| [Impostazioni](settings.html) | Ogni variabile d'ambiente che legge, e il suo valore predefinito |

---

## Cos'è

L'RTE Runner è un prodotto a sé, [ansibleforms/runner](https://github.com/ansibleforms/runner): l'RTE portato in Go.

Si unisce al controller come fa un RTE ed esegue i playbook e i workflow che il controller gli affida. A differenza dell'RTE Node, non
esegue nessun playbook nel proprio container: ogni job gira in un container nuovo e proprio, su Docker, Podman o Kubernetes, rimosso
alla fine del job.

Parla solo le modalità socket: `outbound` e `inbound` (vedi [Modalità](../modes.html)). La modalità database deprecata resta sull'RTE
Node fino alla 8.0. Un RTE ancora in modalità database passa prima a una modalità socket, come mostra [Database (deprecata)](../modes.html#database-deprecated).

---

## Come funziona

Il controller affida ogni job a uno dei suoi Runner, con i file del playbook e le credenziali del job sigillati per esso.

1. **Il container del job** : il Runner avvia per il job un container di [`RTE_IMAGE`](settings.html), e scrive il job sul suo
   stdin: i suoi file, le extra vars e i segreti
2. **L'esecuzione** : in quel container il binario stesso del Runner esegue il playbook con l'ansible-core dell'immagine, con il suo
   inventario, le credenziali, il limit e le extra vars
3. **L'output** : l'output, gli eventi e la fine del job tornano come righe numerate, che il Runner legge come log del container e
   invia al controller, con i segreti mascherati
4. **La fine** : il container viene rimosso alla fine del job. Un'interruzione ferma il container

Nulla è condiviso in rete o su disco tra il Runner e i suoi job. Un Runner riavviato ritrova i container dei suoi job e riprende a leggere
da dove si era fermato, e ciò che il controller non aveva ancora salvato viene inviato di nuovo dopo una riconnessione.

---

## Pausa e ripresa

Dal Runner 7.10.0 un job di playbook può essere messo in pausa e ripreso su Docker, Podman e Kubernetes, come sull'RTE Node.

Una pausa lascia che il playbook finisca il task in corso e lo trattiene prima del successivo, con il processo vivo, finché una ripresa
lo lascia proseguire. Il Runner conserva le pause attraverso un riavvio, e un playbook il cui container è andato perso in un riavvio
riprende dal suo primo task non finito.

Una pausa non raggiunge ogni job:

- Su Kubernetes, un job avviato prima dell'aggiornamento del Runner alla 7.10.0 non può essere messo in pausa
- Una pausa che non può raggiungere un job viene registrata nel log del Runner, e il job prosegue

---

## Modalità e motori

Due impostazioni danno forma a un Runner: come incontra il controller, e cosa esegue i container dei suoi job.

| `RTE_MODE` | Come si unisce |
|---|---|
| `outbound` (predefinito) | Chiama il controller e tiene aperto un socket: nessuna porta da aprire dal lato del Runner |
| `inbound` | Il controller lo chiama: per un Runner che il controller può raggiungere, ma non viceversa |

| `RTE_ENGINE` | Di cosa ha bisogno il Runner |
|---|---|
| `docker` | Il socket di Docker montato (`RTE_ENGINE_SOCKET` o `DOCKER_HOST` quando si trova altrove) |
| `podman` | Il socket di Podman montato (`RTE_ENGINE_SOCKET` o `CONTAINER_HOST` quando si trova altrove) |
| `kubernetes` | Un pod il cui service account ha il [Role](kubernetes.html#the-role) di cui ha bisogno |

Senza `RTE_ENGINE` sceglie `kubernetes` quando gira in un pod, altrimenti `docker`.

Un Runner si unisce come fa un RTE: chiede di unirsi e attende l'approvazione di un admin, oppure un [join token](../../runners/registration.html#join-tokens)
lo approva subito (vedi [Registrazione](../../runners/registration.html)).

---

## L'immagine dei job

Un job gira nell'immagine che nomina `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` per impostazione predefinita, salvo che il suo modulo ne nomini un'altra.

L'immagine porta python e ansible-core, e le collection e le librerie che usano i playbook. Il Runner in sé non porta né l'uno né l'altro:
è un piccolo binario, senza Node.js né Python. Funziona anche un'altra delle [immagini RTE](../images.html), o una tua con python e
ansible-core: costruiscila come mostra [Costruire il tuo RTE](../images.html#build-your-own-rte).

---

## Un'immagine per job

Dalla 7.9.0 un job può girare in un'altra immagine, che il controller invia con il job e che il Runner scarica prima di avviarlo.

L'immagine è quella che il suo modulo nomina con `executionEnvironment`, altrimenti l'**Immagine predefinita** del runner nella
[sua pagina](../../runners/runner-page.html#an-rtes-settings), altrimenti `RTE_IMAGE`. Il controller offre solo le sue immagini consentite:
un modulo nomina `rte-full`, `rte-core` o un ambiente di esecuzione del Designer con una build riuscita (vedi
[Il suo ambiente di esecuzione](../../forms/ansible.html#its-runtime-environment)).

Due impostazioni del Runner scelgono e limitano le immagini in cui girano i suoi job:

| Variabile | Cosa fa |
|---|---|
| `RTE_IMAGE` | L'immagine di un job che non ne nomina nessuna (l'**Immagine predefinita** della pagina del runner ha la precedenza) |
| `RTE_IMAGES_ALLOWED` | Pattern delle immagini che un job può nominare, separati da virgole, `*` per qualsiasi testo (`ghcr.io/myteam/*`); vuoto: qualsiasi |

Il Runner si fida del controller per i playbook che esegue, quindi per impostazione predefinita accetta qualsiasi immagine il controller
invii. `RTE_IMAGES_ALLOWED` aggiunge un controllo dal lato del Runner, per un controller condiviso o meno fidato: un pattern corrisponde
all'intera immagine, barre comprese, e il Runner rifiuta un job la cui immagine non corrisponde a nessun pattern, nominando l'immagine.

Un'immagine privata viene scaricata con il login del suo [registro](../../registries.html), inviato sigillato con il job, usato per
quel solo download e mai dato al job. Su Kubernetes i pod dei job scaricano invece con i secret che nomina `RTE_IMAGE_PULL_SECRETS`.

---

## Accanto all'RTE Node

Per il controller entrambi sono runner di tipo RTE, e un controller può averne alcuni di ciascuno.

| | RTE Node | RTE Runner |
|---|---|---|
| Scritto in | Node.js, il server di AnsibleForms con `AF_ROLE=rte` | Go, un unico binario statico |
| Modalità | `outbound`, `inbound` e `database` (deprecata) | `outbound` e `inbound` |
| Dove gira un playbook | Nel container stesso dell'RTE, come processo figlio | In un container nuovo per job, di `RTE_IMAGE` |
| Di cosa ha bisogno | python e ansible nella propria immagine | Un socket Docker o Podman, o un Role su Kubernetes |
| Pausa e ripresa | Sì | Sì, dalla 7.10.0, su Docker, Podman e Kubernetes |
| Immagine | `ansibleforms-rte-base`, `-core` o `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Release

La versione del Runner segue quella di AnsibleForms: ogni release dell'app ha un Runner della stessa versione, dalla 7.8.0 in poi.

Ogni release pubblica l'immagine `ghcr.io/ansibleforms/ansibleforms-rte-runner` per amd64 e arm64, e binari Linux statici per
amd64 e arm64 con i loro `SHA256SUMS`, nelle [release](https://github.com/ansibleforms/runner/releases) di ansibleforms/runner.
Le sue modifiche sono nel suo [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un Runner funziona con qualsiasi controller dello stesso contratto socket, qualunque sia la sua release.
