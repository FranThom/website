---
layout: default
title: Une image par job
parent: Environnements d'exécution
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Une image par job
{: .no_toc }

L'image d'un job, les images qu'un runner autorise, les images privées
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : depuis la 7.9.0, le [Runner](runner/) exécute chaque job dans l'image d'un environnement d'exécution, choisie par job.

---

## L'image des jobs

Un job tourne dans l'image que nomme `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` par défaut, sauf si son formulaire en nomme une autre. L'image apporte python et ansible-core, ainsi que les collections et les bibliothèques qu'utilisent les playbooks. Le runner lui-même n'apporte ni l'un ni l'autre : c'est un petit binaire, sans Node.js ni Python. Une autre des [images publiées](images.html), ou l'une des vôtres avec python et ansible-core, convient aussi : construisez-la comme le montre [Construire votre propre RTE](images.html#build-your-own-rte), ou dans le [concepteur](designer.html).

---

## Quelle image

Depuis la 7.9.0, un job peut tourner dans une autre image, que le contrôleur envoie avec le job et que le runner tire avant de le démarrer. L'image est celle que nomme son formulaire avec `executionEnvironment`, sinon l'**Image par défaut** du runner sur [sa page](../runners/runner-page.html#the-settings-tab), sinon `RTE_IMAGE`. Le contrôleur ne propose que ses images autorisées : un formulaire nomme `rte-full`, `rte-core` ou un environnement d'exécution du concepteur dont la construction a réussi (voir [Son environnement d'exécution](../forms/ansible.html#its-execution-environment)).

Un runner Node exécute chaque job dans sa propre image, si bien qu'un job qui nomme une image y échoue, en le signalant.

---

## Images autorisées

Deux paramètres du runner choisissent et limitent les images dans lesquelles tournent ses jobs :

| Variable | Ce qu'elle fait |
|---|---|
| `RTE_IMAGE` | L'image d'un job qui n'en nomme aucune (l'**Image par défaut** de la page du runner l'emporte sur elle) |
| `RTE_IMAGES_ALLOWED` | Les motifs des images qu'un job peut nommer, séparés par des virgules, `*` pour n'importe quel texte (`ghcr.io/myteam/*`) ; vide : toutes |

Le runner fait confiance au contrôleur pour les playbooks qu'il exécute, donc par défaut il accepte toute image que le contrôleur envoie. `RTE_IMAGES_ALLOWED` ajoute un contrôle côté runner, pour un contrôleur partagé ou moins fiable : un motif porte sur l'image entière, barres obliques comprises, et le runner refuse un job dont aucun motif ne correspond à l'image, en nommant l'image.

---

## Images privées

Une image privée est tirée avec l'accès de son [registre](../registries.html), envoyé scellé avec le job. Cet accès sert à ce seul pull et n'est jamais transmis au job. Sur Kubernetes, les pods des jobs tirent plutôt avec les secrets que nomme `RTE_IMAGE_PULL_SECRETS` (voir [Kubernetes](runner/kubernetes.html)).
