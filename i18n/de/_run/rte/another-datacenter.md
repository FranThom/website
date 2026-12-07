---
layout: default
title: Anderes Rechenzentrum
parent: AnsibleForms-Runner
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Ein Runner in einem anderen Rechenzentrum
{: .no_toc }

Ein Runbook: vom leeren Host im zweiten Rechenzentrum zum ersten Job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Für Administratoren: wenn die verwalteten Hosts eines zweiten Rechenzentrums von einem Runner in diesem Rechenzentrum aus erreicht werden sollen, nicht vom ersten aus.

{: .note }
> **Der einfache Weg.** Das [Installationsprogramm](../installation/installer.html#a-runner) erledigt jeden der folgenden Schritte auf dem Runner-Host mit einem Befehl:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Mit `--join afj_...` wird er sofort freigegeben. Dieses Runbook macht dasselbe von Hand mit Docker oder Podman, damit Sie jeden Teil davon sehen und an Ihr Rechenzentrum anpassen können.

---

## Was Sie am Ende haben

Der Controller, sein Worker und seine Datenbank bleiben, wo sie sind, in Rechenzentrum 1. Rechenzentrum 2 erhält einen Host, der den [AnsibleForms-Runner](runner/) im ausgehenden Modus betreibt (`RTE_MODE=outbound`, siehe [Modi](modes.html#outbound)): Er wählt sich über HTTPS beim Controller ein, hält einen WebSocket offen, tritt als eigener Runner bei und führt jeden Job der Formulare, die ihn nennen, in einem frischen eigenen Container aus, gegen die verwalteten Hosts von Rechenzentrum 2.

| Wo | Was dort läuft | Spricht mit |
|---|---|---|
| Rechenzentrum 1 | Die Controller-Knoten, der Worker, die Datenbank (wie bisher) | Nichts Neues: Es nimmt den Socket des Runners unter seiner üblichen HTTPS-Adresse an |
| Rechenzentrum 2, der Runner-Host | Docker oder Podman und der Container des Runners | Den Controller unter `CONTROLLER_URL` über HTTPS und den Socket der Engine auf diesem Host |
| Rechenzentrum 2, der Container eines Jobs | Einer pro Job, aus dem Image einer [Ausführungsumgebung](../runtime-environments.html), an seinem Ende entfernt | Die verwalteten Hosts von Rechenzentrum 2 |

Der Runner hält keine Datenbank-Anmeldedaten und kein `ENCRYPTION_SECRET`, nur ein eigenes Token. Nichts verbindet sich mit ihm, daher braucht er keinen offenen Port, keinen DNS-Namen und kein Zertifikat. Der Controller sendet die Playbooks, die Inventare und die Anmeldedaten des Jobs versiegelt mit jedem Job (`RTE_FILES=transfer`, der Standard), sodass der Host keine Kopie davon und keine gemeinsame Festplatte braucht.

Jeder der folgenden Befehle läuft auf dem Runner-Host als Benutzer mit `sudo`, sofern nicht anders angegeben. Es dauert etwa 20 Minuten.

---

## 0. Bevor Sie beginnen

Sammeln Sie Folgendes:

| Was | Woher es kommt |
|---|---|
| Die Adresse des Controllers | `CONTROLLER_URL`: die Adresse, die Benutzer im Browser öffnen, etwa `https://forms.example.com`, mit ihrem Basispfad, falls sie einen hat |
| Das Zertifikat des Controllers | Von einer öffentlichen CA signiert, von einer privaten CA (Sie brauchen deren Zertifikat, Schritt 5) oder selbstsigniert |
| Ein Proxy | Der `HTTPS_PROXY`, über den dieses Rechenzentrum Rechenzentrum 1 erreicht, falls vorhanden |
| Der Name des Runners | Sein Name unter **Verbindungen > Runner**, den Formulare mit `runner:` nennen, etwa `rte-dc2`: Buchstaben, Ziffern und `_ . : @ -` |
| Ein Beitrittstoken | Optional: Ein [Beitrittstoken](../runners/list.html#join-tokens) (`afj_...`) gibt den Runner sofort frei. Ohne eines gibt ein Admin ihn frei (Schritt 8) |
| Die SSH-Anmeldung | SSH-Anmeldedaten unter **Verbindungen > Anmeldedaten** mit dem Schlüssel, mit dem sich die Playbooks anmelden (Schritt 3) |
| Die Images | Woher dieser Host sie bekommt: `ghcr.io`, eine eigene Registry oder mitgebrachte Dateien (Schritt 4) |

Verwenden Sie einen Controller ab 7.9.0: Ab diesem Release wählt er das Image jedes Jobs (siehe [Ein Image pro Job](job-image.html)). Um ein Beitrittstoken für genau diesen Runner zu erstellen, ruft ein Admin einmal die API auf (siehe [Beitrittstoken](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Den Host vorbereiten

Der Runner startet über den Socket der Engine einen Container für jeden Job, daher braucht der Host eine Container-Engine und sonst nichts.

| Bedarf | Warum |
|---|---|
| Linux auf **x86_64** (amd64) oder **aarch64** (arm64) | Das Image des Runners und die EE-Images werden für beide veröffentlicht |
| 2 CPUs und 4 GB Speicher oder mehr | Bis zu [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) Jobs (10) laufen gleichzeitig, jeder ein Container mit seinen Forks: Dimensionieren Sie ihn dafür |
| 20 GB freier Festplattenplatz | Das Image `-rte-full` ist etwa 3,3 GB groß, dazu ein neues während Updates, die Jobdateien, die der Controller sendet, und die Container der Jobs |
| Docker oder Podman mit seinem Socket | Der Runner startet darüber die Container der Jobs |
| Die Uhrzeit per NTP gestellt | Die Zeiten der Jobs werden mit denen des Controllers verglichen |

Python und Ansible braucht der Host nicht: Sie sind im Image der Ausführungsumgebung, und der Runner ist eine einzige Go-Binärdatei.

**Docker**, auf Ubuntu oder Debian (andere Distributionen: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, auf RHEL, Rocky oder Alma Linux, mit dem Socket, mit dem der Runner spricht:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Schreiben Sie mit Podman in jedem der folgenden Befehle `sudo podman` statt `docker` und `sudo podman-compose` statt `docker compose`: Der Runner verwendet das Podman von root über `/run/podman/podman.sock` und damit die Images, die das Podman von root hält. Schritt 6 zeigt, was sich sonst ändert.

---

## 2. Netzwerk und Firewall

Der Runner und seine Jobs öffnen jede Verbindung selbst. Von außen erreicht den Host nichts:

| Von | Nach | Port | Warum |
|---|---|---|---|
| Der Container des Runners | Den Controller, unter `CONTROLLER_URL` (über `HTTPS_PROXY`, falls gesetzt) | Der Port des Controllers, `443` hinter den meisten Proxys | Der Socket, über den die Jobs, ihre Dateien und ihre Ausgabe laufen |
| Die Container der Jobs, über den Host | Die verwalteten Hosts von Rechenzentrum 2 | ssh (`22`), WinRM, ihre APIs | Die Playbooks laufen von hier aus |
| Docker oder Podman auf dem Host | `ghcr.io` oder Ihre eigene Registry | `443` | Um die Images zu ziehen, sofern sie nicht aus einer Datei kommen (Schritt 4) |

Öffnen Sie keinen eingehenden Port für den Runner. Sein `PORT` (`8000`) bedient nur `/live` und `/ready`, für die Probes auf diesem Host. Die Pulls macht die Engine selbst, nicht der Runner: Ein Proxy dafür wird bei Docker oder Podman gesetzt, nicht in den Einstellungen des Runners.

Der Runner wählt `CONTROLLER_URL` mit angehängtem `/api/v2/rte/socket` an, als WebSocket. Ein Reverse Proxy vor dem Controller muss das Upgrade für diesen Pfad weiterreichen (siehe [Runner-WebSockets](../production/reverse-proxy.html#runner-websockets)). Prüfen Sie von hier, dass der Controller antwortet:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Ordner

Alles liegt unter `/opt/af-rte`. Der Runner läuft als Benutzer `node` (uid 1000), daher gehören seine Daten dieser uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Ordner | Im Runner | Enthält |
|---|---|---|
| `data/` | `/app/dist/persistent` | Den Spool (`rte-spool`: Ausgabe und Ende jedes Jobs, bis der Controller sie gespeichert hat), die vom Controller gesendeten Jobdateien (`rte-files`), eine private CA |
| `data/ssh/` | `/home/node/.ssh` in jedem Job | Die `known_hosts` der Playbooks und eine Schlüsseldatei, falls sie eine verwenden |
| `data/ansible/` | `/etc/ansible/roles` und `/etc/ansible/collections` in jedem Job | Eigene Rollen und Collections, eingehängt statt ins Image eingebaut |

Behalten Sie `data/` auf dem Host: Ein neu gestarteter Runner sendet dann noch, was der Controller nicht gespeichert hatte, und behält seinen Cache an Jobdateien. Die Jobs erhalten die Ordner `ssh` und `ansible` über [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), gesetzt in Schritt 5.

**SSH-Schlüssel.** Der Container eines Jobs startet leer, daher kommt der Schlüssel mit dem Job: SSH-Anmeldedaten, die sich mit **Privater Schlüssel** anmelden, genannt in `ansibleCredentials` des Formulars, erreichen nur das Playbook dieses Jobs (siehe [Der private Schlüssel von SSH-Anmeldedaten](../credentials/types.html#an-ssh-credentials-private-key)). Geben Sie seinen öffentlichen Teil den verwalteten Hosts und bewahren Sie deren Host-Schlüssel hier auf, damit SSH ihnen vertraut:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Ein als Datei gehaltener Schlüssel, wie ihn ein Node-Runner hatte, kommt ebenfalls in `data/ssh/`, und jeder Job findet ihn in `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Übergeben Sie dann alles an uid 1000, wobei ein Schlüssel nur für seinen Besitzer lesbar ist:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Die Images

Der Host braucht zwei Images: das des Runners selbst und die Ausführungsumgebung, in der seine Jobs laufen.

| Image | Was es ist |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | Der Runner: eine Go-Binärdatei auf Alpine, ohne Python oder Ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Eine Ausführungsumgebung: Python, ansible-core und die Collections, die die Playbooks verwenden (siehe [Was darin steckt](images.html)) |

Vor jedem Job lässt der Runner die Engine das Image des Jobs ziehen, nur wenn es dem Host fehlt: Ein Image, das schon auf dem Host liegt, wird so verwendet, wie es ist. Das Image eines Jobs ist das, welches sein Formular nennt, sonst das **Standard-Image** seiner Runner-Seite, sonst `RTE_IMAGE` des Runners (Schritt 5).

### Option A: die veröffentlichten Images
{: .no_toc }

Beide liegen in der GitHub Container Registry, öffentlich, ohne Anmeldung. Nehmen Sie dieselbe Ausführungsumgebung wie in Rechenzentrum 1. `:7` folgt dem neuesten Release 7, wie `:7` des Controllers:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Ein Host ohne Internetzugang erhält beide von einem, der sie hat, in einer Datei:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Laden Sie auch jedes Image, das die Formulare von Rechenzentrum 2 nennen: `rte-core` eines Formulars ist `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, und ein Job, dessen Image dem Host fehlt, schlägt fehl, wenn die Engine es nicht ziehen kann. Oder pushen Sie die Images einmal in Ihre eigene Registry mit `docker tag` und `docker push` und verwenden Sie diese Namen in den nächsten Schritten.

### Option B: eine eigene Ausführungsumgebung
{: .no_toc }

Wenn die Playbooks von Rechenzentrum 2 Collections oder Python-Bibliotheken brauchen, die den veröffentlichten Images fehlen (zum Beispiel die VMware-Collections für das vCenter dieses Rechenzentrums), bauen Sie eine Ausführungsumgebung und pushen Sie sie in eine Registry, die dieser Host erreicht. Es gibt zwei Wege:

| Weg | Wie | Wie ein Job sie erhält |
|---|---|---|
| Im Designer | Beschreiben Sie sie unter **Ausführungsumgebungen**; ein [Builder](builder.html) baut sie und pusht sie in eine [Registry](../registries.html) | Ein Formular nennt sie mit `executionEnvironment`, oder das **Standard-Image** der Runner-Seite tut es. Der Runner zieht sie mit der Anmeldung der Registry, versiegelt mit dem Job gesendet |
| Ein Dockerfile | Bauen Sie auf `ansibleforms-rte-core:7` auf, wie unten, und pushen Sie es in Ihre eigene Registry | Sein Name als `RTE_IMAGE` (Schritt 5), für jeden Job dieses Runners, dessen Formular kein Image nennt |

Ein Dockerfile mit den Collections und Python-Bibliotheken dieses Rechenzentrums:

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

Der Runner zieht `RTE_IMAGE` ohne eigene Anmeldung: Aus einer privaten Registry führen Sie auf diesem Host einmal `docker login` und `docker pull` dafür aus, und erneut nach jedem Neubau. Offline übertragen Sie es mit `docker save` und `docker load` wie in Option A. Den Rest finden Sie unter [Im Designer](designer.html) und [Private Images](job-image.html#private-images).

---

## 5. Einstellungen

Ein neues eigenes [`RTE_TOKEN`](runner/settings.html#the-controller), mindestens 16 Zeichen. Es ist das Passwort dieses Runners: Der Controller bewahrt es in den AnsibleForms-Anmeldedaten des Runners auf und versiegelt die Geheimnisse jedes Jobs damit.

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

| Variable | Bedeutung |
|---|---|
| `RTE_MODE` | `outbound`, der Standard: Der Runner wählt sich beim Controller ein |
| `CONTROLLER_URL` | Die Adresse des Controllers, `http://` oder `https://`, mit ihrem Basispfad, falls vorhanden |
| `RTE_NAME` | Der Name seines Runners. Nicht gesetzt: `rte-<hostname>-<port>`, was sich mit dem Container ändert |
| `RTE_TOKEN` | Sein eigenes Token, mindestens 16 Zeichen. Bewahren Sie es auf: Der Runner meldet sich ab jetzt damit an |
| `RTE_JOIN_TOKEN` | Optional: ein Beitrittstoken, nur verwendet, solange sein Runner noch nicht existiert oder auf Freigabe wartet |
| `RTE_IMAGE` | Das Image eines Jobs, dessen Formular und Runner-Seite keines nennen. Nicht gesetzt: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Muster der Images, die ein Job nennen darf, durch Kommas getrennt. Leer: jedes Image, das der Controller sendet |
| `RTE_JOB_MOUNTS` | Ordner, die jeder Job erhält, `runner path:job path`, schreibgeschützt außer mit `:rw`. Der Runner findet den Host-Ordner hinter seinem eigenen Pfad |

Fügen Sie diese hinzu, wenn das Netz sie braucht:

| Variable | Wann |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | Der Runner erreicht den Controller über einen Proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Ein in `NO_PROXY` aufgeführter Host (durch Kommas getrennt, `.example.com` für eine Domäne) wird direkt angewählt |
| `NODE_EXTRA_CA_CERTS` | Das Zertifikat des Controllers stammt von einer privaten CA: Legen Sie das Zertifikat der CA in `/opt/af-rte/data/certificates/ca.pem` ab und setzen Sie `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` akzeptiert jedes Zertifikat des Controllers, auch ein selbstsigniertes. Nur innerhalb eines vertrauenswürdigen Netzes: Ziehen Sie `NODE_EXTRA_CA_CERTS` vor |
| `LOG_LEVEL` | Standardmäßig `notice`, `debug`, während Sie ein Problem suchen, `warning` oder `error` für weniger |

Jede Einstellung, die der Runner liest, steht unter [Einstellungen](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` und `RTE_FILES` lassen sich später auch auf seiner Runner-Seite setzen, ebenso sein **Standard-Image**: Ein Wert dort gewinnt über die Variable (siehe [Der Tab Einstellungen](../runners/runner-page.html#the-settings-tab)).

---

## 6. Starten

Eine Compose-Datei hält die gesamte Definition neben den Einstellungen. Der Runner erhält den Socket von Docker und dessen Gruppe, um ihn zu öffnen:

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

Docker startet ihn nach einem Neustart wieder (`unless-stopped`), und das Image prüft sich selbst mit `ansibleforms-rte-runner health`. Der Socket gibt dem Runner die Rechte von Docker auf diesem Host: Behandeln Sie den Container des Runners mit derselben Sorgfalt wie den des Controllers.

Mit Podman dieselbe Datei mit diesen Änderungen (siehe [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` in `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` statt des Sockets von Docker
- `DOCKER_GID` aus `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman hat keinen Daemon, der ihn nach einem Neustart startet
- Mit erzwungenem SELinux: `:Z` an `./data` und `security_opt: [label=disable]` für den Socket

Ohne Compose derselbe Container mit einem Befehl:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Auf dem Host prüfen

Der Zustand des Containers, sein Protokoll und seine Bereitschaft zeigen, ob der Runner den Controller erreicht hat:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Das Protokoll zeigt, wie der Runner startet, sich beim Controller einwählt und verbindet, jede Zeile nach ihrer Uhrzeit:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Ohne Beitrittstoken sagt eine weitere Zeile, dass er wartet, mit dem Fingerabdruck seines Tokens. Notieren Sie diesen Fingerabdruck: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` antwortet mit `503` und `not connected to the controller`, bis der Socket offen ist. Der Healthcheck sagt nur, dass der Prozess lauscht.

---

## 8. Freigeben

Ohne Beitrittstoken hat der Runner um Beitritt gebeten: **Verbindungen > Runner** zeigt über der Liste einen orangefarbenen Hinweis, **1 Runner wartet auf Freigabe**. Öffnen Sie ihn, prüfen Sie, dass der **Fingerabdruck** der aus dem Protokoll des Runners ist und dass **Modus** Ausgehend lautet, und klicken Sie dann auf **Freigeben** (siehe [Einen Runner freigeben](../runners/list.html#approving-a-runner)). Eine Anfrage, die niemand innerhalb von 24 Stunden bearbeitet, wird entfernt, und der Runner fragt erneut, wenn er sich das nächste Mal beim Controller einwählt.

Mit einem Beitrittstoken wird der Runner sofort freigegeben, und seine Beschreibung nennt das Beitrittstoken. In beiden Fällen bewahrt der Controller das Token des Runners in neuen AnsibleForms-Anmeldedaten auf, `rte-dc2-rte`, und der Runner meldet sich ab dann mit seinem eigenen `RTE_TOKEN` an: `RTE_JOIN_TOKEN` wird nicht mehr verwendet, und Sie können es aus `runner.env` entfernen.

---

## 9. In AnsibleForms prüfen

Der Eintrag des Runners unter **Verbindungen > Runner** zeigt, ob er verbunden ist und in welchen Images seine Jobs laufen:

1. **Verbindungen > Runner** listet den Runner `rte-dc2`, Typ AnsibleForms. Schalten Sie **Spalten > Verbindung** ein, um **Verbunden** in der Liste zu sehen
2. Öffnen Sie ihn. Sein Tab **Einstellungen** zeigt **Modus** Ausgehend und die Plakette **Verbindung** mit **Verbunden**; beim Überfahren nennt sie den Controller-Knoten, der den Socket hält, das Release des Runners und wie viele seiner Jobs laufen
3. Auf demselben Tab bleibt **Standard-Image** bei **Sein eigenes Image (RTE_IMAGE)** oder nennt ein anderes Image für die Jobs dieses Runners
4. Klicken Sie auf **Verbindung testen**: Es meldet **Runner-Verbindung ist OK**. Es ruft nichts auf: Es liest, welcher Controller-Knoten den Socket des Runners hält (`runner_leases`), und prüft den Vertrag, den der Runner beim Verbinden gesprochen hat
5. Geben Sie ihm eine Beschreibung, etwa *Rechenzentrum 2*
6. Lassen Sie **Standard** auf dem Runner von Rechenzentrum 1, es sei denn, jedes Playbook-Formular ohne `runner:` soll in Rechenzentrum 2 laufen

Die Seite **Status** listet den neuen Runner mit seiner Version neben den anderen auf.

---

## 10. Ein erster Job

Beweisen Sie den ganzen Weg mit einem Playbook, das nichts ändert. Fügen Sie `ping-dc2.yaml` den Playbooks des Controllers hinzu, wie in Rechenzentrum 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Fügen Sie dann im Designer ein Formular hinzu, das den neuen Runner und die SSH-Anmeldedaten aus Schritt 3 nennt:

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

Starten Sie es. Die Ausgabe beginnt mit `ok: [Running on runner rte-dc2 (outbound)]`, zeigt `pong` für jeden Host, und der Job endet erfolgreich; seine Seite zeigt das **Image**, in dem er lief. Während er läuft, listet `docker ps --filter label=ansibleforms.job` auf dem Host den Container des Jobs, und der Runner entfernt diesen Container, sobald der Job beendet ist.

Der Controller sendet den Playbook-Ordner und das Inventar mit dem Job, und der Runner bewahrt sie nach ihrem Hash auf, sodass ein unveränderter Ordner nie zweimal gesendet wird. Ein Ordner, der größer ist als [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (standardmäßig 512), wird nicht gesendet: Der Job schlägt fehl und sagt das.

---

## 11. Die Formulare dorthin senden

Ein Formular läuft auf dem Runner, den es nennt, fügen Sie also jedem Formular für Rechenzentrum 2 dieselbe Zeile hinzu, und seine Ausführungsumgebung, falls es eine braucht:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Den Standard-Runner und die anderen Runner-Typen finden Sie unter [Runner](../runners.html).

---

## Wenn etwas fehlschlägt

Der Runner schreibt ab `notice` in `docker logs`, auch eine fehlgeschlagene Einwahl mit ihrer Ursache, alle 5 Minuten wiederholt, solange sie andauert. Um mehr zu sehen, setzen Sie `LOG_LEVEL=debug` in `runner.env` und führen Sie `docker compose up -d` erneut aus.

| Was Sie sehen | Wo | Was zu tun ist |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` fehlt in `runner.env` oder ist zu kurz |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Setzen Sie `CONTROLLER_URL` in `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` beginnt mit `https://` (oder `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Jeder Eintrag von `RTE_JOB_MOUNTS` ist `runner path:job path`, mit optionalem `:ro` oder `:rw` |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | Das Netz aus Schritt 2: Rufen Sie den Controller von diesem Host mit `curl` auf, prüfen Sie seinen DNS-Namen und den Proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Nennen Sie die private CA mit `NODE_EXTRA_CA_CERTS` (Schritt 5) |
| `no runner socket at this address (HTTP 404 ...)`, oder `the socket was not let through (HTTP 400 ...)` | `docker logs` | Ein Reverse Proxy reicht den WebSocket auf `/api/v2/rte/socket` nicht weiter, oder `CONTROLLER_URL` fehlt der Basispfad des Controllers |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Geben Sie sie in `HTTPS_PROXY` an: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Ein Runner `rte-dc2` existiert mit einem anderen Token: Geben Sie dem Runner dieses Token (das Passwort seiner Anmeldedaten) oder löschen Sie den Runner, damit er um Beitritt bittet. Oder das Beitrittstoken ist unbekannt, widerrufen, abgelaufen oder aufgebraucht: Erstellen Sie ein neues oder entfernen Sie `RTE_JOIN_TOKEN` und geben Sie den Runner frei (Schritt 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | Der Runner `rte-dc2` existiert und ist freigegeben, und ein Beitrittstoken kann ihm kein neues Token geben: Verwenden Sie das Token seiner Anmeldedaten oder lassen Sie es von einem Admin ändern |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Folgt auf eine Ablehnung. Beheben Sie die Ursache und führen Sie dann `docker restart af-runner-dc2` aus, statt zu warten |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Geben Sie ihn frei (Schritt 8). Er ist verbunden, nimmt aber bis dahin keinen Job an |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | Der Controller und der Runner führen Releases eines anderen [Vertrags](images.html#the-contract) aus: Aktualisieren Sie den Runner auf das Release des Controllers (siehe Aktualisieren) |
| **Nicht verbunden**, oder **Verbindung testen** meldet *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | Der Controller | Kein Controller-Knoten hält seinen Socket: Der Runner ist angehalten oder erreicht den Controller nicht. Lesen Sie seine `docker logs` |
| Ein Job wartet und schlägt dann fehl mit *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | Die Ausgabe des Jobs | Der Runner war nicht verbunden, während der Job wartete |
| `[ERROR]: the job's container could not start: ... permission denied` | Die Ausgabe des Jobs | Der Runner kann den Socket der Engine nicht öffnen: Geben Sie ihm die Gruppe des Sockets (`DOCKER_GID`, Schritt 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | Die Ausgabe des Jobs | Die Engine erreicht die Registry nicht: Laden Sie das Image auf den Host (Schritt 4), setzen Sie den Proxy der Engine oder melden Sie sich bei der Registry an |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | Die Ausgabe des Jobs | Fügen Sie `RTE_IMAGES_ALLOWED` ein Muster für dieses Image hinzu oder nennen Sie ein Image, das es erlaubt |
| `[ERROR]: Failed to get ansible credentials` | Die Ausgabe des Jobs | `ansibleCredentials` des Formulars nennt Anmeldedaten, die nicht existieren oder die der Benutzer nicht verwenden darf |
| `UNREACHABLE` für die verwalteten Hosts | Die Ausgabe des Jobs | SSH von diesem Host aus: der Schlüssel der Anmeldedaten auf den Hosts, `known_hosts` in `data/ssh` (Schritt 3), die Firewall zu den Hosts |

Auf der Seite des Controllers erscheint ein abgewiesener Runner im Protokoll des Controllers als `Refused a runner socket from <address>: <why>`.

---

## Aktualisieren

Wenn der Controller auf ein neues Release wechselt, ziehen Sie auch auf diesem Host nach. Ein Runner desselben Vertrags funktioniert in der Zwischenzeit weiter; wenn ein Release den Vertrag ändert, sagen seine Release Notes das (siehe [Der Vertrag](images.html#the-contract)). Mit `:7` in `compose.yml` und `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Ein laufender Job läuft in der Zwischenzeit in seinem Container weiter: Der neue Container des Runners, mit demselben Hostnamen, findet ihn und folgt ihm wieder (`job <n>'s container is still there: following it again`). Offline laden Sie die neuen Images mit `docker load` (Schritt 4) vor `docker compose up -d`. Bauen Sie auch eine eigene Ausführungsumgebung bei jedem Release neu: **Neu bauen** im Designer, oder erneut `docker build` und `docker push`.

---

## Zurückrollen

Halten Sie den Runner an und entfernen Sie die Container, die seine Jobs hinterlassen haben, falls vorhanden:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

Der Socket schließt sich, und der Runner zeigt sofort **Nicht verbunden**: Kein Controller-Knoten hält mehr seinen Socket (`runner_leases`). Ein Host, der verschwindet, ohne ihn zu schließen, zeigt innerhalb etwa einer Minute **Nicht verbunden**, sobald der Controller-Knoten nichts mehr auf dem Socket hört. Der Runner bleibt: Ein über einen Socket beigetretener Runner wird nie von selbst entfernt. Löschen Sie ihn unter **Verbindungen > Runner** und seine Anmeldedaten `rte-dc2-rte` unter **Verbindungen > Anmeldedaten**. Entfernen Sie zuerst die Zeile `runner:` aus den Formularen, die ihn nannten: Bis dahin warten ihre Jobs auf den Runner, bis zu `RTE_QUEUE_MINUTES`, und schlagen fehl.

---

## Mehr Kapazität in Rechenzentrum 2

Wiederholen Sie die Schritte 1 bis 9 auf weiteren Hosts von Rechenzentrum 2, jeder mit eigenem `RTE_NAME` und `RTE_TOKEN`, etwa `rte-dc2-b`: Jeder tritt als eigener Runner bei und führt bis zu [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) Jobs auf seiner eigenen Engine aus. Ein Formular wählt einen mit `runner:`. Zwei Runner mit demselben `RTE_NAME` teilen sich die Arbeit nicht: Der zweite übernimmt den Socket vom ersten (siehe [Mehrere Runner](several.html#several-runners)).

---

## Noch auf dem Node-Runner

Vor dem AnsibleForms-Runner richtete dieses Runbook einen Node-Runner ein: das Image `ansibleforms-rte-full:7` selbst, gestartet mit `rte.env`, seine Playbooks liefen in diesem Container. Er funktioniert durch alle 7.x-Releases und wird in 8.0 entfernt: [Der Node-Runner](run.html) beschreibt ihn.

Um einen solchen Host umzustellen, warten Sie, bis kein Playbook mehr darauf läuft, halten Sie ihn mit `docker compose down` in `/opt/af-rte` an und folgen Sie dann den Schritten 4 bis 7 im selben Ordner, mit `RTE_NAME` und `RTE_TOKEN` aus seiner `rte.env`: Der Runner behält seinen Eintrag und braucht keine neue Freigabe. Ein Node-Runner, der noch im Datenbankmodus läuft, wechselt zuerst auf ausgehend, wie [Datenbank (veraltet)](modes.html#database-deprecated) zeigt.
