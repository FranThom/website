---
layout: default
title: Builder
parent: Ambienti di esecuzione
nav_order: 3
translated_from: 31fa3cec73747c3f3771eee1f028a7b19d96faf7
---

# Il builder RTE
{: .no_toc }

Esegui il builder che costruisce gli ambienti di esecuzione del Designer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cos'è

Il builder RTE è un piccolo prodotto a sé, [ansibleforms/builder](https://github.com/ansibleforms/builder), rilasciato con ogni release di AnsibleForms alla stessa versione. Si aggiunge come un runner, in **Impostazioni > Connessioni > Builder**, e chiama il controller con il suo nome e il suo token. Quando qualcuno costruisce un ambiente di esecuzione, il controller ne scrive il Dockerfile e affida la build a un builder online, con il login del registro e la chiave di firma sigillati per quel builder. Il builder costruisce l'immagine con BuildKit, la invia, la firma se richiesto, e rimanda il log della build come job nella pagina **Job**.

Invia l'immagine al registro che l'ambiente di esecuzione nomina, uno di [Connessioni > Registri](../registries.html), con l'indirizzo di quel registro e il login della sua credenziale. Con la **Verifica TLS** del registro disattivata, invia e firma senza verificare il certificato del registro, per uno autofirmato.

Un builder richiede un controller con gli ambienti di esecuzione, AnsibleForms 7.9.0 o successivo. Non legge mai il database del controller né i suoi repository, e non esegue nessun playbook.

---

## Installarlo

Un builder chiama il controller e i registri su cui invia le immagini; nulla deve raggiungerlo. Installalo in uno di tre modi:

| Come | Dove è descritto |
|---|---|
| L'installer | [Un Builder](../installation/installer.html#a-builder): `--role builder`, su Docker, Podman, Kubernetes o direttamente sul server, con BuildKit come servizio root |
| Il chart Helm | [Un Builder su Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): la modalità builder del chart, `builder.enabled` |
| A mano | [Docker](#docker), [Docker Compose](#docker-compose) o [Podman](#podman) qui sotto |

L'installer e il chart danno al builder un token proprio e lo lasciano chiedere di unirsi, o unirsi con un join token: vedi [Unirsi al controller](#joining-the-controller).

---

## Unirsi al controller

Il controller accetta un builder in uno di tre modi, come fa con un [Runner](../runners/list.html#asking-to-join).

| Modo | Come |
|---|---|
| Aggiunto prima | Apri **Impostazioni > Connessioni > Builder** e fai clic su **Nuovo**: dagli un nome e una credenziale token RTE (**Aggiungi credenziale** sotto l'elenco ne crea una, con un token di almeno 16 caratteri). Avvia il builder con quel nome come `RTE_NAME` e il token della credenziale come `RTE_TOKEN`: si connette subito |
| Approvato da un admin | Avviato con un nome e un token propri, il builder chiede di unirsi e attende. Un admin lo approva nell'avviso sopra l'elenco in **Builder**, dopo aver verificato che l'impronta mostrata sia quella stampata dall'installer |
| Con un join token | Un [join token](../runners/list.html#join-tokens), creato con `POST /api/v2/runner/jointoken` (`maxUses: 1` per un solo builder), passato come `RTE_JOIN_TOKEN`: approva il builder la prima volta. Poi si autentica con il suo `RTE_TOKEN` |

Una volta approvato, il builder si autentica con il suo `RTE_TOKEN`, che il controller conserva nella sua credenziale: tieni quel token con il builder.

---

## Docker

Il builder esegue un proprio BuildKit rootless, che richiede due opzioni di sicurezza per creare i suoi user namespace.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Per un builder che chiede di unirsi, dagli come `RTE_TOKEN` un token proprio di almeno 16 caratteri, e `RTE_JOIN_TOKEN` per essere approvato subito. Il [README](https://github.com/ansibleforms/builder#readme) del builder riporta lo stesso comando.

---

## Docker Compose

Lo stesso come servizio, con la sua cartella di lavoro su un volume, così la cache di BuildKit sopravvive a un riavvio.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman da root esegue il builder con lo stesso comando di Docker, `podman run` al posto di `docker run`. Podman rootless richiede altre due opzioni: `--user 0` e `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un container rootless vive già in uno user namespace, dove rootlesskit non può mappare di nuovo gli id subordinati dell'immagine. Così il builder gira come root del container e avvia direttamente il suo buildkitd. Quel root è l'id non privilegiato dell'utente dell'host, e `--privileged` concede capability solo dentro il namespace di quell'utente: il container non ottiene sull'host più di quanto abbia già l'utente che lo esegue. Il suo buildkitd usa poi lo snapshotter `overlayfs` sul volume di lavoro; `BUILDKIT_SNAPSHOTTER` ne nomina un altro (`native` funziona ovunque ma è lento, `fuse-overlayfs` richiede `--device /dev/fuse`). L'[installer](../installation/installer.html#a-builder) scrive da solo queste opzioni con Podman rootless.

---

## amd64 e arm64

L'`arch` di un ambiente di esecuzione dice per cosa è costruito: `all` (il valore predefinito) crea un'immagine per amd64 e arm64. Il builder costruisce nativamente l'architettura del suo host; l'altra è emulata con QEMU, che l'host deve registrare una volta:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Eseguilo di nuovo dopo un riavvio dell'host, o avvialo con l'host. Le build emulate sono più lente, spesso di parecchie volte, quando pip compila un pacchetto senza wheel per quell'architettura. Senza QEMU, una build che ne ha bisogno si ferma e lo dice: imposta l'`arch` dell'ambiente di esecuzione su quella dell'host, o registra QEMU. Su Kubernetes, registralo sui nodi su cui gira il builder. Un [Builder nativo](../installation/installer.html#a-native-builder) non ne ha bisogno: il suo BuildKit porta i propri emulatori QEMU.

---

## Kubernetes

La modalità builder del chart Helm esegue un builder per release: vedi [Un Builder su Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Il suo pod richiede un namespace al livello di Pod Security **privileged**, per i suoi user namespace. Dove non è consentito, esegui BuildKit come servizio a sé (il chart Helm o i manifest del progetto BuildKit) e indirizza il builder verso di esso con `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): il builder allora non richiede nessuna opzione speciale, e il suo pod gira come richiede il livello **restricted**.

---

## Impostazioni

Ogni impostazione è una variabile d'ambiente del container del builder; solo le prime tre sono obbligatorie.

| Variabile | Cosa imposta |
|---|---|
| `CONTROLLER_URL` | L'indirizzo del controller, come lo aprono le persone |
| `RTE_NAME` | Il suo nome in **Builder** (predefinito `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Il token della sua credenziale, almeno 16 caratteri |
| `RTE_JOIN_TOKEN` | Solo per un builder non aggiunto con **Nuovo**: un join token che lo approva la prima volta |
| `CONTROLLER_TLS_VERIFY` | `0` accetta il certificato autofirmato del controller, solo in una rete fidata |
| `BUILDKIT_HOST` | Un altro BuildKit con cui costruire; vuoto, il suo BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Solo con Podman rootless: lo snapshotter del suo buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Il suo spool, i file delle sue build e la cache di BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | Il proxy attraverso cui chiama il controller |
| `PORT` | I suoi `/live` e `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinito), `warning` o `error` |

---

## Risoluzione dei problemi

Il log del builder dice perché non può avviarsi o unirsi; gli errori di una build sono nel log del suo job.

| Cosa vedi | Cosa verificare |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Eseguilo con le due opzioni di sicurezza, o imposta `BUILDKIT_HOST`. Con Podman rootless, aggiungi `--user 0 --privileged` |
| `violates PodSecurity`, nessun pod si avvia | Il suo namespace non è al livello **privileged**: etichettalo, o imposta `builder.buildkitHost` |
| Una chiamata rifiutata con 401 | Il suo `RTE_NAME` o `RTE_TOKEN` non sono il nome del builder e il token della sua credenziale, o il join token è esaurito, scaduto o revocato |
| Una chiamata rifiutata con 409 | Un runner, non un builder, ha il suo nome: imposta un altro `RTE_NAME` |
| `waiting for an admin to approve it` | Approvalo in **Impostazioni > Connessioni > Builder** |
| Un push dice `unauthorized` | L'utente, la password o il token della credenziale del registro: **Testa connessione** sul registro li verifica |
| Un push dice `x509: certificate signed by unknown authority` | Il registro ha un certificato autofirmato: disattiva la sua **Verifica TLS** |
| `server gave HTTP response to HTTPS client` | Il registro risponde in http semplice: un registro si raggiunge solo in https |
| **Build** dice `The registry '<name>' is disabled` | Il registro è disattivato: attivalo in **Connessioni > Registri** |
| La firma fallisce con `decrypt` | La password della credenziale della chiave di firma non è quella della chiave; l'immagine è inviata, non firmata |
