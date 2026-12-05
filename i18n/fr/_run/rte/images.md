---
layout: default
title: Ce qu'il contient
parent: Environnements d'exécution
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# Ce que contient un environnement d'exécution
{: .no_toc }

Les trois images publiées, les vôtres, et le contrat que parle un runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les images RTE

Un environnement d'exécution est l'image dans laquelle s'exécute un job : python, ansible-core, et les collections et bibliothèques qu'utilisent les playbooks. Trois sont publiées en couches, chacune construite sur la précédente, avec les mêmes tags que le contrôleur (voir [Tags d'image](../installation/#image-tags)) :

| Image | Ce qu'elle contient | À utiliser |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js et le contrôleur (le [runner Node](run.html)), git, ssh et sshpass. Ni python ni ansible, elle n'exécute donc aucun playbook à elle seule | Pour construire une image avec vos propres versions de python et d'ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | La base, plus python 3.14, ansible-core et quelques bibliothèques courantes (`jmespath`, `netaddr`, `requests`, `paramiko`). Aucune collection | Pour construire une image plus petite avec uniquement les collections et les bibliothèques qu'utilisent vos playbooks |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | Le core, plus le paquet `ansible` sur le même ansible-core, et ce que contenait l'image d'AnsibleForms 6.5 : les collections NetApp, AWS et community, `pandas`, `pyvmomi`, `boto3`, le client mariadb, ytt et quelques outils système | Exécutez-la telle quelle : les playbooks de la 6.5 y trouvent ce qu'ils utilisaient |

Le [Runner](runner/) exécute chaque job dans un conteneur de l'une d'elles, `rte-core` sauf réglage contraire, et le runner Node tourne lui-même dans l'une d'elles. Chaque couche tourne en tant qu'utilisateur `node` (uid 1000), et les playbooks tournent aussi sous cet utilisateur.

Depuis la 7.6.0, chaque couche est publiée pour `linux/amd64` et `linux/arm64` sous le même tag. Une image que vous construisez à partir d'une couche est construite pour l'architecture de la machine qui la construit : pour des hôtes arm64, construisez-la sur l'un d'eux, ou avec `docker buildx build --platform linux/arm64`.

---

## Construire votre propre RTE

Partez de `ansibleforms-rte-core` et ajoutez les collections et bibliothèques python de vos playbooks, comme ce Dockerfile NetApp :

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

L'environnement python et le dossier des collections appartiennent à `node`, ces installations n'ont donc pas besoin de root. Une couche qui installe des paquets système passe en `USER root` pour eux et revient à `USER node` à la fin. Pour apporter votre propre python et votre propre ansible, partez de `ansibleforms-rte-base`, qui n'a ni l'un ni l'autre.

Gardez l'image alignée sur la version du contrôleur : `:7` suit le `:7` du contrôleur. Les collections et les rôles peuvent aussi être montés au lieu d'être intégrés, dans `/etc/ansible/collections` et `/etc/ansible/roles`. Aucune reconstruction n'est alors nécessaire à chaque modification, mais ce qui s'exécute dépend de ce volume ; les bibliothèques python vont toujours dans l'image. Tout intégrer est reproductible et démarre vite, c'est donc la voie à suivre en production.

Le concepteur peut aussi définir une telle image et la construire pour vous : voir [Dans le concepteur](designer.html).

---

## Le contrat

Ce que le contrôleur et un runner AnsibleForms doivent partager, c'est leur contrat, un numéro que les deux annoncent. Un runner d'une version plus ancienne continue de fonctionner avec un contrôleur plus récent tant que les deux parlent le même contrat ; quand une version le change, ses notes de version indiquent que les runners doivent être mis à jour. Chaque mode a le sien :

| Mode | Contrat | En cas de discordance |
|---|---|---|
| Sortant, Entrant | 3, nouveau dans la 7.3.0 | Le contrôleur ferme le socket du runner avec le code `4409` et journalise *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Un runner sortant journalise *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Un job envoyé avec un autre contrat est refusé |
| Base de données (obsolète) | 2, depuis la 7.0.0 | Le runner refuse les jobs du contrôleur |

**Tester la connexion** sur le runner indique quel contrat il parle et lequel il faut au contrôleur (voir [Tester la connexion](../runners/runner-page.html#test-connection)), et la ligne **Runners** de la page **Statut** exécute la même vérification.
