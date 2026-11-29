---
layout: default
title: Ajouter un dépôt
parent: Dépôts git
nav_order: 1
translated_from: 8ca8c4cfcf31ad82473adb945ea594e34326d99c
---

# Ajouter un dépôt
{: .no_toc }

La page Dépôts, chaque champ d'un dépôt, et la déclaration d'un dépôt dans le config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La page Dépôts

Les dépôts se gèrent dans **Paramètres > Connexions > Dépôts**, qui nécessite l'[option de rôle](../config/roles.html#role-options) `showSettings` ou, depuis la 7.3.0,
`showConnectionsSettings`. Certaines modifications sont réservées à un admin, voir [ci-dessous](#who-may-change-a-repository).

![Dépôts](../assets/screenshots/git.jpg)

La liste affiche **Activé** (depuis la 7.9.0), le **Nom**, la **Branche**, le **Head** (le hash court du commit extrait), la **Description**,
**Pull** et **Push**. L'onglet **Détails** d'un dépôt affiche les mêmes badges Pull et Push au-dessus de son head :

| Colonne | Ce qu'elle indique |
|---|---|
| **Pull** | Le dernier clonage, pull ou réinitialisation : **En cours** pendant que git travaille, puis **Réussi** ou **Échoué** ; un tiret avant le premier |
| **Push** | **Échoué** quand le dernier push a échoué ; **Modifications en attente** quand des modifications enregistrées ici, par le concepteur, ne sont pas encore poussées vers le dépôt distant ; **Réussi** quand rien n'attend ; un tiret avant le premier push |

**Réussi** dans la colonne Push signifie seulement que rien n'attend d'être poussé : le dépôt distant peut encore contenir des commits plus récents qu'un
pull rapatrie. Le menu de chaque ligne contient ces actions :

| Action | Ce qu'elle fait |
|---|---|
| **Modifier** | Modifier les champs ci-dessous |
| **Pull** | Cloner le dépôt, ou faire un pull quand l'arbre de travail existe déjà |
| **Push** | Committer et pousser l'arbre de travail ; uniquement sur les dépôts ayant un type d'usage coché, et activé seulement tant qu'il y a des modifications non encore poussées |
| **Réinitialiser** | Supprimer l'arbre de travail et le cloner de nouveau, ce qui abandonne les modifications locales |
| **Modifier les identifiants** | Ouvrir l'onglet **Identifiants** du dépôt, pour choisir l'identifiant qu'utilise git |
| **Activer** ou **Désactiver** | L'activer ou la désactiver à l'instant, selon le cas (depuis la 7.9.0), voir [Désactiver un dépôt](#turning-a-repository-off) |
| **Afficher la sortie du dernier pull** | Afficher la sortie de git pour le dernier clonage, pull ou réinitialisation, avec le mot de passe masqué |
| **Afficher la sortie du dernier push** | Afficher la sortie de git pour le dernier push, avec le mot de passe masqué |
| **Supprimer** | Supprimer l'enregistrement et son arbre de travail sous `REPO_PATH` ; réservé à un admin |

**Tout puller**, au-dessus de la liste, fait un pull de tous les dépôts à la fois, ceux qui sont désactivés exceptés. Depuis la 7.9.0, chaque ligne a une case à cocher : les
lignes cochées sont supprimées ensemble, sauf un dépôt qui contient des objets de l'application, dont la suppression pose sa propre question depuis sa ligne.

Une seule opération git s'exécute à la fois sur un dépôt. Une deuxième est refusée avec
`Repository '<name>' not found or already running, try again later`.

---

## Ajouter un dépôt

Cliquez sur **Ajouter un dépôt** : un assistant demande les champs en quatre étapes (**Dépôt**, **Identifiants**, **Utilisation**, **Planification
du pull**), et AnsibleForms lance le clonage en arrière-plan dès que vous enregistrez.

![Modifier un dépôt](../assets/screenshots/git-edit.jpg)

| Champ | Obligatoire | Signification |
|---|---|---|
| **Nom** | oui | Le nom du dossier sous `REPO_PATH` ; lettres, chiffres, tiret, tiret bas et point |
| **Branche** | oui | La branche à cloner, à puller et à pousser, par exemple `main` ; obligatoire depuis la 7.3.0. Seul un dépôt du config seed peut l'omettre, pour cloner la branche par défaut du dépôt distant |
| **Identifiant** | non | Un identifiant de [Connexions > Identifiants](../credentials.html) avec le mot de passe ou le jeton qu'utilise git, l'utilisateur étant facultatif ; **Ajouter un identifiant** en crée un |
| **URI** | oui | Le dépôt distant, `https://...` ou SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Activer le pull planifié** | non | Faire un pull du dépôt selon une planification |
| **Planification du pull** | non | Quand faire le pull, sous forme d'expression cron ; affiché une fois le pull planifié activé |
| **Description** | oui | Une description libre |
| **Utilisation** | non | Les types d'usage, ce que contient le dépôt : une case chacun, sous six rubriques, voir [Configuration dans git](config-as-code.html#the-usage-types) |
| **Pull au démarrage de l'application** | non | Cloner le dépôt, ou en faire un pull, à chaque démarrage d'AnsibleForms |
| **Activé** | non | Depuis la 7.9.0, à la fin des **Détails** de sa page, activé par défaut : voir [Désactiver un dépôt](#turning-a-repository-off) |

Renommer un dépôt déplace son arbre de travail vers le nouveau dossier, ainsi que sa planification de pull. Un dépôt d'avant
la 7 qui a encore son propre utilisateur l'indique dans son onglet **Identifiants** : choisissez un identifiant pour le remplacer.

---

## Désactiver un dépôt

Depuis la 7.9.0, un dépôt désactivé garde ses paramètres et son arbre de travail, mais l'application ne le puise plus et ne le lit plus.

Désactivez-le avec **Désactiver** dans le menu de sa ligne, à l'instant, ou avec l'interrupteur **Activé** à la fin de son onglet **Détails**, écrit par
**Enregistrer**. Tant qu'il est désactivé :

- il n'est pas pullé : ni selon sa planification, ni au démarrage, ni par **Tout puller**, et un **Pull**, **Push** ou **Réinitialiser** de ce dépôt est refusé,
  avec `The repository '<name>' is disabled` ;
- rien n'en est lu : ses formulaires, playbooks, inventaires, workflows, rôles, catégories, constantes, environnements d'exécution et les
  objets de ses types d'usage sont ignorés, comme s'il n'existait pas ;
- rien n'y est enregistré : un enregistrement du concepteur ou d'un objet qu'il contient est refusé, en le disant.

Réactivé, il est pullé aussitôt en arrière-plan, ou cloné s'il ne l'a jamais été. Un dépôt ajouté désactivé n'est pas cloné
tant qu'il n'est pas activé.

---

## Qui peut modifier un dépôt

Le contenu d'un dépôt devient ce qu'AnsibleForms charge et exécute : depuis la 7.3.0, un utilisateur sans le rôle `admin` ne peut donc plus :

- ajouter ou supprimer un dépôt ;
- changer son **URI** ou sa **Branche** ;
- cocher ou décocher l'un de ses types d'usage.

Il peut toujours changer sa description, sa planification de pull et son identifiant, et faire un pull, un push ou une réinitialisation. Un identifiant qu'utilise un runner,
une connexion ou une méthode de connexion ne peut pas être choisi par lui ; le refus le nomme, et ne dit rien de ce qu'il contient.

---

## Déclarer des dépôts dans le config seed

Les dépôts peuvent aussi être déclarés dans le [config seed](../seed/), pour qu'une nouvelle instance les clone à son premier démarrage.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Les champs sont ceux de la page, `credential` (un identifiant du seed ou de l'application), `rebase_on_start` (**Pull au démarrage de
l'application**) et `cron` (la planification du pull) compris ; `user` et `password` sont toujours acceptés à la place d'un identifiant. Un
dépôt issu du seed est en lecture seule dans l'interface, et il est cloné de nouveau au démarrage quand son arbre de travail est absent ; voir
[Objets gérés](../seed/managed-objects.html).

Un dépôt avec `enabled: false` est désactivé, et l'entrée `controller_repositories:` d'un dépôt l'écrit quand il est désactivé.
Chaque type d'usage est un drapeau `use_for_<type>`, comme `use_for_credentials`. Depuis la 7.8.0, `use_for_config` est un alias déprécié de
`use_for_roles`, `use_for_categories` et `use_for_constants`, encore lu avec un avertissement et supprimé dans la 8.0.
