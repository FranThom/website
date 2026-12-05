---
layout: default
title: Runner AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# Le runner AnsibleForms
{: .no_toc }

Le runner propre à AnsibleForms, en Go : chaque job dans un conteneur à lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce qu'est le runner propre à AnsibleForms, où il tourne, et ce à quoi il peut toucher.

| Page | Ce qu'elle couvre |
|---|---|
| [Modes](../modes.html) | Sortant, entrant ou base de données : qui ouvre la connexion, le spool, les fichiers du job |
| [Paramètres](settings.html) | Chaque variable d'environnement qu'il lit, et sa valeur par défaut |
| [Docker et Podman](docker.html) | L'exécuter sur un hôte de conteneurs, depuis son image ou comme binaire statique |
| [Kubernetes](kubernetes.html) | L'exécuter dans un cluster, chaque job dans un pod à lui, et le Role dont il a besoin |
| [Plusieurs runners](../several.html) | La capacité, plusieurs runners, et ce qui se passe quand l'un s'arrête ou meurt |
| [Un autre datacenter](../another-datacenter.html) | Un runbook : ajouter un runner dans un second datacenter, d'un hôte nu jusqu'à son premier job |
| [Le runner Node](../run.html) | Le premier runner, écrit en Node.js : obsolète, et supprimé dans la 8.0 |

---

## Ce qu'il est

AnsibleForms n'exécute aucun playbook dans le conteneur du contrôleur : le job d'un formulaire `ansible` ou d'un workflow est confié à un [runner](../../runners.html) de type AnsibleForms. Ce runner est le Runner, un produit à part, [ansibleforms/runner](https://github.com/ansibleforms/runner), écrit en Go. Il rejoint le contrôleur et exécute les playbooks et les workflows que le contrôleur lui confie, chacun dans un nouveau conteneur à lui, sur Docker, Podman ou Kubernetes, supprimé une fois le job terminé. Le conteneur exécute l'image d'un [environnement d'exécution](../../runtime-environments.html).

Il parle au contrôleur via un seul WebSocket et ne détient aucun identifiant de base de données ([`RTE_MODE`](settings.html#the-controller) `outbound` ou `inbound`, voir [Modes](../modes.html)). Le mode base de données, obsolète, reste sur le [runner Node](../run.html) jusqu'à la 8.0 : un runner encore en mode base de données passe d'abord à un mode socket, comme le montre [Base de données (obsolète)](../modes.html#database-deprecated).

---

## Qui le démarre

Le runner est un conteneur ou un service de longue durée que vous exécutez vous-même, à côté du contrôleur ou dans un autre réseau.

| Comment vous exécutez AnsibleForms | Qui démarre le runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | Le service `rte` de `docker-compose.yml`, à côté de `app` et `mysqldb`. Son seed de configuration le déclare comme runner par défaut `rte`, entrant, à `http://rte:8000` |
| [Chart Helm](../../installation/kubernetes.html) | Kubernetes, dans le pod du contrôleur (`containers.rte`). Le contrôleur le contacte sur `127.0.0.1`, en entrant, et le seed du chart le déclare comme runner par défaut (voir [Kubernetes](kubernetes.html#with-helm)) |
| [L'installateur](../../installation/installer.html) | Docker Compose ou le chart Helm comme ci-dessus, ou un runner à part sur un serveur, qui demande à rejoindre et attend l'approbation d'un admin |
| `docker run` ou `podman run` | Vous, comme le montre [Docker et Podman](docker.html), sur n'importe quel hôte qui joint le contrôleur, ou que le contrôleur joint |

Le moteur de conteneurs est le vôtre : Docker ou Podman sur l'hôte, ou votre cluster Kubernetes, installé et tenu à jour par vous. Le contrôleur ne lui parle jamais : seul le runner le fait, via le socket du moteur ou l'API Kubernetes, pour démarrer les conteneurs de ses jobs.

---

## Fonctionnement

Le contrôleur confie chaque job à l'un de ses runners, avec les fichiers du playbook et les identifiants du job scellés pour lui.

1. **Le conteneur du job** : le runner démarre un conteneur de l'image du job (voir [Une image par job](#an-image-per-job)), et écrit le job sur son stdin : ses fichiers, ses extra vars et ses secrets
2. **L'exécution** : dans ce conteneur, le propre binaire du runner exécute le playbook avec l'ansible-core de l'image, avec son inventaire, ses identifiants, sa limite et ses extra vars
3. **La sortie** : la sortie du job, ses événements et sa fin reviennent sous forme de lignes numérotées, que le runner lit comme les logs du conteneur et envoie au contrôleur, ses secrets masqués
4. **La fin** : le conteneur est supprimé une fois le job terminé. Un abandon arrête le conteneur

Rien n'est partagé sur le réseau ni sur un disque entre le runner et ses jobs. Un runner redémarré retrouve les conteneurs de ses jobs et reprend la lecture là où il s'était arrêté, et ce que le contrôleur n'avait pas encore enregistré est renvoyé après une reconnexion.

---

## Pause et reprise

Depuis le Runner 7.10.0, un job de playbook peut être mis en pause et repris sur Docker, Podman et Kubernetes, comme sur le runner Node. Une pause laisse le playbook finir la tâche en cours et le retient avant la suivante, son processus vivant, jusqu'à ce qu'une reprise le laisse continuer. Le runner garde ses pauses après un redémarrage, et un playbook dont un redémarrage a perdu le conteneur reprend à sa première tâche non terminée.

Une pause n'atteint pas tous les jobs :

- Sur Kubernetes, un job démarré avant la mise à jour du runner vers la 7.10.0 ne peut pas être mis en pause
- Une pause qui ne peut pas atteindre un job est consignée dans le log du runner, et le job continue

Qui peut mettre un job en pause, et ce qu'une pause fait à un workflow, est décrit dans [Mettre des jobs en pause](../../jobs/pausing.html).

---

## Modes et moteurs

Deux paramètres façonnent un runner : la façon dont il rejoint le contrôleur, et ce qui exécute les conteneurs de ses jobs.

| `RTE_MODE` | Comment il rejoint |
|---|---|
| `outbound` (par défaut) | Il appelle le contrôleur et garde un socket ouvert : aucun port à ouvrir côté runner |
| `inbound` | Le contrôleur l'appelle : pour un runner que le contrôleur peut atteindre, mais pas l'inverse |

| `RTE_ENGINE` | Ce dont le runner a besoin |
|---|---|
| `docker` | Le socket Docker monté (`RTE_ENGINE_SOCKET` ou `DOCKER_HOST` s'il est ailleurs) |
| `podman` | Le socket Podman monté (`RTE_ENGINE_SOCKET` ou `CONTAINER_HOST` s'il est ailleurs) |
| `kubernetes` | Un pod dont le service account a le [Role](kubernetes.html#the-role) dont il a besoin |

Sans `RTE_ENGINE`, il choisit `kubernetes` quand il tourne dans un pod, sinon `docker`.

Un runner demande à rejoindre et attend l'approbation d'un admin, ou un [jeton d'adhésion](../../runners/list.html#join-tokens) l'approuve aussitôt (voir [Demander à rejoindre](../../runners/list.html#asking-to-join)).

---

## Une image par job

Un job tourne dans l'image d'un environnement d'exécution, `RTE_IMAGE` sauf si son formulaire ou la page du runner en nomme une autre. L'image apporte python, ansible-core et les collections ; le runner lui-même est un petit binaire, sans Node.js ni Python. [Une image par job](../job-image.html) décrit comment l'image est choisie, comment `RTE_IMAGES_ALLOWED` limite les images qu'accepte un runner, et comment une image privée est tirée.

---

## La frontière de sécurité

Le runner exécute du code écrit par les auteurs de formulaires, il est donc conçu pour détenir le moins possible :

* **Son jeton uniquement** : le runner ne détient aucun identifiant de base de données ni `ENCRYPTION_SECRET`. Il n'accepte aucun appel sauf le socket du contrôleur, avec son jeton, et n'a ni utilisateurs, ni connexion, ni pages web. Via le socket, il peut seulement exécuter les jobs que le contrôleur lui envoie, en rendre compte et demander leurs fichiers : il ne peut ni créer un job, ni lire un autre job, ni distribuer des identifiants
* **Des secrets scellés** : le runner ne lit jamais la table des identifiants ni un coffre de secrets. Il reçoit les secrets des jobs qu'il exécute, scellés pour son jeton et cet id de job uniquement, si bien qu'un paquet destiné à un autre runner ou à un autre job ne s'ouvre pas, et qu'un octet modifié est refusé
* **Une connexion vérifiée** : en sortant, le runner vérifie le certificat du contrôleur. En entrant via HTTPS, le contrôleur épingle le certificat propre du runner quand il rejoint, et ne le contacte que s'il présente celui-là (voir [Modes](../modes.html#inbound)). Un runner entrant en HTTP simple a sa place sur un réseau privé, comme celui du projet Docker Compose
* **Aucun modèle venant des utilisateurs** : {% raw %}une valeur de formulaire qui contient `{{`, `{%` ou `{#` atteint le playbook comme une chaîne unsafe{% endraw %} qu'ansible ne passe jamais au moteur de templates, sauf si le formulaire définit `allowJinjaInExtravars`, et aucun shell n'exécute jamais la ligne de commande
* **Pas root** : le runner et ses jobs tournent avec l'uid 1000, si bien qu'un playbook peut faire ce que cet utilisateur peut faire dans son conteneur, et rien de plus

Traitez son conteneur, le socket du moteur qu'il détient, ses images et son environnement avec le même soin que ceux du contrôleur.

---

## À côté du runner Node

Pour le contrôleur, tous deux sont des runners de type AnsibleForms, et un contrôleur peut avoir des deux.

| | Runner Node | Runner |
|---|---|---|
| Écrit en | Node.js, le contrôleur avec `AF_ROLE=rte` | Go, un seul binaire statique |
| Modes | `outbound`, `inbound`, et `database` (obsolète) | `outbound` et `inbound` |
| Où tourne un playbook | Dans le propre conteneur du runner, comme processus enfant | Dans un nouveau conteneur par job, de l'image du job |
| Ce dont il a besoin | python et ansible dans sa propre image | Un socket Docker ou Podman, ou un Role sur Kubernetes |
| Pause et reprise | Oui | Oui, depuis la 7.10.0, sur Docker, Podman et Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` ou `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

Le runner Node est obsolète, et supprimé dans la 8.0 avec le mode base de données : [Le runner Node](../run.html) le décrit d'ici là.

---

## Versions

La version du runner suit celle d'AnsibleForms : chaque version de l'application a un runner du même numéro, depuis la 7.8.0. Chaque version publie l'image `ghcr.io/ansibleforms/ansibleforms-rte-runner` pour amd64 et arm64, et des binaires Linux statiques pour amd64 et arm64 avec leurs `SHA256SUMS`, dans les [releases](https://github.com/ansibleforms/runner/releases) d'ansibleforms/runner. Ses changements sont dans son [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un runner fonctionne avec tout contrôleur du même contrat de socket, quelle que soit sa version.
