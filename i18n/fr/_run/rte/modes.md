---
layout: default
title: Modes
parent: Runner AnsibleForms
nav_order: 1
translated_from: 12955b73e5cb5b84186bf7e0f8723c44d19fb898
---

# Comment un runner parle au contrôleur
{: .no_toc }

Sortant, entrant ou base de données : qui contacte qui, et ce qui y circule
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : depuis la 7.3.0, un runner parle au contrôleur via un seul WebSocket et ne détient aucun identifiant de base de données. Choisissez le mode qui convient au réseau entre eux : qui peut ouvrir une connexion vers qui, et à travers quels proxies et pare-feux elle passe.

---

## Les trois modes

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) sur le runner indique comment il joint le contrôleur ; son entrée dans **Connexions > Runners** a le même **Mode** :

| Mode | Qui ouvre la connexion | Ce que détient le runner | Pour |
|---|---|---|---|
| `outbound` | Le runner contacte le contrôleur à [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) et garde un WebSocket ouvert | Son `RTE_TOKEN`, aucun identifiant de base de données | Une DMZ, du NAT, ou une zone qui n'autorise aucune connexion entrante : rien n'atteint le runner depuis l'extérieur |
| `inbound` | Le contrôleur contacte le runner à l'adresse de son identifiant et garde un WebSocket ouvert | Son `RTE_TOKEN`, aucun identifiant de base de données | Un réseau où le côté central ouvre toutes les connexions, un projet compose, un pod |
| `database` (obsolète) | Le contrôleur appelle l'API du runner en HTTP, et le runner lit et écrit lui-même la base de données du contrôleur | Les identifiants de la base de données (`DB_*`) et `ENCRYPTION_SECRET` | Le comportement de la 7.0 à la 7.2, supprimé dans la 8.0.0 |

Un runner sans `RTE_MODE` tourne en mode base de données pendant toute la 7.x, et journalise un avertissement `[DEPRECATED] This runner runs in database mode` à son démarrage. Un runner ajouté avant la 7.3.0 a le mode **Base de données (obsolète)** ; mettez-le au mode dans lequel tourne le runner quand vous le migrez.

---

## Sortant

Le runner ouvre la connexion, cela fonctionne donc depuis un réseau qui n'accepte aucune connexion entrante :

* **Le socket** : le runner contacte `CONTROLLER_URL` suivi de `/api/v2/rte/socket`, en `wss://` (`ws://` pour une adresse `http://`), avec son `RTE_TOKEN` et le nom de son runner, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). Il rappelle quand le socket tombe
* **La première fois** : il demande à rejoindre, et son runner attend l'approbation d'un admin dans **Connexions > Runners**, connecté mais sans jobs (voir [Demander à rejoindre](../runners/list.html#asking-to-join)). Un jeton d'adhésion, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), l'approuve immédiatement. À partir de là, il se connecte avec son propre jeton
* **Le réseau** : uniquement de la zone du runner vers le contrôleur, sur le port du contrôleur, via un proxy quand `HTTPS_PROXY` l'indique. Un reverse proxy devant le contrôleur doit laisser passer le WebSocket sur ce chemin (voir [WebSockets des runners](../production/reverse-proxy.html#runner-websockets))
* **Le certificat** : le certificat du contrôleur est vérifié. Indiquez une CA privée avec `NODE_EXTRA_CA_CERTS`, ou, uniquement à l'intérieur d'un réseau de confiance, désactivez la vérification avec [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **Le runner** : il n'a besoin d'aucune adresse, son identifiant AnsibleForms ne contient donc que le jeton
* **Prêt** : `/ready` répond `503` tant que le socket vers le contrôleur n'est pas ouvert

Avec plusieurs nœuds du contrôleur derrière un répartiteur de charge, le nœud que joint le runner détient son socket. N'importe quel nœud peut lancer un job : le nœud qui détient le socket l'envoie au runner, en moins de deux secondes quand le job a été lancé sur un autre nœud.

---

## Entrant

Le runner écoute sur son `PORT`, et le contrôleur le contacte à l'adresse de son identifiant, suivie de `/rte/v1/socket`, avec le jeton du runner. Avec plusieurs nœuds du contrôleur, un seul à la fois détient le socket de chaque runner entrant ; quand ce nœud s'arrête, un autre prend le relais et rappelle. Le contrôleur a besoin de l'entrée du runner dans **Connexions > Runners** avant de pouvoir le contacter : type AnsibleForms, mode **Entrant**, et un identifiant AnsibleForms avec l'adresse du runner et son `RTE_TOKEN`. Il y parvient de l'une de deux façons :

| Comment | Que définir |
|---|---|
| Le runner demande à rejoindre | `CONTROLLER_URL` et [`RTE_URL`](../customization/server.html#env_RTE_URL) (l'adresse que contacte le contrôleur). Le runner fait un seul appel, `POST /api/v2/rte/register`, et attend l'approbation d'un admin : le contrôleur le contacte une fois approuvé (voir [Demander à rejoindre](../runners/list.html#asking-to-join)). Avec `RTE_JOIN_TOKEN`, il est approuvé immédiatement. Un runner entrant avec `CONTROLLER_URL` mais sans `RTE_URL` refuse de démarrer |
| Vous ajoutez le runner | Pas d'`CONTROLLER_URL` : ajoutez le runner dans **Connexions > Runners**, ou dans le [seed de configuration](../seed/), comme dans [Le runner Node](run.html#start-it) |

Le projet Docker Compose, le chart Helm et le contrôleur de l'installateur exécutent leur propre runner de cette façon, en entrant, déclaré par le seed.

**Via HTTPS.** Avec [`HTTPS=1`](../customization/server.html#env_HTTPS), le runner sert son socket en TLS, avec la clé et le certificat de [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) et [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (`key.pem` et `cert.pem` dans son dossier `certificates` par défaut). Un runner avec un `RTE_URL` en `https://` envoie ce certificat quand il demande à rejoindre, et le contrôleur l'épingle : il ne contacte le runner que s'il présente le même certificat, si bien qu'un certificat auto-signé fonctionne sans CA. Le runner journalise l'empreinte du certificat à son démarrage (les 8 premiers chiffres hexadécimaux du SHA-256 de ses octets DER, sous la forme `abcd-ef12`), et la boîte de dialogue d'approbation montre celle qu'a reçue le contrôleur : vérifiez qu'elles correspondent avant de l'approuver. L'[installateur](../installation/installer.html#a-runner) configure ainsi ses Runners entrants, avec un certificat pour leur propre adresse.

---

## Base de données (obsolète)

Le runner de la 7.0 à la 7.2 : le contrôleur appelle son API en HTTP, et le runner réclame le job dans la base de données, y écrit la sortie et tient à jour sa propre ligne de runner, avec [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Mode base de données](run.html#database-mode-deprecated) explique en quoi ses étapes diffèrent. Il fonctionne encore en 7.x, avec un avertissement à chaque démarrage, et sera supprimé dans la 8.0.0. Pour passer un tel runner à un mode socket, gardez son entrée dans **Connexions > Runners** et son jeton :

1. Un runner du [seed de configuration](../seed/) : définissez d'abord `rte_mode: outbound` ou `rte_mode: inbound` pour lui dans le seed (entrant : avec l'adresse que contacte le contrôleur dans le `url` de son identifiant). Le runner ne peut pas modifier lui-même une entrée issue du seed
2. Sur le runner, définissez `RTE_MODE=outbound` avec `CONTROLLER_URL`, ou `RTE_MODE=inbound` (avec `CONTROLLER_URL` et `RTE_URL` pour faire son unique appel d'enregistrement), et mettez [`RTE_NAME`](../customization/server.html#env_RTE_NAME) au nom qu'a son runner dans **Connexions > Runners**. Gardez son `RTE_TOKEN`
3. Retirez `DB_*` et `ENCRYPTION_SECRET` de son environnement, ainsi que `RTE_REGISTER`, que seul le mode base de données lit, puis redémarrez-le

Quand le runner mis à jour se connecte avec le nom et le jeton de son entrée, le contrôleur passe immédiatement cette entrée au mode du runner, sans approbation, et journalise *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. L'entrée n'est plus une ligne que le runner a enregistrée, si bien que le worker ne la supprime jamais quand l'ancien conteneur cesse de répondre. Un runner du seed de configuration encore en mode base de données est refusé à la place, avec *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. N'utilisez pas de jeton d'adhésion pour cela : un jeton d'adhésion est refusé pour un runner déjà approuvé. Un runner entrant sans `CONTROLLER_URL` ne fait aucun appel : mettez plutôt son **Mode** à **Entrant** dans **Connexions > Runners**, et le contrôleur le contacte. L'[installateur](../installation/installer.html#a-72-runner) met à jour un Runner 7.2 de cette façon.

---

## Ce qui circule sur le socket

Dans les deux modes socket, le contrôleur envoie au runner chaque job avec tout ce que le runner lisait auparavant dans la base de données, et enregistre ce qui revient, la sortie, les événements, le journal du job et la fin, exactement une fois. Le contrôleur envoie aussi les notifications de fin. **Le spool.** Chaque lot de sortie, lot d'événements, journal, début et fin est numéroté et écrit dans le fichier spool du job ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) avant d'être envoyé, et conservé jusqu'à ce que le contrôleur indique l'avoir enregistré. Après une reconnexion, au même nœud du contrôleur ou à un autre, le runner renvoie ce qui n'a pas été acquitté, et le contrôleur ignore ce qu'il a déjà enregistré : rien n'est perdu, et rien n'est enregistré deux fois. Gardez le spool sur un volume, afin qu'un runner qui redémarre envoie encore ce qu'il n'avait pas livré. Un playbook qui tournait quand le runner a redémarré ne peut pas continuer : son job se termine comme abandonné.

**Capacité.** Le runner exécute jusqu'à [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks à la fois, ou la valeur définie sur sa [page de runner](../runners/runner-page.html#the-settings-tab), et indique au contrôleur toutes les 20 secondes combien tournent. Un job destiné à un runner plein attend, comme décrit dans [Plusieurs runners](several.html#several-jobs-on-one-runner).

**Les fichiers du job.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES), ou le paramètre **Fichiers de job** de sa page de runner, indique où le runner obtient les playbooks et les inventaires :

| `RTE_FILES` | D'où viennent les fichiers |
|---|---|
| `transfer` (par défaut) | Le contrôleur envoie le dossier des playbooks et les inventaires avec le job, chacun empaqueté et nommé par un hash de son contenu. Le runner les garde empaquetés sous [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), les derniers utilisés jusqu'à [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (1024 Mo par défaut), et ne demande qu'un hash qu'il n'a pas : un dossier inchangé n'est jamais envoyé deux fois. Le runner n'a besoin d'aucun disque partagé ni d'aucun accès aux dépôts |
| `local` | Le runner exécute depuis ses propres dossiers, comme un runner en mode base de données : montez-y les playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) et les dépôts ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) |

Avec `transfer`, chaque job décompresse ses fichiers dans un dossier privé qui lui est propre, supprimé à la fin du job : aucun job ne voit ce qu'un autre a écrit, et aucun fichier d'inventaire ou d'extravars ne reste décompressé sur le disque du runner. Des runners peuvent partager un même `RTE_CACHE_PATH` ; chacun garde ses jobs dans un dossier à lui, et le dossier d'un runner qui s'est arrêté (tué en plein job, ou recréé avec un autre nom d'hôte) est supprimé par les autres au bout de 10 minutes. Un dossier plus gros que [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 par défaut, lu par le contrôleur, appliqué sans redémarrage) n'est pas envoyé : le job échoue et indique de monter plutôt le dossier sur le runner. Le dossier ssh n'est jamais envoyé : le runner garde sa propre clé privée et son `known_hosts` dans `/home/node/.ssh`.

**Hôtes et tâches.** Depuis la 7.3.0, un runner dans n'importe quel mode enregistre les événements structurés d'un playbook à côté de sa sortie texte : chaque play, tâche et résultat d'hôte, et le récapitulatif, écrits par son plugin de callback `af_events`. La page du job les affiche sous **Hôtes et tâches** (voir [Suivre un job](../jobs/following.html#hosts-and-tasks)).

---

## Réseau

Ce qu'il faut ouvrir entre le contrôleur, le runner et les hôtes gérés, par mode :

| Mode | De | Vers | Port |
|---|---|---|---|
| Sortant | Le runner | Le contrôleur, à `CONTROLLER_URL` | Le port du contrôleur (`443` derrière la plupart des proxies) |
| Entrant | Les nœuds du contrôleur | Le runner, à l'adresse de son identifiant | Le `PORT` du runner (`8000`) |
| Base de données (obsolète) | Le runner, ainsi que les nœuds du contrôleur et le worker | La base de données, et le runner | `3306`, et le `PORT` du runner |
| Tous les modes | Le runner | Les hôtes gérés | ssh (`22`), WinRM, leurs API |

En mode socket, le runner ne se connecte jamais à la base de données. Son API ne répond qu'au socket et aux sondes : `/live`, `/ready`, `/metrics`.
