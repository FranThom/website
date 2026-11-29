---
layout: default
title: "La page d'un registre"
parent: Registres
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# La page d'un registre
{: .no_toc }

Ses onglets, les environnements d'exécution qui le nomment, et son test
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Onglets

La page d'un registre affiche les étapes de sa boîte de dialogue sous forme d'onglets, plus les environnements d'exécution qui le nomment :

| Onglet | Ce qu'il contient |
|---|---|
| Détails | Le **Nom**, celui que donne le `registry` d'un environnement d'exécution, la **Description**, l'**Adresse** et la **Vérification TLS**, puis **Activé** |
| Identifiants | L'**Identifiant** avec lequel il se connecte, un identifiant de Connexions > Identifiants de type **Registre de conteneurs**, ou aucun pour un registre public |
| Utilisé par | Les environnements d'exécution qui y sont poussés, avec leur nombre sur l'onglet, voir [Utilisé par](#used-by) |

Chaque onglet a sa propre adresse, comme `/settings/registries/<id>/used-by`, si bien qu'un lien ou un favori l'ouvre. La recherche de la
ligne de titre filtre tous les onglets à la fois. Un registre conservé dans un [dépôt git](../repositories/config-as-code.html) affiche ce
dépôt en haut de son onglet **Détails**.

**Activé** et **Vérification TLS** sont des champs comme les autres : ils marquent la page comme modifiée et sont écrits par **Enregistrer**.
Dans l'onglet **Identifiants**, **Ajouter un identifiant** crée un nouvel identifiant de type **Registre de conteneurs** et le choisit. Un mot
de passe ou un jeton n'est plus jamais affiché une fois enregistré : modifiez-le sur l'identifiant.

---

## Utilisé par

L'onglet **Utilisé par** liste les environnements d'exécution du Designer dont le `registry` nomme ce registre.

Une ligne ouvre cet environnement d'exécution dans le Designer. Quand il n'y en a aucun, l'onglet indique
**Aucun environnement d'exécution n'est poussé vers ce registre**. Tant qu'il en liste un, le registre ne peut pas être supprimé.

---

## Tester la connexion et Supprimer

Les boutons en haut à droite agissent sur le registre tel qu'il est enregistré.

**Tester la connexion** envoie une requête à l'API v2 du registre, `https://<host>/v2/`, avec l'utilisateur et le mot de passe ou jeton de son
identifiant. À un registre qui demande un jeton, on en demande d'abord un avec cet accès. Sans identifiant, il suffit d'un registre qui répond
sur son API. Le message indique **Connexion &lt;name&gt; OK**, ou la raison de l'échec : `the registry refused the login`, ou
`the registry needs a login: choose its credential`. Avec la **Vérification TLS** désactivée, le certificat n'est pas vérifié.

**Supprimer** demande d'abord, puis supprime le registre et revient à la liste. C'est refusé tant qu'un environnement d'exécution le nomme, et
le refus les nomme chacun. Son identifiant reste dans **Connexions > Identifiants**. À côté, **Enregistrer** enregistre les onglets Détails et Identifiants.
