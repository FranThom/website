---
layout: default
title: Un altro datacenter
parent: Runner AnsibleForms
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Un runner in un altro datacenter
{: .no_toc }

Un runbook: da un host vuoto in un secondo datacenter al suo primo job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Per gli amministratori: quando gli host gestiti di un secondo datacenter vanno raggiunti da un runner in quel datacenter, non dal primo.

{: .note }
> **La strada facile.** L'[installer](../installation/installer.html#a-runner) esegue ogni passaggio qui sotto sull'host del runner con un solo comando:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Aggiungi `--join afj_...` per farlo approvare subito. Questo runbook fa lo stesso a mano con Docker o Podman, così puoi vederne ogni parte e adattarla al tuo datacenter.

---

## Cosa ottieni alla fine

Il controller, il suo worker e il suo database restano dove sono, nel datacenter 1. Il datacenter 2 riceve un host che esegue il [runner AnsibleForms](runner/) in modalità in uscita (`RTE_MODE=outbound`, vedi [Modalità](modes.html#outbound)): contatta il controller su HTTPS, tiene aperto un WebSocket, si unisce come runner proprio, ed esegue ogni job dei moduli che lo indicano in un container nuovo tutto suo, sugli host gestiti del datacenter 2.

| Dove | Cosa gira lì | Parla con |
|---|---|---|
| Datacenter 1 | I nodi del controller, il worker, il database (come oggi) | Niente di nuovo: riceve il socket del runner sul suo solito indirizzo HTTPS |
| Datacenter 2, l'host del runner | Docker o Podman, e il container del runner | Il controller in `CONTROLLER_URL` su HTTPS, e il socket del motore su questo host |
| Datacenter 2, il container di un job | Uno per job, dall'immagine di un [ambiente di esecuzione](../runtime-environments.html), rimosso alla sua fine | Gli host gestiti del datacenter 2 |

Il runner non contiene credenziali del database né `ENCRYPTION_SECRET`, solo un token proprio. Nulla si connette a lui, quindi non ha bisogno di porte aperte, di un nome DNS né di un certificato. Il controller invia i playbook, gli inventari e le credenziali del job, sigillate, con ogni job (`RTE_FILES=transfer`, il predefinito), quindi l'host non ha bisogno di una loro copia né di un disco condiviso.

Ogni comando qui sotto si esegue sull'host del runner come utente con `sudo`, salvo dove indicato diversamente. Richiede circa 20 minuti.

---

## 0. Prima di iniziare

Raccogli queste informazioni:

| Cosa | Da dove arriva |
|---|---|
| L'indirizzo del controller | `CONTROLLER_URL`: l'indirizzo che le persone aprono in un browser, come `https://forms.example.com`, con il suo percorso di base se ne ha uno |
| Il certificato del controller | Firmato da una CA pubblica, da una CA privata (ti serve il suo certificato, passaggio 5), o autofirmato |
| Un proxy | L'`HTTPS_PROXY` che questo datacenter usa per raggiungere il datacenter 1, se c'è |
| Il nome del runner | Il suo nome in **Connessioni > Runner**, che i moduli indicano con `runner:`, come `rte-dc2`: lettere, cifre e `_ . : @ -` |
| Un join token | Facoltativo: un [join token](../runners/list.html#join-tokens) (`afj_...`) approva subito il runner. Senza, lo approva un admin (passaggio 8) |
| L'accesso ssh | Una credenziale SSH in **Connessioni > Credenziali** con la chiave con cui i playbook accedono (passaggio 3) |
| Le immagini | Da dove le prende questo host: `ghcr.io`, un tuo registry, o file portati qui (passaggio 4) |

Usa un controller alla 7.9.0 o successiva: da quella versione sceglie l'immagine di ogni job (vedi [Un'immagine per job](job-image.html)). Per creare un join token per questo solo runner, un admin chiama l'API una volta (vedi [Join token](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Preparare l'host

Il runner avvia un container per ogni job tramite il socket del motore, quindi l'host ha bisogno di un motore dei container e di nient'altro.

| Requisito | Perché |
|---|---|
| Linux su **x86_64** (amd64) o **aarch64** (arm64) | L'immagine del runner e le immagini EE sono pubblicate per entrambe |
| 2 CPU e 4 GB di memoria, o di più | Fino a [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) job (10) girano insieme, ognuno un container con i suoi fork: dimensionalo per quelli |
| 20 GB di disco libero | L'immagine `-rte-full` occupa circa 3,3 GB, più una nuova durante gli aggiornamenti, i file dei job che il controller invia e i container dei job |
| Docker, o Podman con il suo socket | Il runner avvia tramite esso i container dei job |
| L'ora impostata via NTP | Gli orari dei job vengono confrontati con quelli del controller |

Python e ansible non servono sull'host: sono nell'immagine dell'ambiente di esecuzione, e il runner è un solo binario Go.

**Docker**, su Ubuntu o Debian (altre distribuzioni: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, su RHEL, Rocky o Alma Linux, con il socket con cui parla il runner:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Con Podman, scrivi `sudo podman` al posto di `docker` e `sudo podman-compose` al posto di `docker compose` in ogni comando qui sotto: il runner usa il Podman di root tramite `/run/podman/podman.sock`, e quindi le immagini che ha il Podman di root. Il passaggio 6 mostra cos'altro cambia.

---

## 2. Rete e firewall

Il runner e i suoi job aprono da soli ogni connessione. Nulla raggiunge l'host dall'esterno:

| Da | A | Porta | Perché |
|---|---|---|---|
| Il container del runner | Il controller, in `CONTROLLER_URL` (tramite `HTTPS_PROXY` se impostato) | La porta del controller, `443` dietro la maggior parte dei proxy | Il socket su cui passano i job, i loro file e il loro output |
| I container dei job, tramite l'host | Gli host gestiti del datacenter 2 | ssh (`22`), WinRM, le loro API | I playbook girano da qui |
| Docker o Podman sull'host | `ghcr.io`, o il tuo registry | `443` | Per scaricare le immagini, a meno che non arrivino da un file (passaggio 4) |

Non aprire nessuna porta in entrata per il runner. La sua `PORT` (`8000`) serve solo `/live` e `/ready`, per le probe su questo host. I pull sono del motore, non del runner: un proxy per essi si imposta su Docker o Podman, non nelle impostazioni del runner.

Il runner contatta `CONTROLLER_URL` con aggiunto `/api/v2/rte/socket`, come WebSocket. Un reverse proxy davanti al controller deve far passare l'upgrade per quel percorso (vedi [WebSocket dei runner](../production/reverse-proxy.html#runner-websockets)). Verifica da qui che il controller risponda:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Cartelle

Tutto sta sotto `/opt/af-rte`. Il runner gira come utente `node` (uid 1000), quindi i suoi dati appartengono a quell'uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Cartella | Nel runner | Contiene |
|---|---|---|
| `data/` | `/app/dist/persistent` | Lo spool (`rte-spool`: l'output e la fine di ogni job finché il controller non li ha salvati), i file dei job inviati dal controller (`rte-files`), una CA privata |
| `data/ssh/` | `/home/node/.ssh` in ogni job | Il `known_hosts` dei playbook, e un file di chiave se ne usano uno |
| `data/ansible/` | `/etc/ansible/roles` e `/etc/ansible/collections` in ogni job | Ruoli e collection tuoi, montati invece che integrati nell'immagine |

Tieni `data/` sull'host: un runner riavviato invia ancora ciò che il controller non aveva salvato, e conserva la sua cache dei file dei job. I job ricevono le cartelle `ssh` e `ansible` tramite [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), impostata nel passaggio 5.

**Chiave ssh.** Il container di un job parte vuoto, quindi la chiave arriva con il job: una credenziale SSH che accede con una **Chiave privata**, indicata negli `ansibleCredentials` del modulo, raggiunge solo il playbook di quel job (vedi [La chiave privata di una credenziale SSH](../credentials/types.html#an-ssh-credentials-private-key)). Dai la sua metà pubblica agli host gestiti, e tieni qui le loro chiavi host, così che ssh si fidi di loro:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Anche una chiave conservata come file, come l'aveva un runner Node, va in `data/ssh/`, e ogni job la trova in `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Poi assegna tutto all'uid 1000, con la chiave leggibile solo dal suo proprietario:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Le immagini

L'host ha bisogno di due immagini: quella del runner, e l'ambiente di esecuzione in cui girano i suoi job.

| Immagine | Che cos'è |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | Il runner: un solo binario Go su Alpine, senza python né ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Un ambiente di esecuzione: python, ansible-core e le collection che usano i playbook (vedi [Cosa contiene](images.html)) |

Prima di ogni job il runner fa scaricare al motore l'immagine del job, solo quando l'host non ce l'ha: un'immagine già sull'host si usa così com'è. L'immagine di un job è quella che indica il suo modulo, altrimenti l'**Immagine predefinita** della pagina del suo runner, altrimenti l'`RTE_IMAGE` del runner (passaggio 5).

### Opzione A: le immagini pubblicate
{: .no_toc }

Entrambe sono nel GitHub Container Registry, pubbliche, senza bisogno di accesso. Prendi lo stesso ambiente di esecuzione del datacenter 1. `:7` segue l'ultima versione 7, come fa il `:7` del controller:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Un host senza accesso a internet le riceve entrambe da uno che le ha, in un solo file:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Carica anche ogni immagine che indicano i moduli del datacenter 2: l'`rte-core` di un modulo è `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, e un job la cui immagine manca all'host fallisce quando il motore non riesce a scaricarla. Oppure carica le immagini una volta nel tuo registry con `docker tag` e `docker push`, e usa quei nomi nei passaggi successivi.

### Opzione B: il tuo ambiente di esecuzione
{: .no_toc }

Quando i playbook del datacenter 2 hanno bisogno di collection o librerie python che mancano alle immagini pubblicate (quelle VMware per il vCenter di questo datacenter, per esempio), costruisci un ambiente di esecuzione e caricalo in un registry che questo host raggiunge. Ci sono due modi:

| Modo | Come | Come lo riceve un job |
|---|---|---|
| Nel Designer | Descrivilo in **Ambienti di esecuzione**; un [builder](builder.html) lo costruisce e lo carica in un [registry](../registries.html) | Un modulo lo indica con `executionEnvironment`, o lo fa l'**Immagine predefinita** della pagina del runner. Il runner lo scarica con l'accesso del registry, inviato sigillato con il job |
| Un Dockerfile | Costruisci su `ansibleforms-rte-core:7`, come qui sotto, e caricalo nel tuo registry | Il suo nome come `RTE_IMAGE` (passaggio 5), per ogni job di questo runner il cui modulo non indica un'immagine |

Un Dockerfile con le collection e le librerie python di questo datacenter:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

Il runner scarica `RTE_IMAGE` senza un accesso proprio: da un registry privato, esegui `docker login` e `docker pull` su questo host una volta, e di nuovo dopo ogni ricostruzione. Offline, usa `docker save` e `docker load` come nell'opzione A. Vedi [Nel Designer](designer.html) e [Immagini private](job-image.html#private-images) per il resto.

---

## 5. Impostazioni

Un nuovo [`RTE_TOKEN`](runner/settings.html#the-controller) proprio, di almeno 16 caratteri. È la password di questo runner: il controller lo conserva nella credenziale AnsibleForms del runner, e sigilla con esso i segreti di ogni job.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| Variabile | Significato |
|---|---|
| `RTE_MODE` | `outbound`, il predefinito: il runner contatta il controller |
| `CONTROLLER_URL` | L'indirizzo del controller, `http://` o `https://`, con il suo percorso di base se c'è |
| `RTE_NAME` | Il nome del suo runner. Se non è impostata: `rte-<hostname>-<port>`, che cambia con il container |
| `RTE_TOKEN` | Il suo token, di almeno 16 caratteri. Conservalo: d'ora in poi il runner accede con esso |
| `RTE_JOIN_TOKEN` | Facoltativa: un join token, usato solo finché il suo runner non esiste ancora o attende l'approvazione |
| `RTE_IMAGE` | L'immagine di un job il cui modulo e la cui pagina del runner non ne indicano una. Se non è impostata: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | I modelli delle immagini che un job può indicare, separati da virgole. Vuota: qualsiasi immagine invii il controller |
| `RTE_JOB_MOUNTS` | Cartelle che riceve ogni job, `runner path:job path`, in sola lettura salvo `:rw`. Il runner trova la cartella dell'host dietro il suo percorso |

Aggiungi queste quando la rete ne ha bisogno:

| Variabile | Quando |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | Il runner raggiunge il controller tramite un proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Un host elencato in `NO_PROXY` (separati da virgole, `.example.com` per un dominio) viene contattato direttamente |
| `NODE_EXTRA_CA_CERTS` | Il certificato del controller proviene da una CA privata: metti il certificato della CA in `/opt/af-rte/data/certificates/ca.pem` e imposta `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` accetta qualsiasi certificato del controller, compreso uno autofirmato. Solo all'interno di una rete fidata: preferisci `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` per impostazione predefinita, `debug` mentre cerchi un problema, `warning` o `error` per averne meno |

Ogni impostazione che legge il runner è in [Impostazioni](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` e `RTE_FILES` si possono impostare anche in seguito nella pagina del suo runner, come la sua **Immagine predefinita**: un valore lì vince sulla variabile (vedi [La scheda Impostazioni](../runners/runner-page.html#the-settings-tab)).

---

## 6. Avviarlo

Un file compose tiene l'intera definizione accanto alle impostazioni. Il runner riceve il socket di Docker, e il suo gruppo per aprirlo:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

Docker lo riavvia dopo un reboot (`unless-stopped`), e l'immagine si verifica da sola con `ansibleforms-rte-runner health`. Il socket dà al runner i diritti di Docker su questo host: tratta il container del runner con la stessa cura di quello del controller.

Con Podman, lo stesso file con queste modifiche (vedi [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` in `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` al posto del socket di Docker
- `DOCKER_GID` da `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman non ha un demone che lo riavvii dopo un reboot
- Con SELinux in modalità enforcing: `:Z` su `./data`, e `security_opt: [label=disable]` per il socket

Senza compose, lo stesso container con un solo comando:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Verificarlo sull'host

Lo stato del container, il suo log e la sua prontezza dicono se il runner ha raggiunto il controller:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Il log mostra il runner che parte, contatta il controller e si connette, ogni riga dopo il suo orario:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Senza un join token, un'altra riga dice che è in attesa, con l'impronta del suo token. Annota quell'impronta: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` risponde `503` con `not connected to the controller` finché il socket non è aperto. L'healthcheck dice solo che il processo è in ascolto.

---

## 8. Approvarlo

Senza un join token, il runner ha chiesto di unirsi: **Connessioni > Runner** mostra un avviso arancione sopra la lista, **1 Runner attende l'approvazione**. Aprilo, verifica che l'**Impronta** sia quella del log del runner e che **Modalità** dica In uscita, poi fai clic su **Approva** (vedi [Approvare un runner](../runners/list.html#approving-a-runner)). Una richiesta che nessuno gestisce entro 24 ore viene rimossa, e il runner chiede di nuovo la prossima volta che contatta il controller.

Con un join token, il runner viene approvato subito e la sua descrizione indica il join token. In entrambi i casi il controller conserva il token del runner in una nuova credenziale AnsibleForms, `rte-dc2-rte`, e da quel momento il runner accede con il proprio `RTE_TOKEN`: `RTE_JOIN_TOKEN` non viene più usato, e puoi rimuoverlo da `runner.env`.

---

## 9. Verificarlo in AnsibleForms

La voce del runner in **Connessioni > Runner** mostra se è connesso e in quali immagini girano i suoi job:

1. **Connessioni > Runner** elenca il runner `rte-dc2`, tipo AnsibleForms. Attiva **Colonne > Connessione** per vedere **Connesso** nella lista
2. Aprilo. La sua scheda **Impostazioni** mostra **Modalità** In uscita e il badge **Connessione** **Connesso**; al passaggio del puntatore indica il nodo del controller che detiene il socket, la versione del runner e quanti dei suoi job sono in esecuzione
3. Nella stessa scheda, **Immagine predefinita** resta **La sua immagine (RTE_IMAGE)**, o indica un'altra immagine per i job di questo runner
4. Fai clic su **Testa connessione**: dice **La connessione al runner è OK**. Non chiama nulla: legge quale nodo del controller detiene il socket del runner (`runner_leases`) e verifica il contratto che il runner ha parlato quando si è connesso
5. Dagli una descrizione, come *Datacenter 2*
6. Lascia **Predefinito** sul runner del datacenter 1, a meno che ogni modulo di playbook senza `runner:` non debba girare nel datacenter 2

La pagina **Stato** elenca il nuovo runner con la sua versione, accanto agli altri.

---

## 10. Un primo job

Prova l'intero percorso con un playbook che non cambia nulla. Aggiungi `ping-dc2.yaml` ai playbook del controller, come nel datacenter 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Poi aggiungi nel designer un modulo che indica il nuovo runner, e la credenziale SSH del passaggio 3:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

Avvialo. L'output inizia con `ok: [Running on runner rte-dc2 (outbound)]`, mostra `pong` per ogni host, e il job termina con successo; la sua pagina mostra l'**Immagine** in cui ha girato. Mentre gira, `docker ps --filter label=ansibleforms.job` sull'host elenca il container del job, e il runner rimuove quel container una volta terminato il job.

Il controller invia la cartella dei playbook e l'inventario con il job, e il runner li conserva in base al loro hash, così una cartella invariata non viene mai inviata due volte. Una cartella più grande di [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 per impostazione predefinita) non viene inviata: il job fallisce e lo segnala.

---

## 11. Mandargli i moduli

Un modulo gira sul runner che indica, quindi aggiungi la stessa riga a ogni modulo per il datacenter 2, e il suo ambiente di esecuzione se gliene serve uno:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Vedi [Runner](../runners.html) per il runner predefinito e gli altri tipi di runner.

---

## Quando qualcosa non funziona

Il runner scrive in `docker logs` da `notice` in su, compresa una connessione fallita, con la sua causa, ripetuta ogni 5 minuti finché dura. Per vederne di più, imposta `LOG_LEVEL=debug` in `runner.env` ed esegui di nuovo `docker compose up -d`.

| Cosa vedi | Dove | Cosa fare |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` manca o è troppo corto in `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Imposta `CONTROLLER_URL` in `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` deve iniziare con `https://` (o `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Ogni voce di `RTE_JOB_MOUNTS` è `runner path:job path`, con un `:ro` o `:rw` facoltativo |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | La rete del passaggio 2: fai `curl` al controller da questo host, il suo nome DNS, il proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Indica la CA privata con `NODE_EXTRA_CA_CERTS` (passaggio 5) |
| `no runner socket at this address (HTTP 404 ...)`, o `the socket was not let through (HTTP 400 ...)` | `docker logs` | Un reverse proxy non fa passare il WebSocket su `/api/v2/rte/socket`, o ad `CONTROLLER_URL` manca il percorso di base del controller |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Indicale in `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Esiste un runner `rte-dc2` con un altro token: dai al runner quel token (la password della sua credenziale), o elimina il runner così che chieda di unirsi. Oppure il join token è sconosciuto, revocato, scaduto o esaurito: creane uno nuovo, o rimuovi `RTE_JOIN_TOKEN` e approva il runner (passaggio 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | Il runner `rte-dc2` esiste ed è approvato, e un join token non può dargli un nuovo token: usa il token della sua credenziale, o fallo cambiare a un admin |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Segue un rifiuto. Correggine la causa, poi `docker restart af-runner-dc2` invece di aspettare |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Approvalo (passaggio 8). È connesso, ma fino ad allora non riceve job |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | Il controller e il runner eseguono versioni con un altro [contratto](images.html#the-contract): aggiorna il runner alla versione del controller (vedi Aggiornarlo) |
| **Non connesso**, o **Testa connessione** dice *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | Il controller | Nessun nodo del controller detiene il suo socket: il runner è fermo, o non riesce a raggiungere il controller. Leggi i suoi `docker logs` |
| Un job attende, poi fallisce con *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | L'output del job | Il runner non era connesso mentre il job attendeva |
| `[ERROR]: the job's container could not start: ... permission denied` | L'output del job | Il runner non riesce ad aprire il socket del motore: dagli il gruppo del socket (`DOCKER_GID`, passaggio 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | L'output del job | Il motore non raggiunge il registry: carica l'immagine sull'host (passaggio 4), imposta il proxy del motore, o accedi al registry |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | L'output del job | Aggiungi un modello per quell'immagine a `RTE_IMAGES_ALLOWED`, o indica un'immagine che consente |
| `[ERROR]: Failed to get ansible credentials` | L'output del job | Gli `ansibleCredentials` del modulo indicano una credenziale che non esiste, o che l'utente non può usare |
| `UNREACHABLE` per gli host gestiti | L'output del job | ssh da questo host: la chiave della credenziale sugli host, `known_hosts` in `data/ssh` (passaggio 3), il firewall verso gli host |

Sul lato del controller, un runner rifiutato compare nel log del controller come `Refused a runner socket from <address>: <why>`.

---

## Aggiornarlo

Quando il controller passa a una nuova versione, seguilo anche su questo host. Un runner con lo stesso contratto continua a funzionare nel frattempo; quando una versione cambia il contratto, le sue note di rilascio lo dicono (vedi [Il contratto](images.html#the-contract)). Con `:7` in `compose.yml` e in `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Un job in esecuzione prosegue nel frattempo nel suo container: il nuovo container del runner, con lo stesso nome host, lo trova e torna a seguirlo (`job <n>'s container is still there: following it again`). Offline, esegui `docker load` delle nuove immagini (passaggio 4) prima di `docker compose up -d`. Ricostruisci anche a ogni versione un tuo ambiente di esecuzione: **Ricreali** nel Designer, o di nuovo `docker build` e `docker push`.

---

## Tornare indietro

Ferma il runner, e rimuovi i container lasciati dai suoi job, se ce ne sono:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

Il socket si chiude, e il runner mostra subito **Non connesso**: nessun nodo del controller detiene più il suo socket (`runner_leases`). Un host che se ne va senza chiuderlo mostra **Non connesso** entro circa un minuto, quando il nodo del controller non sente più nulla sul socket. Il runner resta: un runner che si è unito tramite un socket non viene mai rimosso da solo. Eliminalo in **Connessioni > Runner**, e la sua credenziale `rte-dc2-rte` in **Connessioni > Credenziali**. Rimuovi prima la riga `runner:` dai moduli che lo indicavano: fino ad allora i loro job attendono il runner, fino a `RTE_QUEUE_MINUTES`, e falliscono.

---

## Più capacità nel datacenter 2

Ripeti i passaggi da 1 a 9 su altri host del datacenter 2, ognuno con il proprio `RTE_NAME` e `RTE_TOKEN`, come `rte-dc2-b`: ognuno si unisce come runner proprio ed esegue fino a [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) job sul proprio motore. Un modulo ne sceglie uno con `runner:`. Due runner con lo stesso `RTE_NAME` non si dividono il lavoro: il secondo prende il socket al primo (vedi [Più runner](several.html#several-runners)).

---

## Ancora sul runner Node

Prima del runner AnsibleForms, questo runbook configurava un runner Node: l'immagine `ansibleforms-rte-full:7` stessa, avviata con `rte.env`, con i suoi playbook eseguiti dentro quel container. Funziona per tutta la 7.x e viene rimosso nella 8.0: lo descrive [Il runner Node](run.html).

Per spostare un host del genere, attendi che non ci sia nessun playbook in esecuzione, fermalo con `docker compose down` in `/opt/af-rte`, poi segui i passaggi da 4 a 7 nella stessa cartella, con l'`RTE_NAME` e l'`RTE_TOKEN` del suo `rte.env`: il runner mantiene la sua voce e non ha bisogno di una nuova approvazione. Un runner Node ancora in modalità database passa prima alla modalità in uscita, come mostra [Database (deprecata)](modes.html#database-deprecated).
