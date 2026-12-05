---
layout: default
title: Docker
parent: Installazione
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

L'app e il suo runner su Docker o Podman, con un tuo MySQL
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Puoi eseguire AnsibleForms con Docker o Podman come due container, l'app e il [runner](../rte/runner/) che avvia un container per ogni job, collegati a un database MySQL.

---

## Prerequisiti

Prima di iniziare ti servono:

* **Docker o Podman** : uno dei due installato e in esecuzione
* **MySQL** : installato e in esecuzione

---

## Installa MySQL

Installa MySQL 8+, o MariaDB, su un server Linux raggiungibile dal container:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu include MySQL 8:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian include MariaDB al posto di MySQL, supportato anch'esso da AnsibleForms:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 e successivi, e le sue ricompilazioni, includono MySQL 8 in AppStream:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms si connette al database tramite la rete, come `DB_USER` con `DB_PASSWORD`. Dagli un utente tutto suo, con diritti solo sullo schema `AnsibleForms`, non root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

È tutto ciò che serve ad AnsibleForms: con questo crea e aggiorna il suo schema e fa i suoi backup. La pagina **Stato** e il log avvisano quando l'utente ha diritti su tutti i database. Su Ubuntu e Debian il server ascolta solo su localhost: imposta `bind-address` nella sua configurazione in modo che i container possano raggiungerlo.

---

## Prepara le cartelle

AnsibleForms 7 gira in due container: l'app, e il [Runner](../rte/runner/) che esegue ogni job in un container proprio. Entrambi montano una cartella per la tua configurazione, moduli, playbook, log e certificati, e una cartella per la chiave SSH. Le immagini girano come utente `node` (uid 1000), quindi assegna a quell'utente entrambe le cartelle:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Metti le impostazioni dell'app in un file di ambiente: la connessione al database, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) prima di salvare qualsiasi credenziale, il token che l'app e il runner condividono ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), almeno 16 caratteri) e il config seed che dichiara il runner:

```bash
sudo tee /srv/apps/ansibleforms/ansibleforms.env > /dev/null <<'END'
DB_HOST=192.168.0.1
DB_PORT=3306
DB_USER=ansibleforms
DB_PASSWORD=<password>
ENCRYPTION_SECRET=<a long random string>
RTE_TOKEN=<at least 16 characters>
CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml
END
sudo chmod 600 /srv/apps/ansibleforms/ansibleforms.env
```

Il runner riceve un file tutto suo, senza le impostazioni del database. L'app lo contatta e tiene aperto un WebSocket (`RTE_MODE=inbound`, vedi [Modalità](../rte/modes.html)), e i job prendono i loro playbook dalle stesse cartelle (`RTE_FILES=local`). Ogni job gira in un container di [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), che riceve anche la chiave SSH (`RTE_JOB_MOUNTS`, vedi [Le impostazioni del runner](../rte/runner/settings.html#the-jobs)):

```bash
sudo tee /srv/apps/ansibleforms/rte.env > /dev/null <<'END'
RTE_MODE=inbound
RTE_TOKEN=<the same token>
RTE_FILES=local
PORT=8000
HTTPS=0
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
RTE_JOB_MOUNTS=/home/node/.ssh:/home/node/.ssh:rw
END
sudo chmod 600 /srv/apps/ansibleforms/rte.env
```

Il [config seed](../seed/) dichiara una credenziale AnsibleForms con l'indirizzo del runner e il suo token, e il runner predefinito `rte` che accede con essa:

```bash
sudo tee /srv/apps/ansibleforms/persistent/seed.yaml > /dev/null <<'END'
version: 1
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
END
sudo chown 1000:1000 /srv/apps/ansibleforms/persistent/seed.yaml
```

---

## Avvia i container

Esegui le immagini pubblicate sul GitHub Container Registry (vedi [Tag delle immagini](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) per l'app e [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) per il runner. Il seed aggiunge il runner in **Connessioni > Runner** come `rte`, quello predefinito, così i moduli playbook vengono eseguiti su di esso senza altra configurazione. Il runner avvia il container di ogni job tramite il socket del motore, quindi monta quel socket ed entra nel suo gruppo. L'app crea lo schema al primo avvio, e contatta il runner quando entrambi sono in esecuzione:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker network create ansibleforms

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Una volta avviati, entrambi i container compaiono nell'elenco:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman accetta le stesse opzioni e non richiede un servizio, ma il runner ha bisogno del suo socket API (`sudo systemctl enable --now podman.socket`) e di `RTE_ENGINE=podman`:

```bash
podman network create ansibleforms

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Una volta avviati, entrambi i container compaiono nell'elenco:

```bash
podman ps
```

Con Podman rootless, monta invece `$XDG_RUNTIME_DIR/podman/podman.sock` su `/run/podman/podman.sock`, e sostituisci `--group-add` con `--user 0`: in un container rootless, root è l'utente che esegue Podman.

</div>
</div>

L'app ascolta sulla porta `8000`, in HTTP a meno che tu non imposti `HTTPS=1`. Il runner non è pubblicato sull'host: solo l'app lo contatta, dentro la rete. Il container di un job prosegue durante un riavvio del runner, che riprende a leggere da dove si era fermato.

Il socket del motore dà al runner tutti i diritti di quel motore sull'host: dedica quel server ad AnsibleForms. Vedi [Il runner su Docker e Podman](../rte/runner/docker.html) per saperne di più. Se i tuoi playbook hanno bisogno di altre collection o librerie Python, costruisci un'immagine tua e indicala come `RTE_IMAGE` (vedi [Costruire il tuo RTE](../rte/images.html#build-your-own-rte)).

---

## Prova l'applicazione

Una volta avviati i container, apri AnsibleForms in un browser:

* Apri `http://your_ip:8000` (o HTTPS, se hai impostato `HTTPS=1`)
* Accedi come `admin` / `AnsibleForms!123` (o con la password che hai impostato con `ADMIN_PASSWORD`), e scegli una nuova password
* Controlla in **Connessioni > Runner** che il runner sia elencato come `rte`, il runner predefinito, e che la sua pagina mostri la sua **Connessione** come **Connesso**
* Prossimi passi:
  * Crea moduli aggiungendo file YAML alla cartella `forms` o usando il designer integrato
  * Aggiungi i tuoi playbook alla cartella `playbooks` della cartella persistente montata
  * Aggiungi una connessione LDAP
  * Aggiungi utenti e gruppi
  * Aggiungi runner per i moduli template: AWX, AAP o Ascender, Semaphore, Rundeck o Jenkins
  * Aggiungi credenziali per connessioni esterne, come altri server MySQL o API REST, o da passare ai playbook Ansible
