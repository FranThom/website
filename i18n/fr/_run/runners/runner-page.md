---
layout: default
title: "Paramètres d'un runner"
parent: Runners
nav_order: 3
translated_from: ad871a50242485eae263cd826f1795ea67641e61
---

# Paramètres d'un runner
{: .no_toc }

Ses onglets, les paramètres d'un runner AnsibleForms, Tester la connexion
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Onglets

La page d'un runner affiche les étapes de sa boîte de dialogue sous forme d'onglets, plus ce qui s'exécute sur lui :

| Onglet | Ce qu'il contient |
|---|---|
| Détails | Le nom et la description, l'interrupteur **Par défaut** et l'interrupteur **Activé**, identiques pour tous les types de runners |
| Type | Le produit, comme dans la boîte de dialogue. Pour un runner AnsibleForms, aussi son **Mode** : **Base de données (obsolète)**, **Entrant** ou **Sortant**, le `RTE_MODE` avec lequel il tourne (voir [Modes](../rte/modes.html)) |
| Paramètres | Propre à un runner AnsibleForms : son **Mode** en toutes lettres et, en mode socket, sa **Connexion**, ses paramètres (voir [L'onglet Paramètres](#the-settings-tab)), son **Image par défaut** et son **Image** |
| Identifiants | L'**Identifiant** avec lequel il se connecte, un identifiant de Connexions > Identifiants du type du runner, qui contient son jeton ou son accès et l'adresse de son serveur. Celui d'un runner AnsibleForms contient son `RTE_TOKEN`, et son adresse sauf s'il est sortant. **Projet** pour Semaphore, Rundeck et Jenkins |
| Formulaires | Les formulaires qui s'exécutent sur lui, et comment : **Le nomme** ou **Comme runner par défaut**. Une ligne ouvre le formulaire |
| Jobs | Les 100 derniers jobs exécutés sur lui, avec leur statut, leur début, leur fin et leur durée. Une ligne ouvre le job |

Chaque onglet a sa propre adresse, comme `/settings/runners/<id>/rte` pour Paramètres, si bien qu'un lien ou un favori l'ouvre. Un runner sans cet onglet s'ouvre sur Détails.

Les deux interrupteurs de l'onglet Détails sont des champs comme les autres, écrits par **Enregistrer**. **Par défaut** fait du runner celui par défaut de son type ; il se désactive en faisant d'un autre runner celui par défaut. **Activé** active ou désactive le runner : désactivé, aucun job ne lui est envoyé, y compris comme runner par défaut de son type (voir [Par défaut et Activé](list.html#default-and-enabled)).

Un runner qui a demandé à rejoindre s'ouvre avec un encadré jaune, **Ce runner demande à rejoindre**, avec son empreinte et ce qu'il a dit de lui-même, et **Approuver** et **Refuser** (voir [Approuver un runner](list.html#approving-a-runner)). Un runner du [seed de configuration](../seed/) l'indique en haut de sa page, et est en lecture seule.

---

## L'onglet Paramètres

L'onglet Paramètres gère un runner AnsibleForms depuis le contrôleur, sans modifier son environnement là où il tourne. **Connexion.** Un runner en mode socket affiche un badge : **Connecté** ou **Non connecté**. Au survol, **Connecté** montre le nœud du contrôleur qui détient son socket, la version du runner, et combien de ses jobs tournent. **Non connecté** signifie qu'aucun nœud du contrôleur ne détient de socket vers lui : vérifiez que le runner tourne, son adresse ou `CONTROLLER_URL`, et son jeton.

**Paramètres.** Un runner en mode sortant ou entrant a quatre paramètres, chacun vide par défaut :

| Paramètre | Équivalent de | Ce qu'il fait |
|---|---|---|
| Jobs simultanés max. | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Combien de playbooks il exécute à la fois, `10` par défaut ; `0` ne fixe aucune limite |
| Cache des fichiers | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Quelle quantité des fichiers de job envoyés par le contrôleur il conserve, en Mo, `1024` par défaut ; `0` n'en garde aucun |
| Délai d'arrêt | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Combien de temps un runner qui s'arrête attend ses playbooks en cours, `25` secondes par défaut |
| Fichiers de job | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfert** : le contrôleur envoie les fichiers d'un job avec le job. **Local** : il exécute depuis ses propres dossiers montés |

**Quelle valeur l'emporte.** Une valeur sur la page l'emporte sur la même variable définie sur le runner. Un champ laissé vide utilise la variable propre du runner, sinon la valeur par défaut. Sous chaque champ, la page indique laquelle : **Remplace RTE_MAX_JOBS défini sur le runner (3)**, ou **Vide : le runner utilise sa propre RTE_MAX_JOBS, 3** ; le texte indicatif montre la valeur que représente un champ vide.

**Comment ils atteignent le runner.** Les paramètres sont stockés avec le runner dans la base de données du contrôleur. Le contrôleur les envoie par le socket du runner quand il se connecte et chaque fois qu'ils sont enregistrés, et le runner les applique immédiatement : un cache plus petit est réduit, une nouvelle limite compte à partir du job suivant. Le runner ne les garde qu'en mémoire et n'écrit aucun fichier : après un redémarrage, il les reçoit à nouveau en se connectant, avant son premier job.

Un runner Node en mode base de données (obsolète) n'a pas de socket : il lit ces paramètres depuis ses propres variables, et l'onglet l'indique.

**Image par défaut.** Depuis la 7.9.0, un [Runner](../rte/runner/) connecté, qui exécute chaque job dans un conteneur à part, a une **Image par défaut** sur cet onglet : l'image dans laquelle ses jobs s'exécutent quand leur formulaire n'en nomme aucune. Il propose `rte-full`, `rte-core` et les environnements d'exécution du concepteur dont la construction a réussi. Laissée sur **Sa propre image (RTE_IMAGE)**, les jobs s'exécutent dans le `RTE_IMAGE` du Runner. Un formulaire nomme la sienne avec `executionEnvironment` (voir [Son environnement d'exécution](../forms/ansible.html#its-execution-environment)). Un runner Node exécute chaque job dans sa propre image : son onglet n'a pas ce champ.

---

## Tester la connexion

Les boutons en haut à droite agissent sur le runner tel qu'il est enregistré. À côté d'**Enregistrer** se trouvent **Tester la connexion** et **Supprimer**, et dans l'onglet Identifiants **Ajouter un identifiant**, qui crée un identifiant du type du runner et le choisit. Un jeton ou un mot de passe n'est plus jamais affiché une fois enregistré : changez-le sur l'identifiant.

**Tester la connexion** vérifie que le runner répond et accepte son jeton ou son accès, et l'indique dans un message : **Runner connection is OK**, ou la raison de l'échec. Il n'exécute aucun job. Pour un runner AnsibleForms, il vérifie aussi le contrat que parle le runner (voir [Le contrat](../rte/images.html#the-contract)) :

| Mode | Ce que lit le test | Quand il échoue |
|---|---|---|
| Sortant ou Entrant | Qui détient son socket, tel que chaque nœud du contrôleur l'enregistre, et ce qu'a dit le runner à sa connexion. Il n'appelle rien | Aucun nœud du contrôleur ne détient de socket vers lui : *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, ou pour un runner entrant, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Ou le runner parle un autre contrat que le 3 |
| Base de données (obsolète) | Le `/rte/v1/health` du runner, appelé avec son jeton | Le runner ne répond pas à son adresse, refuse le jeton, ou parle un autre contrat que le 2 |

Le badge **Connexion** de l'onglet Paramètres montre le même état du socket sans test.
