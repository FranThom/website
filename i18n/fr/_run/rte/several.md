---
layout: default
title: Plusieurs runners
parent: Runner AnsibleForms
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Plusieurs runners
{: .no_toc }

Les jobs d'un runner, davantage de runners, et quand l'un s'arrête ou meurt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Plusieurs jobs sur un runner

Un runner exécute jusqu'à [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks côte à côte, 10 par défaut (`0` ne fixe aucune limite). Un job destiné à un runner plein n'est pas réclamé. En mode socket, le contrôleur ne l'envoie pas tant que le dernier rapport de santé du runner ne montre aucun emplacement libre, et un runner plein ou en cours d'arrêt répond `refused` comme occupé ; en mode base de données, le runner répond `503`. Dans les deux cas, le contrôleur écrit une fois `Waiting for a free slot on runner <name>` dans la sortie et propose à nouveau le job toutes les 10 secondes, pendant [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) au plus (60 par défaut). Le job échoue alors avec *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Un job interrompu pendant son attente se termine `aborted` sans jamais atteindre le runner.

---

## Plusieurs runners

Le contrôleur ne répartit pas de lui-même les jobs entre les runners : chaque job va à un seul runner, celui que nomme le formulaire ou celui par défaut. Davantage de conteneurs de runner aident de deux façons :

* **Comme runners à part entière** : chacun a son propre `RTE_NAME` et sa propre entrée dans **Connexions > Runners** : il demande à rejoindre et un admin l'approuve, ou il présente un jeton d'adhésion (voir [Demander à rejoindre](../runners/list.html#asking-to-join)). Un formulaire en choisit un avec `runner: <name>`, par exemple un runner avec les collections VMware, ou un dans une autre zone réseau ; les autres tournent sur le runner par défaut
* **Comme répliques derrière une même adresse** (mode base de données uniquement) : plusieurs conteneurs de runner avec le même `RTE_URL` et le même `RTE_TOKEN`, comme les pods derrière un Service Kubernetes, partagent un runner, et l'adresse répartit les appels entre eux. Une réplique pleine répond `503`, et l'essai suivant peut tomber sur une autre. Le contrôleur suit un job via la base de données, peu importe donc quelle réplique répond à ses appels de statut

En mode socket (voir [Modes](modes.html)), une entrée de **Connexions > Runners** détient un socket, vers un seul runner : un second runner qui se connecte avec le même `RTE_NAME` reprend le socket au premier. Donnez à chaque runner un nom à lui, et laissez les formulaires choisir entre eux avec `runner:`.

Chaque runner en mode base de données écrit un heartbeat dans la base de données toutes les 10 secondes, et celui qui s'enregistre lui-même vérifie sa ligne de runner toutes les 30 secondes. Pour un runner en mode socket, le nœud du contrôleur qui détient son socket écrit le heartbeat pour lui toutes les 20 secondes, tant que le socket est ouvert. La page **Statut** liste chaque runner avec sa version. Le worker supprime l'entrée qu'un runner en mode base de données a enregistrée lui-même dès que ce runner n'a écrit aucun heartbeat pendant 10 minutes, et quand celui par défaut est une telle entrée dont le runner s'est arrêté, le prochain runner qui vérifie prend le rôle par défaut. Un runner issu du seed de configuration, ajouté à la main ou ayant rejoint via un socket n'est jamais supprimé de cette façon.

---

## Quand un runner s'arrête ou meurt

**Quand un runner s'arrête.** Sur `SIGTERM` (`docker stop`, une mise à jour progressive, une réduction d'échelle), le runner cesse de prendre des jobs : `/ready` répond `503`, et un nouveau job est refusé comme occupé (`503` en mode base de données), si bien que le contrôleur attend, ou, en mode base de données, l'adresse l'envoie à une autre réplique. Les playbooks en cours disposent de [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) pour se terminer, 25 par défaut, puis le runner s'arrête. **Quand un runner meurt.** Un runner Node tué (mémoire épuisée, nœud perdu, fin du délai d'arrêt) emporte ses playbooks avec lui : rien ne les déplace vers un autre runner, et rien ne les exécute à nouveau. Leurs jobs sont terminés comme `abandoned`, par le runner lui-même ou par le contrôleur quand il revient sous le même id, qu'un conteneur redémarré conserve (`rte-<hostname>-<port>`), ou par le worker, une fois que le heartbeat du runner a deux minutes en mode base de données, ou [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) dans un mode socket (60 par défaut). Un playbook qui a gardé des [points de reprise](../jobs/pausing.html#resuming-after-a-runner-restart) est mis en pause à la place. Vérifiez sur les hôtes gérés ce qu'a fait le playbook avant de le relancer.

Un [Runner](runner/) en Go exécute ses jobs dans des conteneurs à eux, qui continuent sans lui : redémarré, il les retrouve et reprend la lecture là où il s'était arrêté. Le conteneur d'un job qui est tué termine son job comme `abandoned` de la même façon.

**Pendant qu'un runner est indisponible.** En mode socket, un nouveau job pour lui attend son socket, jusqu'à `RTE_QUEUE_MINUTES` plus une minute, puis échoue avec *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. En mode base de données, il échoue immédiatement avec *the runner at ... is unreachable*, sauf si une autre réplique répond à son adresse.
