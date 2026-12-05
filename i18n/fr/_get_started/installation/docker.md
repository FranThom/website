---
layout: default
title: Docker
parent: Installation
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

L'application et son runner sur Docker ou Podman, avec votre propre MySQL
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vous pouvez faire tourner AnsibleForms avec Docker ou Podman sous forme de deux conteneurs, l'application et le [runner](../rte/runner/) qui démarre un conteneur pour chaque job, connectés à une base de données MySQL.

---

## Prérequis

Avant de commencer, il vous faut :

* **Docker ou Podman** : l'un des deux installé et en fonctionnement
* **MySQL** : installé et en fonctionnement

---

## Installer MySQL

Installez MySQL 8+, ou MariaDB, sur un serveur Linux que le conteneur peut joindre :

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu fournit MySQL 8 :

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian fournit MariaDB à la place de MySQL, qu'AnsibleForms prend aussi en charge :

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 et ultérieur, ainsi que ses recompilations, fournissent MySQL 8 dans AppStream :

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms se connecte à la base de données par le réseau, en tant que `DB_USER` avec `DB_PASSWORD`. Donnez-lui un utilisateur dédié, avec des droits sur le seul schéma `AnsibleForms`, pas root :

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

C'est tout ce dont AnsibleForms a besoin : avec cela, il crée et met à jour son schéma et fait ses sauvegardes. La page **Statut** et le journal avertissent quand l'utilisateur a des droits sur toutes les bases de données. Sur Ubuntu et Debian, le serveur n'écoute que sur localhost : définissez `bind-address` dans sa configuration pour que les conteneurs puissent le joindre.

---

## Préparer les dossiers

AnsibleForms 7 tourne dans deux conteneurs : l'application, et le [Runner](../rte/runner/) qui exécute chaque job dans un conteneur à part. Les deux montent un dossier pour votre configuration, vos formulaires, playbooks, journaux et certificats, et un dossier pour la clé SSH. Les images tournent sous l'utilisateur `node` (uid 1000), donnez donc les deux dossiers à cet utilisateur :

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Mettez les paramètres de l'application dans un fichier d'environnement : la connexion à la base de données, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) avant d'enregistrer le moindre identifiant, le jeton que l'application et le runner partagent ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), au moins 16 caractères) et le seed de configuration qui déclare le runner :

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

Le runner reçoit son propre fichier, sans les paramètres de la base de données. L'application l'appelle et garde un WebSocket ouvert (`RTE_MODE=inbound`, voir [Modes](../rte/modes.html)), et les jobs prennent leurs playbooks dans les mêmes dossiers (`RTE_FILES=local`). Chaque job s'exécute dans un conteneur de [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), qui reçoit aussi la clé SSH (`RTE_JOB_MOUNTS`, voir [Les paramètres du runner](../rte/runner/settings.html#the-jobs)) :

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

Le [seed de configuration](../seed/) déclare un identifiant AnsibleForms avec l'adresse du runner et son jeton, et le runner par défaut `rte` qui s'authentifie avec :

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

## Démarrer les conteneurs

Lancez les images publiées sur le GitHub Container Registry (voir [Tags d'image](./#image-tags)) : [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) pour l'application et [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) pour le runner. Le seed ajoute le runner sous **Connexions > Runners** comme `rte`, celui par défaut, les formulaires de playbook s'exécutent donc dessus sans autre configuration. Le runner démarre le conteneur de chaque job via le socket du moteur : il monte donc ce socket et rejoint son groupe. L'application crée le schéma à son premier démarrage, et appelle le runner dès que les deux tournent :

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

Une fois démarrés, les deux conteneurs sont listés :

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman accepte les mêmes options et ne nécessite pas de service, mais le runner a besoin de son socket d'API (`sudo systemctl enable --now podman.socket`) et de `RTE_ENGINE=podman` :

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

Une fois démarrés, les deux conteneurs sont listés :

```bash
podman ps
```

Avec Podman rootless, montez plutôt `$XDG_RUNTIME_DIR/podman/podman.sock` sur `/run/podman/podman.sock`, et remplacez `--group-add` par `--user 0` : dans un conteneur rootless, root est l'utilisateur qui lance Podman.

</div>
</div>

L'application écoute sur le port `8000`, en HTTP sauf si vous définissez `HTTPS=1`. Le runner n'est pas publié sur l'hôte : seule l'application l'appelle, à l'intérieur du réseau. Le conteneur d'un job continue pendant un redémarrage du runner, qui reprend la lecture là où il s'était arrêté.

Le socket du moteur donne au runner tous les droits de ce moteur sur l'hôte : réservez ce serveur à AnsibleForms. Voir [Le runner sur Docker et Podman](../rte/runner/docker.html) pour en savoir plus. Quand vos playbooks ont besoin de plus de collections ou de bibliothèques Python, construisez votre propre image et définissez-la comme `RTE_IMAGE` (voir [Construire votre propre RTE](../rte/images.html#build-your-own-rte)).

---

## Tester l'application

Une fois les conteneurs démarrés, ouvrez AnsibleForms dans un navigateur :

* Ouvrez `http://your_ip:8000` (ou HTTPS, si vous avez défini `HTTPS=1`)
* Connectez-vous en tant que `admin` / `AnsibleForms!123` (ou avec le mot de passe défini par `ADMIN_PASSWORD`), et choisissez un nouveau mot de passe
* Vérifiez sous **Connexions > Runners** que le runner est listé comme `rte`, le runner par défaut, et que sa page affiche sa **Connexion** comme **Connecté**
* Étapes suivantes :
  * Créez des formulaires en ajoutant des fichiers YAML au dossier `forms` ou en utilisant le concepteur intégré
  * Ajoutez vos playbooks au dossier `playbooks` du dossier persistant monté
  * Ajoutez une connexion LDAP
  * Ajoutez des utilisateurs et des groupes
  * Ajoutez des runners pour les formulaires de modèle : AWX, AAP ou Ascender, Semaphore, Rundeck ou Jenkins
  * Ajoutez des identifiants pour les connexions externes, comme d'autres serveurs MySQL ou des API REST, ou à transmettre aux playbooks Ansible
