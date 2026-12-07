---
layout: default
title: Builder
parent: Environnements d'exécution
nav_order: 3
translated_from: 6bd1f25c91c0152b5b1d050675436461d19aa43a
---

# Le builder RTE
{: .no_toc }

Exécuter le builder qui construit les environnements d'exécution du concepteur
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qu'il est

Le builder RTE est un petit produit à part, [ansibleforms/builder](https://github.com/ansibleforms/builder), publié avec chaque version d'AnsibleForms, au même numéro. Il s'ajoute comme un runner, sous **Paramètres > Connexions > Builders**, et appelle le contrôleur avec son nom et son jeton. Quand quelqu'un construit un environnement d'exécution, le contrôleur écrit son Dockerfile et confie la construction à un builder en ligne, avec l'accès au registre et la clé de signature scellés pour ce builder. Le builder construit son image avec BuildKit, la pousse, la signe si on le demande, et renvoie le log de la construction sous forme de job sur la page **Jobs**.

Il pousse vers le registre que nomme l'environnement d'exécution, l'un des [Connexions > Registres](../registries.html), avec l'adresse de ce registre et l'accès de son identifiant. Avec la **Vérification TLS** du registre désactivée, il pousse et signe sans vérifier le certificat du registre, pour un certificat auto-signé.

Un builder demande un contrôleur doté des environnements d'exécution, AnsibleForms 7.9.0 ou ultérieur. Il ne lit jamais la base de données du contrôleur ni ses dépôts, et n'exécute aucun playbook.

---

## L'installer

Un builder appelle le contrôleur et les registres vers lesquels il pousse ; rien n'a besoin de l'atteindre. Installez-le de l'une de trois façons :

| Comment | Où c'est décrit |
|---|---|
| L'installateur | [Un Builder](../installation/installer.html#a-builder) : `--role builder`, sur Docker, Podman, Kubernetes ou directement sur le serveur, avec BuildKit comme service root |
| Le chart Helm | [Un Builder sur Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes) : le mode builder du chart, `builder.enabled` |
| À la main | [Docker](#docker), [Docker Compose](#docker-compose) ou [Podman](#podman) ci-dessous |

L'installateur et le chart donnent au builder un jeton à lui et le laissent demander à rejoindre, ou rejoindre avec un jeton d'adhésion : voir [Rejoindre le contrôleur](#joining-the-controller).

---

## Rejoindre le contrôleur

Le contrôleur admet un builder de l'une de trois façons, comme il le fait pour un [Runner](../runners/list.html#asking-to-join).

| Façon | Comment |
|---|---|
| Ajouté d'abord | Ouvrez **Paramètres > Connexions > Builders** et cliquez sur **Nouveau** : donnez-lui un nom et un identifiant de jeton RTE (**Ajouter un identifiant** sous la liste en crée un, avec un jeton d'au moins 16 caractères). Démarrez le builder avec ce nom comme `RTE_NAME` et le jeton de l'identifiant comme `RTE_TOKEN` : il se connecte aussitôt |
| Approuvé par un admin | Démarré avec un nom et un jeton à lui, le builder demande à rejoindre et attend. Un admin l'approuve dans l'avis au-dessus de la liste sous **Builders**, après avoir vérifié que l'empreinte affichée est celle qu'a imprimée l'installateur |
| Avec un jeton d'adhésion | Un [jeton d'adhésion](../runners/list.html#join-tokens), créé avec `POST /api/v2/runner/jointoken` (`maxUses: 1` pour un seul builder), passé comme `RTE_JOIN_TOKEN` : il approuve le builder la première fois. Ensuite, celui-ci se connecte avec son propre `RTE_TOKEN` |

Une fois approuvé, le builder se connecte avec son propre `RTE_TOKEN`, que le contrôleur garde dans son identifiant : gardez ce jeton avec le builder.

---

## Docker

Le builder exécute son propre BuildKit rootless, qui a besoin de deux options de sécurité pour créer ses espaces de noms utilisateur.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Pour un builder qui demande à rejoindre, donnez-lui comme `RTE_TOKEN` un jeton à lui d'au moins 16 caractères, et `RTE_JOIN_TOKEN` pour être approuvé aussitôt. Le [README](https://github.com/ansibleforms/builder#readme) du builder contient la même commande.

---

## Docker Compose

La même chose sous forme de service, son dossier de travail sur un volume pour que le cache de BuildKit survive à un redémarrage.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman en root exécute le builder avec la même commande que Docker, `podman run` à la place de `docker run`. Podman rootless demande deux options de plus : `--user 0` et `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un conteneur rootless vit déjà dans un espace de noms utilisateur, où rootlesskit ne peut pas mapper une seconde fois les ids subordonnés de l'image. Le builder s'exécute donc en tant que root du conteneur et démarre directement son buildkitd. Ce root est l'id non privilégié de l'utilisateur de l'hôte, et `--privileged` n'accorde des capacités que dans l'espace de noms de cet utilisateur : le conteneur n'obtient rien de plus sur l'hôte que ce dont dispose déjà l'utilisateur qui l'exécute. Son buildkitd utilise alors le snapshotter `overlayfs` sur le volume de travail ; `BUILDKIT_SNAPSHOTTER` en nomme un autre (`native` fonctionne partout mais est lent, `fuse-overlayfs` demande `--device /dev/fuse`). L'[installateur](../installation/installer.html#a-builder) écrit lui-même ces options sous Podman rootless.

---

## amd64 et arm64

L'`arch` d'un environnement d'exécution dit pour quoi il est construit : `all` (la valeur par défaut) crée une image pour amd64 et arm64. Le builder construit nativement l'architecture de son hôte ; l'autre est émulée avec QEMU, que l'hôte doit enregistrer une fois :

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Relancez-le après un redémarrage de l'hôte, ou démarrez-le avec l'hôte. Les constructions émulées sont plus lentes, souvent plusieurs fois, quand pip compile un paquet qui n'a pas de wheel pour cette architecture. Sans QEMU, une construction qui en a besoin s'arrête et le dit : réglez l'`arch` de l'environnement d'exécution sur celle de l'hôte, ou enregistrez QEMU. Sur Kubernetes, enregistrez-le sur les nœuds où tourne le builder. Un [Builder natif](../installation/installer.html#a-native-builder) n'en a pas besoin : son BuildKit apporte ses propres émulateurs QEMU.

---

## Kubernetes

Le mode builder du chart Helm exécute un builder par release : voir [Un Builder sur Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Son pod a besoin d'un namespace au niveau Pod Security **privileged**, pour ses espaces de noms utilisateur. Là où ce n'est pas permis, exécutez BuildKit comme service à part (le chart Helm ou les manifestes du projet BuildKit) et dirigez-y le builder avec `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`) : le builder n'a alors besoin d'aucune option spéciale, et son pod tourne comme le demande le niveau **restricted**.

---

## Paramètres

Chaque paramètre est une variable d'environnement du conteneur du builder ; seules les trois premières sont obligatoires.

| Variable | Ce qu'elle règle |
|---|---|
| `CONTROLLER_URL` | L'adresse du contrôleur, telle que les gens l'ouvrent |
| `RTE_NAME` | Son nom sous **Builders** (par défaut `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Le jeton de son identifiant, d'au moins 16 caractères |
| `RTE_JOIN_TOKEN` | Seulement pour un builder non ajouté avec **Nouveau** : un jeton d'adhésion qui l'approuve la première fois |
| `CONTROLLER_TLS_VERIFY` | `0` accepte le certificat auto-signé du contrôleur, dans un réseau de confiance uniquement |
| `BUILDKIT_HOST` | Un autre BuildKit avec lequel construire ; vide, son propre BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Sous Podman rootless uniquement : le snapshotter de son buildkitd (`overlayfs`), `native` ou `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Son spool, les fichiers de ses constructions et le cache de BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | Le proxy par lequel il appelle le contrôleur |
| `PORT` | Son `/live` et son `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (par défaut), `warning` ou `error` |

---

## Dépannage

Le log du builder dit pourquoi il ne peut pas démarrer ou rejoindre ; les erreurs d'une construction sont dans le log de son job.

| Ce que vous voyez | Ce qu'il faut vérifier |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Exécutez-le avec les deux options de sécurité, ou réglez `BUILDKIT_HOST`. Sous Podman rootless, ajoutez `--user 0 --privileged` |
| `violates PodSecurity`, aucun pod ne démarre | Son namespace n'est pas au niveau **privileged** : étiquetez-le, ou réglez `builder.buildkitHost` |
| Un appel refusé avec 401 | Son `RTE_NAME` ou son `RTE_TOKEN` ne sont pas le nom du builder et le jeton de son identifiant, ou le jeton d'adhésion est épuisé, expiré ou révoqué |
| Un appel refusé avec 409 | Un runner, et non un builder, porte son nom : choisissez un autre `RTE_NAME` |
| `waiting for an admin to approve it` | Approuvez-le dans **Paramètres > Connexions > Builders** |
| Un push dit `unauthorized` | L'utilisateur, le mot de passe ou le jeton de l'identifiant du registre : **Tester la connexion** sur le registre les vérifie |
| Un push dit `x509: certificate signed by unknown authority` | Le registre a un certificat auto-signé : désactivez sa **Vérification TLS** |
| `server gave HTTP response to HTTPS client` | Le registre répond en http simple : un registre ne s'atteint qu'en https |
| **Construire** dit `The registry '<name>' is disabled` | Le registre est désactivé : activez-le sous **Connexions > Registres** |
| La signature échoue avec `decrypt` | Le mot de passe de l'identifiant de clé de signature n'est pas celui de la clé ; l'image est poussée, non signée |
