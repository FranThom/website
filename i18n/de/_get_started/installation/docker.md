---
layout: default
title: Docker
parent: Installation
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

Die App und ihr Runner auf Docker oder Podman, mit einem eigenen MySQL
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Sie können AnsibleForms mit Docker oder Podman als zwei Container betreiben, die App und den [Runner](../rte/runner/), der für jeden Job einen Container startet, verbunden mit einer MySQL-Datenbank.

---

## Voraussetzungen

Bevor Sie beginnen, benötigen Sie:

* **Docker oder Podman** : eines davon installiert und laufend
* **MySQL** : installiert und laufend

---

## MySQL installieren

Installieren Sie MySQL 8+ oder MariaDB auf einem Linux-Server, den der Container erreichen kann:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu liefert MySQL 8 mit:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian liefert statt MySQL MariaDB mit, das AnsibleForms ebenfalls unterstützt:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 und neuer sowie seine Nachbauten liefern MySQL 8 in AppStream mit:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms verbindet sich über das Netzwerk mit der Datenbank, als `DB_USER` mit `DB_PASSWORD`. Geben Sie ihm einen eigenen Benutzer, mit Rechten nur auf dem Schema `AnsibleForms`, nicht root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

Mehr braucht AnsibleForms nicht: damit legt es sein Schema an, aktualisiert es und erstellt seine Backups. Die Seite **Status** und das Protokoll warnen, wenn der Benutzer Rechte auf jeder Datenbank hat. Unter Ubuntu und Debian lauscht der Server nur auf localhost: setzen Sie `bind-address` in seiner Konfiguration, damit die Container ihn erreichen.

---

## Die Ordner vorbereiten

AnsibleForms 7 läuft in zwei Containern: der App und dem [Runner](../rte/runner/), der jeden Job in einem eigenen Container ausführt. Beide hängen einen Ordner für Ihre Konfiguration, Formulare, Playbooks, Protokolle und Zertifikate ein sowie einen Ordner für den SSH-Schlüssel. Die Images laufen als Benutzer `node` (uid 1000), geben Sie diesem Benutzer daher beide Ordner:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Legen Sie die Einstellungen der App in eine Umgebungsdatei: die Datenbankverbindung, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET), bevor Sie Anmeldedaten speichern, das Token, das App und Runner teilen ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), mindestens 16 Zeichen), und den Konfigurations-Seed, der den Runner deklariert:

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

Der Runner bekommt eine eigene Datei, ohne die Einstellungen der Datenbank. Die App verbindet sich mit ihm und hält einen WebSocket offen (`RTE_MODE=inbound`, siehe [Modi](../rte/modes.html)), und die Jobs holen ihre Playbooks aus denselben Ordnern (`RTE_FILES=local`). Jeder Job läuft in einem Container von [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), der ebenfalls den SSH-Schlüssel erhält (`RTE_JOB_MOUNTS`, siehe [Die Einstellungen des Runners](../rte/runner/settings.html#the-jobs)):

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

Der [Konfigurations-Seed](../seed/) deklariert AnsibleForms-Anmeldedaten mit der Adresse des Runners und seinem Token sowie den Standard-Runner `rte`, der sich damit anmeldet:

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

## Die Container starten

Starten Sie die veröffentlichten Images aus der GitHub Container Registry (siehe [Image-Tags](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) für die App und [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) für den Runner. Der Seed fügt den Runner unter **Verbindungen > Runner** als `rte` hinzu, den Standard-Runner, sodass Playbook-Formulare ohne weitere Einrichtung darauf laufen. Der Runner startet den Container jedes Jobs über den Socket der Engine, daher hängt er diesen Socket ein und tritt seiner Gruppe bei. Die App legt das Schema beim ersten Start an und verbindet sich mit dem Runner, sobald beide laufen:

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

Nach dem Start sind beide Container aufgeführt:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman nimmt dieselben Optionen und braucht keinen Dienst, aber der Runner braucht seinen API-Socket (`sudo systemctl enable --now podman.socket`) und `RTE_ENGINE=podman`:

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

Nach dem Start sind beide Container aufgeführt:

```bash
podman ps
```

Mit rootless Podman hängen Sie stattdessen `$XDG_RUNTIME_DIR/podman/podman.sock` auf `/run/podman/podman.sock` ein und ersetzen `--group-add` durch `--user 0`: In einem rootless Container ist root der Benutzer, der Podman ausführt.

</div>
</div>

Die App lauscht auf Port `8000`, über HTTP, sofern Sie nicht `HTTPS=1` setzen. Der Runner wird nicht auf dem Host veröffentlicht: nur die App verbindet sich mit ihm, innerhalb des Netzwerks. Der Container eines Jobs läuft über einen Neustart des Runners hinweg weiter, und der Runner liest dort weiter, wo er aufgehört hat.

Der Socket der Engine gibt dem Runner deren volle Rechte auf dem Host: Behalten Sie diesen Server für AnsibleForms. Mehr unter [Der Runner auf Docker und Podman](../rte/runner/docker.html). Brauchen Ihre Playbooks weitere Collections oder Python-Bibliotheken, bauen Sie ein eigenes Image und tragen es als `RTE_IMAGE` ein (siehe [Eine eigene RTE bauen](../rte/images.html#build-your-own-rte)).

---

## Die Anwendung testen

Sobald die Container laufen, öffnen Sie AnsibleForms im Browser:

* Öffnen Sie `http://your_ip:8000` (oder HTTPS, wenn Sie `HTTPS=1` gesetzt haben)
* Melden Sie sich als `admin` / `AnsibleForms!123` an (oder mit dem Passwort, das Sie mit `ADMIN_PASSWORD` gesetzt haben), und wählen Sie ein neues Passwort
* Prüfen Sie unter **Verbindungen > Runner**, dass der Runner als `rte` aufgeführt ist, der Standard-Runner, und dass seine Seite seine **Verbindung** als **Verbunden** zeigt
* Nächste Schritte:
  * Erstellen Sie Formulare, indem Sie YAML-Dateien in den Ordner `forms` legen oder den eingebauten Designer verwenden
  * Legen Sie Ihre Playbooks in den Ordner `playbooks` des eingehängten persistenten Ordners
  * Fügen Sie eine LDAP-Verbindung hinzu
  * Fügen Sie Benutzer und Gruppen hinzu
  * Fügen Sie Runner für Vorlagenformulare hinzu: AWX, AAP oder Ascender, Semaphore, Rundeck oder Jenkins
  * Fügen Sie Anmeldedaten für externe Verbindungen hinzu, etwa andere MySQL-Server oder REST-APIs, oder um sie an Ansible-Playbooks zu übergeben
