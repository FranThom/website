---
layout: default
title: Docker
parent: Installation
nav_order: 3
---

# Docker
{: .no_toc }

The app and its runner on Docker or Podman, with a MySQL of your own
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

You can run AnsibleForms with Docker or Podman as two containers, the app and the [runner](../rte/runner/) that starts a container for each job, connected to a MySQL database.

---

## Prerequisites

Before you start, you need:

* **Docker or Podman** : one of them installed and running
* **MySQL** : installed and running

---

## Install MySQL

Install MySQL 8+, or MariaDB, on a Linux server that the container can reach:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu ships MySQL 8:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian ships MariaDB in place of MySQL, which AnsibleForms also supports:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 and later, and its rebuilds, ship MySQL 8 in AppStream:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms connects to the database over the network, as `DB_USER` with `DB_PASSWORD`. Give it a user of its own, with rights on the `AnsibleForms` schema only, not root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

That is all AnsibleForms needs: with it, it creates and patches its schema and makes its backups. The **Status** page and the log warn when the user has rights on every database. On Ubuntu and Debian the server listens on localhost only: set `bind-address` in its configuration so that the containers can reach it.

---

## Prepare the folders

AnsibleForms 7 runs in two containers: the app, and the [Runner](../rte/runner/) that runs each job in a container of its own. Both mount a folder for your configuration, forms, playbooks, logs and certificates, and a folder for the SSH key. The images run as the user `node` (uid 1000), so give that user both folders:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Put the app's settings in an environment file: the database connection, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) before you store any credential, the token the app and the runner share ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), at least 16 characters) and the config seed that declares the runner:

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

The runner gets a file of its own, without the database's settings. The app dials it and keeps one WebSocket open (`RTE_MODE=inbound`, see [Modes](../rte/modes.html)), and the jobs get their playbooks from the same folders (`RTE_FILES=local`). Each job runs in a container of [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), which gets the SSH key too (`RTE_JOB_MOUNTS`, see [The runner's settings](../rte/runner/settings.html#the-jobs)):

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

The [config seed](../seed/) declares an AnsibleForms credential with the runner's address and its token, and the default runner `rte` that signs in with it:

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

## Start the containers

Run the published images from the GitHub Container Registry (see [Image tags](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) for the app and [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) for the runner. The seed adds the runner under **Connections > Runners** as `rte`, the default one, so playbook forms run on it without further setup. The runner starts each job's container through the engine's socket, so it mounts that socket and joins its group. The app creates the schema at its first start, and dials the runner once both run:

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

Once started, both containers are listed:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman takes the same options and does not require a service, but the runner needs its API socket (`sudo systemctl enable --now podman.socket`) and `RTE_ENGINE=podman`:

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

Once started, both containers are listed:

```bash
podman ps
```

With rootless Podman, mount `$XDG_RUNTIME_DIR/podman/podman.sock` on `/run/podman/podman.sock` instead, and replace `--group-add` with `--user 0`: in a rootless container, root is the user who runs Podman.

</div>
</div>

The app listens on port `8000`, over HTTP unless you set `HTTPS=1`. The runner is not published on the host: only the app dials it, inside the network. A job's container goes on through a restart of the runner, which reads on where it stopped.

The engine's socket gives the runner that engine's full rights on the host: keep that server for AnsibleForms. See [The runner on Docker and Podman](../rte/runner/docker.html) for more. When your playbooks need more collections or Python libraries, build an image of your own and set it as `RTE_IMAGE` (see [Build your own RTE](../rte/images.html#build-your-own-rte)).

---

## Test the application

Once the containers are up, open AnsibleForms in a browser:

* Open `http://your_ip:8000` (or HTTPS, if you set `HTTPS=1`)
* Log in as `admin` / `AnsibleForms!123` (or with the password you set with `ADMIN_PASSWORD`), and choose a new password
* Check under **Connections > Runners** that the runner is listed as `rte`, the default runner, and that its page shows its **Connection** as **Connected**
* Next steps:
  * Create forms by adding YAML files to the `forms` folder or by using the built-in designer
  * Add your playbooks to the `playbooks` folder of the mounted persistent folder
  * Add an LDAP connection
  * Add users and groups
  * Add runners for template forms: AWX, AAP or Ascender, Semaphore, Rundeck or Jenkins
  * Add credentials for external connections, such as other MySQL servers or REST APIs, or to pass to Ansible playbooks
