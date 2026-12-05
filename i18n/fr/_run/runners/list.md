---
layout: default
title: Ajouter un runner
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Ajouter un runner
{: .no_toc }

Qui peut ajouter un runner, la liste, et approuver celui qui veut rejoindre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qui peut en ajouter un

Un runner reçoit les identifiants de chaque job qu'il exécute, c'est pourquoi seul le rôle **admin** gère les runners. Un admin ajoute, modifie, active ou désactive et supprime des runners, et approuve ou refuse un runner qui a demandé à rejoindre. Les utilisateurs ayant accès aux paramètres les voient et peuvent les tester, mais pas les modifier. Un runner déclaré dans le [seed de configuration](../seed/) est en lecture seule sur sa page : modifiez-le plutôt dans le fichier seed.

---

## La liste

La page **Connexions > Runners** liste chaque runner avec ces colonnes :

| Colonne | Signification |
|---|---|
| Activé | S'il reçoit des jobs. Un runner désactivé ne reçoit aucun job, même comme runner par défaut de son type. |
| Nom | Comment les formulaires y font référence, avec `runner: <name>`. |
| Type | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck ou Jenkins. Le runner par défaut de son type a une pastille **Par défaut** après lui. |
| Description | À quoi il sert. |

**Colonnes** en ajoute deux autres, masquées par défaut : **Mode**, le mode d'un runner AnsibleForms (Sortant, Entrant ou Base de données (obsolète), voir [Modes](../rte/modes.html)), et **Connexion**, si un nœud du contrôleur détient un socket vers un runner en mode socket : **Connecté** ou **Non connecté**.

Depuis la 7.3.0, les runners en attente d'approbation ne figurent pas dans la liste mais dans un avis au-dessus, voir [Approuver un runner](#approving-a-runner). **Ajouter un runner** ouvre une boîte de dialogue en étapes : **Runner** (nom et description), **Type** et **Identifiants**. Un runner AnsibleForms en a deux de plus après **Type** : **Mode** (Sortant, la valeur par défaut pour un nouveau, Entrant ou Base de données (obsolète)) et **Image**, l'image qu'exécute son conteneur, pour le démarrer. Dans l'étape **Type**, chaque produit a une indication : celle d'AnsibleForms dit *Le runner propre à AnsibleForms, pour les playbooks et workflows*. Une ligne ouvre la page du runner, et son menu propose :

| Action | Ce qu'elle fait |
|---|---|
| Modifier | Ouvre sa page |
| Tester la connexion | Vérifie qu'il répond et accepte son identifiant, voir [Tester la connexion](runner-page.html#test-connection) |
| Activer, Désactiver | L'active ou le désactive, selon son état |
| Modifier les identifiants | Ouvre l'onglet Identifiants de sa page |
| Supprimer | Le retire |

---

## Par défaut et Activé

Le runner par défaut de chaque type est celui où s'exécutent les formulaires de ce type quand ils ne nomment aucun runner :

| Par défaut pour | Où s'exécutent ces formulaires quand ils ne nomment aucun runner |
|---|---|
| Formulaires playbook et workflows | Les formulaires `ansible` et les workflows, sur un runner AnsibleForms |
| Formulaires AWX, AAP et Ascender | Les formulaires `awx`, `aap` et `ascender`, sur un runner AWX |
| Formulaires Semaphore | Les formulaires `semaphore` |
| Formulaires Rundeck | Les formulaires `rundeck` |
| Formulaires Jenkins | Les formulaires `jenkins` |

Le premier runner d'un type devient celui par défaut, si bien qu'un seul runner par type ne nécessite aucune étape supplémentaire. Pour faire d'un autre runner celui par défaut, activez l'interrupteur **Par défaut** sur sa page (voir [Paramètres d'un runner](runner-page.html)).

Un runner désactivé reste listé avec ses paramètres, mais aucun job ne lui est envoyé, y compris comme runner par défaut de son type. Un job qui lui est destiné échoue avec *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Activez-le ou désactivez-le avec **Activer** ou **Désactiver** dans le menu de sa ligne, ou avec l'interrupteur **Activé** sur sa page. Un nouveau runner est activé, et les runners qui existaient avant la 7.3.0 sont activés après la mise à jour. Le [seed de configuration](../seed/example.html) peut en désactiver un avec `enabled: false`.

---

## Demander à rejoindre

Depuis la 7.3.0, un runner AnsibleForms en mode socket (`outbound` ou `inbound`) que le contrôleur ne connaît pas encore demande à rejoindre. Il se présente avec son propre `RTE_TOKEN` et son `RTE_NAME` : un runner sortant lors de son premier contact avec le contrôleur, un runner entrant lors de son unique appel d'enregistrement. Sans jeton d'adhésion, le contrôleur alors :

1. Stocke le `RTE_TOKEN` du runner dans un nouvel identifiant de type AnsibleForms nommé `<name>-rte` (avec un numéro ajouté quand ce nom est pris), et pour un runner entrant son adresse, `RTE_URL`
2. Ajoute un runner nommé d'après `RTE_NAME`, de type AnsibleForms, dans son mode, qui se connecte avec cet identifiant, marqué **En attente d'approbation** et désactivé. Sa description indique l'hôte depuis lequel il a fait la demande

Un runner sortant reste connecté pendant qu'il attend, mais ne reçoit aucun job. Le contrôleur ne contacte pas un runner entrant tant qu'il n'est pas approuvé. Les deux journalisent qu'ils attendent qu'un admin les approuve dans **Connexions > Runners**, avec l'empreinte de leur jeton.

Un runner entrant avec un `RTE_URL` en `https://` envoie aussi son certificat quand il demande à rejoindre, et le contrôleur l'épingle : à partir de là, le contrôleur ne contacte ce runner que s'il présente le même certificat, si bien qu'un certificat auto-signé fonctionne sans CA (voir [Entrant](../rte/modes.html#inbound)).

Au plus 20 runners attendent l'approbation en même temps : les suivants sont refusés jusqu'à ce que certains soient approuvés ou refusés. Une demande que personne ne traite dans les 24 heures est supprimée par le worker, avec son identifiant.

Un runner nommé d'après un runner que le contrôleur connaît déjà, mais avec un autre jeton, est refusé et ne demande pas à rejoindre. Donnez-lui le jeton de ce runner, ou supprimez le runner pour qu'il demande à rejoindre. Un [jeton d'adhésion](#join-tokens) n'aide que tant que ce runner attend encore l'approbation.

---

## Approuver un runner

Les runners en attente d'approbation quittent la liste de **Connexions > Runners** pour un avis orange au-dessus d'elle, comme **2 Runners attendent l'approbation**, avec une ligne par runner : son nom, son hôte, son adresse IP, son mode, son adresse et son empreinte. La cloche de l'en-tête les compte, pour les utilisateurs qui peuvent voir les runners (voir [la cloche](../jobs/#the-jobs-page)). Un clic sur l'avis ouvre la boîte de dialogue **Examiner l'approbation** pour chaque runner tour à tour ; un clic sur un nom n'ouvre que celui-là. Sa page montre les mêmes informations dans un encadré jaune, **Ce runner demande à rejoindre**. Vérifiez que c'est bien un runner que vous avez démarré avant de l'approuver :

| Champ | Ce qu'il montre |
|---|---|
| Empreinte | Les 8 premiers chiffres hexadécimaux du SHA-256 de son `RTE_TOKEN`, sous la forme `abcd-ef12`. Le runner la journalise à son démarrage, et l'[installateur](../installation/installer.html#a-runner) l'affiche à la fin. Elle doit être identique |
| Empreinte du certificat | Dans la boîte de dialogue, pour un runner entrant en HTTPS : les 8 premiers chiffres hexadécimaux du SHA-256 du certificat qu'épingle le contrôleur (ses octets DER), sous la forme `abcd-ef12`. Le runner la journalise à son démarrage et l'[installateur](../installation/installer.html#a-runner) l'affiche à la fin. Elle doit être identique |
| Hôte | L'hôte sur lequel il tourne |
| Adresse IP | L'adresse depuis laquelle il a appelé le contrôleur |
| Mode | Sortant ou Entrant |
| URI | L'adresse d'un runner entrant, là où le contrôleur le contacte |
| Version | Sa version |
| Demandé le | Quand il a demandé à rejoindre |

**Approuver** et **Refuser**, dans la boîte de dialogue ou dans l'encadré de sa page, décident :

| Action | Ce qui se passe |
|---|---|
| Approuver | Le runner est activé et reçoit des jobs dès maintenant. Il devient le runner par défaut de son type quand il n'y en a aucun |
| Refuser | Le runner est supprimé avec son identifiant, et son socket est fermé. Il peut redemander à rejoindre ; il attend alors à nouveau l'approbation |

Seul un admin approuve ou refuse un runner.

---

## Jetons d'adhésion

Un jeton d'adhésion approuve un runner immédiatement, pour les installations sans intervention : un runner démarré avec [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), ou installé avec le `--join` de l'installateur, le présente une fois et est ajouté activé, sans attente. Les jetons d'adhésion n'ont pas de page dans l'interface : un admin les crée via l'[API REST](../api/), sous `/api/v2/runner` :

| Appel | Ce qu'il fait |
|---|---|
| `POST /api/v2/runner/jointoken` | Crée un jeton d'adhésion. Le corps contient son `name`, et en option `expiresInHours` (absent : il n'expire jamais) et `maxUses` (absent : un nombre quelconque de runners) |
| `GET /api/v2/runner/jointoken` | Liste les jetons d'adhésion, du plus récent au plus ancien, avec leurs utilisations et s'ils sont encore utilisables ; jamais les jetons eux-mêmes |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Le révoque : il n'ajoute plus aucun runner, et reste dans la liste |
| `DELETE /api/v2/runner/jointoken/<id>` | Le supprime |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

La réponse contient le jeton, qui commence par `afj_`, cette seule fois : seul son SHA-256 est stocké. Un runner qui le présente reçoit le même identifiant et le même runner qu'un runner qui [demande à rejoindre](#asking-to-join), activé, et sa description nomme le jeton d'adhésion. À partir de là, le runner se connecte avec son propre jeton, si bien que le jeton d'adhésion peut expirer ou être révoqué sans l'affecter. Révoquer ou supprimer un jeton d'adhésion laisse les runners qu'il a ajoutés.

Un jeton d'adhésion ne donne jamais un nouveau jeton à un runner approuvé. Quand un runner AnsibleForms de ce nom existe déjà :

| Le runner | Ce qui se passe |
|---|---|
| Attend l'approbation | Il reçoit le nouveau jeton dans son identifiant, et attend toujours l'approbation d'un admin |
| Est approuvé | Refusé avec `409` : *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. Le jeton d'adhésion n'est pas consommé |
| Provient du [seed de configuration](../seed/) | Refusé : *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Un runner réinstallé avec un nouveau jeton se connecte donc avec le jeton de son identifiant, ou un admin change ce jeton dans **Connexions > Identifiants**, ou supprime le runner pour qu'il rejoigne comme nouveau.

---

## Enregistrement en mode base de données

Un runner Node en mode base de données, déprécié depuis la 7.3.0, s'enregistre lui-même par défaut, à son `RTE_URL` ou sinon à sa propre adresse et son propre port. Le worker supprime un tel runner dès qu'il n'a écrit aucun heartbeat pendant 10 minutes. Un runner ajouté à la main, par le seed de configuration ou par un runner en mode socket n'est jamais supprimé de cette façon. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), qui active ou désactive cet enregistrement, est dépréciée dans la 7.3.0 avec le mode base de données : un runner en mode socket demande à rejoindre, ou rejoint avec un jeton d'adhésion. Pour gérer vous-même de tels runners en attendant, démarrez le runner avec `RTE_REGISTER=0` et ajoutez-le ici avec le type AnsibleForms, le mode **Base de données (obsolète)**, et un identifiant AnsibleForms avec son adresse et le même jeton. Pour le passer à un mode socket, voir [Modes](../rte/modes.html#database-deprecated).
