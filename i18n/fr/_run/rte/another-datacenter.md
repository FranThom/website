---
layout: default
title: Un autre datacenter
parent: Runner AnsibleForms
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Un runner dans un autre datacenter
{: .no_toc }

Un runbook : d'un hôte nu dans un second datacenter à son premier job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Pour les administrateurs : quand les hôtes gérés d'un second datacenter doivent être joints depuis un runner de ce datacenter, et non depuis le premier.

{: .note }
> **La voie facile.** L'[installateur](../installation/installer.html#a-runner) réalise toutes les étapes ci-dessous sur l'hôte du runner en une seule commande :
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Ajoutez `--join afj_...` pour le faire approuver immédiatement. Ce runbook fait la même chose à la main avec Docker ou Podman, pour que vous puissiez en voir chaque partie et l'adapter à votre datacenter.

---

## Le résultat

Le contrôleur, son worker et sa base de données restent où ils sont, dans le datacenter 1. Le datacenter 2 reçoit un hôte qui exécute le [runner AnsibleForms](runner/) en mode sortant (`RTE_MODE=outbound`, voir [Modes](modes.html#outbound)) : il contacte le contrôleur en HTTPS, garde un WebSocket ouvert, rejoint comme runner à part entière, et exécute chaque job des formulaires qui le nomment dans un conteneur neuf qui lui est propre, sur les hôtes gérés du datacenter 2.

| Où | Ce qui y tourne | Parle à |
|---|---|---|
| Datacenter 1 | Les nœuds du contrôleur, le worker, la base de données (comme aujourd'hui) | Rien de nouveau : il accepte le socket du runner sur son adresse HTTPS habituelle |
| Datacenter 2, l'hôte du runner | Docker ou Podman, et le conteneur du runner | Le contrôleur à `CONTROLLER_URL` en HTTPS, et le socket du moteur sur cet hôte |
| Datacenter 2, le conteneur d'un job | Un par job, à partir de l'image d'un [environnement d'exécution](../runtime-environments.html), supprimé à sa fin | Les hôtes gérés du datacenter 2 |

Le runner ne détient aucun identifiant de base de données ni `ENCRYPTION_SECRET`, seulement un jeton à lui. Rien ne s'y connecte, il n'a donc besoin d'aucun port ouvert, d'aucun nom DNS ni d'aucun certificat. Le contrôleur envoie les playbooks, les inventaires et les identifiants du job, scellés, avec chaque job (`RTE_FILES=transfer`, la valeur par défaut), l'hôte n'a donc besoin ni d'en avoir une copie ni d'un disque partagé.

Toutes les commandes ci-dessous s'exécutent sur l'hôte du runner en tant qu'utilisateur disposant de `sudo`, sauf indication contraire. Comptez environ 20 minutes.

---

## 0. Avant de commencer

Rassemblez ceci :

| Quoi | D'où cela vient |
|---|---|
| L'adresse du contrôleur | `CONTROLLER_URL` : l'adresse que les gens ouvrent dans un navigateur, comme `https://forms.example.com`, avec son chemin de base s'il en a un |
| Le certificat du contrôleur | Signé par une CA publique, une CA privée (il vous faut son certificat, étape 5), ou auto-signé |
| Un proxy | Le `HTTPS_PROXY` qu'utilise ce datacenter pour joindre le datacenter 1, s'il y en a un |
| Le nom du runner | Son nom dans **Connexions > Runners**, que les formulaires nomment avec `runner:`, comme `rte-dc2` : lettres, chiffres et `_ . : @ -` |
| Un jeton d'adhésion | Facultatif : un [jeton d'adhésion](../runners/list.html#join-tokens) (`afj_...`) approuve le runner immédiatement. Sans lui, un admin l'approuve (étape 8) |
| La connexion ssh | Un identifiant SSH dans **Connexions > Identifiants** avec la clé avec laquelle les playbooks se connectent (étape 3) |
| Les images | D'où cet hôte les obtient : `ghcr.io`, un registre à vous, ou des fichiers apportés (étape 4) |

Utilisez un contrôleur en 7.9.0 ou ultérieure : à partir de cette version, il choisit l'image de chaque job (voir [Une image par job](job-image.html)). Pour créer un jeton d'adhésion pour ce seul runner, un admin appelle l'API une fois (voir [Jetons d'adhésion](../runners/list.html#join-tokens)) :

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Préparer l'hôte

Le runner démarre un conteneur pour chaque job via le socket du moteur, l'hôte n'a donc besoin que d'un moteur de conteneurs.

| Besoin | Pourquoi |
|---|---|
| Linux sur **x86_64** (amd64) ou **aarch64** (arm64) | L'image du runner et les images EE sont publiées pour les deux |
| 2 CPU et 4 Go de mémoire, ou plus | Jusqu'à [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs (10) tournent à la fois, chacun un conteneur avec ses forks : dimensionnez-le en conséquence |
| 20 Go d'espace disque libre | L'image `-rte-full` fait environ 3,3 Go, plus une nouvelle pendant les mises à jour, les fichiers de job qu'envoie le contrôleur et les conteneurs des jobs |
| Docker, ou Podman avec son socket | Le runner démarre les conteneurs des jobs par son intermédiaire |
| L'heure réglée par NTP | Les heures des jobs sont comparées à celles du contrôleur |

Python et ansible ne sont pas nécessaires sur l'hôte : ils sont dans l'image de l'environnement d'exécution, et le runner est un seul binaire Go.

**Docker**, sur Ubuntu ou Debian (autres distributions : [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)) :

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, sur RHEL, Rocky ou Alma Linux, avec le socket auquel parle le runner :

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Avec Podman, écrivez `sudo podman` au lieu de `docker` et `sudo podman-compose` au lieu de `docker compose` dans toutes les commandes ci-dessous : le runner utilise le Podman de root via `/run/podman/podman.sock`, et donc les images que détient le Podman de root. L'étape 6 montre ce qui change d'autre.

---

## 2. Réseau et pare-feu

Le runner et ses jobs ouvrent eux-mêmes chaque connexion. Rien n'atteint l'hôte depuis l'extérieur :

| De | Vers | Port | Pourquoi |
|---|---|---|---|
| Le conteneur du runner | Le contrôleur, à `CONTROLLER_URL` (via `HTTPS_PROXY` s'il est défini) | Le port du contrôleur, `443` derrière la plupart des proxies | Le socket par lequel passent les jobs, leurs fichiers et leur sortie |
| Les conteneurs des jobs, via l'hôte | Les hôtes gérés du datacenter 2 | ssh (`22`), WinRM, leurs API | Les playbooks s'exécutent d'ici |
| Docker ou Podman sur l'hôte | `ghcr.io`, ou votre propre registre | `443` | Pour tirer les images, sauf si elles viennent d'un fichier (étape 4) |

N'ouvrez aucun port entrant pour le runner. Son `PORT` (`8000`) ne sert que `/live` et `/ready`, pour les sondes sur cet hôte. Les pulls sont ceux du moteur, pas du runner : un proxy pour eux se définit sur Docker ou Podman, pas dans les paramètres du runner.

Le runner contacte `CONTROLLER_URL` suivi de `/api/v2/rte/socket`, en WebSocket. Un reverse proxy devant le contrôleur doit transmettre l'upgrade pour ce chemin (voir [WebSockets des runners](../production/reverse-proxy.html#runner-websockets)). Vérifiez d'ici que le contrôleur répond :

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Dossiers

Tout se trouve sous `/opt/af-rte`. Le runner tourne en tant qu'utilisateur `node` (uid 1000), ses données appartiennent donc à cet uid :

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Dossier | Dans le runner | Contient |
|---|---|---|
| `data/` | `/app/dist/persistent` | Le spool (`rte-spool` : la sortie et la fin de chaque job jusqu'à ce que le contrôleur les ait enregistrées), les fichiers de job qu'a envoyés le contrôleur (`rte-files`), une CA privée |
| `data/ssh/` | `/home/node/.ssh` dans chaque job | Le `known_hosts` des playbooks, et un fichier de clé s'ils en utilisent un |
| `data/ansible/` | `/etc/ansible/roles` et `/etc/ansible/collections` dans chaque job | Des rôles et des collections à vous, montés au lieu d'être intégrés à l'image |

Gardez `data/` sur l'hôte : un runner redémarré envoie encore ce que le contrôleur n'avait pas enregistré, et garde son cache de fichiers de job. Les jobs reçoivent les dossiers `ssh` et `ansible` via [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), défini à l'étape 5.

**Clé ssh.** Le conteneur d'un job démarre vide, la clé vient donc avec le job : un identifiant SSH qui se connecte avec **Clé privée**, nommé dans le `ansibleCredentials` du formulaire, n'atteint que le playbook de ce job (voir [La clé privée d'un identifiant SSH](../credentials/types.html#an-ssh-credentials-private-key)). Donnez sa partie publique aux hôtes gérés, et gardez leurs clés d'hôte ici, pour que ssh leur fasse confiance :

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Une clé gardée dans un fichier, comme l'avait un runner Node, va aussi dans `data/ssh/`, et chaque job la trouve dans `~/.ssh` :

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Donnez ensuite tout à l'uid 1000, avec une clé lisible par son seul propriétaire :

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Les images

L'hôte a besoin de deux images : celle du runner lui-même, et l'environnement d'exécution dans lequel tournent ses jobs.

| Image | Ce que c'est |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | Le runner : un binaire Go sur Alpine, sans python ni ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Un environnement d'exécution : python, ansible-core et les collections qu'utilisent les playbooks (voir [Ce qu'il contient](images.html)) |

Avant chaque job, le runner fait tirer l'image du job par le moteur, seulement quand elle manque à l'hôte : une image déjà sur l'hôte est utilisée telle quelle. L'image d'un job est celle que nomme son formulaire, sinon l'**Image par défaut** de sa page de runner, sinon le `RTE_IMAGE` du runner (étape 5).

### Option A : les images publiées
{: .no_toc }

Les deux sont sur le GitHub Container Registry, publiques, sans connexion nécessaire. Prenez le même environnement d'exécution que dans le datacenter 1. `:7` suit la dernière version 7, comme le fait le `:7` du contrôleur :

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Un hôte sans accès à internet obtient les deux depuis un hôte qui les a, dans un seul fichier :

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Chargez aussi chaque image que nomment les formulaires du datacenter 2 : le `rte-core` d'un formulaire est `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, et un job dont l'image manque à l'hôte échoue quand le moteur ne peut pas la tirer. Ou poussez une fois les images vers votre propre registre avec `docker tag` et `docker push`, et utilisez ces noms dans les étapes suivantes.

### Option B : votre propre environnement d'exécution
{: .no_toc }

Quand les playbooks du datacenter 2 ont besoin de collections ou de bibliothèques python absentes des images publiées (celles de VMware pour le vCenter de ce datacenter, par exemple), construisez un environnement d'exécution et poussez-le vers un registre que cet hôte atteint. Il y a deux façons :

| Façon | Comment | Comment un job l'obtient |
|---|---|---|
| Dans le concepteur | Décrivez-le dans **Environnements d'exécution** ; un [builder](builder.html) le construit et le pousse vers un [registre](../registries.html) | Un formulaire le nomme avec `executionEnvironment`, ou l'**Image par défaut** de la page du runner le fait. Le runner le tire avec la connexion du registre, envoyée scellée avec le job |
| Un Dockerfile | Partez de `ansibleforms-rte-core:7`, comme ci-dessous, et poussez-le vers votre propre registre | Son nom comme `RTE_IMAGE` (étape 5), pour chaque job de ce runner dont le formulaire ne nomme aucune image |

Un Dockerfile avec les collections et les bibliothèques python de ce datacenter :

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

Le runner tire `RTE_IMAGE` sans connexion à lui : depuis un registre privé, faites-en `docker login` et `docker pull` une fois sur cet hôte, et à nouveau après chaque reconstruction. Hors ligne, faites-en `docker save` et `docker load` comme dans l'option A. Voir [Dans le concepteur](designer.html) et [Images privées](job-image.html#private-images) pour le reste.

---

## 5. Paramètres

Un nouveau [`RTE_TOKEN`](runner/settings.html#the-controller) qui lui est propre, d'au moins 16 caractères. C'est le mot de passe de ce runner : le contrôleur le conserve dans l'identifiant AnsibleForms du runner, et scelle avec lui les secrets de chaque job.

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

| Variable | Signification |
|---|---|
| `RTE_MODE` | `outbound`, la valeur par défaut : le runner contacte le contrôleur |
| `CONTROLLER_URL` | L'adresse du contrôleur, `http://` ou `https://`, avec son chemin de base s'il y en a un |
| `RTE_NAME` | Le nom de son runner. Non définie : `rte-<hostname>-<port>`, qui change avec le conteneur |
| `RTE_TOKEN` | Son propre jeton, d'au moins 16 caractères. Gardez-le : le runner se connecte avec lui à partir de maintenant |
| `RTE_JOIN_TOKEN` | Facultative : un jeton d'adhésion, utilisé uniquement tant que son runner n'existe pas encore ou attend l'approbation |
| `RTE_IMAGE` | L'image d'un job dont le formulaire et la page du runner n'en nomment aucune. Non définie : `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Les motifs des images qu'un job peut nommer, séparés par des virgules. Vide : toute image qu'envoie le contrôleur |
| `RTE_JOB_MOUNTS` | Les dossiers que reçoit chaque job, `runner path:job path`, en lecture seule sauf avec `:rw`. Le runner trouve le dossier de l'hôte derrière son propre chemin |

Ajoutez celles-ci quand le réseau l'exige :

| Variable | Quand |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | Le runner joint le contrôleur via un proxy : `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Un hôte listé dans `NO_PROXY` (séparé par des virgules, `.example.com` pour un domaine) est contacté directement |
| `NODE_EXTRA_CA_CERTS` | Le certificat du contrôleur provient d'une CA privée : placez le certificat de la CA dans `/opt/af-rte/data/certificates/ca.pem` et définissez `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` accepte n'importe quel certificat du contrôleur, y compris un certificat auto-signé. Uniquement à l'intérieur d'un réseau de confiance : préférez `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` par défaut, `debug` pendant que vous cherchez un problème, `warning` ou `error` pour moins |

Tous les paramètres que lit le runner sont sur [Paramètres](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` et `RTE_FILES` peuvent aussi être définies plus tard sur sa page de runner, tout comme son **Image par défaut** : une valeur définie là l'emporte sur la variable (voir [L'onglet Paramètres](../runners/runner-page.html#the-settings-tab)).

---

## 6. Le démarrer

Un fichier compose garde toute la définition à côté des paramètres. Le runner reçoit le socket de Docker, et son groupe pour l'ouvrir :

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

Docker le redémarre après un reboot (`unless-stopped`), et l'image se vérifie elle-même avec `ansibleforms-rte-runner health`. Le socket donne au runner les droits de Docker sur cet hôte : traitez le conteneur du runner avec le même soin que celui du contrôleur.

Avec Podman, le même fichier avec ces changements (voir [Podman](runner/docker.html#podman)) :

- `RTE_ENGINE=podman` dans `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` au lieu du socket de Docker
- `DOCKER_GID` tiré de `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart` : Podman n'a pas de démon pour le démarrer après un reboot
- Avec SELinux en mode enforcing : `:Z` sur `./data`, et `security_opt: [label=disable]` pour le socket

Sans compose, le même conteneur en une seule commande :

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Le vérifier sur l'hôte

L'état du conteneur, son journal et sa disponibilité indiquent si le runner a joint le contrôleur :

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Le journal montre le runner démarrer, contacter le contrôleur et se connecter, chaque ligne après son heure :

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Sans jeton d'adhésion, une ligne de plus indique qu'il attend, avec l'empreinte de son jeton. Notez cette empreinte : `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` répond `503` avec `not connected to the controller` tant que le socket n'est pas ouvert. Le healthcheck indique seulement que le processus écoute.

---

## 8. L'approuver

Sans jeton d'adhésion, le runner a demandé à rejoindre : **Connexions > Runners** affiche un avis orange au-dessus de la liste, **1 Runner attend l'approbation**. Ouvrez-le, vérifiez que l'**Empreinte** est celle du journal du runner et que **Mode** indique Sortant, puis **Approuver** (voir [Approuver un runner](../runners/list.html#approving-a-runner)). Une demande que personne ne traite dans les 24 heures est supprimée, et le runner redemande à son prochain contact avec le contrôleur.

Avec un jeton d'adhésion, le runner est approuvé immédiatement et sa description nomme le jeton d'adhésion. Dans les deux cas, le contrôleur conserve le jeton du runner dans un nouvel identifiant AnsibleForms, `rte-dc2-rte`, et le runner se connecte avec son propre `RTE_TOKEN` à partir de là : `RTE_JOIN_TOKEN` n'est plus utilisé, et vous pouvez le retirer de `runner.env`.

---

## 9. Le vérifier dans AnsibleForms

L'entrée du runner dans **Connexions > Runners** montre s'il est connecté et dans quelles images tournent ses jobs :

1. **Connexions > Runners** liste le runner `rte-dc2`, de type AnsibleForms. Activez **Colonnes > Connexion** pour voir **Connecté** dans la liste
2. Ouvrez-le. Son onglet **Paramètres** montre **Mode** Sortant et le badge **Connexion** **Connecté** ; au survol, il nomme le nœud du contrôleur qui détient le socket, la version du runner et combien de ses jobs tournent
3. Sur le même onglet, **Image par défaut** reste à **Sa propre image (RTE_IMAGE)**, ou nomme une autre image pour les jobs de ce runner
4. Cliquez sur **Tester la connexion** : il indique **La connexion au runner est OK**. Il n'appelle rien : il lit quel nœud du contrôleur détient le socket du runner (`runner_leases`) et vérifie le contrat qu'a parlé le runner à sa connexion
5. Donnez-lui une description, comme *Datacenter 2*
6. Laissez **Par défaut** sur le runner du datacenter 1, sauf si chaque formulaire de playbook sans `runner:` doit s'exécuter dans le datacenter 2

La page **Statut** liste le nouveau runner avec sa version, à côté des autres.

---

## 10. Un premier job

Prouvez tout le chemin avec un playbook qui ne change rien. Ajoutez `ping-dc2.yaml` aux playbooks du contrôleur, comme dans le datacenter 1 :

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Ajoutez ensuite dans le concepteur un formulaire qui nomme le nouveau runner, et l'identifiant SSH de l'étape 3 :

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

Lancez-le. La sortie commence par `ok: [Running on runner rte-dc2 (outbound)]`, montre `pong` pour chaque hôte, et le job se termine en succès ; sa page montre l'**Image** dans laquelle il a tourné. Pendant qu'il tourne, `docker ps --filter label=ansibleforms.job` sur l'hôte liste le conteneur du job, et le runner supprime ce conteneur une fois le job terminé.

Le contrôleur envoie le dossier des playbooks et l'inventaire avec le job, et le runner les conserve par leur hash, si bien qu'un dossier inchangé n'est jamais envoyé deux fois. Un dossier plus gros que [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 par défaut) n'est pas envoyé : le job échoue et l'indique.

---

## 11. Lui envoyer les formulaires

Un formulaire s'exécute sur le runner qu'il nomme, ajoutez donc la même ligne à chaque formulaire destiné au datacenter 2, et son environnement d'exécution s'il en faut un :

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Voir [Runners](../runners.html) pour le runner par défaut et les autres types de runners.

---

## Quand quelque chose échoue

Le runner écrit dans `docker logs` à partir de `notice`, y compris un échec de connexion avec sa cause, répété toutes les 5 minutes tant qu'il dure. Pour en voir plus, définissez `LOG_LEVEL=debug` dans `runner.env` et relancez `docker compose up -d`.

| Ce que vous voyez | Où | Que faire |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` manque ou est trop court dans `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Définissez `CONTROLLER_URL` dans `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` doit commencer par `https://` (ou `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Chaque entrée de `RTE_JOB_MOUNTS` est `runner path:job path`, avec un `:ro` ou `:rw` facultatif |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | Le réseau de l'étape 2 : faites un `curl` du contrôleur depuis cet hôte, son nom DNS, le proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Nommez la CA privée avec `NODE_EXTRA_CA_CERTS` (étape 5) |
| `no runner socket at this address (HTTP 404 ...)`, ou `the socket was not let through (HTTP 400 ...)` | `docker logs` | Un reverse proxy ne transmet pas le WebSocket sur `/api/v2/rte/socket`, ou il manque à `CONTROLLER_URL` le chemin de base du contrôleur |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Donnez-les dans `HTTPS_PROXY` : `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Un runner `rte-dc2` existe avec un autre jeton : donnez ce jeton au runner (le mot de passe de son identifiant), ou supprimez le runner pour qu'il demande à rejoindre. Ou le jeton d'adhésion est inconnu, révoqué, expiré ou épuisé : créez-en un nouveau, ou retirez `RTE_JOIN_TOKEN` et approuvez le runner (étape 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | Le runner `rte-dc2` existe et est approuvé, et un jeton d'adhésion ne peut pas lui donner un nouveau jeton : utilisez le jeton de son identifiant, ou faites-le changer par un admin |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Suit un refus. Corrigez-en la cause, puis faites `docker restart af-runner-dc2` au lieu d'attendre |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Approuvez-le (étape 8). Il est connecté, mais ne prend aucun job d'ici là |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | Le contrôleur et le runner exécutent des versions d'un autre [contrat](images.html#the-contract) : mettez le runner à la version du contrôleur (voir Le mettre à jour) |
| **Non connecté**, ou **Tester la connexion** indique *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | Le contrôleur | Aucun nœud du contrôleur ne détient son socket : le runner est arrêté, ou ne peut pas joindre le contrôleur. Lisez ses `docker logs` |
| Un job attend, puis échoue avec *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | La sortie du job | Le runner n'était pas connecté pendant l'attente du job |
| `[ERROR]: the job's container could not start: ... permission denied` | La sortie du job | Le runner ne peut pas ouvrir le socket du moteur : donnez-lui le groupe du socket (`DOCKER_GID`, étape 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | La sortie du job | Le moteur n'atteint pas le registre : chargez l'image sur l'hôte (étape 4), définissez le proxy du moteur, ou connectez-vous au registre |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | La sortie du job | Ajoutez un motif pour cette image à `RTE_IMAGES_ALLOWED`, ou nommez une image qu'il autorise |
| `[ERROR]: Failed to get ansible credentials` | La sortie du job | Le `ansibleCredentials` du formulaire nomme un identifiant qui n'existe pas, ou que l'utilisateur ne peut pas utiliser |
| `UNREACHABLE` pour les hôtes gérés | La sortie du job | Le ssh depuis cet hôte : la clé de l'identifiant sur les hôtes, `known_hosts` dans `data/ssh` (étape 3), le pare-feu vers les hôtes |

Côté contrôleur, un runner refusé apparaît dans le journal du contrôleur sous la forme `Refused a runner socket from <address>: <why>`.

---

## Le mettre à jour

Quand le contrôleur passe à une nouvelle version, suivez-le aussi sur cet hôte. Un runner du même contrat continue de fonctionner entre-temps ; quand une version change le contrat, ses notes de version l'indiquent (voir [Le contrat](images.html#the-contract)). Avec `:7` dans `compose.yml` et `RTE_IMAGE` :

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Un job en cours continue entre-temps dans son conteneur : le nouveau conteneur du runner, avec le même nom d'hôte, le retrouve et le suit à nouveau (`job <n>'s container is still there: following it again`). Hors ligne, faites `docker load` des nouvelles images (étape 4) avant `docker compose up -d`. Reconstruisez aussi à chaque version un environnement d'exécution à vous : **Les reconstruire** dans le concepteur, ou à nouveau `docker build` et `docker push`.

---

## Revenir en arrière

Arrêtez le runner, et supprimez les conteneurs qu'ont laissés ses jobs, s'il y en a :

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

Le socket se ferme, et le runner affiche immédiatement **Non connecté** : plus aucun nœud du contrôleur ne détient son socket (`runner_leases`). Un hôte qui disparaît sans le fermer affiche **Non connecté** en environ une minute, une fois que le nœud du contrôleur n'entend plus rien sur le socket. Le runner reste : un runner qui a rejoint via un socket n'est jamais supprimé de lui-même. Supprimez-le dans **Connexions > Runners**, et son identifiant `rte-dc2-rte` dans **Connexions > Identifiants**. Retirez d'abord la ligne `runner:` des formulaires qui le nommaient : d'ici là, leurs jobs attendent le runner, jusqu'à `RTE_QUEUE_MINUTES`, et échouent.

---

## Plus de capacité dans le datacenter 2

Répétez les étapes 1 à 9 sur d'autres hôtes du datacenter 2, chacun avec son propre `RTE_NAME` et son propre `RTE_TOKEN`, comme `rte-dc2-b` : chacun rejoint comme runner à part entière et exécute jusqu'à [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs sur son propre moteur. Un formulaire en choisit un avec `runner:`. Deux runners avec le même `RTE_NAME` ne se partagent pas le travail : le second reprend le socket au premier (voir [Plusieurs runners](several.html#several-runners)).

---

## Encore sur le runner Node

Avant le runner AnsibleForms, ce runbook mettait en place un runner Node : l'image `ansibleforms-rte-full:7` elle-même, démarrée avec `rte.env`, ses playbooks exécutés dans ce conteneur. Il fonctionne pendant toute la 7.x et sera supprimé dans la 8.0 : [Le runner Node](run.html) le décrit.

Pour migrer un tel hôte, attendez qu'aucun playbook n'y tourne, arrêtez-le avec `docker compose down` dans `/opt/af-rte`, puis suivez les étapes 4 à 7 dans le même dossier, avec le `RTE_NAME` et le `RTE_TOKEN` de son `rte.env` : le runner garde son entrée et n'a besoin d'aucune nouvelle approbation. Un runner Node encore en mode base de données passe d'abord en sortant, comme le montre [Base de données (obsolète)](modes.html#database-deprecated).
