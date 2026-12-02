---
layout: default
title: Uwierzytelnianie JWT
parent: Uwierzytelnianie
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# Uwierzytelnianie JWT
{: .no_toc }

Niech API przyjmuje tokeny użytkowników od dostawcy OpenID Connect
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Kiedy tego używać

Od wersji 7.10.0 integracja, która loguje użytkowników przez dostawcę OpenID Connect, może wywoływać API jako każdy z nich.

[Serwer MCP](../mcp/setup.html), portal lub potok często ma już token dostępu swojego użytkownika: JWT podpisany przez
dostawcę. Z dostawcą **Uwierzytelnianie JWT** integracja wysyła ten token bez zmian, w nagłówku
`Authorization: Bearer <token>`, a każde uruchomienie, harmonogram czy odczyt zadania należy do samego użytkownika: jest audytowane pod jego
nazwą i ograniczone jego rolami. Nie ma wspólnego konta usługowego ani [tokenu API](../profile/api-token.html) do
utworzenia dla każdego użytkownika.

Dostawca Uwierzytelnianie JWT nikogo nie loguje na stronie logowania: nie ma przycisku, przekierowania ani client secret.
Aby logować się w przeglądarce przez tego samego dostawcę, dodaj także dostawcę [OIDC](oidc.html).

---

## Jak sprawdzany jest token

Każde żądanie API najpierw próbuje własnego tokenu AnsibleForms, a potem dostawców Uwierzytelnianie JWT:

1. Token AnsibleForms (sesji lub [token API](../profile/api-token.html)) jest sprawdzany jak dotąd. Token, który
   wygasł lub został unieważniony, jest odrzucany i nigdy nie trafia do dostawcy.
2. Próbowany jest tylko token podpisany algorytmem asymetrycznym: RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384 lub
   ES512. Token podpisany wspólnym sekretem (HS256) lub bez podpisu (`none`) jest odrzucany.
3. Claim `iss` tokenu wybiera włączonych dostawców, których **URL wystawcy** mu odpowiada; końcowy `/` nie ma znaczenia.
4. Klucze podpisu pochodzą z dokumentu wykrywania dostawcy, `<issuer>/.well-known/openid-configuration`, przez jego
   `jwks_uri`. Klucze są buforowane i odczytywane ponownie, gdy token wskazuje klucz, którego nie ma w buforze (rotacja kluczy).
5. Weryfikowane są podpis, wystawca, odbiorca (`aud` musi zawierać **Odbiorcę** dostawcy) i czas wygaśnięcia,
   z tolerancją 30 sekund dla rozbieżnych zegarów.

Na token, którego nie przyjmuje żaden dostawca, odpowiedzią jest `401 Unauthorized`, jak na żądanie bez tokenu. Serwer zapisuje
przyczynę w dzienniku na poziomie debug, z nazwą dostawcy, ale nigdy z tokenem.

---

## Dodaj dostawcę

Dodaj dostawcę w **Dostęp > SSO**, z **Uwierzytelnianie JWT** w kroku **Typ** kreatora:

| Krok | Pole | Znaczenie |
|---|---|---|
| Szczegóły | Nazwa, Opis | Unikalna nazwa dostawcy i opcjonalny opis |
| Typ | Dostawca | **Uwierzytelnianie JWT**; ustawiany przy tworzeniu, potem się nie zmienia |
| Poświadczenia | URL wystawcy | Wymagane. Claim `iss` tokenów, np. `https://keycloak.example.com/realms/example` |
| Poświadczenia | Odbiorca | Wymagane. Wartość, którą musi zawierać claim `aud` tokenów; kilka rozdziela się przecinkami |
| Poświadczenia | Claim użytkownika | Claim wskazujący użytkownika, np. `email` lub `preferred_username`. Puste: `email` |
| Poświadczenia | Claim grup | Claim z listą grup użytkownika, np. `groups` lub `realm_access.roles`. Puste: brak grup |
| Grupy | Filtr grup | Wyrażenie regularne; zachowywane są tylko pasujące grupy. Puste zachowuje wszystkie grupy |

Nazwa claimu z kropkami sięga do wnętrza claimu obiektowego: `realm_access.roles` to lista `roles` claimu `realm_access`.
URL wystawcy musi używać HTTPS; zwykły HTTP jest przyjmowany tylko dla `localhost`. Nie może zawierać użytkownika, hasła, zapytania
ani fragmentu, a `jwks_uri` jego dokumentu wykrywania podlega tej samej zasadzie.

Kilku dostawców Uwierzytelnianie JWT może być włączonych naraz, po jednym na wystawcę albo kilku dla jednego wystawcy z różnymi
odbiorcami: token przyjmuje pierwszy dostawca, dla którego jest ważny. Przełącznik **Włączony** dostawcy włącza lub wyłącza
jego tokeny. Zapisanie dostawcy stosuje go natychmiast na tym serwerze; pozostałe serwery klastra odczytują go w ciągu minuty.

---

## Użytkownik

Użytkownik tokenu jest ustalany tak jak przy logowaniu [OIDC](oidc.html), więc obowiązują te same role i blokady:

- Typ użytkownika to `oidc`, a nazwa użytkownika to wartość **Claimu użytkownika**: token bez niego jest odrzucany.
- Każda wartość **Claimu grup**, która przejdzie przez **Filtr grup**, staje się grupą `oidc/<value>`.
- [Role](../config/roles.html) w config.yaml dopasowują te grupy i `oidc/<username>`, tak jak przy logowaniu OIDC.
- Użytkownik, którego role ustawiają `allowLogin` na `false` lub którego admin zablokował w **Dostęp > Użytkownicy**, jest odrzucany.
- Użytkownik pojawia się w **Dostęp > Użytkownicy** po pierwszym żądaniu, z grupami i rolami ze swojego tokenu.

Role użytkownika tokenu są ustalane ponownie najwyżej co 30 sekund, więc zmiana roli lub blokada dociera do
integracji w tym czasie. Każdy wpis audytu takiego żądania podaje użytkownika, z `via: jwt` i nazwą dostawcy
w szczegółach. Podobnie jak token API, token dostawcy pomija [zastrzeżenie](../disclaimer.html) i nie może
utworzyć tokenu API AnsibleForms.

---

## Przykład Keycloak

Ten przykład przyjmuje tokeny realmu `example` na `https://keycloak.example.com`, wydane dla klienta
`ansibleforms-api`:

1. W Keycloak dodaj mapper **Audience** do client scope klienta integracji, z **Included Client
   Audience** `ansibleforms-api` i włączonym **Add to access token**.
2. Dodaj mapper **Group Membership** z **Token Claim Name** `groups`, wyłączonym **Full group path** i włączonym **Add to access
   token**.
3. W AnsibleForms dodaj dostawcę Uwierzytelnianie JWT z wystawcą `https://keycloak.example.com/realms/example`,
   odbiorcą `ansibleforms-api`, claimem użytkownika `preferred_username` i claimem grup `groups`.

Integracja wywołuje wtedy API z tokenem dostępu użytkownika:

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

Rola nadaje uprawnienia grupie Keycloak `af-operators` jako `oidc/af-operators`. Z claimem użytkownika `preferred_username`
użytkownik ma tę samą nazwę przez API co przy logowaniu OIDC i ten sam rekord w **Dostęp > Użytkownicy**.
