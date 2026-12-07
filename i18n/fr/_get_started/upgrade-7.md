---
layout: default
title: Passer à la v7
parent: Mise à niveau
nav_order: 0.5
translated_from: b9bc64e051d3a3a4214da817aa15269ee166932d
---

# Passer à la v7
{: .no_toc }

Ce qu'il faut changer encore en 6.5, et ce qui change quand vous passez à la version 7
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

La version 7 supprime tout ce que la 6.x avait rendu obsolète ; corrigez-le d'abord en 6.5, où l'ancien et le nouveau fonctionnent tous les deux, puis mettez à niveau.

---

## Avant la mise à niveau (en 6.5)

### Les formulaires sont dans leurs propres fichiers

Les formulaires ne se trouvent que dans le dossier des formulaires (`FORMS_FOLDER_PATH`) ou dans un dépôt de formulaires ; la configuration de base garde les catégories, les rôles et les constantes.

- **Un fichier `forms.yaml` :** renommez-le en `config.yaml`. En 6.5, la page des paramètres propose pour cela un bouton **Convert forms.yaml to config.yaml**.
- **Une section `forms:` dans la configuration de base :** la version 7 la rejette. Déplacez chaque formulaire dans son propre fichier, par exemple en le faisant glisser vers un fichier dans le concepteur de la 6.5.
- **Variables d'environnement :**

  | Supprimée | À utiliser à la place |
  |---|---|
  | `FORMS_PATH` | `CONFIG_PATH` et `FORMS_FOLDER_PATH` |
  | `ENABLE_FORMS_YAML_IN_DATABASE` | `ENABLE_CONFIG_IN_DATABASE` |

### Le champ `table`

La version 7 rejette les champs `table`, et leurs propriétés (`tableFields`, `insertColumns`, `readonlyColumns`, `tableTitleAdd`, `tableTitleEdit`) disparaissent avec eux : utilisez un champ `list` avec un `subform`, et transformez le `from` de chaque colonne en expression sur `__parent__` (voir la [FAQ](faq#how-do-i-migrate-from-table--tablefields-to-list--subform)).

Depuis la 7.6.0, un champ `list` accepte de nouveau `readonlyColumns`, pour les lignes qu'il contient déjà (voir [Liste](formfields/list.html)).

### Propriétés renommées

Chaque propriété supprimée a un remplacement direct :

| Supprimée | À utiliser à la place |
|---|---|
| `disableRelaunch: true` (formulaire) | `allowRelaunch: false` |
| `noOutput: true` (champ) | `output: false` |
| `enableLogin` (option de rôle) | `allowLogin` |

### Sources de données et schémas de données

Les imports de sources de données et leurs pages d'administration ont été supprimés, de même que la collection Galaxy d'AnsibleForms, dont les modules ne servaient qu'à eux.

- Les imports planifiés s'arrêtent et les tables des sources de données sont supprimées : notez d'abord ce dont vous avez besoin.
- Les schémas de données qu'un import remplissait sont des bases de données à part et restent en place. Un formulaire qui les interroge via un identifiant continue de fonctionner.
- Pour garder ces données à jour, exécutez l'import comme un playbook à vous, par exemple depuis une planification.

### API v1

`/api/v1/*` a été supprimé ; utilisez `/api/v2/*` (documentation interactive sur `/api/v2/docs`). Les appels qu'utilisent habituellement les scripts sont :

| v1 | v2 |
|---|---|
| `POST /api/v1/auth/login` | `POST /api/v2/auth/login` |
| `POST /api/v1/token` | `POST /api/v2/token` |
| `POST /api/v1/job` | `POST /api/v2/job` |

La v2 répond avec des codes de statut HTTP (`400`, `403`, `404`, `422`) et un corps JSON simple, et non avec l'enveloppe `{ status, message, data }` de la v1.

**Les callbacks de l'authentification unique aussi.** Une URL de redirection avec `/api/v1/` ne répond plus : la connexion revient à la page de connexion sans connecter l'utilisateur. Remplacez-la par `/api/v2/` à deux endroits, sur le fournisseur SSO dans AnsibleForms et dans le fournisseur d'identité (les URI de redirection de l'inscription d'application Entra ID, les URI de redirection valides du client OIDC) :

- Entra ID : `https://<your host>/api/v2/auth/azureadoauth2/callback`, ou `/api/v2/auth/entraid/callback` depuis la 7.3.0
- OIDC : `https://<your host>/api/v2/auth/oidc/callback`

---

## Ce qui change en 7

La version 7 change la façon dont les playbooks s'exécutent et resserre plusieurs valeurs par défaut. Vérifiez chacun des points ci-dessous quand vous quittez la 6.5.

### Les playbooks s'exécutent sur un runner

La version 7 n'exécute plus `ansible-playbook` dans le conteneur AnsibleForms, et l'image de l'application ne contient plus ni ansible ni python. Le job d'un formulaire de playbook part vers un [runner](runners.html) de type AnsibleForms, qui l'exécute dans un environnement d'exécution, une image avec python, ansible-core et les collections (voir [Comment s'exécute un job](run/)). La façon dont vous installez AnsibleForms décide du runner qui tourne à côté de l'application :

| Comment vous faites tourner AnsibleForms | Son runner |
|---|---|
| [Docker Compose](installation/docker-compose.html) | Le service `rte`, le [Runner](rte/runner/) en Go : chaque job dans un conteneur à part, via le socket du moteur |
| [Chart Helm](installation/kubernetes.html) | Le conteneur `rte` du pod du serveur, le Runner par défaut : chaque job dans un pod à part |
| [Docker](installation/docker.html) | Le conteneur `rte`, le Runner, comme avec Docker Compose |
| [Depuis les sources](installation/from-source.html), [sans conteneurs](installation/native.html) | Le [runner Node](rte/run.html), déprécié : le contrôleur avec `AF_ROLE=rte`, chaque playbook un processus enfant de celui-ci |

Depuis la 7.3.0, l'application appelle le runner et garde un WebSocket ouvert (voir [Modes](rte/modes.html)) : le runner ne reçoit aucun paramètre de base de données ni d'`ENCRYPTION_SECRET`. Ses paramètres :

| Paramètre | Valeur |
|---|---|
| `RTE_MODE` | `inbound` : l'application appelle le runner. Un runner dans un autre réseau utilise `outbound` (voir [Modes](rte/modes.html)). |
| `RTE_TOKEN` | Un jeton d'au moins 16 caractères. L'application s'authentifie avec auprès du socket du runner, et le runner refuse de démarrer sans. |
| `RTE_FILES` | `local` quand le runner monte le même dossier persistant que l'application, comme lorsqu'il est à côté d'elle, pour qu'il trouve les playbooks et les dépôts. |
| `AF_ROLE` | Le runner Node uniquement : `rte`. Les images des environnements d'exécution le définissent déjà. |

Donnez ensuite aux jobs ce que le conteneur de l'application 6.5 montait pour ansible : `ansible.cfg` sur `/etc/ansible/ansible.cfg`, vos rôles sur `/etc/ansible/roles`, vos collections sur `/etc/ansible/collections` et le dossier ssh sur `/home/node/.ssh` :

- **Le Runner** : listez-les dans [`RTE_JOB_MOUNTS`](rte/runner/docker.html#host-folders-in-the-jobs), comme le fait le projet Docker Compose
- **Le Runner du chart Helm** : listez-les dans `containers.rte.podPerJob.mounts`
- **Le runner Node** : montez-les sur son propre conteneur, où s'exécutent ses playbooks

Déclarez ensuite le runner, dans le [seed de configuration](seed/) comme le font le projet Docker Compose et le chart Helm, ou sous **Connexions → Runners** : un identifiant AnsibleForms avec l'adresse du runner (par exemple `http://rte:8000`) et le même jeton, et un runner de type AnsibleForms, en mode entrant, qui le nomme :

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
```

Le seed lit `RTE_TOKEN` dans l'environnement de l'application. Voir [Runners](runners.html) et [Runner AnsibleForms](rte/runner/).

{: .warning }
> **Le même contrat pour l'application et le runner** L'application résout les identifiants d'un job et les remet au runner scellés pour ce runner, et les deux doivent parler le même contrat : le 3 depuis la 7.3.0, dans les modes socket. Un runner d'un autre contrat est refusé : gardez le runner sur la version de l'application, et mettez les deux à niveau ensemble. Un runner d'une version 7 plus ancienne continue de fonctionner tant que le contrat reste le même (voir [Le contrat](rte/images.html#the-contract)).


### Ce que contient l'image RTE

Les images des environnements d'exécution existent en trois couches, chacune construite sur la précédente : le Runner exécute chaque job dans l'une d'elles (`RTE_IMAGE`), et le runner Node tourne lui-même dans l'une d'elles. Choisissez celle qui convient à vos playbooks :

| Image | Contenu |
|---|---|
| `ansibleforms-rte-full` | Celle par défaut du projet Docker Compose et du chart Helm. Ansible 14 avec ansible-core 2.21, et les collections et bibliothèques python qu'avait l'image 6.5. |
| `ansibleforms-rte-core` | Python 3.14, ansible-core et quelques bibliothèques courantes, sans collections. Ajoutez les vôtres dans une image construite dessus. |
| `ansibleforms-rte-base` | Node.js et le contrôleur (le runner Node) seuls, sans python ni ansible, pour construire une image avec vos propres versions. |

Passer de la 6.5 (ansible 12 avec ansible-core 2.19) change aussi ceci pour vos playbooks :

- **ansible-core 2.21 :** lisez les [guides de portage](https://docs.ansible.com/ansible/latest/porting_guides/porting_guides.html) de la 2.20 et de la 2.21.
- **Python 3.14 :** les images des environnements d'exécution tournent avec python 3.14.
- **Plus de `boto` :** l'ancienne bibliothèque `boto` 2 a disparu. La collection `amazon.aws` utilise `boto3`, qui est inclus.

Deux variables d'environnement appartiennent désormais au runner et ne sont plus lues par l'application, définissez-les donc sur le runner :

| Variable | Changement |
|---|---|
| `ANSIBLE_PATH` | Le dossier des playbooks, sur le runner. |
| `PROCESS_MAX_BUFFER` | Désormais 50 MB par défaut. Au-delà, la sortie du job n'est plus stockée (le job l'indique), mais le playbook continue au lieu d'être arrêté. |


### Les conteneurs tournent sous l'uid 1000

Les images de l'application et du RTE tournent sous l'utilisateur `node` (uid 1000) au lieu de root, et leur dossier personnel est `/home/node` :

- **Donnez les volumes à l'uid 1000, une fois.** Pour les volumes persistant et ssh, lancez `docker run --rm -v <volume>:/v alpine chown -R 1000:1000 /v` ; pour un dossier de l'hôte, `sudo chown -R 1000:1000 <folder>`. Sur Kubernetes, définissez `fsGroup: 1000`.
- **Montez le dossier ssh sur `/home/node/.ssh`**, et non sur `/root/.ssh`. Si vous avez mis [`HOME_PATH`](customization/paths.html#env_HOME_PATH) à `/root`, supprimez-le ou mettez-le à `/home/node`.
- **Votre propre image RTE**, construite sur une couche RTE, passe en `USER root` pour ses installations et revient en `USER node` à la fin.


### La validation au lancement est activée

[`LAUNCH_VALIDATION`](customization/features.html#env_LAUNCH_VALIDATION) vaut désormais `enforce` par défaut (6.5 : `off`). Chaque lancement, depuis le navigateur ou depuis `POST /api/v2/job`, est vérifié selon les règles du formulaire, et le job utilise les extravars et les identifiants que le serveur construit à partir des valeurs vérifiées.

- **Les appelants REST doivent envoyer `rawFormData`**, les valeurs brutes des champs telles que le navigateur les envoie. Un lancement avec seulement des `extravars` est refusé, car ses valeurs ne peuvent pas être vérifiées.
- **Pour voir d'abord ce qui serait refusé**, mettez `LAUNCH_VALIDATION=log` et lisez les avertissements dans le journal. `off` rétablit le comportement de la 6.5.

Voir [Validation au lancement](launch-validation/) pour les détails.


### Les playbooks ne voient plus les paramètres de l'application

Un playbook n'hérite plus des variables d'environnement qu'AnsibleForms lit lui-même : `ENCRYPTION_SECRET`, les paramètres `DB_*`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, les paramètres `VAULT_*`, toutes les autres variables documentées et toutes les variables `MYSQL_*`. Sur le runner Node, le reste de son environnement, comme `PATH`, les proxys, les paramètres `ANSIBLE_*` et les identifiants cloud, est transmis comme avant. Sur le Runner, le conteneur d'un job a l'environnement de son image, et de celui du Runner seulement `PYTHONPATH` et `TZ` : définissez les autres dans l'image.

Un playbook qui lisait l'une de ces variables avec `lookup('env', ...)` doit obtenir la valeur autrement : passez-la comme extravar ou comme identifiant, ou définissez-la sous un autre nom dans l'image, ou sur le runner Node.

### Seul le rôle admin gère les runners et les admins

Un utilisateur qui a accès aux paramètres n'a plus le contrôle total sur qui est admin et sur la destination des identifiants :

- **Runners :** seul le rôle admin ajoute, modifie ou supprime un runner, car un runner reçoit les identifiants des jobs qu'il exécute. Les utilisateurs qui ont accès aux paramètres peuvent toujours voir et tester les runners.
- **Comptes et groupes admin :** seul le rôle admin accorde le statut d'admin. Sans lui, un utilisateur ne peut pas mettre un compte dans un groupe que le rôle admin nomme, ni modifier, réinitialiser ou supprimer un compte admin ou un tel groupe.
- **Rôles :** un concepteur sans le rôle admin ne peut pas modifier les rôles. Un enregistrement ou une restauration dont les rôles diffèrent est refusé.

Donnez le rôle admin à la personne qui gère les runners, les admins et les rôles.

### Le mot de passe par défaut doit être changé

Un utilisateur qui se connecte avec le mot de passe par défaut public `AnsibleForms!123` doit d'abord le changer. D'ici là, tous les autres appels d'API répondent `403` avec le code `password_change_required`, et le navigateur affiche la page de changement de mot de passe.

Connectez-vous une fois et choisissez un nouveau mot de passe, ou définissez [`ADMIN_PASSWORD`](customization/server.html#env_ADMIN_PASSWORD) avant le premier démarrage. Les scripts qui se connectent avec le mot de passe par défaut doivent en utiliser un autre.

### Les jetons prennent fin à la déconnexion et au changement de mot de passe

Une déconnexion met désormais fin aux jetons de cette session, et un changement de mot de passe met fin à toutes les sessions de cet utilisateur : reconnectez-vous donc après avoir changé un mot de passe.

Un jeton d'API demandé avec `?expiryDays=` vit au plus [`API_TOKEN_MAX_DAYS`](customization/security.html#env_API_TOKEN_MAX_DAYS) jours (90 par défaut). Les scripts qui utilisent des jetons d'API de longue durée doivent en demander un nouveau avant son expiration.

### Entra ID a besoin de votre tenant

La connexion Entra ID (Azure AD) utilise désormais OpenID Connect sur votre propre tenant uniquement, et un utilisateur d'un autre tenant ne peut pas se connecter. Un fournisseur sans tenant id, ou avec `common`, `organizations` ou `consumers`, est refusé.

- **Définissez le tenant id** sur le fournisseur SSO : le Directory (tenant) ID, un GUID, ou le domaine du tenant.
- **Accordez les permissions Graph :** la connexion demande `openid profile email User.Read GroupMember.Read.All`. Donnez à l'inscription d'application les permissions déléguées Microsoft Graph `User.Read` et `GroupMember.Read.All`, avec le consentement administrateur.
- **Préférez les id de groupe dans les rôles :** nommez un groupe `azuread/<object id>` (`entraid/<object id>` depuis la 7.3.0) plutôt que par son nom d'affichage.

Voir [Entra ID](authentication/entra-id.html) pour la configuration.

### Les mots de passe ont une longueur minimale

Un mot de passe local défini via l'application doit compter au moins [`PASSWORD_MIN_LENGTH`](customization/security.html#env_PASSWORD_MIN_LENGTH) caractères (8 par défaut), et ne peut pas être le nom d'utilisateur ni le mot de passe par défaut. `PASSWORD_MIN_LENGTH=0` désactive la vérification de longueur. Les mots de passe existants continuent de fonctionner.

### Lancez les conteneurs avec une politique de redémarrage

Une exception non interceptée termine désormais le processus, journalisée au niveau `crit`, au lieu de le laisser tourner dans un état inconnu. Lancez les conteneurs avec une politique de redémarrage, comme `--restart unless-stopped` avec Docker (le projet docker-compose la définit). Kubernetes redémarre les pods de lui-même.

### Les connexions AWX et le lien d'accueil

Deux autres choses disparaissent en 7, sans rien à faire en 6.5 :

- **Connexions AWX et AAP :** la table `awx`, `/api/v2/awx` et la page A.A.P. ont disparu. La mise à niveau déplace chaque connexion AWX ou AAP vers **Connexions → Runners**, comme runner de type `awx`, et les formulaires avec `awx:` continuent de fonctionner.
- **`NAV_HOME_LABEL` et `NAV_HOME_ICON` :** ne sont plus lus. Le premier lien de l'en-tête est toujours Formulaires.

### Obsolète en 7, supprimé en 8

Ces éléments fonctionnent encore en 7, mais chacun écrit un avertissement dans le journal quand il est utilisé. Passez au remplacement avant la version 8 :

| Obsolète | À utiliser à la place |
|---|---|
| Variables d'environnement `VAULT_*` | Un coffre de secrets nommé `vault` (**Connexions → Coffres de secrets**). Le premier démarrage en 7 importe les variables une fois comme ce coffre, puis les ignore. |
| Variables d'environnement `LOG_SYSLOG_*` | Un serveur syslog (**Connexions → Syslog**). Quand `LOG_SYSLOG_HOST` est défini, le premier démarrage en 7 les importe une fois comme le serveur `syslog`, qui reçoit le journal du serveur comme avant, puis les ignore. Pour envoyer aussi les entrées d'audit, configurez-le pour recevoir les deux. |
| `vault_path` sur un identifiant (API, seed de configuration) | `secret_store` et `secret_ref`. Voir [Coffres de secrets](secret-stores/). |
| Le rôle `public` dans la configuration de base | Le rôle `default`. Le fichier est renommé au chargement de la configuration ; renommez un modèle ytt à la main. `public` dans les `roles:` d'un formulaire continue de correspondre. |
| `POST /api/v2/config/vault/check`, `GET /api/v2/config/vault/mounts` | `POST /api/v2/secretstore/{id}/check`, `GET /api/v2/secretstore/{id}/mounts` |
| `hasApproval` sur un formulaire ou une étape | `approval`. `hasApproval` n'a aucun effet. |
| `awx: <name>` sur un formulaire | `runner: <name>`. Une connexion AWX est un runner de type `awx`. |
| `type: multistep` sur un formulaire, avec ses `steps` | `type: workflow`, avec des nœuds qui nomment un `runner`. Voir [Formulaires workflow](forms/workflow.html). |
| La section `awx:` du seed de configuration | Des éléments `runners:` avec `type: awx` |
| `LOCK_PATH` | Rien : n'est plus lu, le verrou du concepteur est conservé dans la base de données. |
| Un runner Node en mode base de données, depuis la 7.3.0 : `RTE_MODE=database` ou pas de `RTE_MODE`, avec les `DB_*` de la base de données et `ENCRYPTION_SECRET` sur le runner | `RTE_MODE=outbound` ou `RTE_MODE=inbound`, sans `DB_*`. Le runner rejoint une fois avec un jeton d'adhésion (`RTE_JOIN_TOKEN`), ou son runner est passé dans ce mode sous **Connexions → Runners** ou dans le seed de configuration (`rte_mode`). Voir [Modes](rte/modes.html). |
| `RTE_REGISTER`, depuis la 7.3.0 (mode base de données uniquement) | Un jeton d'adhésion (`RTE_JOIN_TOKEN`) : le runner s'ajoute lui-même, et s'authentifie avec un identifiant AnsibleForms. |
| Un identifiant `api` ou `userpass` sur un runner du seed de configuration, depuis la 7.3.0 | Un identifiant du type du runner (`credential_type: rte`, `awx`, `aap`, `ascender`, `semaphore`, `rundeck` ou `jenkins`), avec son serveur dans `url`. |
| Un runner du seed de configuration avec son propre `token`, ou `username` et `password`, depuis la 7.3.0 | Un identifiant du type du runner dans la section `credentials`, avec son serveur dans `url`, que le runner nomme avec `credential:`. En attendant, le seed en crée un nommé d'après le runner. |
| Les clés mail des `settings:` du seed de configuration (`mail_server`, `mail_port`, `mail_secure`, `mail_username`, `mail_password`, `mail_from`), depuis la 7.6.0 | Un canal mail sous `notification_channels:`, avec un identifiant smtp de la section `credentials`, ou ses propres `server`, `port` et `secure` pour un relais. En attendant, le seed en fait le canal mail `default`. Voir [Mail](notification-channels/mail.html). |
| `forms_yaml` dans `GET` et `PUT /api/v2/settings/config`, depuis la 7.6.0 | `config_yaml`. Un `PUT` avec `forms_yaml` fonctionne toujours et journalise un avertissement. |
| Le fichier combiné d'avant d'un dépôt avec `roles:`, `categories:` ou `constants:`, depuis la 7.8.0 | Chaque clé dans un fichier à part, `roles.yaml` contenant `controller_roles:` par exemple. La 7.x le lit encore pour une clé qu'aucun fichier ne donne, avec un avertissement ; la 8.0 ne le lit plus. Voir [Rôles](repositories/roles.html), [Catégories](repositories/categories.html) et [Constantes](repositories/constants.html). |

`ENABLE_SSO` et `SSO_AUTO_LOGIN` ne sont plus lus depuis la 7.3.0. Le premier démarrage en 7.3 les reprend une fois : `ENABLE_SSO=0` désactive tous les fournisseurs SSO, et `SSO_AUTO_LOGIN=1` coche **Passer la page de connexion** sur le seul fournisseur activé. Ils sont ensuite ignorés : chaque démarrage écrit un avertissement tant qu'ils sont définis, et chaque fournisseur a **Activé** et **Passer la page de connexion** sous **Accès → SSO**.

---

## Tags d'image

`latest` passe à la 7 avec la 7.0.0. Pour rester en 6, utilisez le tag `6` (ou `6.5`) au lieu de `latest`. Tous les tags sont listés sous [Tags d'image](installation/#image-tags).

---

## Revenir en arrière

Faites une sauvegarde avant la mise à niveau (**Paramètres → Sauvegardes**). La 6.5 tourne sur une base de données mise à niveau en 7, mais seule la sauvegarde restaure les définitions de sources de données supprimées.
