---
layout: default
title: Registres
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# Registres
{: .no_toc }

Les registres de conteneurs où vont les environnements d'exécution
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : nommez les registres de conteneurs où sont poussés et d'où sont tirés les environnements d'exécution du Designer, depuis la 7.9.0.

---

## Dans cette section

| Page | Ce qu'elle couvre |
|---|---|
| [La page des registres](registries/list.html) | La liste des registres, ses colonnes, et la boîte de dialogue qui en ajoute un |
| [La page d'un registre](registries/registry-page.html) | Les onglets d'un registre, les environnements d'exécution qui le nomment, Tester la connexion et Supprimer |

---

## Fonctionnement

Depuis la 7.9.0, un **registre** est une connexion à part entière, ajoutée dans **Connexions > Registres**, juste sous **Dépôts**.
Il comporte ces champs :

| Champ | Ce que c'est |
|---|---|
| Nom | Le nom que donne le `registry` d'un environnement d'exécution pour y être poussé, comme `ghcr` |
| Description | À quoi il sert, facultatif |
| Adresse | L'hôte du registre, avec son port et son chemin s'il y en a : `ghcr.io/myorg`, `registry.example.com:5000` |
| Vérification TLS | Activée par défaut : le certificat du registre est vérifié. Désactivée pour un registre au certificat auto-signé |
| Identifiant | Facultatif : un identifiant de [Connexions > Identifiants](credentials.html), de type **Registre de conteneurs**. Aucun pour un registre public |
| Activé | Activé par défaut. Désactivé, rien n'y est construit ni n'en est tiré, voir [Désactiver un registre](#turning-a-registry-off) |

Un registre est toujours joint en https. Une adresse saisie avec `https://` est conservée sans lui, et tout autre schéma, `http://`
compris, est refusé. Avec la **Vérification TLS** désactivée, un [builder](rte/builder.html) pousse l'image et la signe sans vérifier
le certificat du registre, et **Tester la connexion** ne le vérifie pas non plus.

Un identifiant **Registre de conteneurs** n'est qu'un accès : un utilisateur et son mot de passe ou jeton, sans adresse. Le registre
contient l'adresse, si bien qu'un même accès peut servir plusieurs registres du même service. Un registre n'a aucun secret propre.

Un [environnement d'exécution](rte/images.html#build-it-in-the-designer) nomme son registre par son nom, avec le chemin de l'image dans celui-ci et son tag :

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Une construction pousse l'image vers l'adresse du registre avec l'accès de son identifiant, et transmet sa vérification TLS au builder. Un job
d'un formulaire qui nomme cet environnement d'exécution (`executionEnvironment`) tire l'image du même registre, avec le même accès.

---

## Désactiver un registre

Un registre désactivé est conservé tel quel, mais rien ne l'utilise tant qu'il n'est pas réactivé.

Désactivez-le avec **Désactiver** dans le menu de sa ligne, à l'instant, ou avec l'interrupteur **Activé** à la fin de son onglet **Détails**, écrit par
**Enregistrer**. Tant qu'il est désactivé, la construction d'un environnement d'exécution qui le nomme, un job dont l'image en est tirée et son
**Tester la connexion** sont refusés, chacun avec `The registry '<name>' is disabled`. Un autre registre n'est jamais pris à sa place.

---

## Identifiants utilisés

Un identifiant avec lequel un registre se connecte est utilisé, comme celui avec lequel une base de données se connecte.

Il ne peut être ni supprimé ni renommé tant qu'un registre le nomme, et l'onglet **Utilisé par** de sa page liste les registres (voir
[Identifiants utilisés](credentials.html#credentials-in-use)). Supprimer un registre laisse son identifiant tel quel.

Un registre ne peut lui-même pas être supprimé tant qu'un environnement d'exécution le nomme : le refus les nomme chacun. Nommez-y d'abord un autre registre.

---

## Qui gère les registres

Les registres suivent les options de rôle des autres connexions.

La liste, la page d'un registre et son API nécessitent l'option de rôle `showSettings` ou `showConnectionsSettings`. Un identifiant
**Registre de conteneurs** ne peut être modifié et nommé que par un admin, comme celui d'un runner (voir
[Qui peut modifier un identifiant](credentials.html#who-may-change-a-credential)) : seul un admin peut faire se connecter un registre avec
un tel identifiant, ou modifier l'adresse d'un registre qui en nomme un, puisque son accès irait alors à cette adresse. Un autre utilisateur
peut enregistrer à nouveau un registre avec l'identifiant qu'il nomme déjà.

Un registre déclaré dans le [seed de configuration](seed/) est en lecture seule sur sa page : modifiez-le plutôt dans le fichier seed.

---

## Le seed de configuration

Un seed déclare ses registres dans une section `registries:`, appliquée après les identifiants qu'ils nomment.

Chaque élément a un `name` et une `url`, et facultativement une `description`, un `credential` de type registry, `tls_verify` (activé sauf
mention contraire) et `enabled` (`false` le désactive). L'identifiant peut venir de la section `credentials` du même seed ou être un
identifiant créé dans l'application :

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name a runtime environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Voir l'[exemple](seed/example.html) complet et [Objets gérés](seed/managed-objects.html) pour la façon dont le seed prend en charge ce qu'il déclare.

---

## Dans un dépôt git

Un dépôt avec l'usage **Registres** (`use_for_registries`) contient les registres, comme les autres connexions qu'il peut contenir.

Chaque entrée d'une liste `controller_registries:`, dans n'importe quel fichier YAML de ce dépôt, est un élément de la section `registries:` du
seed. Une entrée dont l'identifiant n'est pas encore là attend, et est relue au prochain pull des identifiants. Une entrée encore nommée par un
environnement d'exécution ne peut pas être retirée. Voir [Configuration dans git](repositories/config-as-code.html#registries).

---

## L'API REST

Les scripts gèrent les registres via l'[API REST](api/), sous `/api/v2/registry`, avec les mêmes options de rôle que la page.

| Appel | Ce qu'il fait |
|---|---|
| `GET /api/v2/registry` | Liste les registres, chacun avec le nombre d'environnements d'exécution qui le nomment (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Renvoie le registre de ce nom |
| `GET /api/v2/registry/<id>` | Renvoie un registre, avec les environnements d'exécution qui le nomment (`used_by`) |
| `POST /api/v2/registry` | Ajoute un registre : son `name` et son `url`, et facultativement `description`, `credential`, `tls_verify` et `enabled` |
| `PUT /api/v2/registry/<id>` | Modifie un registre |
| `DELETE /api/v2/registry/<id>` | Supprime un registre, refusé tant qu'un environnement d'exécution le nomme ; son identifiant reste |
| `POST /api/v2/registry/<id>/check` | Le teste : se connecte à son API v2 avec l'accès de son identifiant |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Une adresse qui n'est pas valide, ou un `credential` qui n'existe pas ou n'est pas de type registry, est refusé avec `400`.
