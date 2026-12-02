---
layout: default
title: Docker et Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# Le RTE Runner sur Docker et Podman
{: .no_toc }

Exécuter le Runner sur un hôte de conteneurs, ses jobs dans des conteneurs à côté de lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Avant de commencer

Le Runner démarre un conteneur par job via l'API du moteur, il a donc besoin du socket du moteur et de rien d'autre sur l'hôte.

1. Choisissez-lui un jeton d'au moins 16 caractères comme `RTE_TOKEN` : le contrôleur le garde pour lui une fois qu'il a rejoint.
2. Facultatif : un [jeton d'adhésion](../../runners/registration.html#join-tokens) (`afj_...`) comme `RTE_JOIN_TOKEN` l'approuve
   aussitôt, la première fois. Sans jeton, un admin l'approuve sous **Connexions > Runners** (voir
   [Approuver un RTE](../../runners/registration.html#approving-an-rte)).
3. Donnez-lui un nom avec `RTE_NAME` : sans nom, il s'appelle `rte-<hostname>-<port>`, qui change avec le conteneur.

Le conteneur de chaque job exécute l'image que nomme `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` par défaut : l'hôte la
tire s'il ne l'a pas.

---

## Docker

Montez le socket Docker, et donnez à l'utilisateur du Runner (uid 1000) le groupe du socket pour qu'il puisse l'ouvrir.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Le volume sur `/app/dist/persistent` contient son spool et son cache de fichiers : gardez-le, pour qu'un Runner redémarré reprenne là où il
s'était arrêté. Rien n'a besoin d'atteindre un Runner sortant : ne publiez aucun port.

---

## Docker Compose

La même chose sous forme de service, son état sur un volume nommé.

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
      - ${DOCKER_GID}           # le groupe de /var/run/docker.sock sur l'hôte
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Réglez `RTE_ENGINE=podman` et montez le socket Podman là où le Runner le cherche, `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Le Runner tourne en uid 1000, cet utilisateur doit donc pouvoir ouvrir le socket. Le socket d'un Podman rootless se trouve sous
`$XDG_RUNTIME_DIR/podman/podman.sock` : montez plutôt celui-là. Un socket monté ailleurs se nomme avec `RTE_ENGINE_SOCKET`.

---

## Entrant

Un Runner entrant écoute sur son `PORT`, et le contrôleur l'y appelle.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Avec `CONTROLLER_URL`, il demande à rejoindre, et `RTE_URL` est l'adresse que le contrôleur appelle. Sans `CONTROLLER_URL`, il ne fait
aucun appel : ajoutez son runner sous **Connexions > Runners**, type RTE, mode **Entrant**, comme le montre [Entrant](../modes.html#inbound).

---

## Dossiers de l'hôte dans les jobs

Depuis la 7.9.0, comme les « Paths to expose to isolated jobs » d'AWX, `RTE_JOB_MOUNTS` donne au conteneur de chaque job des dossiers ou des
fichiers de l'hôte.

C'est une liste séparée par des virgules de `host:container[:ro|rw]`, les deux chemins absolus et en lecture seule sauf `rw`, pour un
`ansible.cfg`, des rôles, des collections ou des paquets python gardés sur l'hôte. Un Runner avec une entrée erronée ne démarre pas, et dit
laquelle :

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Le premier chemin est celui du Runner. Dans un conteneur du même moteur, il trouve ses propres montages au premier job et donne au job le
dossier de l'hôte derrière le montage sous lequel se trouve ce chemin : ci-dessus, les dossiers du volume `af-runner`. Exécuté directement
sur un hôte, comme l'est [le binaire](#the-binary), les chemins du Runner sont ceux de l'hôte.

`PYTHONPATH`, quand il est réglé sur le Runner, atteint aussi chaque job, pour les paquets python montés de cette façon. Sur Kubernetes, le
même paramètre monte plutôt des volumes du pod du Runner (voir [Les volumes du Runner dans les jobs](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## Le binaire

Chaque version d'[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) a des binaires Linux statiques pour amd64 et arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Il lit les mêmes [paramètres](settings.html) depuis son environnement et exécute toujours chaque job dans un conteneur : l'hôte a donc
besoin de Docker ou de Podman, et l'utilisateur du binaire doit avoir accès au socket. Il se copie lui-même dans le conteneur de chaque job.
Son spool et son cache de fichiers vont par défaut dans des dossiers sous `/app/dist/persistent` : sur un hôte, dirigez `RTE_SPOOL_PATH`
et `RTE_CACHE_PATH` vers vos propres dossiers.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` affiche sa version, et `ansibleforms-rte-runner health` vérifie qu'un Runner en marche écoute sur son `PORT`.
