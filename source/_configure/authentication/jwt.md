---
layout: default
title: JWT Authentication
parent: Authentication
nav_order: 5
---

# JWT Authentication
{: .no_toc }

Let the API accept your users' tokens from an OpenID Connect provider
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## When to use it

From 7.10.0, an integration that signs its users in through an OpenID Connect provider can call the API as each of them.

An [MCP server](../mcp/setup.html), a portal or a pipeline often holds its user's access token already: a JWT signed by
the provider. With a **JWT Authentication** provider, the integration sends that token as is, in an
`Authorization: Bearer <token>` header, and every launch, schedule or job read is the user's own: audited under their
name and limited by their roles. There is no shared service account, and no [API token](../profile/api-token.html) to
create for each user.

A JWT Authentication provider signs no one in on the login page: it has no button, no redirect and no client secret.
For browser sign-in through the same provider, add an [OIDC](oidc.html) provider as well.

---

## How a token is checked

Each API request tries AnsibleForms' own token first, and then the JWT Authentication providers:

1. A token of AnsibleForms (a session's or an [API token](../profile/api-token.html)) is checked as before. One that
   expired or was revoked is refused, and is never tried against a provider.
2. Only a token signed with an asymmetric algorithm is tried: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 or
   ES512. A token signed with a shared secret (HS256) or without a signature (`none`) is refused.
3. The token's `iss` claim picks the enabled providers whose **Issuer URL** it is; a final `/` makes no difference.
4. The signing keys come from the provider's discovery document, `<issuer>/.well-known/openid-configuration`, through its
   `jwks_uri`. The keys are cached, and read again when a token names a key the cache does not hold (a key rotation).
5. The signature, the issuer, the audience (`aud` must hold the provider's **Audience**) and the expiry are verified,
   with 30 seconds of tolerance for clocks that differ.

A token that no provider accepts is answered `401 Unauthorized`, as a request without a token. The server logs the
reason at debug level, with the provider's name and never the token.

---

## Add the provider

Add the provider under **Access > SSO**, with **JWT Authentication** on the **Type** step of the wizard:

| Step | Field | Meaning |
|---|---|---|
| Details | Name, Description | A unique name for the provider, and an optional description |
| Type | Provider | **JWT Authentication**; set when it is made, it stays |
| Credentials | Issuer URL | Required. The tokens' `iss` claim, e.g. `https://keycloak.example.com/realms/example` |
| Credentials | Audience | Required. A value the tokens' `aud` claim must hold; several are separated by commas |
| Credentials | Username claim | The claim that names the user, e.g. `email` or `preferred_username`. Empty: `email` |
| Credentials | Groups claim | The claim that lists the user's groups, e.g. `groups` or `realm_access.roles`. Empty: no groups |
| Groups | Group filter | Regular expression; only the groups that match are kept. Empty keeps every group |

A claim name with dots reads into an object claim: `realm_access.roles` is the `roles` list of the `realm_access` claim.
The issuer URL must use HTTPS; plain HTTP is accepted for `localhost` only. It must hold no user, password, query or
fragment, and the `jwks_uri` of its discovery document follows the same rule.

Several JWT Authentication providers can be enabled at once, one per issuer, or several for one issuer with different
audiences: a token is accepted by the first one it is valid for. The **Enabled** switch of a provider turns its tokens
on or off. Saving a provider applies it on that server at once; other servers of a cluster read it within a minute.

---

## The user

A token's user is resolved as an [OIDC](oidc.html) sign-in, so the same roles and blocks apply:

- The user's type is `oidc`, and the username is the value of the **Username claim**: a token without it is refused.
- Each value of the **Groups claim** that passes the **Group filter** becomes a group `oidc/<value>`.
- The [roles](../config/roles.html) in config.yaml match those groups and `oidc/<username>`, as for an OIDC sign-in.
- A user whose roles set `allowLogin` to `false`, or whom an admin blocked in **Access > Users**, is refused.
- The user appears in **Access > Users** after their first request, with the groups and roles of their token.

The roles of a token's user are resolved again every 30 seconds at most, so a role change or a block reaches the
integration within that time. Each audit entry of such a request names the user, with `via: jwt` and the provider's
name in its detail. Like an API token, a token of a provider skips the [disclaimer](../disclaimer.html), and it cannot
create an AnsibleForms API token.

---

## Keycloak example

This example accepts the tokens of the realm `example` on `https://keycloak.example.com`, issued for the client
`ansibleforms-api`:

1. In Keycloak, add an **Audience** mapper to the client scope of the integration's client, with **Included Client
   Audience** `ansibleforms-api` and **Add to access token** on.
2. Add a **Group Membership** mapper with **Token Claim Name** `groups`, **Full group path** off and **Add to access
   token** on.
3. In AnsibleForms, add a JWT Authentication provider with the issuer `https://keycloak.example.com/realms/example`, the
   audience `ansibleforms-api`, the username claim `preferred_username` and the groups claim `groups`.

The integration then calls the API with the user's access token:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

A role grants the Keycloak group `af-operators` as `oidc/af-operators`. With the username claim `preferred_username`,
a user has the same username through the API as through the OIDC sign-in, and the same record in **Access > Users**.
