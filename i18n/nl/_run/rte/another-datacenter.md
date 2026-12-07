---
layout: default
title: Een ander datacenter
parent: AnsibleForms-runner
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Een runner in een ander datacenter
{: .no_toc }

Een runbook: van een kale host in een tweede datacenter tot de eerste job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Voor beheerders: wanneer de beheerde hosts van een tweede datacenter vanuit een runner in dat datacenter moeten worden bereikt, niet vanuit het eerste.

{: .note }
> **De makkelijke weg.** Het [installatieprogramma](../installation/installer.html#a-runner) voert elke stap hieronder met één opdracht uit op de runnerhost:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Voeg `--join afj_...` toe om hem meteen te laten goedkeuren. Dit runbook doet hetzelfde met de hand met Docker of Podman, zodat je elk onderdeel kunt zien en aan je datacenter kunt aanpassen.

---

## Waar je mee eindigt

De controller, de worker en de database blijven waar ze zijn, in datacenter 1. Datacenter 2 krijgt een host die de [AnsibleForms-runner](runner/) in uitgaande modus draait (`RTE_MODE=outbound`, zie [Modi](modes.html#outbound)): hij belt de controller via HTTPS, houdt één WebSocket open, wordt lid als eigen runner, en draait elke job van de formulieren die hem noemen in een eigen, verse container, tegen de beheerde hosts van datacenter 2.

| Waar | Wat daar draait | Praat met |
|---|---|---|
| Datacenter 1 | De controller-nodes, de worker, de database (zoals nu) | Niets nieuws: het neemt de socket van de runner aan op zijn gebruikelijke HTTPS-adres |
| Datacenter 2, de runnerhost | Docker of Podman, en de container van de runner | De controller op `CONTROLLER_URL` via HTTPS, en de socket van de engine op deze host |
| Datacenter 2, de container van een job | Eén per job, uit het image van een [uitvoeringsomgeving](../runtime-environments.html), aan het einde verwijderd | De beheerde hosts van datacenter 2 |

De runner bevat geen databasereferenties en geen `ENCRYPTION_SECRET`, alleen een eigen token. Niets maakt er verbinding mee, dus hij heeft geen open poort, geen DNS-naam en geen certificaat nodig. De controller stuurt de playbooks, de inventories en de referenties van de job verzegeld met elke job mee (`RTE_FILES=transfer`, de standaard), dus de host heeft er geen kopie van nodig en geen gedeelde schijf.

Elke opdracht hieronder draait op de runnerhost als een gebruiker met `sudo`, tenzij anders vermeld. Het duurt ongeveer 20 minuten.

---

## 0. Voordat je begint

Verzamel het volgende:

| Wat | Waar het vandaan komt |
|---|---|
| Het adres van de controller | `CONTROLLER_URL`: het adres dat mensen in een browser openen, zoals `https://forms.example.com`, met het basispad als dat er is |
| Het certificaat van de controller | Ondertekend door een publieke CA, een private CA (je hebt het certificaat ervan nodig, stap 5), of zelfondertekend |
| Een proxy | De `HTTPS_PROXY` die dit datacenter gebruikt om datacenter 1 te bereiken, als die er is |
| De naam van de runner | Zijn naam onder **Verbindingen > Runners**, die formulieren noemen met `runner:`, zoals `rte-dc2`: letters, cijfers en `_ . : @ -` |
| Een jointoken | Optioneel: een [jointoken](../runners/list.html#join-tokens) (`afj_...`) keurt de runner meteen goed. Zonder jointoken keurt een admin hem goed (stap 8) |
| De ssh-aanmelding | Een SSH-referentie onder **Verbindingen > Inloggegevens** met de sleutel waarmee de playbooks zich aanmelden (stap 3) |
| De images | Waar deze host ze vandaan haalt: `ghcr.io`, een eigen registry, of meegebrachte bestanden (stap 4) |

Gebruik een controller op 7.9.0 of later: vanaf die release kiest hij het image van elke job (zie [Een image per job](job-image.html)). Om een jointoken voor deze ene runner te maken, roept een admin de API één keer aan (zie [Jointokens](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. De host voorbereiden

De runner start voor elke job een container via de socket van de engine, dus de host heeft een container-engine nodig en verder niets.

| Nodig | Waarom |
|---|---|
| Linux op **x86_64** (amd64) of **aarch64** (arm64) | Het image van de runner en de EE-images worden voor beide gepubliceerd |
| 2 CPU's en 4 GB geheugen, of meer | Tot [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs (10) draaien tegelijk, elk een container met zijn forks: dimensioneer hem daarvoor |
| 20 GB vrije schijfruimte | Het image `-rte-full` is ongeveer 3,3 GB, plus een nieuw image tijdens updates, de jobbestanden die de controller stuurt en de containers van de jobs |
| Docker, of Podman met zijn socket | De runner start de containers van de jobs daarmee |
| De tijd ingesteld via NTP | De tijden van de jobs worden met die van de controller vergeleken |

Python en ansible zijn op de host niet nodig: ze zitten in het image van de uitvoeringsomgeving, en de runner is één Go-binary.

**Docker**, op Ubuntu of Debian (andere distributies: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, op RHEL, Rocky of Alma Linux, met de socket waarmee de runner praat:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Schrijf met Podman in elke opdracht hieronder `sudo podman` voor `docker` en `sudo podman-compose` voor `docker compose`: de runner gebruikt de Podman van root via `/run/podman/podman.sock`, en dus de images die de Podman van root heeft. Stap 6 laat zien wat er verder verandert.

---

## 2. Netwerk en firewall

De runner en zijn jobs openen elke verbinding zelf. Niets bereikt de host van buitenaf:

| Van | Naar | Poort | Waarom |
|---|---|---|---|
| De container van de runner | De controller, op `CONTROLLER_URL` (via `HTTPS_PROXY` als die is ingesteld) | De poort van de controller, `443` achter de meeste proxy's | De socket waarover de jobs, hun bestanden en hun uitvoer gaan |
| De containers van de jobs, via de host | De beheerde hosts van datacenter 2 | ssh (`22`), WinRM, hun API's | De playbooks draaien vanaf hier |
| Docker of Podman op de host | `ghcr.io`, of je eigen registry | `443` | Om de images te pullen, tenzij ze uit een bestand komen (stap 4) |

Open geen inkomende poort voor de runner. Zijn `PORT` (`8000`) bedient alleen `/live` en `/ready`, voor de probes op deze host. De pulls zijn van de engine zelf, niet van de runner: een proxy daarvoor stel je in op Docker of Podman, niet in de instellingen van de runner.

De runner belt `CONTROLLER_URL` met `/api/v2/rte/socket` erachter, als WebSocket. Een reverse proxy voor de controller moet de upgrade voor dat pad doorgeven (zie [Runner-WebSockets](../production/reverse-proxy.html#runner-websockets)). Controleer vanaf hier of de controller antwoordt:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Mappen

Alles staat onder `/opt/af-rte`. De runner draait als de gebruiker `node` (uid 1000), dus zijn gegevens horen bij die uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Map | In de runner | Bevat |
|---|---|---|
| `data/` | `/app/dist/persistent` | De spool (`rte-spool`: de uitvoer en het einde van elke job tot de controller ze heeft opgeslagen), de jobbestanden die de controller stuurde (`rte-files`), een private CA |
| `data/ssh/` | `/home/node/.ssh` in elke job | De `known_hosts` van de playbooks, en een sleutelbestand als ze er een gebruiken |
| `data/ansible/` | `/etc/ansible/roles` en `/etc/ansible/collections` in elke job | Eigen rollen en collecties, gekoppeld in plaats van in het image ingebouwd |

Houd `data/` op de host: een herstarte runner verstuurt dan nog wat de controller nog niet had opgeslagen, en behoudt zijn cache van jobbestanden. De jobs krijgen de mappen `ssh` en `ansible` via [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), ingesteld in stap 5.

**ssh-sleutel.** De container van een job start leeg, dus de sleutel komt met de job mee: een SSH-referentie die zich aanmeldt met een **Privésleutel**, genoemd in de `ansibleCredentials` van het formulier, bereikt alleen het playbook van die job (zie [De privésleutel van een SSH-referentie](../credentials/types.html#an-ssh-credentials-private-key)). Geef de publieke helft aan de beheerde hosts, en bewaar hun hostsleutels hier, zodat ssh ze vertrouwt:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Een sleutel die als bestand wordt bewaard, zoals een Node-runner hem had, komt ook in `data/ssh/`, en elke job vindt hem in `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Geef daarna alles aan uid 1000, met een sleutel die alleen leesbaar is voor de eigenaar:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. De images

De host heeft twee images nodig: dat van de runner zelf, en de uitvoeringsomgeving waarin zijn jobs draaien.

| Image | Wat het is |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | De runner: één Go-binary op Alpine, zonder python of ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Een uitvoeringsomgeving: python, ansible-core en de collecties die de playbooks gebruiken (zie [Wat erin zit](images.html)) |

Voor elke job laat de runner de engine het image van de job pullen, alleen als de host het mist: een image dat al op de host staat, wordt gebruikt zoals het is. Het image van een job is dat wat zijn formulier noemt, anders de **Standaardimage** van zijn runnerpagina, anders de `RTE_IMAGE` van de runner (stap 5).

### Optie A: de gepubliceerde images
{: .no_toc }

Beide staan in de GitHub Container Registry, openbaar, zonder aanmelding. Neem dezelfde uitvoeringsomgeving als in datacenter 1. `:7` volgt de nieuwste release van 7, zoals de `:7` van de controller:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Een host zonder internettoegang haalt ze allebei, in één bestand, van een host die ze wel heeft:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Laad ook elk image dat de formulieren van datacenter 2 noemen: de `rte-core` van een formulier is `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, en een job waarvan de host het image mist, mislukt als de engine het niet kan pullen. Of push de images één keer naar je eigen registry met `docker tag` en `docker push`, en gebruik die namen in de volgende stappen.

### Optie B: je eigen uitvoeringsomgeving
{: .no_toc }

Als de playbooks van datacenter 2 collecties of python-bibliotheken nodig hebben die de gepubliceerde images missen (bijvoorbeeld die van VMware voor de vCenter van dit datacenter), bouw dan een uitvoeringsomgeving en push die naar een registry die deze host bereikt. Dat kan op twee manieren:

| Manier | Hoe | Hoe een job hem krijgt |
|---|---|---|
| In de Designer | Beschrijf hem onder **Uitvoeringsomgevingen**; een [builder](builder.html) bouwt hem en pusht hem naar een [registry](../registries.html) | Een formulier noemt hem met `executionEnvironment`, of de **Standaardimage** van de runnerpagina doet dat. De runner pullt hem met de aanmelding van de registry, verzegeld met de job meegestuurd |
| Een Dockerfile | Bouw op `ansibleforms-rte-core:7`, zoals hieronder, en push naar je eigen registry | Zijn naam als `RTE_IMAGE` (stap 5), voor elke job van deze runner waarvan het formulier geen image noemt |

Een Dockerfile met de collecties en python-bibliotheken van dit datacenter:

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

De runner pullt `RTE_IMAGE` zonder eigen aanmelding: doe bij een private registry één keer `docker login` en `docker pull` op deze host, en opnieuw na elke rebuild. Offline doe je `docker save` en `docker load` zoals in optie A. Zie [In de Designer](designer.html) en [Privé-images](job-image.html#private-images) voor de rest.

---

## 5. Instellingen

Een nieuw eigen [`RTE_TOKEN`](runner/settings.html#the-controller), minstens 16 tekens. Het is het wachtwoord van deze runner: de controller bewaart het in de AnsibleForms-referentie van de runner, en verzegelt er de geheimen van elke job mee.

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

| Variabele | Betekenis |
|---|---|
| `RTE_MODE` | `outbound`, de standaard: de runner belt de controller |
| `CONTROLLER_URL` | Het adres van de controller, `http://` of `https://`, met het basispad als dat er is |
| `RTE_NAME` | De naam van zijn runner. Niet ingesteld: `rte-<hostname>-<port>`, dat met de container verandert |
| `RTE_TOKEN` | Zijn eigen token, minstens 16 tekens. Bewaar het: de runner meldt zich er vanaf nu mee aan |
| `RTE_JOIN_TOKEN` | Optioneel: een jointoken, alleen gebruikt zolang zijn runner nog niet bestaat of op goedkeuring wacht |
| `RTE_IMAGE` | Het image van een job waarvoor formulier en runnerpagina er geen noemen. Niet ingesteld: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Patronen van de images die een job mag noemen, kommagescheiden. Leeg: elk image dat de controller stuurt |
| `RTE_JOB_MOUNTS` | Mappen die elke job krijgt, `runner path:job path`, alleen-lezen tenzij `:rw`. De runner vindt de hostmap achter zijn eigen pad |

Voeg deze toe als het netwerk ze nodig heeft:

| Variabele | Wanneer |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | De runner bereikt de controller via een proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Een host die in `NO_PROXY` staat (kommagescheiden, `.example.com` voor een domein) wordt rechtstreeks gebeld |
| `NODE_EXTRA_CA_CERTS` | Het certificaat van de controller komt van een private CA: zet het certificaat van de CA in `/opt/af-rte/data/certificates/ca.pem` en stel `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` in |
| `CONTROLLER_TLS_VERIFY` | `0` accepteert elk certificaat van de controller, ook een zelfondertekend. Alleen binnen één vertrouwd netwerk: gebruik liever `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | Standaard `notice`, `debug` terwijl je een probleem zoekt, `warning` of `error` voor minder |

Elke instelling die de runner leest, staat op [Instellingen](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` en `RTE_FILES` kunnen later ook op zijn runnerpagina worden ingesteld, net als zijn **Standaardimage**: een waarde daar gaat voor op de variabele (zie [Het tabblad Instellingen](../runners/runner-page.html#the-settings-tab)).

---

## 6. Hem starten

Een compose-bestand houdt de hele definitie naast de instellingen. De runner krijgt de socket van Docker, en de groep ervan om hem te openen:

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

Docker start hem na een herstart van de host opnieuw (`unless-stopped`), en het image controleert zichzelf met `ansibleforms-rte-runner health`. De socket geeft de runner de rechten van Docker op deze host: behandel de container van de runner met dezelfde zorg als die van de controller.

Met Podman hetzelfde bestand, met deze wijzigingen (zie [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` in `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` in plaats van de socket van Docker
- `DOCKER_GID` uit `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman heeft geen daemon die hem na een herstart start
- Met SELinux in enforcing-modus: `:Z` op `./data`, en `security_opt: [label=disable]` voor de socket

Zonder compose, dezelfde container in één opdracht:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Controleren op de host

De status van de container, zijn log en zijn gereedheid laten zien of de runner de controller heeft bereikt:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Het log toont hoe de runner start, de controller belt en verbinding maakt, elke regel na zijn tijd:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Zonder jointoken zegt nog een regel dat hij wacht, met de vingerafdruk van zijn token. Noteer die vingerafdruk: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` antwoordt `503` met `not connected to the controller` totdat de socket open is. De healthcheck zegt alleen dat het proces luistert.

---

## 8. Hem goedkeuren

Zonder jointoken heeft de runner gevraagd om lid te worden: **Verbindingen > Runners** toont een oranje melding boven de lijst, **1 Runner wacht op goedkeuring**. Open die, controleer dat de **Vingerafdruk** die uit het log van de runner is en dat **Modus** Uitgaand zegt, en klik dan op **Goedkeuren** (zie [Een runner goedkeuren](../runners/list.html#approving-a-runner)). Een aanvraag die niemand binnen 24 uur afhandelt, wordt verwijderd, en de runner vraagt het opnieuw wanneer hij de controller de volgende keer belt.

Met een jointoken wordt de runner meteen goedgekeurd en noemt zijn beschrijving het jointoken. In beide gevallen bewaart de controller het token van de runner in een nieuwe AnsibleForms-referentie, `rte-dc2-rte`, en meldt de runner zich vanaf dan aan met zijn eigen `RTE_TOKEN`: `RTE_JOIN_TOKEN` wordt niet meer gebruikt, en je kunt het uit `runner.env` verwijderen.

---

## 9. Controleren in AnsibleForms

Het item van de runner onder **Verbindingen > Runners** laat zien of hij verbonden is en in welke images zijn jobs draaien:

1. **Verbindingen > Runners** toont de runner `rte-dc2`, type AnsibleForms. Zet **Kolommen > Verbinding** aan om **Verbonden** in de lijst te zien
2. Open hem. Het tabblad **Instellingen** toont **Modus** Uitgaand en de badge **Verbinding** **Verbonden**; bij aanwijzen noemt die de controller-node die de socket vasthoudt, de release van de runner en hoeveel van zijn jobs draaien
3. Op hetzelfde tabblad blijft **Standaardimage** op **Zijn eigen image (RTE_IMAGE)**, of noemt een ander image voor de jobs van deze runner
4. Klik op **Verbinding testen**: dat zegt **Runner verbinding is OK**. Het roept niets aan: het leest welke controller-node de socket van de runner vasthoudt (`runner_leases`) en controleert het contract dat de runner sprak toen hij verbinding maakte
5. Geef hem een beschrijving, zoals *Datacenter 2*
6. Laat **Standaard** aan bij de runner van datacenter 1, tenzij elk playbookformulier zonder `runner:` in datacenter 2 moet draaien

De pagina **Status** toont de nieuwe runner met zijn versie, naast de andere.

---

## 10. Een eerste job

Bewijs het hele pad met een playbook dat niets wijzigt. Voeg `ping-dc2.yaml` toe aan de playbooks van de controller, zoals in datacenter 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Voeg daarna in de designer een formulier toe dat de nieuwe runner noemt, en de SSH-referentie van stap 3:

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

Start het. De uitvoer begint met `ok: [Running on runner rte-dc2 (outbound)]`, toont `pong` voor elke host, en de job eindigt met succes; zijn pagina toont het **Image** waarin hij draaide. Terwijl hij draait, toont `docker ps --filter label=ansibleforms.job` op de host de container van de job, en de runner verwijdert die container zodra de job is geëindigd.

De controller stuurt de playbookmap en de inventory met de job mee, en de runner bewaart ze op hun hash, zodat een ongewijzigde map nooit twee keer wordt verstuurd. Een map die groter is dan [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (standaard 512) wordt niet verstuurd: de job mislukt en zegt dat.

---

## 11. De formulieren ernaartoe sturen

Een formulier draait op de runner die het noemt, dus voeg dezelfde regel toe aan elk formulier voor datacenter 2, en zijn uitvoeringsomgeving als het er een nodig heeft:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Zie [Runners](../runners.html) voor de standaardrunner en de andere typen runners.

---

## Als er iets misgaat

De runner schrijft naar `docker logs` vanaf `notice`, ook een mislukte verbinding, met de oorzaak, elke 5 minuten herhaald zolang die duurt. Om meer te zien, stel je `LOG_LEVEL=debug` in `runner.env` in en voer je `docker compose up -d` opnieuw uit.

| Wat je ziet | Waar | Wat te doen |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` ontbreekt of is te kort in `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Stel `CONTROLLER_URL` in `runner.env` in |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` begint met `https://` (of `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Elk item van `RTE_JOB_MOUNTS` is `runner path:job path`, met een optionele `:ro` of `:rw` |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | Het netwerk van stap 2: `curl` de controller vanaf deze host, zijn DNS-naam, de proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Noem de private CA met `NODE_EXTRA_CA_CERTS` (stap 5) |
| `no runner socket at this address (HTTP 404 ...)`, of `the socket was not let through (HTTP 400 ...)` | `docker logs` | Een reverse proxy geeft de WebSocket op `/api/v2/rte/socket` niet door, of `CONTROLLER_URL` mist het basispad van de controller |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Geef ze in `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Er bestaat een runner `rte-dc2` met een ander token: geef de runner dat token (het wachtwoord van zijn referentie), of verwijder de runner zodat hij vraagt om lid te worden. Of het jointoken is onbekend, ingetrokken, verlopen of opgebruikt: maak een nieuw, of verwijder `RTE_JOIN_TOKEN` en keur de runner goed (stap 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | De runner `rte-dc2` bestaat en is goedgekeurd, en een jointoken kan hem geen nieuw token geven: gebruik het token van zijn referentie, of laat een admin het wijzigen |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Volgt op een weigering. Los de oorzaak op, en doe dan `docker restart af-runner-dc2` in plaats van te wachten |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Keur hem goed (stap 8). Hij is verbonden, maar krijgt tot dan geen job |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | De controller en de runner draaien releases van een ander [contract](images.html#the-contract): werk de runner bij naar de release van de controller (zie Bijwerken) |
| **Niet verbonden**, of **Verbinding testen** zegt *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | De controller | Geen enkele controller-node houdt zijn socket vast: de runner is gestopt, of kan de controller niet bereiken. Lees zijn `docker logs` |
| Een job wacht, en mislukt dan met *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | De uitvoer van de job | De runner was niet verbonden terwijl de job wachtte |
| `[ERROR]: the job's container could not start: ... permission denied` | De uitvoer van de job | De runner kan de socket van de engine niet openen: geef hem de groep van de socket (`DOCKER_GID`, stap 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | De uitvoer van de job | De engine bereikt de registry niet: laad het image op de host (stap 4), stel de proxy van de engine in, of meld je aan bij de registry |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | De uitvoer van de job | Voeg een patroon voor dat image toe aan `RTE_IMAGES_ALLOWED`, of noem een image dat hij toestaat |
| `[ERROR]: Failed to get ansible credentials` | De uitvoer van de job | De `ansibleCredentials` van het formulier noemt een referentie die niet bestaat, of die de gebruiker niet mag gebruiken |
| `UNREACHABLE` voor de beheerde hosts | De uitvoer van de job | ssh vanaf deze host: de sleutel van de referentie op de hosts, `known_hosts` in `data/ssh` (stap 3), de firewall naar de hosts |

Aan de kant van de controller verschijnt een geweigerde runner in het log van de controller als `Refused a runner socket from <address>: <why>`.

---

## Bijwerken

Als de controller naar een nieuwe release gaat, volg die dan ook op deze host. Een runner met hetzelfde contract blijft in de tussentijd werken; als een release het contract wijzigt, zeggen de release notes dat (zie [Het contract](images.html#the-contract)). Met `:7` in `compose.yml` en `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Een lopende job gaat in de tussentijd door in zijn container: de nieuwe container van de runner, met dezelfde hostnaam, vindt hem en volgt hem opnieuw (`job <n>'s container is still there: following it again`). Doe offline eerst `docker load` met de nieuwe images (stap 4) vóór `docker compose up -d`. Bouw ook een eigen uitvoeringsomgeving bij elke release opnieuw: **Opnieuw bouwen** in de Designer, of opnieuw `docker build` en `docker push`.

---

## Terugdraaien

Stop de runner, en verwijder de containers die zijn jobs hebben achtergelaten, als die er zijn:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

De socket sluit, en de runner toont meteen **Niet verbonden**: geen enkele controller-node houdt zijn socket nog vast (`runner_leases`). Een host die verdwijnt zonder hem te sluiten, toont binnen ongeveer een minuut **Niet verbonden**, zodra de controller-node niets meer op de socket hoort. De runner blijft: een runner die via een socket lid is geworden, wordt nooit vanzelf verwijderd. Verwijder hem onder **Verbindingen > Runners**, en zijn referentie `rte-dc2-rte` onder **Verbindingen > Inloggegevens**. Verwijder eerst de regel `runner:` uit de formulieren die hem noemden: tot dan wachten hun jobs op de runner, tot `RTE_QUEUE_MINUTES`, en mislukken ze.

---

## Meer capaciteit in datacenter 2

Herhaal stap 1 tot en met 9 op meer hosts van datacenter 2, elk met een eigen `RTE_NAME` en `RTE_TOKEN`, zoals `rte-dc2-b`: elk wordt lid als eigen runner en draait tot [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs op zijn eigen engine. Een formulier kiest er een met `runner:`. Twee runners met dezelfde `RTE_NAME` delen het werk niet: de tweede neemt de socket van de eerste over (zie [Meerdere runners](several.html#several-runners)).

---

## Nog op de Node-runner

Vóór de AnsibleForms-runner zette dit runbook een Node-runner op: het image `ansibleforms-rte-full:7` zelf, gestart met `rte.env`, met zijn playbooks binnen die container. Hij werkt in heel 7.x en wordt in 8.0 verwijderd: [De Node-runner](run.html) beschrijft hem.

Om zo'n host over te zetten, wacht je tot er geen playbook meer op draait, stop je hem met `docker compose down` in `/opt/af-rte`, en volg je dan stap 4 tot en met 7 in dezelfde map, met de `RTE_NAME` en `RTE_TOKEN` van zijn `rte.env`: de runner behoudt zijn item en hoeft niet opnieuw te worden goedgekeurd. Een Node-runner die nog in databasemodus draait, gaat eerst naar uitgaand, zoals [Database (verouderd)](modes.html#database-deprecated) laat zien.
