---
layout: default
title: Impostazioni
parent: Runner AnsibleForms
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# Le impostazioni del runner
{: .no_toc }

Ogni variabile d'ambiente che il Runner legge, e il suo valore predefinito
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Il controller

Queste dicono come il Runner incontra il controller; solo `RTE_TOKEN` è sempre obbligatoria.

| Variabile | Cosa imposta |
|---|---|
| `RTE_MODE` | `outbound` (predefinito): chiama il controller. `inbound`: il controller lo chiama |
| `CONTROLLER_URL` | L'indirizzo del controller come lo aprono le persone: quello che chiama (outbound), o presso cui si registra (inbound) |
| `CONTROLLER_TLS_VERIFY` | `1` (predefinito) verifica il certificato del controller. `0` ne accetta uno autofirmato, solo in una rete fidata |
| `RTE_TOKEN` | Il suo token, almeno 16 caratteri: il controller lo conserva per lui una volta che si è unito |
| `RTE_JOIN_TOKEN` | Un [join token](../../runners/list.html#join-tokens) (`afj_...`) che lo approva subito, la prima volta; altrimenti lo approva un admin |
| `RTE_NAME` | Il suo nome tra i runner del controller (predefinito `rte-<hostname>-<port>`) |
| `RTE_URL` | Inbound: il suo indirizzo, quello che il controller chiama |

Un Runner outbound ha bisogno di `CONTROLLER_URL`. Uno inbound con `CONTROLLER_URL` chiede di unirsi e ha bisogno anche di `RTE_URL`; senza `CONTROLLER_URL` attende che il controller lo chiami.

---

## I job

Queste dicono dove e come girano i suoi job.

| Variabile | Cosa imposta |
|---|---|
| `RTE_MAX_JOBS` | Quanti job esegue contemporaneamente, `10` per impostazione predefinita (`0`: nessun limite) |
| `RTE_FILES` | `transfer` (predefinito): il controller invia i file di ogni job. `local`: sono montati sul Runner |
| `RTE_CACHE_MB` | Il massimo che occupa su disco la sua cache dei file dei job, in MB, `1024` per impostazione predefinita (`0`: nessuna cache) |
| `RTE_DRAIN_SECONDS` | `25` per impostazione predefinita. Accettata perché la pagina del runner la imposta, e non usata: il container di un job prosegue attraverso un riavvio |
| `RTE_IMAGE` | L'immagine che esegue il container di ogni job, con python e ansible-core (predefinita `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` o `kubernetes`: cosa esegue i container dei job (predefinito `kubernetes` in un pod, altrimenti `docker`) |
| `RTE_ENGINE_SOCKET` | Il socket del motore (predefinito `DOCKER_HOST` o `CONTAINER_HOST`, altrimenti `/var/run/docker.sock` o `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Le immagini che un job può nominare, pattern separati da virgole, `*` per qualsiasi testo (vuoto: qualsiasi invii il controller; vedi [Un'immagine per job](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Cartelle o file che riceve il container di ogni job, `source:container[:ro\|rw]` separati da virgole, in sola lettura salvo `rw`. La sorgente è il percorso del Runner stesso: vedi [Cartelle dell'host nei job](docker.html#host-folders-in-the-jobs), e su Kubernetes [I volumi del Runner nei job](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Impostata sul Runner, raggiunge anche ogni job: per le librerie python montate con `RTE_JOB_MOUNTS` |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` e `RTE_DRAIN_SECONDS` si possono impostare anche nella pagina del runner, nella scheda Impostazioni, come per il runner Node: un valore lì ha la precedenza sulla variabile (vedi [La scheda Impostazioni](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Queste si leggono solo con il motore `kubernetes`.

| Variabile | Cosa imposta |
|---|---|
| `RTE_NAMESPACE` | Il namespace dei pod dei job (predefinito: quello del Runner) |
| `RTE_RUNNER_IMAGE` | L'immagine del Runner stesso, il cui binario viene copiato nel pod di ogni job (predefinita: l'immagine della sua versione) |
| `RTE_IMAGE_PULL_SECRETS` | Gli image pull secret dei pod dei job, separati da virgole |
| `POD_NAME` | Il pod del Runner stesso, di cui `RTE_JOB_MOUNTS` legge i volumi, impostato dalla downward API (predefinito: il suo host name) |
| `RTE_JOB_NODE_SELECTOR` | Il `nodeSelector` dei pod dei job, un oggetto JSON di stringhe (vedi [Posizionare i pod dei job](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | Le `tolerations` dei pod dei job, un array JSON di oggetti |
| `RTE_JOB_AFFINITY` | L'`affinity` dei pod dei job, un oggetto JSON; un claim ReadWriteOnce di `RTE_JOB_MOUNTS` li vincola comunque al nodo del Runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | La priority class dei pod dei job |
| `RTE_JOB_RESOURCES` | Le `resources` del container di un job e del suo init container `agent`, un oggetto JSON di `requests` e `limits` (predefinito: nessuna, quindi si applicano i valori predefiniti di un LimitRange) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Per quanto tempo l'attach del pod di un job viene ritentato mentre l'API risponde 5xx, come su un nodo appena aggiunto (vedi [Un job su un nodo appena aggiunto](kubernetes.html#a-job-on-a-node-just-added)), secondi interi da 0 a 3600, 0 per non ritentare (predefinito: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | L'attesa più lunga tra due tentativi di quell'attach, secondi interi da 1 a 60 (predefinito: 2) |

---

## Il Runner stesso

Queste impostano le sue cartelle, la sua porta e il suo log.

| Variabile | Cosa imposta |
|---|---|
| `RTE_SPOOL_PATH` | Dove attendono le righe di ogni job finché il controller non le ha salvate (predefinito `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Dove si conservano i file che il controller ha inviato (predefinito `/app/dist/persistent/rte-files`) |
| `PORT` | I suoi `/live` e `/ready`, e il socket del controller in modalità inbound (predefinito `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinito), `warning` o `error` |

Il [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) del Runner elenca queste impostazioni con un valore di esempio.
