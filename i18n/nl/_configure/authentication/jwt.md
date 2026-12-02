---
layout: default
title: JWT-authenticatie
parent: Authenticatie
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# JWT-authenticatie
{: .no_toc }

Laat de API tokens van je gebruikers van een OIDC-provider accepteren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wanneer te gebruiken

Vanaf 7.10.0 kan een integratie die haar gebruikers aanmeldt via een OpenID Connect-provider de API aanroepen als elk van hen.

Een [MCP-server](../mcp/setup.html), een portaal of een pipeline heeft het toegangstoken van zijn gebruiker vaak al: een JWT
ondertekend door de provider. Met een provider van het type **JWT-authenticatie** stuurt de integratie dat token ongewijzigd mee, in een
header `Authorization: Bearer <token>`, en elke start, planning of gelezen job is van de gebruiker zelf: geaudit onder zijn
naam en beperkt door zijn rollen. Er is geen gedeeld serviceaccount, en geen [API-token](../profile/api-token.html) om
voor elke gebruiker aan te maken.

Een JWT-authenticatieprovider meldt niemand aan op de aanmeldpagina: hij heeft geen knop, geen omleiding en geen client secret.
Voeg voor aanmelden in de browser via dezelfde provider ook een [OIDC](oidc.html)-provider toe.

---

## Hoe een token wordt gecontroleerd

Elk API-verzoek probeert eerst het eigen token van AnsibleForms, en daarna de JWT-authenticatieproviders:

1. Een token van AnsibleForms (van een sessie of een [API-token](../profile/api-token.html)) wordt gecontroleerd zoals voorheen. Een
   verlopen of ingetrokken token wordt geweigerd, en wordt nooit bij een provider geprobeerd.
2. Alleen een token ondertekend met een asymmetrisch algoritme wordt geprobeerd: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 of
   ES512. Een token ondertekend met een gedeeld geheim (HS256) of zonder handtekening (`none`) wordt geweigerd.
3. De claim `iss` van het token kiest de ingeschakelde providers waarvan het de **Uitgever-URL** is; een afsluitende `/` maakt geen verschil.
4. De ondertekeningssleutels komen uit het discovery-document van de provider, `<issuer>/.well-known/openid-configuration`, via zijn
   `jwks_uri`. De sleutels worden gecachet, en opnieuw gelezen wanneer een token een sleutel noemt die niet in de cache staat (een sleutelrotatie).
5. De handtekening, de uitgever, de doelgroep (`aud` moet de **Doelgroep** van de provider bevatten) en de vervaldatum worden gecontroleerd,
   met 30 seconden speling voor klokken die verschillen.

Een token dat geen enkele provider accepteert, krijgt `401 Unauthorized` als antwoord, net als een verzoek zonder token. De server logt de
reden op debugniveau, met de naam van de provider en nooit het token.

---

## De provider toevoegen

Voeg de provider toe onder **Toegang > SSO**, met **JWT-authenticatie** in de stap **Type** van de wizard:

| Stap | Veld | Betekenis |
|---|---|---|
| Details | Naam, Beschrijving | Een unieke naam voor de provider, en een optionele beschrijving |
| Type | Provider | **JWT-authenticatie**; ingesteld bij het aanmaken, blijft zo |
| Referenties | Uitgever-URL | Verplicht. De claim `iss` van de tokens, bijv. `https://keycloak.example.com/realms/example` |
| Referenties | Doelgroep | Verplicht. Een waarde die de claim `aud` van de tokens moet bevatten; meerdere worden gescheiden door komma's |
| Referenties | Gebruikersnaam-claim | De claim die de gebruiker noemt, bijv. `email` of `preferred_username`. Leeg: `email` |
| Referenties | Groepen-claim | De claim met de groepen van de gebruiker, bijv. `groups` of `realm_access.roles`. Leeg: geen groepen |
| Groepen | Groepfilter | Reguliere expressie; alleen de groepen die overeenkomen blijven over. Leeg houdt elke groep |

Een claimnaam met punten leest in een objectclaim: `realm_access.roles` is de lijst `roles` van de claim `realm_access`.
De uitgever-URL moet HTTPS gebruiken; gewone HTTP wordt alleen voor `localhost` geaccepteerd. Hij mag geen gebruiker, wachtwoord, query of
fragment bevatten, en voor de `jwks_uri` van zijn discovery-document geldt dezelfde regel.

Er kunnen meerdere JWT-authenticatieproviders tegelijk ingeschakeld zijn, één per uitgever, of meerdere voor één uitgever met verschillende
doelgroepen: een token wordt geaccepteerd door de eerste waarvoor het geldig is. De schakelaar **Ingeschakeld** van een provider zet zijn tokens
aan of uit. Het opslaan van een provider past hem meteen toe op die server; andere servers van een cluster lezen hem binnen een minuut.

---

## De gebruiker

De gebruiker van een token wordt bepaald zoals bij een [OIDC](oidc.html)-aanmelding, dus dezelfde rollen en blokkeringen gelden:

- Het type van de gebruiker is `oidc`, en de gebruikersnaam is de waarde van de **Gebruikersnaam-claim**: een token zonder die claim wordt geweigerd.
- Elke waarde van de **Groepen-claim** die door het **Groepfilter** komt, wordt een groep `oidc/<value>`.
- De [rollen](../config/roles.html) in config.yaml matchen met die groepen en met `oidc/<username>`, zoals bij een OIDC-aanmelding.
- Een gebruiker wiens rollen `allowLogin` op `false` zetten, of die een admin heeft geblokkeerd in **Toegang > Gebruikers**, wordt geweigerd.
- De gebruiker verschijnt in **Toegang > Gebruikers** na zijn eerste verzoek, met de groepen en rollen van zijn token.

De rollen van de gebruiker van een token worden hooguit elke 30 seconden opnieuw bepaald, dus een rolwijziging of een blokkering bereikt de
integratie binnen die tijd. Elke auditregel van zo'n verzoek noemt de gebruiker, met `via: jwt` en de naam van de provider
in de details. Net als een API-token slaat een token van een provider de [disclaimer](../disclaimer.html) over, en het kan
geen API-token van AnsibleForms aanmaken.

---

## Voorbeeld voor Keycloak

Dit voorbeeld accepteert de tokens van de realm `example` op `https://keycloak.example.com`, uitgegeven voor de client
`ansibleforms-api`:

1. Voeg in Keycloak een mapper **Audience** toe aan de client scope van de client van de integratie, met **Included Client
   Audience** `ansibleforms-api` en **Add to access token** aan.
2. Voeg een mapper **Group Membership** toe met **Token Claim Name** `groups`, **Full group path** uit en **Add to access
   token** aan.
3. Voeg in AnsibleForms een JWT-authenticatieprovider toe met de uitgever `https://keycloak.example.com/realms/example`, de
   doelgroep `ansibleforms-api`, de gebruikersnaam-claim `preferred_username` en de groepen-claim `groups`.

De integratie roept de API dan aan met het toegangstoken van de gebruiker:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Een rol kent de Keycloak-groep `af-operators` toe als `oidc/af-operators`. Met de gebruikersnaam-claim `preferred_username`
heeft een gebruiker via de API dezelfde gebruikersnaam als via de OIDC-aanmelding, en hetzelfde record in **Toegang > Gebruikers**.
