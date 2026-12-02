---
layout: default
title: Autenticazione JWT
parent: Autenticazione
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Autenticazione JWT
{: .no_toc }

L'API accetta i token dei tuoi utenti da un provider OpenID Connect
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quando usarla

Dalla 7.10.0, un'integrazione che fa accedere i suoi utenti tramite un provider OpenID Connect può chiamare l'API come
ciascuno di loro.

Un [server MCP](../mcp/setup.html), un portale o una pipeline ha spesso già il token di accesso del suo utente: un JWT
firmato dal provider. Con un provider **Autenticazione JWT**, l'integrazione invia quel token così com'è, in un header
`Authorization: Bearer <token>`, e ogni avvio, pianificazione o lettura di un job è dell'utente stesso: registrata
nell'audit a suo nome e limitata dai suoi ruoli. Non c'è nessun account di servizio condiviso, e nessun
[token API](../profile/api-token.html) da creare per ogni utente.

Un provider Autenticazione JWT non fa accedere nessuno dalla pagina di accesso: non ha pulsante, né reindirizzamento, né
client secret. Per l'accesso nel browser tramite lo stesso provider, aggiungi anche un provider [OIDC](oidc.html).

---

## Come viene verificato un token

Ogni richiesta API prova prima il token di AnsibleForms, e poi i provider Autenticazione JWT:

1. Un token di AnsibleForms (quello di una sessione o un [token API](../profile/api-token.html)) viene verificato come
   prima. Uno scaduto o revocato viene rifiutato, e non viene mai provato su un provider.
2. Si prova solo un token firmato con un algoritmo asimmetrico: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 o
   ES512. Un token firmato con un segreto condiviso (HS256) o senza firma (`none`) viene rifiutato.
3. La claim `iss` del token sceglie i provider abilitati di cui è l'**URL dell'emittente**; una `/` finale non fa
   differenza.
4. Le chiavi di firma vengono dal documento di discovery del provider, `<issuer>/.well-known/openid-configuration`,
   tramite il suo `jwks_uri`. Le chiavi sono in cache, e vengono rilette quando un token indica una chiave che la cache non
   contiene (una rotazione delle chiavi).
5. Si verificano la firma, l'emittente, l'audience (`aud` deve contenere l'**Audience** del provider) e la scadenza, con
   30 secondi di tolleranza per gli orologi che differiscono.

A un token che nessun provider accetta si risponde `401 Unauthorized`, come a una richiesta senza token. Il server
registra il motivo a livello debug, con il nome del provider e mai il token.

---

## Aggiungere il provider

Aggiungi il provider in **Accesso > SSO**, con **Autenticazione JWT** nel passaggio **Tipo** della procedura guidata:

| Passaggio | Campo | Significato |
|---|---|---|
| Dettagli | Nome, Descrizione | Un nome unico per il provider, e una descrizione facoltativa |
| Tipo | Provider | **Autenticazione JWT**; si imposta quando viene creato, e resta |
| Credenziali | URL dell'emittente | Obbligatorio. La claim `iss` dei token, es. `https://keycloak.example.com/realms/example` |
| Credenziali | Audience | Obbligatorio. Un valore che la claim `aud` dei token deve contenere; più valori si separano con virgole |
| Credenziali | Claim del nome utente | La claim che indica l'utente, es. `email` o `preferred_username`. Vuoto: `email` |
| Credenziali | Claim dei gruppi | La claim che elenca i gruppi dell'utente, es. `groups` o `realm_access.roles`. Vuoto: nessun gruppo |
| Gruppi | Filtro gruppi | Espressione regolare; si tengono solo i gruppi che corrispondono. Vuoto tiene tutti i gruppi |

Un nome di claim con punti legge dentro una claim oggetto: `realm_access.roles` è la lista `roles` della claim
`realm_access`. L'URL dell'emittente deve usare HTTPS; l'HTTP semplice è accettato solo per `localhost`. Non deve
contenere utente, password, query o fragment, e il `jwks_uri` del suo documento di discovery segue la stessa regola.

Si possono abilitare più provider Autenticazione JWT allo stesso tempo, uno per emittente, o più per uno stesso
emittente con audience diverse: un token viene accettato dal primo per cui è valido. L'interruttore **Abilitato** di un
provider attiva o disattiva i suoi token. Salvare un provider lo applica subito su quel server; gli altri server di un
cluster lo leggono entro un minuto.

---

## L'utente

L'utente di un token si ricava come per un accesso [OIDC](oidc.html), quindi valgono gli stessi ruoli e blocchi:

- Il tipo dell'utente è `oidc`, e il nome utente è il valore della **Claim del nome utente**: un token senza di essa
  viene rifiutato.
- Ogni valore della **Claim dei gruppi** che supera il **Filtro gruppi** diventa un gruppo `oidc/<value>`.
- I [ruoli](../config/roles.html) in config.yaml confrontano quei gruppi e `oidc/<username>`, come per un accesso OIDC.
- Un utente i cui ruoli impostano `allowLogin` a `false`, o che un admin ha bloccato in **Accesso > Utenti**, viene
  rifiutato.
- L'utente compare in **Accesso > Utenti** dopo la sua prima richiesta, con i gruppi e i ruoli del suo token.

I ruoli dell'utente di un token si ricavano di nuovo al massimo ogni 30 secondi, così un cambio di ruolo o un blocco
raggiunge l'integrazione entro quel tempo. Ogni voce di audit di una tale richiesta indica l'utente, con `via: jwt` e il
nome del provider nel dettaglio. Come un token API, un token di un provider salta il [disclaimer](../disclaimer.html), e
non può creare un token API di AnsibleForms.

---

## Esempio con Keycloak

Questo esempio accetta i token del realm `example` su `https://keycloak.example.com`, emessi per il client
`ansibleforms-api`:

1. In Keycloak, aggiungi un mapper **Audience** allo scope client del client dell'integrazione, con **Included Client
   Audience** `ansibleforms-api` e **Add to access token** attivato.
2. Aggiungi un mapper **Group Membership** con **Token Claim Name** `groups`, **Full group path** disattivato e **Add to
   access token** attivato.
3. In AnsibleForms, aggiungi un provider Autenticazione JWT con l'emittente
   `https://keycloak.example.com/realms/example`, l'audience `ansibleforms-api`, la claim del nome utente
   `preferred_username` e la claim dei gruppi `groups`.

L'integrazione chiama poi l'API con il token di accesso dell'utente:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Un ruolo concede il gruppo Keycloak `af-operators` come `oidc/af-operators`. Con la claim del nome utente
`preferred_username`, un utente ha lo stesso nome utente tramite l'API e tramite l'accesso OIDC, e lo stesso record in
**Accesso > Utenti**.
