---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# Le RTE Runner en Go
{: .no_toc }

Un Runner en Go qui exécute chaque job dans un conteneur à lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ce qu'est le RTE Runner, en quoi il diffère du RTE Node, et où l'exécuter.

| Page | Ce qu'elle couvre |
|---|---|
| [Docker et Podman](docker.html) | L'exécuter sur un hôte de conteneurs, depuis son image ou comme binaire statique |
| [Kubernetes](kubernetes.html) | L'exécuter dans un cluster, chaque job dans un pod à lui, et le Role dont il a besoin |
| [Paramètres](settings.html) | Chaque variable d'environnement qu'il lit, et sa valeur par défaut |

---

## Ce qu'il est

Le RTE Runner est un produit à part, [ansibleforms/runner](https://github.com/ansibleforms/runner) : le RTE porté en Go.

Il rejoint le contrôleur comme le fait un RTE et exécute les playbooks et les workflows que le contrôleur lui confie. Contrairement au
RTE Node, il n'exécute aucun playbook dans son propre conteneur : chaque job tourne dans un nouveau conteneur à lui, sur Docker, Podman ou
Kubernetes, supprimé une fois le job terminé.

Il ne parle que les modes socket : `outbound` et `inbound` (voir [Modes](../modes.html)). Le mode base de données, obsolète, reste sur le
RTE Node jusqu'à la 8.0. Un RTE encore en mode base de données passe d'abord à un mode socket, comme le montre
[Base de données (obsolète)](../modes.html#database-deprecated).

---

## Fonctionnement

Le contrôleur confie chaque job à l'un de ses Runners, avec les fichiers du playbook et les identifiants du job scellés pour lui.

1. **Le conteneur du job** : le Runner démarre pour le job un conteneur de [`RTE_IMAGE`](settings.html), et écrit le job sur son
   stdin : ses fichiers, ses extra vars et ses secrets
2. **L'exécution** : dans ce conteneur, le propre binaire du Runner exécute le playbook avec l'ansible-core de l'image, avec son
   inventaire, ses identifiants, sa limite et ses extra vars
3. **La sortie** : la sortie du job, ses événements et sa fin reviennent sous forme de lignes numérotées, que le Runner lit comme
   les logs du conteneur et envoie au contrôleur, ses secrets masqués
4. **La fin** : le conteneur est supprimé une fois le job terminé. Un abandon arrête le conteneur

Rien n'est partagé sur le réseau ni sur un disque entre le Runner et ses jobs. Un Runner redémarré retrouve les conteneurs de ses jobs et
reprend la lecture là où il s'était arrêté, et ce que le contrôleur n'avait pas encore enregistré est renvoyé après une reconnexion.

---

## Pause et reprise

Depuis le Runner 7.10.0, un job de playbook peut être mis en pause et repris sur Docker, Podman et Kubernetes, comme sur le RTE Node.

Une pause laisse le playbook finir la tâche en cours et le retient avant la suivante, son processus vivant, jusqu'à ce qu'une reprise
le laisse continuer. Le Runner garde ses pauses après un redémarrage, et un playbook dont un redémarrage a perdu le conteneur reprend à
sa première tâche non terminée.

Une pause n'atteint pas tous les jobs :

- Sur Kubernetes, un job démarré avant la mise à jour du Runner vers la 7.10.0 ne peut pas être mis en pause
- Une pause qui ne peut pas atteindre un job est consignée dans le log du Runner, et le job continue

---

## Modes et moteurs

Deux paramètres façonnent un Runner : la façon dont il rejoint le contrôleur, et ce qui exécute les conteneurs de ses jobs.

| `RTE_MODE` | Comment il rejoint |
|---|---|
| `outbound` (par défaut) | Il appelle le contrôleur et garde un socket ouvert : aucun port à ouvrir côté Runner |
| `inbound` | Le contrôleur l'appelle : pour un Runner que le contrôleur peut atteindre, mais pas l'inverse |

| `RTE_ENGINE` | Ce dont le Runner a besoin |
|---|---|
| `docker` | Le socket Docker monté (`RTE_ENGINE_SOCKET` ou `DOCKER_HOST` s'il est ailleurs) |
| `podman` | Le socket Podman monté (`RTE_ENGINE_SOCKET` ou `CONTAINER_HOST` s'il est ailleurs) |
| `kubernetes` | Un pod dont le service account a le [Role](kubernetes.html#the-role) dont il a besoin |

Sans `RTE_ENGINE`, il choisit `kubernetes` quand il tourne dans un pod, sinon `docker`.

Un Runner rejoint comme le fait un RTE : il demande à rejoindre et attend l'approbation d'un admin, ou un
[jeton d'adhésion](../../runners/registration.html#join-tokens) l'approuve aussitôt (voir [Enregistrement](../../runners/registration.html)).

---

## L'image des jobs

Un job tourne dans l'image que nomme `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` par défaut, sauf si son formulaire en nomme une autre.

L'image apporte python et ansible-core, ainsi que les collections et les bibliothèques qu'utilisent les playbooks. Le Runner lui-même
n'apporte ni l'un ni l'autre : c'est un petit binaire, sans Node.js ni Python. Une autre des [images RTE](../images.html), ou l'une des
vôtres avec python et ansible-core, convient aussi : construisez-la comme le montre [Construire votre propre RTE](../images.html#build-your-own-rte).

---

## Une image par job

Depuis la 7.9.0, un job peut tourner dans une autre image, que le contrôleur envoie avec le job et que le Runner tire avant de le démarrer.

L'image est celle que nomme son formulaire avec `executionEnvironment`, sinon l'**Image par défaut** du runner sur
[sa page](../../runners/runner-page.html#an-rtes-settings), sinon `RTE_IMAGE`. Le contrôleur ne propose que ses images autorisées : un
formulaire nomme `rte-full`, `rte-core` ou un environnement d'exécution du Designer dont la construction a réussi (voir
[Son environnement d'exécution](../../forms/ansible.html#its-runtime-environment)).

Deux paramètres du Runner choisissent et limitent les images dans lesquelles tournent ses jobs :

| Variable | Ce qu'elle fait |
|---|---|
| `RTE_IMAGE` | L'image d'un job qui n'en nomme aucune (l'**Image par défaut** de la page du runner l'emporte sur elle) |
| `RTE_IMAGES_ALLOWED` | Les motifs des images qu'un job peut nommer, séparés par des virgules, `*` pour n'importe quel texte (`ghcr.io/myteam/*`) ; vide : toutes |

Le Runner fait confiance au contrôleur pour les playbooks qu'il exécute, donc par défaut il accepte toute image que le contrôleur envoie.
`RTE_IMAGES_ALLOWED` ajoute un contrôle côté Runner, pour un contrôleur partagé ou moins fiable : un motif porte sur l'image entière,
barres obliques comprises, et le Runner refuse un job dont aucun motif ne correspond à l'image, en nommant l'image.

Une image privée est tirée avec l'accès de son [registre](../../registries.html), envoyé scellé avec le job, utilisé pour ce seul pull
et jamais transmis au job. Sur Kubernetes, les pods des jobs tirent plutôt avec les secrets que nomme `RTE_IMAGE_PULL_SECRETS`.

---

## À côté du RTE Node

Pour le contrôleur, tous deux sont des runners de type RTE, et un contrôleur peut avoir des deux.

| | RTE Node | RTE Runner |
|---|---|---|
| Écrit en | Node.js, le serveur AnsibleForms avec `AF_ROLE=rte` | Go, un seul binaire statique |
| Modes | `outbound`, `inbound`, et `database` (obsolète) | `outbound` et `inbound` |
| Où tourne un playbook | Dans le propre conteneur du RTE, comme processus enfant | Dans un nouveau conteneur par job, de `RTE_IMAGE` |
| Ce dont il a besoin | python et ansible dans sa propre image | Un socket Docker ou Podman, ou un Role sur Kubernetes |
| Pause et reprise | Oui | Oui, depuis la 7.10.0, sur Docker, Podman et Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` ou `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Versions

La version du Runner suit celle d'AnsibleForms : chaque version de l'application a un Runner du même numéro, depuis la 7.8.0.

Chaque version publie l'image `ghcr.io/ansibleforms/ansibleforms-rte-runner` pour amd64 et arm64, et des binaires Linux statiques pour
amd64 et arm64 avec leurs `SHA256SUMS`, dans les [releases](https://github.com/ansibleforms/runner/releases) d'ansibleforms/runner.
Ses changements sont dans son [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Un Runner fonctionne avec tout contrôleur du même contrat de socket, quelle que soit sa version.
