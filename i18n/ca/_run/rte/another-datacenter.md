---
layout: default
title: Un altre centre de dades
parent: Runner d'AnsibleForms
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Un runner en un altre centre de dades
{: .no_toc }

Un runbook: d'un host buit d'un segon centre de dades a la primera tasca
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Per a administradors: quan els hosts gestionats d'un segon centre de dades s'han de gestionar des d'un runner d'aquell centre de dades, no des del primer.

{: .note }
> **El camí fàcil.** L'[instal·lador](../installation/installer.html#a-runner) fa tots els passos de més avall a l'host del runner amb una sola ordre:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Afegeix `--join afj_...` perquè s'aprovi a l'instant. Aquest runbook fa el mateix a mà amb Docker o Podman, perquè puguis veure cada part i adaptar-la al teu centre de dades.

---

## Què tindràs al final

El controlador, el seu worker i la seva base de dades es queden on són, al centre de dades 1. El centre de dades 2 rep un host que executa el [runner d'AnsibleForms](runner/) en mode sortint (`RTE_MODE=outbound`, vegeu [Modes](modes.html#outbound)): truca al controlador per HTTPS, manté un WebSocket obert, s'uneix com a runner propi, i executa cada tasca dels formularis que el nomenen en un contenidor nou propi, contra els hosts gestionats del centre de dades 2.

| On | Què s'hi executa | Parla amb |
|---|---|---|
| Centre de dades 1 | Els nodes del controlador, el worker, la base de dades (com fins ara) | Res de nou: rep el sòcol del runner a la seva adreça HTTPS habitual |
| Centre de dades 2, l'host del runner | Docker o Podman, i el contenidor del runner | El controlador a `CONTROLLER_URL` per HTTPS, i el sòcol del motor en aquest host |
| Centre de dades 2, el contenidor d'una tasca | Un per tasca, de la imatge d'un [entorn d'execució](../runtime-environments.html), eliminat en acabar | Els hosts gestionats del centre de dades 2 |

El runner no té cap credencial de base de dades ni cap `ENCRYPTION_SECRET`, només un token propi. Res no s'hi connecta, així que no necessita cap port obert, ni cap nom DNS, ni cap certificat. El controlador envia els playbooks, els inventaris i les credencials de la tasca, segellats, amb cada tasca (`RTE_FILES=transfer`, el predeterminat), així que l'host no en necessita cap còpia ni cap disc compartit.

Totes les ordres de més avall s'executen a l'host del runner com a usuari amb `sudo`, tret que s'indiqui el contrari. Calen uns 20 minuts.

---

## 0. Abans de començar

Recull això:

| Què | D'on surt |
|---|---|
| L'adreça del controlador | `CONTROLLER_URL`: l'adreça que la gent obre en un navegador, com ara `https://forms.example.com`, amb el seu camí base si en té |
| El certificat del controlador | Signat per una CA pública, per una CA privada (en necessites el certificat, pas 5), o autosignat |
| Un proxy | L'`HTTPS_PROXY` que fa servir aquest centre de dades per arribar al centre de dades 1, si n'hi ha |
| El nom del runner | El seu nom a **Connexions > Runners**, el que els formularis nomenen amb `runner:`, com ara `rte-dc2`: lletres, xifres i `_ . : @ -` |
| Un token d'unió | Opcional: un [token d'unió](../runners/list.html#join-tokens) (`afj_...`) aprova el runner a l'instant. Sense, l'aprova un admin (pas 8) |
| L'accés ssh | Una credencial SSH a **Connexions > Credencials** amb la clau amb què inicien sessió els playbooks (pas 3) |
| Les imatges | D'on les obté aquest host: `ghcr.io`, un registre propi o fitxers portats d'un altre host (pas 4) |

Fes servir un controlador amb la 7.9.0 o posterior: des d'aquesta versió tria la imatge de cada tasca (vegeu [Una imatge per tasca](job-image.html)). Per crear un token d'unió només per a aquest runner, un admin crida l'API una vegada (vegeu [Tokens d'unió](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Preparar l'host

El runner inicia un contenidor per tasca a través del sòcol del motor, així que l'host necessita un motor de contenidors i res més.

| Cal | Per què |
|---|---|
| Linux en **x86_64** (amd64) o **aarch64** (arm64) | La imatge del runner i les imatges de l'RTE es publiquen per a totes dues |
| 2 CPU i 4 GB de memòria, o més | S'executen alhora fins a [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) tasques (10), cadascuna un contenidor amb els seus forks: dimensiona'l per a elles |
| 20 GB de disc lliure | La imatge `-rte-full` fa uns 3,3 GB, més una de nova durant les actualitzacions, els fitxers de tasca que envia el controlador i els contenidors de les tasques |
| Docker, o Podman amb el seu sòcol | El runner hi inicia els contenidors de les tasques |
| L'hora sincronitzada per NTP | Les hores de les tasques es comparen amb les del controlador |

L'host no necessita python ni ansible: són a la imatge de l'entorn d'execució, i el runner és un sol binari de Go.

**Docker**, a Ubuntu o Debian (altres distribucions: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, a RHEL, Rocky o Alma Linux, amb el sòcol amb què parla el runner:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Amb Podman, escriu `sudo podman` en lloc de `docker` i `sudo podman-compose` en lloc de `docker compose` a totes les ordres de més avall: el runner fa servir el Podman de root a través de `/run/podman/podman.sock`, i per tant les imatges que té el Podman de root. El pas 6 mostra què més canvia.

---

## 2. Xarxa i tallafocs

El runner i les seves tasques obren elles mateixes totes les connexions. Res no arriba a l'host des de fora:

| Des de | Cap a | Port | Per què |
|---|---|---|---|
| El contenidor del runner | El controlador, a `CONTROLLER_URL` (a través d'`HTTPS_PROXY` si està definit) | El port del controlador, `443` darrere de la majoria de proxies | El sòcol per on passen les tasques, els seus fitxers i la seva sortida |
| Els contenidors de les tasques, a través de l'host | Els hosts gestionats del centre de dades 2 | ssh (`22`), WinRM, les seves API | Els playbooks s'executen des d'aquí |
| Docker o Podman a l'host | `ghcr.io`, o el teu propi registre | `443` | Per descarregar les imatges, tret que vinguin d'un fitxer (pas 4) |

No obris cap port d'entrada per al runner. El seu `PORT` (`8000`) només serveix `/live` i `/ready`, per a les sondes d'aquest host. Les descàrregues són del motor, no del runner: un proxy per a elles es defineix a Docker o Podman, no als ajustos del runner.

El runner truca a `CONTROLLER_URL` amb `/api/v2/rte/socket` afegit, com a WebSocket. Un proxy invers davant del controlador ha de deixar passar l'upgrade en aquest camí (vegeu [WebSockets dels runners](../production/reverse-proxy.html#runner-websockets)). Comprova des d'aquí que el controlador respon:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Carpetes

Tot és sota `/opt/af-rte`. El runner s'executa com l'usuari `node` (uid 1000), així que les seves dades pertanyen a aquest uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Carpeta | Al runner | Conté |
|---|---|---|
| `data/` | `/app/dist/persistent` | L'spool (`rte-spool`: la sortida i el final de cada tasca fins que el controlador els ha desat), els fitxers de tasca que ha enviat el controlador (`rte-files`), una CA privada |
| `data/ssh/` | `/home/node/.ssh` a cada tasca | El `known_hosts` dels playbooks, i un fitxer de clau si en fan servir un |
| `data/ansible/` | `/etc/ansible/roles` i `/etc/ansible/collections` a cada tasca | Rols i col·leccions propis, muntats en lloc d'incloure'ls a la imatge |

Mantén `data/` a l'host: un runner reiniciat encara envia el que el controlador no havia desat, i conserva la seva memòria cau de fitxers de tasca. Les tasques reben les carpetes `ssh` i `ansible` a través de [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), definit al pas 5.

**Clau ssh.** El contenidor d'una tasca comença buit, així que la clau arriba amb la tasca: una credencial SSH que inicia sessió amb una **Clau privada**, nomenada a l'`ansibleCredentials` del formulari, només arriba al playbook d'aquella tasca (vegeu [La clau privada d'una credencial SSH](../credentials/types.html#an-ssh-credentials-private-key)). Dona'n la part pública als hosts gestionats, i desa aquí les seves claus d'host, perquè ssh s'hi refiï:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Una clau desada com a fitxer, com la tenia un runner de Node, també va a `data/ssh/`, i cada tasca la troba a `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Després dona-ho tot a l'uid 1000, amb la clau llegible només pel seu propietari:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Les imatges

L'host necessita dues imatges: la del mateix runner, i l'entorn d'execució on corren les seves tasques.

| Imatge | Què és |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | El runner: un sol binari de Go sobre Alpine, sense python ni ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Un entorn d'execució: python, ansible-core i les col·leccions que fan servir els playbooks (vegeu [Què hi ha dins](images.html)) |

Abans de cada tasca el runner fa que el motor descarregui la imatge de la tasca, només quan l'host no la té: una imatge que ja és a l'host es fa servir tal com és. La imatge d'una tasca és la que nomena el seu formulari, si no la **Imatge per defecte** de la pàgina del seu runner, i si no l'`RTE_IMAGE` del runner (pas 5).

### Opció A: les imatges publicades
{: .no_toc }

Totes dues són al GitHub Container Registry, públiques, sense necessitat d'iniciar sessió. Agafa el mateix entorn d'execució que al centre de dades 1. `:7` segueix la darrera versió 7, igual que el `:7` del controlador:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Un host sense accés a internet obté totes dues d'un que les té, en un sol fitxer:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Carrega també cada imatge que nomenen els formularis del centre de dades 2: l'`rte-core` d'un formulari és `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, i una tasca la imatge de la qual l'host no té falla quan el motor no la pot descarregar. O puja les imatges una vegada al teu propi registre amb `docker tag` i `docker push`, i fes servir aquests noms als passos següents.

### Opció B: el teu propi entorn d'execució
{: .no_toc }

Quan els playbooks del centre de dades 2 necessiten col·leccions o biblioteques de python que les imatges publicades no tenen (les de VMware per al vCenter d'aquest centre de dades, per exemple), construeix un entorn d'execució i puja'l a un registre on arribi aquest host. Hi ha dues maneres:

| Manera | Com | Com l'obté una tasca |
|---|---|---|
| Al Dissenyador | Descriu-lo a **Entorns d'execució**; un [builder](builder.html) el construeix i el puja a un [registre](../registries.html) | Un formulari el nomena amb `executionEnvironment`, o ho fa la **Imatge per defecte** de la pàgina del runner. El runner el descarrega amb l'inici de sessió del registre, enviat segellat amb la tasca |
| Un Dockerfile | Construeix sobre `ansibleforms-rte-core:7`, com a sota, i puja'l al teu propi registre | El seu nom com a `RTE_IMAGE` (pas 5), per a cada tasca d'aquest runner el formulari de la qual no nomena cap imatge |

Un Dockerfile amb les col·leccions i les biblioteques de python d'aquest centre de dades:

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

El runner descarrega `RTE_IMAGE` sense un inici de sessió propi: des d'un registre privat, fes-ne `docker login` i `docker pull` en aquest host una vegada, i de nou després de cada reconstrucció. Sense connexió, fes-ne `docker save` i `docker load` com a l'opció A. Vegeu [Al Dissenyador](designer.html) i [Imatges privades](job-image.html#private-images) per a la resta.

---

## 5. Ajustos

Un [`RTE_TOKEN`](runner/settings.html#the-controller) nou i propi, d'almenys 16 caràcters. És la contrasenya d'aquest runner: el controlador el conserva a la credencial AnsibleForms del runner, i hi segella els secrets de cada tasca.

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

| Variable | Significat |
|---|---|
| `RTE_MODE` | `outbound`, el predeterminat: el runner truca al controlador |
| `CONTROLLER_URL` | L'adreça del controlador, `http://` o `https://`, amb el seu camí base si en té |
| `RTE_NAME` | El nom del seu runner. Si no es defineix: `rte-<hostname>-<port>`, que canvia amb el contenidor |
| `RTE_TOKEN` | El seu propi token, d'almenys 16 caràcters. Conserva'l: el runner hi inicia sessió a partir d'ara |
| `RTE_JOIN_TOKEN` | Opcional: un token d'unió, que només es fa servir mentre el seu runner encara no existeix o espera aprovació |
| `RTE_IMAGE` | La imatge d'una tasca el formulari i la pàgina de runner de la qual no en nomenen cap. Si no es defineix: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Patrons de les imatges que pot nomenar una tasca, separats per comes. Buit: qualsevol imatge que enviï el controlador |
| `RTE_JOB_MOUNTS` | Carpetes que rep cada tasca, `runner path:job path`, de només lectura tret de `:rw`. El runner troba la carpeta de l'host darrere del seu propi camí |

Afegeix aquests quan la xarxa els necessiti:

| Variable | Quan |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | El runner arriba al controlador a través d'un proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Un host llistat a `NO_PROXY` (separats per comes, `.example.com` per a un domini) es truca directament |
| `NODE_EXTRA_CA_CERTS` | El certificat del controlador ve d'una CA privada: posa el certificat de la CA a `/opt/af-rte/data/certificates/ca.pem` i defineix `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` accepta qualsevol certificat del controlador, un d'autosignat inclòs. Només dins d'una xarxa de confiança: millor `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` per defecte, `debug` mentre busques un problema, `warning` o `error` per a menys |

Tots els ajustos que llegeix el runner són a [Configuració](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` i `RTE_FILES` també es poden definir més endavant a la seva pàgina de runner, com la seva **Imatge per defecte**: un valor allà guanya a la variable (vegeu [La pestanya Configuració](../runners/runner-page.html#the-settings-tab)).

---

## 6. Iniciar-lo

Un fitxer compose manté tota la definició al costat dels ajustos. El runner rep el sòcol de Docker, i el seu grup per obrir-lo:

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

Docker el torna a iniciar després d'un reinici (`unless-stopped`), i la imatge es comprova ella mateixa amb `ansibleforms-rte-runner health`. El sòcol dona al runner els drets de Docker en aquest host: tracta el contenidor del runner amb la mateixa cura que el del controlador.

Amb Podman, el mateix fitxer amb aquests canvis (vegeu [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` a `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` en lloc del sòcol de Docker
- `DOCKER_GID` a partir de `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman no té cap dimoni que l'iniciï després d'un reinici
- Amb SELinux en mode enforcing: `:Z` a `./data`, i `security_opt: [label=disable]` per al sòcol

Sense compose, el mateix contenidor amb una sola ordre:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Comprovar-lo a l'host

L'estat del contenidor, el seu registre i la seva disponibilitat indiquen si el runner ha arribat al controlador:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

El registre mostra com el runner arrenca, truca al controlador i s'hi connecta, cada línia després de la seva hora:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Sense token d'unió, una línia més indica que espera, amb l'empremta del seu token. Anota't aquesta empremta: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` respon `503` amb `not connected to the controller` fins que el sòcol està obert. El healthcheck només indica que el procés escolta.

---

## 8. Aprovar-lo

Sense token d'unió, el runner ha demanat unir-se: **Connexions > Runners** mostra un avís taronja damunt de la llista, **1 Runner espera aprovació**. Obre'l, comprova que l'**Empremta** és la del registre del runner i que el **Mode** diu Sortint, i després fes clic a **Aprova** (vegeu [Aprovar un runner](../runners/list.html#approving-a-runner)). Una sol·licitud que ningú no gestiona en 24 hores s'elimina, i el runner ho torna a demanar el proper cop que truca al controlador.

Amb un token d'unió, el runner s'aprova a l'instant i la seva descripció nomena el token d'unió. En tots dos casos el controlador conserva el token del runner en una credencial AnsibleForms nova, `rte-dc2-rte`, i el runner hi inicia sessió amb el seu propi `RTE_TOKEN` a partir d'aleshores: `RTE_JOIN_TOKEN` ja no es fa servir, i el pots treure de `runner.env`.

---

## 9. Comprovar-lo a AnsibleForms

L'entrada del runner a **Connexions > Runners** mostra si està connectat i en quines imatges corren les seves tasques:

1. **Connexions > Runners** llista el runner `rte-dc2`, de tipus AnsibleForms. Activa **Columnes > Connexió** per veure **Connectat** a la llista
2. Obre'l. La seva pestanya **Configuració** mostra el **Mode** Sortint i la insígnia de **Connexió** **Connectat**; en passar-hi el punter nomena el node del controlador que té el sòcol, la versió del runner i quantes de les seves tasques s'executen
3. A la mateixa pestanya, **Imatge per defecte** es queda a **La seva pròpia imatge (RTE_IMAGE)**, o nomena una altra imatge per a les tasques d'aquest runner
4. Fes clic a **Prova la connexió**: diu **La connexió amb el runner és correcta**. No crida res: llegeix quin node del controlador té el sòcol del runner (`runner_leases`) i comprova el contracte que el runner ha parlat en connectar-se
5. Dona-li una descripció, com ara *Centre de dades 2*
6. Deixa **És el predeterminat** al runner del centre de dades 1, tret que tots els formularis de playbook sense `runner:` s'hagin d'executar al centre de dades 2

La pàgina **Estat** llista el runner nou amb la seva versió, al costat dels altres.

---

## 10. Una primera tasca

Prova tot el camí amb un playbook que no canviï res. Afegeix `ping-dc2.yaml` als playbooks del controlador, com al centre de dades 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Després afegeix al dissenyador un formulari que nomeni el runner nou, i la credencial SSH del pas 3:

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

Llança'l. La sortida comença amb `ok: [Running on runner rte-dc2 (outbound)]`, mostra `pong` per a cada host, i la tasca acaba amb èxit; la seva pàgina mostra la **Imatge** on s'ha executat. Mentre s'executa, `docker ps --filter label=ansibleforms.job` a l'host llista el contenidor de la tasca, i el runner elimina aquest contenidor un cop la tasca ha acabat.

El controlador envia la carpeta de playbooks i l'inventari amb la tasca, i el runner els conserva pel seu hash, de manera que una carpeta sense canvis no s'envia mai dues vegades. Una carpeta més gran que [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 per defecte) no s'envia: la tasca falla i ho indica.

---

## 11. Enviar-li els formularis

Un formulari s'executa al runner que nomena, així que afegeix la mateixa línia a cada formulari per al centre de dades 2, i el seu entorn d'execució si en necessita un:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Vegeu [Runners](../runners.html) per al runner predeterminat i els altres tipus de runner.

---

## Quan alguna cosa falla

El runner escriu a `docker logs` a partir de `notice`, una trucada fallida inclosa, amb la seva causa, repetida cada 5 minuts mentre dura. Per veure'n més, defineix `LOG_LEVEL=debug` a `runner.env` i torna a executar `docker compose up -d`.

| Què veus | On | Què cal fer |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | Falta `RTE_TOKEN` a `runner.env` o és massa curt |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Defineix `CONTROLLER_URL` a `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` comença per `https://` (o `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Cada entrada d'`RTE_JOB_MOUNTS` és `runner path:job path`, amb un `:ro` o `:rw` opcional |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | La xarxa del pas 2: fes `curl` al controlador des d'aquest host, el seu nom DNS, el proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Indica la CA privada amb `NODE_EXTRA_CA_CERTS` (pas 5) |
| `no runner socket at this address (HTTP 404 ...)`, o `the socket was not let through (HTTP 400 ...)` | `docker logs` | Un proxy invers no deixa passar el WebSocket a `/api/v2/rte/socket`, o a `CONTROLLER_URL` li falta el camí base del controlador |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Indica-les a `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Ja existeix un runner `rte-dc2` amb un altre token: dona al runner aquest token (la contrasenya de la seva credencial), o suprimeix el runner perquè demani unir-se. O el token d'unió és desconegut, revocat, caducat o esgotat: crea'n un de nou, o treu `RTE_JOIN_TOKEN` i aprova el runner (pas 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | El runner `rte-dc2` existeix i està aprovat, i un token d'unió no li pot donar un token nou: fes servir el token de la seva credencial, o demana a un admin que el canviï |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Ve després d'un rebuig. Corregeix-ne la causa, i després `docker restart af-runner-dc2` en lloc d'esperar |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Aprova'l (pas 8). Està connectat, però fins aleshores no rep cap tasca |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | El controlador i el runner executen versions d'un altre [contracte](images.html#the-contract): actualitza el runner a la versió del controlador (vegeu Actualitzar-lo) |
| **No connectat**, o **Prova la connexió** diu *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | El controlador | Cap node del controlador no té el seu sòcol: el runner està aturat, o no arriba al controlador. Llegeix els seus `docker logs` |
| Una tasca espera i després falla amb *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | La sortida de la tasca | El runner no estava connectat mentre la tasca esperava |
| `[ERROR]: the job's container could not start: ... permission denied` | La sortida de la tasca | El runner no pot obrir el sòcol del motor: dona-li el grup del sòcol (`DOCKER_GID`, pas 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | La sortida de la tasca | El motor no arriba al registre: carrega la imatge a l'host (pas 4), defineix el proxy del motor o inicia sessió al registre |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | La sortida de la tasca | Afegeix un patró per a aquella imatge a `RTE_IMAGES_ALLOWED`, o nomena una imatge que permeti |
| `[ERROR]: Failed to get ansible credentials` | La sortida de la tasca | L'`ansibleCredentials` del formulari nomena una credencial que no existeix, o que l'usuari no pot fer servir |
| `UNREACHABLE` per als hosts gestionats | La sortida de la tasca | L'ssh des d'aquest host: la clau de la credencial als hosts, el `known_hosts` a `data/ssh` (pas 3), el tallafocs cap als hosts |

A la banda del controlador, un runner rebutjat apareix al registre del controlador com a `Refused a runner socket from <address>: <why>`.

---

## Actualitzar-lo

Quan el controlador passa a una versió nova, segueix-la també en aquest host. Mentrestant, un runner del mateix contracte continua funcionant; quan una versió canvia el contracte, les seves notes de versió ho diuen (vegeu [El contracte](images.html#the-contract)). Amb `:7` a `compose.yml` i a `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Mentrestant, una tasca en execució continua al seu contenidor: el contenidor nou del runner, amb el mateix nom d'host, la troba i la torna a seguir (`job <n>'s container is still there: following it again`). Sense connexió, fes `docker load` de les imatges noves (pas 4) abans de `docker compose up -d`. Torna a construir també a cada versió un entorn d'execució propi: **Recompila-los** al Dissenyador, o de nou `docker build` i `docker push`.

---

## Revertir-lo

Atura el runner, i elimina els contenidors que hagin deixat les seves tasques, si n'hi ha:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

El sòcol es tanca, i el runner mostra **No connectat** a l'instant: cap node del controlador no té ja el seu sòcol (`runner_leases`). Un host que desapareix sense tancar-lo mostra **No connectat** en un minut aproximadament, quan el node del controlador no sent res pel sòcol. El runner es queda: un runner que s'ha unit per un sòcol no s'elimina mai tot sol. Suprimeix-lo a **Connexions > Runners**, i la seva credencial `rte-dc2-rte` a **Connexions > Credencials**. Primer treu la línia `runner:` dels formularis que el nomenaven: fins aleshores les seves tasques esperen el runner, fins a `RTE_QUEUE_MINUTES`, i fallen.

---

## Més capacitat al centre de dades 2

Repeteix els passos de l'1 al 9 en més hosts del centre de dades 2, cadascun amb el seu propi `RTE_NAME` i `RTE_TOKEN`, com ara `rte-dc2-b`: cadascun s'uneix com a runner propi i executa fins a [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) tasques al seu propi motor. Un formulari en tria un amb `runner:`. Dos runners amb el mateix `RTE_NAME` no es reparteixen la feina: el segon pren el sòcol al primer (vegeu [Diversos runners](several.html#several-runners)).

---

## Encara amb el runner de Node

Abans del runner d'AnsibleForms, aquest runbook configurava un runner de Node: la mateixa imatge `ansibleforms-rte-full:7`, iniciada amb `rte.env`, amb els seus playbooks executant-se dins d'aquell contenidor. Funciona durant tota la 7.x i s'elimina a la 8.0: [El runner de Node](run.html) el descriu.

Per passar un host d'aquests, espera que no s'hi executi cap playbook, atura'l amb `docker compose down` a `/opt/af-rte`, i després segueix els passos 4 a 7 a la mateixa carpeta, amb l'`RTE_NAME` i l'`RTE_TOKEN` del seu `rte.env`: el runner conserva la seva entrada i no necessita cap aprovació nova. Un runner de Node encara en mode base de dades passa primer a sortint, com mostra [Base de dades (obsolet)](modes.html#database-deprecated).
