---
layout: default
title: Authentification JWT
parent: Authentification
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Authentification JWT
{: .no_toc }

Faites accepter à l'API les tokens OpenID Connect de vos utilisateurs
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quand l'utiliser

Depuis la 7.10.0, une intégration qui connecte ses utilisateurs via un fournisseur OpenID Connect peut appeler l'API au
nom de chacun d'eux.

Un [serveur MCP](../mcp/setup.html), un portail ou un pipeline détient souvent déjà le token d'accès de son utilisateur :
un JWT signé par le fournisseur. Avec un fournisseur **Authentification JWT**, l'intégration envoie ce token tel quel,
dans un en-tête `Authorization: Bearer <token>`, et chaque lancement, planification ou lecture de job appartient à
l'utilisateur lui-même : audité sous son nom et limité par ses rôles. Il n'y a ni compte de service partagé, ni
[jeton d'API](../profile/api-token.html) à créer pour chaque utilisateur.

Un fournisseur Authentification JWT ne connecte personne sur la page de connexion : il n'a ni bouton, ni redirection, ni
secret client. Pour la connexion dans le navigateur via le même fournisseur, ajoutez aussi un fournisseur [OIDC](oidc.html).

---

## Comment un token est vérifié

Chaque requête d'API essaie d'abord le token propre à AnsibleForms, puis les fournisseurs Authentification JWT :

1. Un token d'AnsibleForms (celui d'une session ou un [jeton d'API](../profile/api-token.html)) est vérifié comme avant.
   Un token expiré ou révoqué est refusé, et n'est jamais essayé auprès d'un fournisseur.
2. Seul un token signé avec un algorithme asymétrique est essayé : RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384
   ou ES512. Un token signé avec un secret partagé (HS256) ou sans signature (`none`) est refusé.
3. Le claim `iss` du token choisit les fournisseurs activés dont il est l'**URL de l'émetteur** ; un `/` final ne change
   rien.
4. Les clés de signature viennent du document de découverte du fournisseur, `<issuer>/.well-known/openid-configuration`,
   via son `jwks_uri`. Les clés sont mises en cache, et relues quand un token nomme une clé absente du cache (une
   rotation de clés).
5. La signature, l'émetteur, l'audience (`aud` doit contenir l'**Audience** du fournisseur) et l'expiration sont
   vérifiés, avec 30 secondes de tolérance pour les horloges décalées.

Un token qu'aucun fournisseur n'accepte reçoit `401 Unauthorized`, comme une requête sans token. Le serveur journalise la
raison au niveau debug, avec le nom du fournisseur et jamais le token.

---

## Ajouter le fournisseur

Ajoutez le fournisseur dans **Accès > SSO**, avec **Authentification JWT** à l'étape **Type** de l'assistant :

| Étape | Champ | Signification |
|---|---|---|
| Détails | Nom, Description | Un nom unique pour le fournisseur, et une description facultative |
| Type | Fournisseur | **Authentification JWT** ; défini à la création, il ne change plus |
| Identifiants | URL de l'émetteur | Obligatoire. Le claim `iss` des tokens, par ex. `https://keycloak.example.com/realms/example` |
| Identifiants | Audience | Obligatoire. Une valeur que le claim `aud` des tokens doit contenir ; plusieurs sont séparées par des virgules |
| Identifiants | Claim du nom d'utilisateur | Le claim qui nomme l'utilisateur, par ex. `email` ou `preferred_username`. Vide : `email` |
| Identifiants | Claim des groupes | Le claim qui liste les groupes de l'utilisateur, par ex. `groups` ou `realm_access.roles`. Vide : aucun groupe |
| Groupes | Filtre de groupe | Expression régulière ; seuls les groupes qui correspondent sont conservés. Vide, tous les groupes sont conservés |

Un nom de claim avec des points lit dans un claim objet : `realm_access.roles` est la liste `roles` du claim
`realm_access`. L'URL de l'émetteur doit utiliser HTTPS ; le HTTP simple n'est accepté que pour `localhost`. Elle ne doit
contenir ni utilisateur, ni mot de passe, ni query, ni fragment, et le `jwks_uri` de son document de découverte suit la
même règle.

Plusieurs fournisseurs Authentification JWT peuvent être activés à la fois, un par émetteur, ou plusieurs pour un même
émetteur avec des audiences différentes : un token est accepté par le premier pour lequel il est valide. L'interrupteur
**Activé** d'un fournisseur active ou désactive ses tokens. L'enregistrement d'un fournisseur l'applique immédiatement sur
ce serveur ; les autres serveurs d'un cluster le lisent en moins d'une minute.

---

## L'utilisateur

L'utilisateur d'un token est résolu comme pour une connexion [OIDC](oidc.html), donc les mêmes rôles et blocages
s'appliquent :

- Le type de l'utilisateur est `oidc`, et le nom d'utilisateur est la valeur du **Claim du nom d'utilisateur** : un token
  sans ce claim est refusé.
- Chaque valeur du **Claim des groupes** qui passe le **Filtre de groupe** devient un groupe `oidc/<value>`.
- Les [rôles](../config/roles.html) de config.yaml font correspondre ces groupes et `oidc/<username>`, comme pour une
  connexion OIDC.
- Un utilisateur dont les rôles mettent `allowLogin` à `false`, ou qu'un admin a bloqué dans **Accès > Utilisateurs**,
  est refusé.
- L'utilisateur apparaît dans **Accès > Utilisateurs** après sa première requête, avec les groupes et les rôles de son token.

Les rôles de l'utilisateur d'un token sont résolus à nouveau toutes les 30 secondes au plus, si bien qu'un changement de
rôle ou un blocage atteint l'intégration dans ce délai. Chaque entrée d'audit d'une telle requête nomme l'utilisateur,
avec `via: jwt` et le nom du fournisseur dans son détail. Comme un jeton d'API, un token d'un fournisseur passe
l'[avertissement](../disclaimer.html), et il ne peut pas créer de jeton d'API AnsibleForms.

---

## Exemple Keycloak

Cet exemple accepte les tokens du realm `example` sur `https://keycloak.example.com`, émis pour le client
`ansibleforms-api` :

1. Dans Keycloak, ajoutez un mapper **Audience** au client scope du client de l'intégration, avec **Included Client
   Audience** `ansibleforms-api` et **Add to access token** activé.
2. Ajoutez un mapper **Group Membership** avec **Token Claim Name** `groups`, **Full group path** désactivé et **Add to
   access token** activé.
3. Dans AnsibleForms, ajoutez un fournisseur Authentification JWT avec l'émetteur
   `https://keycloak.example.com/realms/example`, l'audience `ansibleforms-api`, le claim du nom d'utilisateur
   `preferred_username` et le claim des groupes `groups`.

L'intégration appelle alors l'API avec le token d'accès de l'utilisateur :

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Un rôle accorde le groupe Keycloak `af-operators` sous la forme `oidc/af-operators`. Avec le claim du nom d'utilisateur
`preferred_username`, un utilisateur a le même nom d'utilisateur via l'API que via la connexion OIDC, et le même
enregistrement dans **Accès > Utilisateurs**.
