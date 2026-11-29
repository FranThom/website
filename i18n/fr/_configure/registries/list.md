---
layout: default
title: La page des registres
parent: Registres
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# La page des registres
{: .no_toc }

La liste des registres, ses colonnes, et l'ajout d'un registre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La liste

La page **Connexions > Registres** liste chaque registre avec ces colonnes :

| Colonne | Signification |
|---|---|
| Activé | Si les constructions et les jobs peuvent l'utiliser, voir [Désactiver un registre](../registries.html#turning-a-registry-off) |
| Nom | Comment un environnement d'exécution y fait référence, avec `registry: { name: <name> }` |
| Adresse | Son hôte, avec son port et son chemin s'il y en a |
| Description | À quoi il sert |

**Colonnes** ajoute **Utilisé par**, masquée par défaut : le nombre d'environnements d'exécution qui le nomment (voir [Utilisé par](registry-page.html#used-by)).
Aucune colonne n'affiche un utilisateur ni un mot de passe : l'accès est celui de son identifiant, dans **Connexions > Identifiants**.

---

## Ajouter un registre

**Ajouter un registre** ouvre une boîte de dialogue en trois étapes, comme celle d'un runner.

| Étape | Champs |
|---|---|
| Registre | **Nom** et **Description**. Le nom est obligatoire et unique |
| Connexion | **Adresse**, obligatoire : `registry.example.com`, `ghcr.io/myorg`. **Vérification TLS**, activée : désactivez-la pour un certificat auto-signé |
| Identifiants | **Identifiant**, facultatif : un identifiant de type **Registre de conteneurs**. Seuls ceux-là sont proposés ; aucun pour un registre public |

À l'étape **Identifiants**, **Ajouter un identifiant** ouvre la boîte de dialogue d'un nouvel identifiant de type **Registre de conteneurs** (voir
[La page des identifiants](../credentials/list.html)) et le choisit une fois enregistré, si bien qu'un registre et son accès s'ajoutent en une fois.
Cet identifiant demande un utilisateur et son **Mot de passe ou jeton**, et aucune adresse.

---

## Le menu de la ligne

Une ligne ouvre la page propre du registre, et son menu propose :

| Action | Ce qu'elle fait |
|---|---|
| Modifier | Ouvre sa page |
| Tester la connexion | Se connecte à l'API v2 du registre avec l'accès de son identifiant, et dit si cela a fonctionné |
| Activer ou Désactiver | L'active ou le désactive à l'instant, selon le cas |
| Supprimer | Supprime le registre, après confirmation. Refusé tant qu'un environnement d'exécution le nomme ; son identifiant reste |
