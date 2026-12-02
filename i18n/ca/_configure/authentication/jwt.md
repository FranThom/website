---
layout: default
title: Autenticació JWT
parent: Autenticació
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Autenticació JWT
{: .no_toc }

Fes que l'API accepti els tokens dels teus usuaris d'un proveïdor OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quan fer-la servir

Des de la 7.10.0, una integració que inicia la sessió dels seus usuaris a través d'un proveïdor OpenID Connect pot cridar l'API com cadascun d'ells.

Un [servidor MCP](../mcp/setup.html), un portal o un pipeline sovint ja té el token d'accés del seu usuari: un JWT signat pel
proveïdor. Amb un proveïdor **Autenticació JWT**, la integració envia aquest token tal qual, en una capçalera
`Authorization: Bearer <token>`, i cada llançament, planificació o lectura de tasques és de l'usuari mateix: auditat amb el seu
nom i limitat pels seus rols. No hi ha cap compte de servei compartit, ni cap [token d'API](../profile/api-token.html) per
crear per a cada usuari.

Un proveïdor d'Autenticació JWT no inicia la sessió de ningú a la pàgina d'inici de sessió: no té botó, ni redirecció, ni secret de client.
Per iniciar sessió al navegador amb el mateix proveïdor, afegeix també un proveïdor [OIDC](oidc.html).

---

## Com es comprova un token

Cada petició a l'API prova primer el token propi d'AnsibleForms, i després els proveïdors d'Autenticació JWT:

1. Un token d'AnsibleForms (d'una sessió o un [token d'API](../profile/api-token.html)) es comprova com abans. Un que
   ha caducat o s'ha revocat es rebutja, i no es prova mai amb un proveïdor.
2. Només es prova un token signat amb un algorisme asimètric: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 o
   ES512. Un token signat amb un secret compartit (HS256) o sense signatura (`none`) es rebutja.
3. El claim `iss` del token tria els proveïdors activats dels quals és la **URL de l'emissor**; una `/` final no hi fa res.
4. Les claus de signatura provenen del document de descobriment del proveïdor, `<issuer>/.well-known/openid-configuration`, a través del seu
   `jwks_uri`. Les claus es desen a la memòria cau, i es tornen a llegir quan un token nomena una clau que la memòria cau no té (una rotació de claus).
5. Es verifiquen la signatura, l'emissor, l'audiència (`aud` ha de contenir l'**Audiència** del proveïdor) i la caducitat,
   amb 30 segons de tolerància per als rellotges que difereixen.

Un token que cap proveïdor no accepta rep la resposta `401 Unauthorized`, com una petició sense token. El servidor registra el
motiu al nivell de depuració, amb el nom del proveïdor i mai el token.

---

## Afegir el proveïdor

Afegeix el proveïdor a **Accés > SSO**, amb **Autenticació JWT** al pas **Tipus** de l'assistent:

| Pas | Camp | Significat |
|---|---|---|
| Detalls | Nom, Descripció | Un nom únic per al proveïdor i una descripció opcional |
| Tipus | Proveïdor | **Autenticació JWT**; es fixa quan es crea i no canvia |
| Credencials | URL de l'emissor | Obligatori. El claim `iss` dels tokens, p. ex. `https://keycloak.example.com/realms/example` |
| Credencials | Audiència | Obligatori. Un valor que ha de contenir el claim `aud` dels tokens; si n'hi ha diversos, se separen amb comes |
| Credencials | Claim de l'usuari | El claim que nomena l'usuari, p. ex. `email` o `preferred_username`. Buit: `email` |
| Credencials | Claim dels grups | El claim que llista els grups de l'usuari, p. ex. `groups` o `realm_access.roles`. Buit: cap grup |
| Grups | Filtre de grups | Expressió regular; només es conserven els grups que coincideixen. Buit conserva tots els grups |

Un nom de claim amb punts llegeix dins d'un claim objecte: `realm_access.roles` és la llista `roles` del claim `realm_access`.
La URL de l'emissor ha de fer servir HTTPS; l'HTTP simple només s'accepta per a `localhost`. No pot contenir usuari, contrasenya, consulta ni
fragment, i el `jwks_uri` del seu document de descobriment segueix la mateixa regla.

Es poden activar diversos proveïdors d'Autenticació JWT alhora, un per emissor, o diversos per a un emissor amb audiències
diferents: un token l'accepta el primer per al qual és vàlid. L'interruptor **Activat** d'un proveïdor activa o desactiva
els seus tokens. Desar un proveïdor l'aplica immediatament en aquest servidor; els altres servidors d'un clúster el llegeixen en un minut.

---

## L'usuari

L'usuari d'un token es resol com un inici de sessió [OIDC](oidc.html), així que s'apliquen els mateixos rols i bloquejos:

- El tipus de l'usuari és `oidc`, i el nom d'usuari és el valor del **Claim de l'usuari**: un token sense aquest claim es rebutja.
- Cada valor del **Claim dels grups** que passa el **Filtre de grups** es converteix en un grup `oidc/<value>`.
- Els [rols](../config/roles.html) de config.yaml comparen aquests grups i `oidc/<username>`, com en un inici de sessió OIDC.
- Un usuari els rols del qual posen `allowLogin` a `false`, o que un admin ha bloquejat a **Accés > Usuaris**, es rebutja.
- L'usuari apareix a **Accés > Usuaris** després de la seva primera petició, amb els grups i els rols del seu token.

Els rols de l'usuari d'un token es tornen a resoldre com a màxim cada 30 segons, així que un canvi de rol o un bloqueig arriba a la
integració dins d'aquest temps. Cada entrada d'auditoria d'una petició així nomena l'usuari, amb `via: jwt` i el nom del proveïdor
al seu detall. Com un token d'API, un token d'un proveïdor se salta l'[avís legal](../disclaimer.html), i no pot
crear un token d'API d'AnsibleForms.

---

## Exemple amb Keycloak

Aquest exemple accepta els tokens del realm `example` a `https://keycloak.example.com`, emesos per al client
`ansibleforms-api`:

1. A Keycloak, afegeix un mapper **Audience** al client scope del client de la integració, amb **Included Client
   Audience** `ansibleforms-api` i **Add to access token** activat.
2. Afegeix un mapper **Group Membership** amb **Token Claim Name** `groups`, **Full group path** desactivat i **Add to access
   token** activat.
3. A AnsibleForms, afegeix un proveïdor d'Autenticació JWT amb l'emissor `https://keycloak.example.com/realms/example`,
   l'audiència `ansibleforms-api`, el claim de l'usuari `preferred_username` i el claim dels grups `groups`.

Llavors la integració crida l'API amb el token d'accés de l'usuari:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Un rol concedeix el grup de Keycloak `af-operators` com a `oidc/af-operators`. Amb el claim de l'usuari `preferred_username`,
un usuari té el mateix nom d'usuari a través de l'API que a través de l'inici de sessió OIDC, i el mateix registre a **Accés > Usuaris**.
