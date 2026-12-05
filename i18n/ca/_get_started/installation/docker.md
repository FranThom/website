---
layout: default
title: Docker
parent: Instal·lació
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

L'aplicació i el seu runner a Docker o Podman, amb un MySQL propi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pots executar AnsibleForms amb Docker o Podman com a dos contenidors, l'aplicació i el [runner](../rte/runner/), que inicia un contenidor per a cada tasca, connectats a una base de dades MySQL.

---

## Requisits previs

Abans de començar, necessites:

* **Docker o Podman** : un dels dos instal·lat i en marxa
* **MySQL** : instal·lat i en marxa

---

## Instal·lar MySQL

Instal·la MySQL 8+, o MariaDB, en un servidor Linux al qual pugui arribar el contenidor:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu inclou MySQL 8:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian inclou MariaDB en lloc de MySQL, que AnsibleForms també admet:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 i posteriors, i les seves recompilacions, inclouen MySQL 8 a AppStream:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms es connecta a la base de dades per la xarxa, com a `DB_USER` amb `DB_PASSWORD`. Dona-li un usuari propi, amb permisos només sobre l'esquema `AnsibleForms`, no root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

És tot el que necessita AnsibleForms: amb això, crea i actualitza el seu esquema i fa les seves còpies de seguretat. La pàgina **Estat** i el registre avisen quan l'usuari té permisos sobre totes les bases de dades. A Ubuntu i Debian el servidor només escolta a localhost: defineix `bind-address` a la seva configuració perquè els contenidors hi puguin arribar.

---

## Preparar les carpetes

AnsibleForms 7 s'executa en dos contenidors: l'aplicació, i el [Runner](../rte/runner/), que executa cada tasca en un contenidor propi. Tots dos munten una carpeta per a la teva configuració, formularis, playbooks, registres i certificats, i una carpeta per a la clau SSH. Les imatges s'executen amb l'usuari `node` (uid 1000), així que dona a aquest usuari totes dues carpetes:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Posa la configuració de l'aplicació en un fitxer d'entorn: la connexió a la base de dades, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) abans de desar cap credencial, el token que comparteixen l'aplicació i el runner ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), com a mínim 16 caràcters) i el config seed que declara el runner:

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

El runner rep un fitxer propi, sense la configuració de la base de dades. L'aplicació el truca i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)), i les tasques prenen els seus playbooks de les mateixes carpetes (`RTE_FILES=local`). Cada tasca s'executa en un contenidor d'[`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), que també rep la clau SSH (`RTE_JOB_MOUNTS`, consulta [La configuració del runner](../rte/runner/settings.html#the-jobs)):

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

El [config seed](../seed/) declara una credencial AnsibleForms amb l'adreça del runner i el seu token, i el runner predeterminat `rte` que s'hi autentica:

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

## Iniciar els contenidors

Executa les imatges publicades al GitHub Container Registry (consulta [Etiquetes d'imatge](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) per a l'aplicació i [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) per al runner. El seed afegeix el runner a **Connexions > Runners** com a `rte`, el predeterminat, així que els formularis de playbook s'hi executen sense cap més configuració. El runner inicia el contenidor de cada tasca a través del sòcol del motor, així que munta aquest sòcol i s'uneix al seu grup. L'aplicació crea l'esquema en el primer inici, i truca al runner un cop tots dos s'executen:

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

Un cop iniciats, es llisten tots dos contenidors:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman accepta les mateixes opcions i no necessita cap servei, però el runner necessita el seu sòcol d'API (`sudo systemctl enable --now podman.socket`) i `RTE_ENGINE=podman`:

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

Un cop iniciats, es llisten tots dos contenidors:

```bash
podman ps
```

Amb Podman rootless, munta en canvi `$XDG_RUNTIME_DIR/podman/podman.sock` a `/run/podman/podman.sock`, i substitueix `--group-add` per `--user 0`: en un contenidor rootless, root és l'usuari que executa Podman.

</div>
</div>

L'aplicació escolta al port `8000`, per HTTP tret que defineixis `HTTPS=1`. El runner no es publica a l'amfitrió: només el truca l'aplicació, dins de la xarxa. El contenidor d'una tasca continua durant un reinici del runner, que reprèn la lectura on s'havia aturat.

El sòcol del motor dona al runner tots els drets d'aquest motor a l'amfitrió: dedica aquest servidor a AnsibleForms. Consulta [El runner a Docker i Podman](../rte/runner/docker.html) per a més informació. Si els teus playbooks necessiten més col·leccions o llibreries de Python, construeix una imatge pròpia i indica-la com a `RTE_IMAGE` (consulta [Construir el teu propi RTE](../rte/images.html#build-your-own-rte)).

---

## Provar l'aplicació

Un cop els contenidors estan en marxa, obre AnsibleForms en un navegador:

* Obre `http://your_ip:8000` (o HTTPS, si has definit `HTTPS=1`)
* Inicia sessió com a `admin` / `AnsibleForms!123` (o amb la contrasenya que hagis definit amb `ADMIN_PASSWORD`), i tria una contrasenya nova
* Comprova a **Connexions > Runners** que el runner apareix com a `rte`, el runner predeterminat, i que la seva pàgina mostra la seva **Connexió** com a **Connectat**
* Passos següents:
  * Crea formularis afegint fitxers YAML a la carpeta `forms` o fent servir el dissenyador integrat
  * Afegeix els teus playbooks a la carpeta `playbooks` de la carpeta persistent muntada
  * Afegeix una connexió LDAP
  * Afegeix usuaris i grups
  * Afegeix runners per als formularis de plantilles: AWX, AAP o Ascender, Semaphore, Rundeck o Jenkins
  * Afegeix credencials per a connexions externes, com ara altres servidors MySQL o API REST, o per passar-les als playbooks d'Ansible
