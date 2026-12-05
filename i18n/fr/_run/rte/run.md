---
layout: default
title: Le runner Node
parent: Runner AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# Le runner Node
{: .no_toc }

Le runner Node.js : obsolète, retiré en 8.0 avec le mode base de données
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : le runner Node tourne pendant toute la 7.x, mais un nouveau runner est le [Runner](runner/) en Go, chaque job dans un conteneur.

---

## Ce qu'il est

Le runner Node est le contrôleur démarré avec `AF_ROLE=rte`, à côté de python et d'ansible, sans interface web. C'est le premier runner d'AnsibleForms 7, et le seul qui parle le mode base de données, obsolète. Son image est l'environnement d'exécution lui-même : l'une des [images publiées](images.html), `ansibleforms-rte-base`, `-core` ou `-full`, ou une image construite dessus, et chaque playbook tourne dans son conteneur comme processus enfant. Il est obsolète, et supprimé dans la 8.0 avec le mode base de données.

---

## Comment il exécute un job

Le runner Node est un conteneur que vous exécutez vous-même, à côté du contrôleur ou dans un autre réseau : AnsibleForms n'en crée jamais. Voici ce qu'il partage avec le contrôleur, et ce qui se passe à l'intérieur depuis le moment où un formulaire est lancé jusqu'à la disparition du processus du playbook :

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Comment le runner Node exécute un playbook</title>
<desc id="afr-desc">Sur un hôte de conteneurs ou dans un cluster Kubernetes, tous deux gérés par l'opérateur, le conteneur du contrôleur et un ou plusieurs conteneurs de runner Node maintiennent chacun un WebSocket entre eux, ouvert par le contrôleur (entrant) ou par le runner (sortant). Seul le contrôleur parle à la base de données. 1 : le navigateur lance un formulaire sur le contrôleur. 2 : le contrôleur enregistre le job dans la base de données, choisit le runner et scelle pour lui les secrets du job. 3 : le contrôleur envoie le job par le socket. 4 : le runner le réclame et obtient les fichiers du job, depuis son cache ou depuis le contrôleur. 5 : le runner lance ansible-playbook comme processus enfant, un par job, jusqu'à RTE_MAX_JOBS. 6 : le playbook atteint les hôtes gérés. 7 : le runner écrit la sortie, les événements et la fin dans son spool et les envoie par le socket ; le contrôleur les enregistre dans la base de données et en accuse réception. 8 : le navigateur suit le job via le contrôleur. Le volume du contrôleur n'est monté dans le runner qu'avec RTE_FILES=local.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Hôte de conteneurs ou cluster Kubernetes</text>
<text class="afr-s" x="181" y="61">géré par vous ; un runner sortant peut être dans un autre réseau</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Navigateur</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formulaires, job</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Contrôleur</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">scellent les secrets</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub runners</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">stocke, puis acquitte</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Fichiers du job</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">en cache par hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">jusqu'à RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">gardé jusqu'à l'acquit</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">un</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Hôtes gérés</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volume de l'app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventaires</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">RTE_FILES=local seul</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">réservé au contrôleur</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

Le schéma montre un socket par runner, quel que soit le côté qui l'a ouvert : le contrôleur contacte un runner entrant, un runner sortant contacte le contrôleur (voir [Modes](modes.html)). Une fois ouvert, les mêmes messages circulent dans les deux sens, et seul le contrôleur lit et écrit la base de données.

**Ce qu'il contient.** Un conteneur, avec ce qu'il faut pour exécuter un playbook et rien de plus :

* **Le serveur** : le même serveur Node.js que le contrôleur, démarré avec `AF_ROLE=rte` (défini dans l'image) sous `tini`
* **Ce qui est laissé de côté** : l'interface web, la connexion, le planificateur, le worker et tous les modules de base de données, que ce rôle ne charge pas
* **Ce sur quoi il écoute** : son `PORT` (`8000`) : `/live` et `/ready` pour les sondes et `/metrics` pour Prometheus, et en entrant le socket que contacte le contrôleur, `/rte/v1/socket`. Un runner sortant n'accepte aucune connexion du contrôleur
* **Python et ansible** : apportés par la couche d'image que vous choisissez (voir [Les images RTE](images.html#the-rte-images))
* **L'utilisateur** : le serveur et chaque playbook tournent en tant que `node` (uid 1000), jamais en root

**Ce qu'il partage avec le contrôleur.** Son jeton, et avec `RTE_FILES=local` les fichiers du contrôleur. Avec `RTE_FILES=transfer`, la valeur par défaut, les playbooks et les inventaires arrivent avec chaque job, et le runner n'a besoin d'aucun disque partagé :

| Partagé avec le contrôleur | Ce qu'en fait le runner |
|---|---|
| `RTE_TOKEN` | Il le présente quand il contacte le contrôleur (sortant), ou le vérifie quand le contrôleur le contacte (entrant). Le contrôleur détient la même valeur dans l'identifiant AnsibleForms du runner, et les secrets du job sont scellés avec |
| Le volume persistant, `/app/dist/persistent`, avec `RTE_FILES=local` uniquement | Le dossier des playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), ou le dépôt de playbooks que le worker a cloné sous [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), les inventaires ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) et les dépôts d'inventaires) et les fichiers téléversés. Le runner écrit les fichiers d'extravars du job dans le dossier du playbook, montez-le donc en lecture-écriture |
| Le dossier ssh, `/home/node/.ssh` | La clé privée et le `known_hosts` qu'utilisent les connexions ssh du playbook : montez ceux du contrôleur, gérés sur ses pages de paramètres, ou donnez au runner les siens |

Le runner ne clone rien : un dépôt lui parvient dans les fichiers d'un job, ou sur le volume qu'il partage avec le contrôleur. Les collections, les rôles et `ansible.cfg` proviennent de l'image, des dossiers `/etc/ansible/collections`, `/etc/ansible/roles` et `/etc/ansible/ansible.cfg` quand vous les y montez (le projet Docker Compose le fait), ou d'un `ansible.cfg` à côté des playbooks.

**La vie d'un job.** Les numéros ci-dessous sont ceux du schéma, pour un formulaire de playbook lancé depuis le navigateur ou l'API :

1. **Lancement** : le contrôleur vérifie le formulaire et ses valeurs, construit les extravars et enregistre le job avec le statut `running`. Un formulaire avec une [approbation](../forms/approval.html) s'arrête là jusqu'à ce qu'un approbateur l'accepte, et n'atteint aucun runner avant cela
2. **Choix du runner** : le contrôleur prend le runner que nomme le formulaire avec `runner: <name>`, sinon le runner AnsibleForms par défaut, et enregistre son nom sur le job. Il résout les identifiants du job depuis la base de données ou un [coffre de secrets](../secret-stores/), son accès ansible et son mot de passe vault, et les scelle en AES-256-GCM avec une clé dérivée du jeton de ce runner et de l'id du job
3. **Remise** : le nœud du contrôleur qui détient le socket du runner lui envoie le job : les extravars, les options du formulaire, les secrets scellés et les hashes des fichiers du job. N'importe quel nœud du contrôleur peut lancer le job ; celui qui détient le socket l'envoie en moins de deux secondes. Un runner plein, ou non connecté, fait attendre le job, jusqu'à [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Réclamation** : le runner répond `claimed`, ou `refused` quand il est plein, en cours d'arrêt, ne peut pas ouvrir les secrets, ou que le job arrive avec un autre [contrat](images.html#the-contract) que le sien. Avec `RTE_FILES=transfer`, il prend les playbooks et les inventaires dans son cache par leur hash, demande au contrôleur un hash qu'il n'a pas, et les décompresse dans un dossier propre au job
5. **Démarrage** : dans le dossier du playbook (plus le `playbookSubPath` du formulaire, qui doit exister), il écrit deux fichiers : `extravars_<id>.json` avec les valeurs du formulaire et les identifiants, et un fichier caché avec l'accès ansible. Puis il lance `ansible-playbook` comme son propre processus enfant, sans shell, dans un groupe de processus à part, avec `-e @` ces fichiers, un `-i` par inventaire, et les tags, la limite, le check, le diff et la verbosité du formulaire. Le mot de passe vault entre par stdin, jamais dans un fichier ni sur la ligne de commande, et le processus tourne en tant que `node` avec un environnement filtré (voir plus bas)
6. **Exécution** : le playbook se connecte aux hôtes gérés depuis le conteneur du runner, en ssh avec la clé et le `known_hosts` de `/home/node/.ssh`, avec `sshpass` pour un accès par mot de passe, ou via les API qu'appellent ses modules. C'est le runner, pas le contrôleur, qui doit pouvoir les joindre
7. **Sortie et fin** : le runner regroupe stdout et stderr toutes les demi-secondes ou tous les 64 Ko, avec les identifiants masqués, et numérote chaque lot. Il écrit chaque élément dans le spool du job sur son disque avant de l'envoyer : la sortie, les événements, le journal du job `.joblogs/job_log_<id>.log` (toutes les 2 secondes), le début et la fin avec le statut final (`success`, `failed` ou `aborted`). Le contrôleur enregistre chaque élément une seule fois et en accuse réception, et le runner abandonne le spool une fois la fin enregistrée. Au-delà de [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) octets sur un flux (50 Mo par défaut), il n'envoie plus rien, et le playbook continue. Le contrôleur envoie ensuite les [notifications](../forms/notifications.html) du formulaire
8. **Suivi** : le navigateur ne parle jamais au runner : la page du formulaire relit le job via le contrôleur toutes les 2 secondes, et la page Jobs le suit en direct à mesure que le contrôleur enregistre chaque élément

**Un socket coupé.** Le playbook continue. Le runner rappelle (sortant), ou un nœud du contrôleur le recontacte (entrant), et renvoie ce que le contrôleur n'avait pas acquitté : le contrôleur ignore ce qu'il a déjà enregistré, si bien qu'aucune ligne n'est perdue ni enregistrée deux fois. Cela tient tant que le socket revient dans le délai de [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 par défaut : le contrôleur n'écrit le heartbeat du runner que tant que son socket est ouvert, et une fois que ce heartbeat est plus ancien que ce délai, le worker termine les jobs en cours du runner comme abandonnés, même si leurs playbooks tournent encore, et met en pause ceux qui ont gardé des [points de reprise](../jobs/pausing.html#resuming-after-a-runner-restart). Gardez le spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) sur un volume, afin qu'un runner redémarré envoie encore ce qu'il avait conservé. Un playbook qui tournait quand son runner a redémarré ne peut pas continuer : le contrôleur termine son job comme abandonné quand le runner revient sans lui.

**Interruption.** Une interruption positionne l'indicateur d'interruption du job, et le nœud du contrôleur qui détient le socket du runner envoie `cancel` en moins de deux secondes. Le runner envoie `SIGTERM` au groupe de processus du playbook, si bien que `ansible-playbook` et chaque fork qu'il a lancé s'arrêtent ensemble, et le job se termine `aborted`. Un cancel qui arrive avant son job est conservé une minute, et le job démarre alors interrompu.

**Nettoyage.** Dès que le processus se termine, quelle qu'en soit l'issue, le runner supprime les deux fichiers d'extravars (un formulaire avec `keepExtravars` garde le fichier visible, jamais le caché), le fichier d'artefacts dans `/tmp`, le fichier de journal du job et le dossier de fichiers propre au job. La fin est enregistrée une seule fois : un second écrivain, comme le contrôleur qui fait échouer un job que le runner a déjà terminé, ne change rien.

**Un processus par job, pas un conteneur par job.** AWX et AAP démarrent un nouveau pod ou conteneur depuis une image d'execution environment pour chaque job. Le runner Node ne démarre rien : son conteneur tourne déjà, et chaque job est un processus enfant à l'intérieur. Un job démarre sans tirer d'image ni planifier de pod, et AnsibleForms n'a besoin d'aucun droit sur votre moteur de conteneurs ou votre cluster. En contrepartie, les playbooks qui tournent sur un même runner Node partagent son CPU, sa mémoire, `/tmp`, son dossier personnel et son python : donnez au conteneur assez de ressources pour `RTE_MAX_JOBS` playbooks avec leurs forks. Pour changer ce qu'un playbook peut utiliser, changez l'image, pas le job.

---

## Paramètres

Ce dont un runner a besoin dépend de son mode (voir [Modes](modes.html)). Tout runner lit celles-ci :

| Variable | Signification |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Depuis la 7.3.0 : `outbound` (il contacte le contrôleur), `inbound` (le contrôleur le contacte) ou `database` (obsolète, la valeur par défaut pendant toute la 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Le jeton entre le contrôleur et le runner, d'au moins 16 caractères ; le runner refuse de démarrer sans lui |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Combien de playbooks il exécute à la fois, `10` par défaut (`0` ne fixe aucune limite). Un job destiné à un runner plein attend qu'un playbook se termine |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | À l'arrêt, combien de temps il attend ses playbooks en cours, `25` par défaut ; ceux qui tournent encore se terminent alors comme abandonnés |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Lue par les nœuds du contrôleur et le worker, pas par le runner : combien de temps un job attend un runner plein ou en cours d'arrêt, `60` par défaut |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | Le dossier des playbooks et la limite de sortie : lues par le runner, définissez-les donc dans son environnement |
| `LISTEN_HOST` | Depuis la 7.3.0 : l'adresse à laquelle se lient ses écouteurs, toutes les interfaces par défaut ; `127.0.0.1` quand rien ne le contacte depuis l'extérieur (un runner sortant) |

Un runner en mode socket, `outbound` ou `inbound`, lit aussi celles-ci, et aucune `DB_*` ni `ENCRYPTION_SECRET` :

| Variable | Signification |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | L'adresse du contrôleur telle que les gens l'ouvrent, comme `https://forms.example.com`. Sortant : l'adresse qu'il contacte. Entrant : l'adresse de son unique appel d'enregistrement |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (par défaut) : le certificat du contrôleur doit être valide. `0` accepte n'importe lequel, uniquement à l'intérieur d'un réseau de confiance |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | Le nom de son runner, que les formulaires nomment avec `runner:`. Non définie : son id de nœud, `rte-<hostname>-<port>`, qui change avec le conteneur : définissez-la en production |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Facultative, la première fois uniquement : un jeton d'adhésion, créé via l'API, qui approuve son runner immédiatement au lieu d'attendre un admin (voir [Jetons d'adhésion](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Entrant, quand il demande à rejoindre : l'adresse que contacte le contrôleur, comme `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (par défaut) : le contrôleur envoie les playbooks et les inventaires avec le job. `local` : il exécute depuis ses propres dossiers montés |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Où la sortie, les événements et la fin de chaque job attendent que le contrôleur les ait enregistrés, `<persistent>/rte-spool` par défaut : gardez-le sur un volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Avec `transfer` : où sont conservés les dossiers envoyés par le contrôleur, `<persistent>/rte-files` par défaut |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Avec `transfer` : combien de place ces dossiers peuvent prendre, `1024` par défaut ; ceux utilisés il y a le plus longtemps partent en premier, et `0` n'en garde aucun |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Lue par le contrôleur, pas par le runner : le plus gros dossier qu'il envoie avec `transfer`, `512` par défaut |

`CONTROLLER_URL` et `CONTROLLER_TLS_VERIFY` sont nouvelles dans la 7.8.0 : un runner d'une version plus ancienne lit `APP_URL` et `APP_TLS_VERIFY`. Les anciens noms sont dépréciés depuis la 7.8.0 et supprimés dans la 8.0. Un runner en lit encore un quand son nouveau nom n'est pas défini, avec un avertissement à son démarrage, et le nouveau nom l'emporte quand les deux sont définis.

Sur un runner en mode socket, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` et `RTE_CACHE_MB` peuvent aussi être définies sur sa page de runner, dans l'onglet Paramètres : une valeur saisie là l'emporte sur la variable, qui ne remplit alors qu'un champ laissé vide (voir [L'onglet Paramètres](../runners/runner-page.html#the-settings-tab)). Une valeur hors limites est ramenée à sa limite, et le runner l'indique à son démarrage.

Un runner en mode base de données (obsolète) lit à la place les paramètres de la base de données, et s'enregistre lui-même :

| Variable | Signification |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Les valeurs propres au contrôleur : le runner lit ses jobs dans la base de données et y écrit leur sortie |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | L'adresse à laquelle le contrôleur appelle le runner, comme `http://rte:8000`. Le runner est nommé d'après son hôte (`rte`), les formulaires peuvent donc utiliser `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Dépréciée dans la 7.3.0, avec le mode base de données : un runner en mode socket rejoint plutôt avec un jeton d'adhésion. `1` (par défaut) : le runner s'ajoute lui-même dans **Connexions > Runners** à son démarrage, et le premier devient le runner par défaut. `0` : ajoutez-le vous-même là, ou dans le [seed de configuration](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | La valeur propre au contrôleur, nécessaire uniquement pour s'enregistrer lui-même (le jeton du runner est stocké chiffré) ; omettez-la avec `RTE_REGISTER=0` |

En mode base de données, sans `RTE_URL`, le runner enregistre son adresse IP et son port sous le nom `rte-<hostname>-<port>`, qui changent quand le conteneur est recréé : définissez `RTE_URL` en production. Le worker supprime un runner qu'il a enregistré lui-même 10 minutes après son dernier heartbeat.

---

## Le démarrer

Le runner exécute les playbooks, il a donc besoin de son dossier ssh, avec la clé privée et le `known_hosts` qu'utilisent les playbooks, et d'un dossier persistant pour son spool et les fichiers qu'envoie le contrôleur. Choisissez le mode :

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Sortant</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Entrant</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Base de données (obsolète)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Démarrez le runner sur n'importe quel hôte qui joint le contrôleur, avec son propre jeton et le nom sous lequel il est listé :

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Il contacte le contrôleur et demande à rejoindre : **Connexions > Runners** montre le runner `rte-dmz` en attente d'approbation, et son journal montre l'empreinte de son jeton. Vérifiez que son examen montre la même empreinte, puis **Approuvez**-le (voir [Approuver un runner](../runners/list.html#approving-a-runner)) : il reçoit des jobs à partir de là, en se connectant avec son propre `RTE_TOKEN`. Pour un démarrage sans intervention, ajoutez `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, qui l'approuve immédiatement. Rien n'a besoin de joindre cet hôte : ne publiez aucun port. Seuls `/live`, `/ready` et `/metrics` écoutent sur son `PORT`, pour les sondes.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Démarrez le runner là où le contrôleur le joint. Celui-ci tourne à côté du contrôleur et exécute les playbooks depuis ses dossiers (`RTE_FILES=local`) :

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Donnez ensuite au contrôleur son runner : dans le [seed de configuration](../seed/), un identifiant AnsibleForms et un runner entrant qui se connecte avec lui :

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Ou ajoutez les deux à la main : l'identifiant dans **Connexions > Identifiants**, type AnsibleForms, et le runner dans **Connexions > Runners**, type AnsibleForms, mode **Entrant**, avec cet identifiant. Pour laisser plutôt le runner demander à rejoindre, démarrez-le avec `CONTROLLER_URL` et `RTE_URL`, et approuvez-le dans **Connexions > Runners** (voir [Entrant](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Déprécié depuis la 7.3.0 et supprimé dans la 8.0.0. Le runner exécute les playbooks depuis son propre disque, montez donc aussi le volume persistant du contrôleur (playbooks, dépôts, fichiers téléversés) et son dossier ssh sur lui. Un exemple Docker, avec le contrôleur joignable sous le nom `ansibleforms` sur le même réseau :

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Gardez un runner entrant hors du réseau public : son socket répond à tout appelant qui a le jeton. `docker stop` n'attend que 10 secondes avant de tuer un conteneur, donnez donc au runner un délai d'arrêt plus long (`--stop-timeout`, ou `stop_grace_period` dans compose) ou diminuez `RTE_DRAIN_SECONDS`. Kubernetes attend 30 secondes par défaut.

L'[installateur](../installation/installer.html) met en place un runner sur un serveur dédié, le [Runner](runner/) avec Docker ou Podman, ou un runner Node [sans conteneurs](../installation/native.html), et affiche l'empreinte avec laquelle l'approuver. Pour mettre en place à la main un runner dans un autre datacenter, suivez [Un autre datacenter](another-datacenter.html).

---

## Mode base de données (obsolète)

Le runner Node de la 7.0 à la 7.2, sans `RTE_MODE`, tourne pendant toute la 7.x et sera supprimé dans la 8.0.0. Il diffère des étapes ci-dessus sur quatre points :

* **Il détient la base de données** : ses paramètres `DB_*`, et `ENCRYPTION_SECRET` quand il s'enregistre lui-même ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **La remise est un appel HTTP** : le contrôleur appelle `POST <address>/rte/v1/jobs` avec le jeton et les secrets scellés, et le runner réclame le job en y écrivant son nom dans la base de données (étapes 3 et 4)
* **Il écrit lui-même la sortie** : dans la base de données, par lots, sans spool (étape 7). Une interruption lui parvient via l'indicateur d'interruption du job, qu'il lit toutes les 2 secondes, et un appel `/cancel`
* **Il lit les fichiers depuis le volume du contrôleur** : il a besoin du même disque que le contrôleur, comme avec `RTE_FILES=local`

Sa page n'a aucun des champs de l'[onglet Paramètres](../runners/runner-page.html#the-settings-tab) : il lit ses propres variables. Pour le passer à un mode socket, voir [Modes](modes.html#database-deprecated).
