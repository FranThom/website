---
layout: default
title: Rôles
parent: Dépôts git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: d8f1e94b5f472de55673a33593062db118cf8d52
---

# Rôles
{: .no_toc }

Associer utilisateurs et groupes à des rôles, sous controller_roles: dans git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins : les rôles disent qui peut se connecter, quels formulaires chaque utilisateur voit et exécute, et ce qu'il peut faire d'autre dans l'application.

---

## Les rôles dans un dépôt

Les rôles sont une liste sous `controller_roles:`, lue depuis le dépôt qui a le type d'usage **Rôles**, un dépôt au plus.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Le type d'usage **Rôles** se trouve sous **Accès** dans l'étape **Utilisation** d'un dépôt (voir [Les types d'usage](config-as-code.html#the-usage-types)). Tout fichier YAML du dépôt, de n'importe quel nom et dans n'importe quel dossier, qui donne `controller_roles:` au premier niveau contient des rôles : un seul fichier peut tous les contenir, ou ils peuvent être répartis sur plusieurs, servis dans l'ordre de leurs fichiers. Un rôle se trouve par son nom, il n'est donc donné qu'une fois, dans un seul fichier.

Chaque rôle est vérifié séparément : un rôle non valide est refusé seul, sa dernière version lue étant servie entre-temps, et les autres sont servis. Un rôle qui nomme un groupe ou un utilisateur local, un runner ou un coffre de secrets absent est servi tel quel, et le nom est signalé sur la page du dépôt et dans sa sortie de pull, pour qu'une faute de frappe ne passe pas inaperçue. Les rôles `admin` et `default` existent toujours : celui qu'un pull ne donne plus garde sa dernière version, sinon `admin` contient `local/admins` et `default` rien de plus que les valeurs par défaut de l'application.

Sans dépôt pour eux, les rôles sont ceux de la configuration de base : sa copie dans la base de données, ou le fichier de [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (voir [D'où la configuration de base est lue](../customization/configuration.html#where-the-base-configuration-is-read-from)). Activer **Rôles** pour un dépôt les y écrit, en attendant son **Push** (voir [Activer ou désactiver un usage](config-as-code.html#turning-a-usage-on-or-off)).

---

## Champs d'un rôle

Chaque entrée de `controller_roles:` a ces champs ; un rôle nomme au moins un groupe ou un utilisateur, le rôle `default` mis à part.

| Champ | Ce qu'il contient |
|---|---|
| `name` | Le nom du rôle, unique parmi les rôles ; un formulaire le liste dans ses `roles` |
| `description` | À quoi sert le rôle, affiché dans la liste des rôles |
| `groups` | Les groupes dont les membres reçoivent le rôle, chacun avec son préfixe : `local/operators`, `ldap/Domain Admins` |
| `users` | Les utilisateurs qui reçoivent le rôle, chacun avec son préfixe : `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Ce que les utilisateurs du rôle peuvent faire, voir [Options de rôle](#role-options) |
| `credentials` | Les identifiants que les utilisateurs du rôle peuvent utiliser, sous forme d'expressions régulières sur le nom entier (depuis la 7.0.0) |
| `secretStores` | Les coffres de secrets que les utilisateurs du rôle peuvent lire en ligne, par nom (depuis la 7.0.0) |
| `runners` | Les runners sur lesquels les jobs du rôle peuvent s'exécuter, par nom (depuis la 7.0.0) |

Un utilisateur dont aucun rôle ne liste `credentials` peut utiliser tous les identifiants. Dès que l'un de ses rôles les liste, il peut utiliser ce qu'autorise l'un des rôles qui les listent, et le rôle `admin` n'est jamais limité ; `__self__` est la base de données propre à AnsibleForms. Un lancement qui a besoin d'un identifiant que les rôles n'autorisent pas est refusé avant la création du job. `secretStores` et `runners` se combinent entre rôles de la même façon : `runners` limite le `runner` du formulaire, ou le runner par défaut quand il n'en nomme aucun.

---

## Qui reçoit un rôle

Un rôle nomme ses membres par leur source et leur nom, et un utilisateur reçoit chaque rôle qui le nomme, lui ou l'un de ses groupes.

| Préfixe | Nomme | Correspondance |
|---|---|---|
| `local/` | Un utilisateur ou un groupe local | [Comptes locaux](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un utilisateur LDAP par son nom d'utilisateur, un groupe par son CN, tous deux sensibles à la casse | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un utilisateur Microsoft Entra ID par son UPN, un groupe par son object id (de préférence) ou son nom d'affichage | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un utilisateur OIDC par son `preferred_username`, un groupe tel que le donne le claim de groupes du fournisseur | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, le préfixe Entra ID d'avant la 7.3, fonctionne toujours comme `entraid/`, déprécié et supprimé dans la 8.0 ; l'application écrit `entraid/`. Un bearer token [JWT](../authentication/jwt.html) est traité comme une connexion OIDC. La façon dont une connexion trouve les groupes d'un utilisateur est décrite dans [De l'utilisateur aux rôles](../authentication/#from-user-to-roles), et les vues [Compte](../profile/account.html) et [Autorisations](../profile/permissions.html) du profil montrent à chaque utilisateur ce qu'il a reçu.

---

## Les rôles admin et default

Chaque ensemble de rôles a un rôle `admin` et un rôle `default`, et la page des rôles les affiche tous deux comme **Requis** : un enregistrement sans l'un d'eux est refusé. Les membres de `admin` sont des admins : tous les formulaires, le concepteur, les paramètres et les utilisateurs. Un rôle d'un autre nom rend aussi ses membres admins avec l'[option `admin`](#role-options), si bien qu'une équipe garde sa propre nomenclature (`platformAdmins`, `infra_admins`). Quand les rôles ne peuvent pas du tout être lus, les membres de `local/admins` reçoivent quand même le rôle `admin`, pour pouvoir se connecter et les corriger.

Chaque utilisateur connecté a le rôle `default`, si bien qu'un formulaire avec `roles: [default]` est ouvert à tous ceux qui peuvent se connecter. Il n'y a pas d'accès anonyme : personne ne reçoit ce rôle sans se connecter. Il ne nomme ni groupes ni utilisateurs, puisqu'il s'applique déjà à tout le monde, et ses `options` sont les valeurs par défaut de tous, comme décrit dans [Options de rôle](#role-options).

`default` s'appelait `public` avant la 7.0.0, et l'ancien nom fonctionne toujours :

- **Dans un formulaire**, `roles: [public]` correspond toujours à tous les utilisateurs, les formulaires de vos dépôts n'ont donc pas besoin d'être modifiés.
- **Dans la configuration de base**, un rôle appelé `public` est renommé `default` au chargement, après une sauvegarde.
- **Dans un modèle ytt**, le rôle n'est renommé que dans ce qu'il produit, avec un avertissement ; la 8.0 y refuse `public`.

Un ensemble de rôles qui a à la fois un rôle `default` et un rôle `public` est refusé, car il s'agit du même rôle.

---

## Modifier les rôles dans l'application

Les rôles se modifient aussi sous **Paramètres > Accès > Rôles**, et un enregistrement les réécrit là d'où ils sont lus. **Ajouter un rôle** ouvre l'assistant **Nouveau rôle**, en quatre étapes depuis la 7.8.0 :

| Étape | Ce qu'elle demande |
|---|---|
| **Détails** | Le nom, unique parmi les rôles, et la description. **Suivant** attend un nom qu'aucun autre rôle ne porte |
| **Autorisations** | Les [options de rôle](#role-options), dans leurs quatre groupes, en partant des valeurs par défaut de tous |
| **Utilisateurs** | Les utilisateurs que nomme le rôle, chacun choisi avec **Ajouter un utilisateur** |
| **Groupes** | Les groupes que nomme le rôle, chacun choisi avec **Ajouter un groupe** |

**Enregistrer**, à la dernière étape, ajoute le rôle et enregistre les rôles ; si l'enregistrement est refusé, l'assistant reste ouvert et rien n'est ajouté. Une ligne de la liste ouvre la page du rôle, avec ses onglets **Détails** (nom, description et autorisations), **Utilisateurs**, **Groupes** et **Formulaires**. **Ajouter un rôle** est désactivé tant que les rôles ne peuvent pas être enregistrés depuis la page, par exemple quand ils viennent d'un modèle ytt.

Un utilisateur ayant accès aux paramètres modifie les rôles, mais seul un admin change qui le rôle `admin` rend admin, et aucun enregistrement ne peut retirer l'administration à l'admin qui enregistre. Un enregistrement est refusé tant que quelqu'un détient le [verrou du concepteur](../designer/lock.html).

Avec un dépôt pour les rôles, un enregistrement n'écrit que les rôles qu'il a modifiés, chacun dans son propre fichier, les commentaires et les autres entrées gardés, et la modification attend le **Push** du dépôt. Il est refusé tant que le dépôt n'est pas cloné, tant que ses rôles sont un modèle ytt, ou tant que git contient un rôle que l'application refuse : corrigez-le d'abord dans git.

---

## Options de rôle

Les `options` d'un rôle activent ou désactivent des fonctionnalités pour ses membres. La page du rôle les affiche en quatre groupes, chaque option avec un (i) qui explique ce qu'elle donne, le même texte que celui de la vue **Autorisations** du profil :

| Option | Permet à l'utilisateur de | Défaut |
|---|---|---|
| **Paramètres** | | |
| `showSettings` | Voir et modifier toutes les pages de paramètres ; le journal du serveur et les sauvegardes ont leurs propres options | Admins uniquement |
| `showAppearanceSettings` | Modifier les paramètres d'apparence, sans les autres paramètres (depuis la 7.3.0) | Désactivé |
| `showConnectionsSettings` | Gérer les paramètres de connexions (identifiants, runners et plus), sans les autres paramètres (depuis la 7.3.0) | Désactivé |
| `showLogs` | Voir le journal du serveur | Admins uniquement |
| `showAuditLog` | Voir le journal d'audit, sans les autres paramètres (depuis la 7.3.0) | Admins uniquement |
| `allowBackupOps` | Sauvegarder et restaurer la base de données | Admins uniquement |
| **Concepteur** | | |
| `showDesigner` | Voir et utiliser le concepteur | Admins uniquement |
| `allowFormDesign` | Modifier les formulaires, les catégories et les constantes dans le concepteur. Sans elle, lecture seule (depuis la 7.3.0) | Activé |
| `designAllForms` | Voir et modifier tous les formulaires dans le concepteur. Sans elle, seulement les formulaires des rôles de l'utilisateur (depuis la 7.5.0) | Activé |
| `allowPlaybookDesign` | Modifier les playbooks dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `designAllPlaybooks` | Voir et modifier tous les playbooks dans le concepteur. Sans elle, seulement ceux qu'utilisent les formulaires de l'utilisateur ou qu'aucun formulaire n'utilise encore (depuis la 7.5.0) | Activé |
| `allowWorkflowDesign` | Modifier les workflows dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `designAllWorkflows` | Voir et modifier tous les workflows dans le concepteur. Sans elle, seulement ceux qu'utilisent les formulaires de l'utilisateur ou qu'aucun formulaire n'utilise encore (depuis la 7.5.0) | Activé |
| `allowInventoryDesign` | Modifier les inventaires dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `allowVarsFileDesign` | Modifier les fichiers de variables dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `allowRteDesign` | Modifier les [environnements d'exécution](../rte/designer.html) dans le concepteur. Sans elle, lecture seule (depuis la 7.8.0) | Activé |
| `allowRteBuild` | Construire les environnements d'exécution sur un [builder](../rte/builder.html) (depuis la 7.8.0) | Admins uniquement |
| `manageBuilders` | Ajouter, approuver, rejeter et retirer les builders (depuis la 7.8.0) | Admins uniquement |
| **Jobs** | | |
| `showJobs` | Voir la page des jobs | Activé |
| `showAllJobLogs` | Voir les jobs de tous les utilisateurs, pas seulement les siens | Admins uniquement |
| `manageAllJobs` | Interrompre, supprimer et relancer les jobs de tous les utilisateurs ; supprimer et relancer nécessitent aussi les deux options ci-dessous (depuis la 7.3.0) | Admins uniquement |
| `showExtravars` | Voir les extravars d'un formulaire et d'un job | Activé |
| `showDebugButtons` | Voir les boutons de débogage d'un formulaire | Activé |
| `showArtifacts` | Voir les artefacts d'un job : ce que renvoie un job AWX, ou ce qu'un playbook a collecté avec `set_stats` | Activé |
| `allowVerboseMode` | Exécuter des jobs en mode verbeux | Activé |
| `allowJobRelaunch` | Relancer un job avec les données de formulaire d'une exécution précédente | Admins uniquement |
| `allowJobDeletion` | Supprimer des jobs : les siens, ou ceux de tous les utilisateurs avec `manageAllJobs`. Sans elle, l'historique des jobs reste complet (depuis la 7.3.0) | Activé |
| `allowScheduledJobs` | Créer et gérer des planifications récurrentes et ponctuelles, sur la page **Planifications** (voir l'avertissement ci-dessous) | Admins uniquement |
| `allowPlannedJobs` | Planifier un job pour qu'il s'exécute une fois à une heure donnée (**Exécuter plus tard**) | Activé |
| `allowStoredJobs` | Enregistrer les données d'un formulaire et les recharger plus tard | Activé |
| `allowStoredJobsShare` | Partager un [job enregistré](../jobs/stored-jobs.html) avec d'autres utilisateurs, qui le chargent depuis le formulaire ; il reste le sien (depuis la 7.5.0) | Admins uniquement |
| `allowStoredJobsViewAll` | Voir et charger les jobs enregistrés que d'autres utilisateurs ont partagés (depuis la 7.5.0) | Admins uniquement |
| `allowFileUploads` | Téléverser des fichiers via les champs fichier d'un formulaire (depuis la 7.3.0) | Activé |
| **Accès et intégrations** | | |
| `admin` | Être admin, comme les membres du rôle `admin` : tous les formulaires, le concepteur, les paramètres et les utilisateurs (depuis la 7.6.0) | Désactivé ; toujours activé pour `admin`, jamais pour `default` |
| `allowLogin` | Se connecter à AnsibleForms | Activé |
| `allowChat` | Utiliser l'[assistant de chat](../chat/), quand il est activé | Activé |
| `allowMcp` | Utiliser le [serveur MCP](../mcp/) depuis un agent IA, quand il est activé | Le `allowChat` du rôle |
| `allowApiTokens` | Créer des [jetons d'API](../profile/api-token.html) pour des scripts, jusqu'à la durée de vie maximale qu'autorise l'instance (depuis la 7.3.0) | Admins uniquement |
| `extendedTokenExpiration` | Créer aussi des jetons d'API qui n'expirent jamais ; nécessite `allowApiTokens` | Désactivé |

Certaines options en incluent d'autres, et la page du rôle affiche celles qui sont incluses activées et grisées :

- **`showSettings`** donne aussi `showAppearanceSettings`, `showConnectionsSettings` et `showAuditLog`.
- **`manageAllJobs`** donne aussi `showAllJobLogs`, car agir sur les jobs de tous les utilisateurs suppose de les voir.
- **Les options de conception** ne comptent qu'avec `showDesigner`, et `extendedTokenExpiration` qu'avec `allowApiTokens`.

Jusqu'à la 7.2.0, `showAllJobLogs` permettait aussi à un utilisateur d'interrompre et de supprimer les jobs qu'elle affichait ; depuis la 7.3.0, il faut `manageAllJobs`. Un rôle d'avant la 7.3.0 avec `extendedTokenExpiration` et sans `allowApiTokens` reçoit `allowApiTokens`, et garde donc ses jetons.

`designAllForms`, `designAllPlaybooks` et `designAllWorkflows` sont toujours activées pour les admins, et ce que le concepteur montre à un utilisateur sans elles est décrit dans [Concepteurs limités](../designer/#limited-designers).

`admin` rend admins les utilisateurs d'un rôle quel que soit son nom : ils reçoivent le rôle `admin` à la connexion, avec ses valeurs par défaut. Seul un admin l'active pour un rôle qui a des membres, ou ajoute des membres à un tel rôle, et un enregistrement des rôles qui retirerait l'administration à l'admin qui les enregistre est refusé.

**Admins uniquement** signifie activé pour les utilisateurs qui ont le rôle `admin`, et désactivé pour tous les autres. Quand un utilisateur correspond à plusieurs rôles, les options se combinent comme suit :

- **Entre les rôles de l'utilisateur**, une option n'est activée que si tous les rôles qui la définissent sont d'accord : un `false` explicite l'emporte.
- **Le rôle `default`** complète les options qu'aucun des autres rôles de l'utilisateur ne définit, il peut donc contenir des valeurs par défaut pour tous.
- **Les options définies nulle part** prennent la valeur par défaut du tableau.

`showExtraVars`, avec un V majuscule, est accepté comme autre orthographe de `showExtravars` ; quand l'une des deux orthographes vaut `false`, l'option est désactivée.

{: .warning }
> Traitez `allowScheduledJobs` comme une option de niveau admin. Les planifications n'appartiennent pas à l'utilisateur qui les a créées : chaque utilisateur ayant l'option voit et peut modifier toutes les planifications. Une planification s'exécute aussi avec des droits d'admin, pour n'importe quel formulaire, quels que soient les accès propres de son créateur. Ne l'accordez qu'aux rôles auxquels vous feriez confiance comme admins.

{: .warning }
> `allowLogin: false` sur le rôle `default` bloque tous les utilisateurs dont les autres rôles ne définissent pas `allowLogin: true`, y compris les admins. Réaccordez-la sur les rôles qui doivent se connecter avant d'enregistrer.
