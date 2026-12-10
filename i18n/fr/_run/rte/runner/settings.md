---
layout: default
title: Paramètres
parent: Runner AnsibleForms
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# Les paramètres du runner
{: .no_toc }

Chaque variable d'environnement que lit le Runner, et sa valeur par défaut
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le contrôleur

Ceux-ci disent comment le Runner rejoint le contrôleur ; seul `RTE_TOKEN` est toujours obligatoire.

| Variable | Ce qu'elle règle |
|---|---|
| `RTE_MODE` | `outbound` (par défaut) : il appelle le contrôleur. `inbound` : le contrôleur l'appelle |
| `CONTROLLER_URL` | L'adresse du contrôleur telle que les gens l'ouvrent : celle qu'il appelle (sortant), ou auprès de laquelle il s'enregistre (entrant) |
| `CONTROLLER_TLS_VERIFY` | `1` (par défaut) vérifie le certificat du contrôleur. `0` accepte un certificat auto-signé, dans un réseau de confiance uniquement |
| `RTE_TOKEN` | Son propre jeton, d'au moins 16 caractères : le contrôleur le garde pour lui une fois qu'il a rejoint |
| `RTE_JOIN_TOKEN` | Un [jeton d'adhésion](../../runners/list.html#join-tokens) (`afj_...`) qui l'approuve aussitôt, la première fois ; sinon un admin l'approuve |
| `RTE_NAME` | Son nom dans les runners du contrôleur (par défaut `rte-<hostname>-<port>`) |
| `RTE_URL` | Entrant : sa propre adresse, celle qu'appelle le contrôleur |

Un Runner sortant a besoin de `CONTROLLER_URL`. Un Runner entrant avec `CONTROLLER_URL` demande à rejoindre et a aussi besoin de `RTE_URL` ; sans `CONTROLLER_URL`, il attend que le contrôleur l'appelle.

---

## Les jobs

Ceux-ci disent où et comment tournent ses jobs.

| Variable | Ce qu'elle règle |
|---|---|
| `RTE_MAX_JOBS` | Combien de jobs il exécute à la fois, `10` par défaut (`0` : aucune limite) |
| `RTE_FILES` | `transfer` (par défaut) : le contrôleur envoie les fichiers de chaque job. `local` : ils sont montés sur le Runner |
| `RTE_CACHE_MB` | La place maximale de son cache de fichiers des jobs sur le disque, en Mo, `1024` par défaut (`0` : aucun cache) |
| `RTE_DRAIN_SECONDS` | `25` par défaut. Accepté parce que la page du runner le règle, et inutilisé : le conteneur d'un job continue pendant un redémarrage |
| `RTE_IMAGE` | L'image qu'exécute le conteneur de chaque job, avec python et ansible-core (par défaut `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` ou `kubernetes` : ce qui exécute les conteneurs des jobs (par défaut `kubernetes` dans un pod, sinon `docker`) |
| `RTE_ENGINE_SOCKET` | Le socket du moteur (par défaut `DOCKER_HOST` ou `CONTAINER_HOST`, sinon `/var/run/docker.sock` ou `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Les images qu'un job peut nommer, des motifs séparés par des virgules, `*` pour n'importe quel texte (vide : toute image que le contrôleur envoie ; voir [Une image par job](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Des dossiers ou des fichiers que reçoit le conteneur de chaque job, `source:container[:ro\|rw]` séparés par des virgules, en lecture seule sauf `rw`. La source est le propre chemin du Runner : voir [Dossiers de l'hôte dans les jobs](docker.html#host-folders-in-the-jobs), et sur Kubernetes [Les volumes du Runner dans les jobs](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Réglé sur le Runner, il atteint aussi chaque job : pour les bibliothèques python montées avec `RTE_JOB_MOUNTS` |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` et `RTE_DRAIN_SECONDS` peuvent aussi se régler sur la page du runner, sous l'onglet Paramètres, comme pour le runner Node : une valeur saisie là l'emporte sur la variable (voir [L'onglet Paramètres](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Ceux-ci ne sont lus qu'avec le moteur `kubernetes`.

| Variable | Ce qu'elle règle |
|---|---|
| `RTE_NAMESPACE` | Le namespace des pods des jobs (par défaut : celui du Runner) |
| `RTE_RUNNER_IMAGE` | La propre image du Runner, dont le binaire est copié dans le pod de chaque job (par défaut : l'image de sa version) |
| `RTE_IMAGE_PULL_SECRETS` | Les secrets de pull d'image des pods des jobs, séparés par des virgules |
| `POD_NAME` | Le propre pod du Runner, dont `RTE_JOB_MOUNTS` lit les volumes, réglé depuis la downward API (par défaut : son nom d'hôte) |
| `RTE_JOB_NODE_SELECTOR` | Le `nodeSelector` des pods des jobs, un objet JSON de chaînes (voir [Placer les pods des jobs](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | Les `tolerations` des pods des jobs, un tableau JSON d'objets |
| `RTE_JOB_AFFINITY` | L'`affinity` des pods des jobs, un objet JSON ; un claim ReadWriteOnce de `RTE_JOB_MOUNTS` continue de les attacher au nœud du Runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | La priority class des pods des jobs |
| `RTE_JOB_RESOURCES` | Les `resources` du conteneur d'un job et de son init container `agent`, un objet JSON de `requests` et `limits` (par défaut : aucune, un LimitRange leur donne donc ses valeurs par défaut) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Pendant combien de temps l'attach au pod d'un job est réessayé tant que l'API y répond par un 5xx, comme sur un nœud qui vient d'être ajouté (voir [Un job sur un nœud qui vient d'être ajouté](kubernetes.html#a-job-on-a-node-just-added)), un nombre entier de secondes, de 0 à 3600, 0 pour ne pas réessayer (par défaut : 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | Le délai maximal entre deux tentatives de cet attach, un nombre entier de secondes, de 1 à 60 (par défaut : 2) |

---

## Le Runner lui-même

Ceux-ci règlent ses dossiers, son port et son log.

| Variable | Ce qu'elle règle |
|---|---|
| `RTE_SPOOL_PATH` | Où les lignes de chaque job attendent que le contrôleur les ait enregistrées (par défaut `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Où sont gardés les fichiers envoyés par le contrôleur (par défaut `/app/dist/persistent/rte-files`) |
| `PORT` | Son `/live` et son `/ready`, et le socket du contrôleur en mode entrant (par défaut `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (par défaut), `warning` ou `error` |

Le [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) du Runner liste ces paramètres avec une valeur d'exemple.
