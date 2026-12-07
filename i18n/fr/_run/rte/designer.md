---
layout: default
title: Dans le concepteur
parent: Environnements d'exécution
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Les environnements d'exécution dans le concepteur
{: .no_toc }

Définir un environnement d'exécution dans le concepteur, le garder dans git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les auteurs de formulaires et les administrateurs : décrivez l'image dont vos playbooks ont besoin, et laissez un builder la construire, depuis la 7.9.0.

---

## La construire dans le concepteur

Depuis la 7.9.0, vous décrivez un environnement d'exécution dans le concepteur ; un [builder](builder.html) construit son image, la pousse et la signe.

1. Donnez à un dépôt l'usage **Environnements d'exécution** (Paramètres > Dépôts) ; il contient les définitions.
2. Ouvrez **Environnements d'exécution** dans le concepteur, cliquez sur **Nouvel environnement d'exécution**, et remplissez-le dans **Visuel** ou **YAML**.
3. **Enregistrer**, puis **Push** pour le committer dans le dépôt, et **Construire** : la construction est un job de la page **Jobs**, avec son log en direct.

Chaque environnement d'exécution est construit à partir de `ansibleforms-rte-base` de la version de l'app : un environnement au tag `app` dont l'image a été construite pour une version plus ancienne est signalé comme tel sur la page **Environnements d'exécution**, avec **Les reconstruire**.

Un formulaire exécute ses jobs dans un environnement d'exécution dont la construction a réussi en le nommant, `executionEnvironment: rte-netapp`, sur un runner qui exécute chaque job dans un conteneur à part (voir [Son environnement d'exécution](../forms/ansible.html#its-execution-environment)).

---

## La définition

Chaque environnement d'exécution est un dossier à lui dans le dépôt, à son nom, qui ne contient que sa définition :

```text
rte-netapp/
  rte.yaml
```

Son `rte.yaml` liste ce qui entre dans l'image, sous `runner_execution_environments:` :

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Toutes les clés sauf le nom peuvent être omises ; la barre d'outils de l'onglet **YAML** règle chaque partie dans une boîte de dialogue.

Avant 7.10.0, la clé était `runner_rte:`, et elle est toujours lue : le Designer la renomme quand il enregistre une entrée du fichier.

| Clé | Ce que c'est |
|---|---|
| `name` | Le nom de l'environnement d'exécution, celui de son dossier et de son image : lettres minuscules, chiffres, points, tirets et tirets bas |
| `arch` | `all`, une image pour amd64 et arm64 comme celles publiées, ou `amd64` ou `arm64` seul ; `all` si omis. Une architecture autre que celle de l'hôte du builder demande [QEMU sur cet hôte](builder.html#amd64-and-arm64) |
| `python` | Le python de l'image, de 3.11 à 3.15 ; 3.15 si omis |
| `ansible_core` | Une release d'ansible-core (`2.22`) ou une version (`2.22.0`) qui tourne sur ce python ; la plus récente qui le fait si omis |
| `ansible_collections` | Les collections, chacune avec son `name` (namespace.name) et une `version` facultative ; la dernière si omise. Ce dont chaque collection a besoin, son `requirements.txt` et son `bindep.txt` (ou son `meta/execution-environment.yml`), est installé avec elle, comme le fait ansible-builder |
| `python_packages` | Des paquets python, comme les lignes d'un `requirements.txt` |
| `os_packages` | Des paquets Debian 13 (trixie) |
| `registry` | `name` : un registre de [Connexions > Registres](../registries.html), qui contient son adresse, sa vérification TLS et son login ; `path` : le chemin de l'image dans celui-ci, son nom si omis ; `tag` : `app`, la version de l'app (`7.9.0`), pour qu'une reconstruction suive chaque mise à jour, ou un tag à vous |
| `sbom` | `true` joint à l'image une nomenclature logicielle (SBOM) |
| `sign` | `credential` : un identifiant **Clé de signature**, avec lequel le builder signe l'image avec cosign 3 ; vérifiez-la avec `cosign verify --key <clé publique>` de cosign 3 (cosign 2 ne lit pas ses signatures) |

Le Dockerfile, `ansible.cfg` et les fichiers de dépendances sont réécrits à chaque construction, à partir de la définition et de la version de l'app : ils ne sont donc jamais périmés dans le dépôt. L'onglet **Fichiers** les montre tels que le builder les reçoit.

---

## La section Environnements d'exécution

La section a l'explorateur de fichiers et l'éditeur du concepteur, comme les autres. L'explorateur liste chaque définition, avec **Nouvel environnement d'exécution** dans son en-tête. L'onglet **Visuel** montre l'**Image de base** sur laquelle l'environnement est construit, l'onglet **YAML** a les boutons de l'éditeur de texte, et **Valider** vérifie le YAML ouvert. L'historique d'un environnement d'exécution est l'historique git de son fichier, chaque version montrant son entrée (voir [Le concepteur](../designer/)).
