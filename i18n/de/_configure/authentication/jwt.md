---
layout: default
title: JWT-Authentifizierung
parent: Authentifizierung
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# JWT-Authentifizierung
{: .no_toc }

Die API nimmt die Token Ihrer Benutzer aus OpenID Connect an
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wann sie sich eignet

Ab 7.10.0 kann eine Integration, die ihre Benutzer über einen OpenID Connect-Anbieter anmeldet, die API im Namen jedes
einzelnen aufrufen.

Ein [MCP-Server](../mcp/setup.html), ein Portal oder eine Pipeline hat das Zugriffstoken seines Benutzers oft schon: ein
vom Anbieter signiertes JWT. Mit einem Anbieter vom Typ **JWT-Authentifizierung** sendet die Integration dieses Token
unverändert in einem Header `Authorization: Bearer <token>`, und jeder Start, jeder Zeitplan und jedes Lesen eines Jobs
gehört dem Benutzer selbst: unter seinem Namen protokolliert und durch seine Rollen begrenzt. Es gibt kein gemeinsames
Dienstkonto und kein [API-Token](../profile/api-token.html), das für jeden Benutzer erstellt werden muss.

Ein Anbieter vom Typ JWT-Authentifizierung meldet niemanden auf der Anmeldeseite an: Er hat keine Schaltfläche, keine
Umleitung und kein Client-Secret. Für die Anmeldung im Browser über denselben Anbieter fügen Sie zusätzlich einen
[OIDC](oidc.html)-Anbieter hinzu.

---

## Wie ein Token geprüft wird

Jede API-Anfrage versucht zuerst das eigene Token von AnsibleForms und dann die Anbieter vom Typ JWT-Authentifizierung:

1. Ein Token von AnsibleForms (das einer Sitzung oder ein [API-Token](../profile/api-token.html)) wird wie bisher geprüft.
   Eines, das abgelaufen ist oder widerrufen wurde, wird abgewiesen und nie bei einem Anbieter versucht.
2. Nur ein Token, das mit einem asymmetrischen Algorithmus signiert ist, wird versucht: RS256, RS384, RS512, PS256, PS384,
   PS512, ES256, ES384 oder ES512. Ein Token, das mit einem gemeinsamen Geheimnis (HS256) oder ohne Signatur (`none`)
   signiert ist, wird abgewiesen.
3. Der Claim `iss` des Tokens wählt die aktivierten Anbieter, deren **Aussteller-URL** er ist; ein abschließendes `/`
   macht keinen Unterschied.
4. Die Signaturschlüssel stammen aus dem Discovery-Dokument des Anbieters, `<issuer>/.well-known/openid-configuration`,
   über dessen `jwks_uri`. Die Schlüssel werden zwischengespeichert und erneut gelesen, wenn ein Token einen Schlüssel
   nennt, den der Cache nicht enthält (ein Schlüsselwechsel).
5. Signatur, Aussteller, Zielgruppe (`aud` muss die **Zielgruppe** des Anbieters enthalten) und Ablauf werden geprüft,
   mit 30 Sekunden Toleranz für abweichende Uhren.

Ein Token, das kein Anbieter akzeptiert, wird mit `401 Unauthorized` beantwortet, wie eine Anfrage ohne Token. Der Server
protokolliert den Grund auf Debug-Ebene, mit dem Namen des Anbieters und nie mit dem Token.

---

## Den Anbieter hinzufügen

Fügen Sie den Anbieter unter **Zugriff > SSO** hinzu, mit **JWT-Authentifizierung** im Schritt **Typ** des Assistenten:

| Schritt | Feld | Bedeutung |
|---|---|---|
| Details | Name, Beschreibung | Ein eindeutiger Name für den Anbieter und eine optionale Beschreibung |
| Typ | Anbieter | **JWT-Authentifizierung**; beim Anlegen festgelegt, bleibt er so |
| Anmeldedaten | Aussteller-URL | Erforderlich. Der Claim `iss` der Token, z. B. `https://keycloak.example.com/realms/example` |
| Anmeldedaten | Zielgruppe | Erforderlich. Ein Wert, den der Claim `aud` der Token enthalten muss; mehrere werden durch Kommas getrennt |
| Anmeldedaten | Benutzername-Claim | Der Claim, der den Benutzer nennt, z. B. `email` oder `preferred_username`. Leer: `email` |
| Anmeldedaten | Gruppen-Claim | Der Claim mit den Gruppen des Benutzers, z. B. `groups` oder `realm_access.roles`. Leer: keine Gruppen |
| Gruppen | Gruppenfilter | Regulärer Ausdruck; nur die passenden Gruppen bleiben erhalten. Leer behält jede Gruppe |

Ein Claim-Name mit Punkten liest in einen Objekt-Claim hinein: `realm_access.roles` ist die Liste `roles` des Claims
`realm_access`. Die Aussteller-URL muss HTTPS verwenden; einfaches HTTP wird nur für `localhost` akzeptiert. Sie darf
keinen Benutzer, kein Passwort, keine Query und kein Fragment enthalten, und die `jwks_uri` ihres Discovery-Dokuments
folgt derselben Regel.

Mehrere Anbieter vom Typ JWT-Authentifizierung können gleichzeitig aktiviert sein, einer pro Aussteller oder mehrere für
einen Aussteller mit verschiedenen Zielgruppen: Ein Token wird vom ersten akzeptiert, für den es gültig ist. Der Schalter
**Aktiviert** eines Anbieters schaltet seine Token ein oder aus. Das Speichern eines Anbieters wendet ihn auf diesem
Server sofort an; andere Server eines Clusters lesen ihn innerhalb einer Minute.

---

## Der Benutzer

Der Benutzer eines Tokens wird wie bei einer [OIDC](oidc.html)-Anmeldung ermittelt, daher gelten dieselben Rollen und
Sperren:

- Der Typ des Benutzers ist `oidc`, und der Benutzername ist der Wert des **Benutzername-Claims**: Ein Token ohne ihn
  wird abgewiesen.
- Jeder Wert des **Gruppen-Claims**, der den **Gruppenfilter** passiert, wird zu einer Gruppe `oidc/<value>`.
- Die [Rollen](../config/roles.html) in config.yaml gleichen diese Gruppen und `oidc/<username>` ab, wie bei einer
  OIDC-Anmeldung.
- Ein Benutzer, dessen Rollen `allowLogin` auf `false` setzen oder den ein Admin unter **Zugriff > Benutzer** gesperrt
  hat, wird abgewiesen.
- Der Benutzer erscheint nach seiner ersten Anfrage unter **Zugriff > Benutzer**, mit den Gruppen und Rollen seines Tokens.

Die Rollen des Benutzers eines Tokens werden höchstens alle 30 Sekunden neu ermittelt, sodass eine Rollenänderung oder
eine Sperre die Integration innerhalb dieser Zeit erreicht. Jeder Audit-Eintrag einer solchen Anfrage nennt den Benutzer,
mit `via: jwt` und dem Namen des Anbieters im Detail. Wie ein API-Token überspringt ein Token eines Anbieters den
[Haftungsausschluss](../disclaimer.html), und es kann kein API-Token von AnsibleForms erstellen.

---

## Beispiel für Keycloak

Dieses Beispiel akzeptiert die Token des Realms `example` auf `https://keycloak.example.com`, ausgestellt für den Client
`ansibleforms-api`:

1. Fügen Sie in Keycloak dem Client-Scope des Clients der Integration einen Mapper **Audience** hinzu, mit **Included
   Client Audience** `ansibleforms-api` und **Add to access token** ein.
2. Fügen Sie einen Mapper **Group Membership** hinzu, mit **Token Claim Name** `groups`, **Full group path** aus und
   **Add to access token** ein.
3. Fügen Sie in AnsibleForms einen Anbieter vom Typ JWT-Authentifizierung hinzu, mit dem Aussteller
   `https://keycloak.example.com/realms/example`, der Zielgruppe `ansibleforms-api`, dem Benutzername-Claim
   `preferred_username` und dem Gruppen-Claim `groups`.

Die Integration ruft die API dann mit dem Zugriffstoken des Benutzers auf:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Eine Rolle berechtigt die Keycloak-Gruppe `af-operators` als `oidc/af-operators`. Mit dem Benutzername-Claim
`preferred_username` hat ein Benutzer über die API denselben Benutzernamen wie bei der OIDC-Anmeldung und denselben
Eintrag unter **Zugriff > Benutzer**.
