---
layout: default
title: Docker e Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# L'RTE Runner su Docker e Podman
{: .no_toc }

Esegui il Runner su un host di container, con i suoi job in container accanto a lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Prima di iniziare

Il Runner avvia un container per job tramite l'API del motore, quindi ha bisogno del socket del motore e di nient'altro dell'host.

1. Scegli per lui un token di almeno 16 caratteri, come `RTE_TOKEN`: il controller lo conserva per lui una volta che si è unito.
2. Facoltativamente, procurati un [join token](../../runners/registration.html#join-tokens) (`afj_...`) come `RTE_JOIN_TOKEN`: approva
   il Runner subito, la prima volta. Senza, un admin lo approva in **Connessioni > Runner** (vedi
   [Approvare un RTE](../../runners/registration.html#approving-an-rte)).
3. Dagli un nome con `RTE_NAME`: senza, si chiama `rte-<hostname>-<port>`, che cambia con il container.

Il container di ogni job esegue l'immagine che nomina `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` per impostazione
predefinita: l'host la scarica quando non ce l'ha.

---

## Docker

Monta il socket di Docker, e dai all'utente del Runner (uid 1000) il gruppo del socket, così può aprirlo.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Il volume su `/app/dist/persistent` contiene il suo spool e la sua cache dei file: conservalo, così un Runner riavviato riprende da
dove si era fermato. Nulla deve raggiungere un Runner outbound: non pubblicare nessuna porta.

---

## Docker Compose

Lo stesso come servizio, con il suo stato su un volume con nome.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Imposta `RTE_ENGINE=podman` e monta il socket di Podman dove il Runner lo cerca, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Il Runner gira come uid 1000, quindi quell'utente deve poter aprire il socket. Il socket di un Podman rootless si trova in
`$XDG_RUNTIME_DIR/podman/podman.sock`: monta invece quello. Un socket montato altrove si nomina con `RTE_ENGINE_SOCKET`.

---

## Inbound

Un Runner inbound è in ascolto sulla sua `PORT`, e il controller lo chiama lì.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Con `CONTROLLER_URL` chiede di unirsi, e `RTE_URL` è l'indirizzo che il controller chiama. Senza `CONTROLLER_URL` non fa nessuna
chiamata: aggiungi il suo runner in **Connessioni > Runner**, tipo RTE, modalità **In entrata**, come mostra [In entrata](../modes.html#inbound).

---

## Cartelle dell'host nei job

Dalla 7.9.0, come i "Paths to expose to isolated jobs" di AWX, `RTE_JOB_MOUNTS` dà al container di ogni job cartelle o file dell'host.

È un elenco separato da virgole di `host:container[:ro|rw]`, entrambi i percorsi assoluti e in sola lettura salvo `rw`, per un
`ansible.cfg`, ruoli, collection o pacchetti python tenuti sull'host. Un Runner con una voce errata non si avvia, e dice quale:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Il primo percorso è quello del Runner stesso. In un container dello stesso motore, trova i propri mount al primo job e dà al job la
cartella dell'host dietro il mount sotto cui si trova quel percorso: sopra, le cartelle del volume `af-runner`. Eseguito direttamente
su un host, come [il binario](#the-binary), i percorsi del Runner sono quelli dell'host.

`PYTHONPATH`, quando è impostato sul Runner, raggiunge anche ogni job, per i pacchetti python montati in questo modo. Su Kubernetes
la stessa impostazione monta invece volumi del pod del Runner (vedi [I volumi del Runner nei job](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## Il binario

Ogni release di [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) ha binari Linux statici per amd64 e arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Legge le stesse [impostazioni](settings.html) dal suo ambiente ed esegue comunque ogni job in un container, quindi l'host ha bisogno
di Docker o Podman, e l'utente del binario ha bisogno di accedere al socket. Si copia da solo nel container di ogni job. Il suo spool
e la sua cache dei file stanno per impostazione predefinita in cartelle sotto `/app/dist/persistent`: su un host, punta
`RTE_SPOOL_PATH` e `RTE_CACHE_PATH` su cartelle tue.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` stampa la sua versione, e `ansibleforms-rte-runner health` verifica che uno in esecuzione sia in ascolto sulla sua `PORT`.
