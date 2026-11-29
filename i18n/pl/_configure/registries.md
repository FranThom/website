---
layout: default
title: Rejestry
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# Rejestry
{: .no_toc }

Rejestry kontenerów, do których wypychane są środowiska uruchomieniowe
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od 7.9.0 nazwij rejestry kontenerów, do których środowiska uruchomieniowe Projektanta są wypychane i z których są pobierane.

---

## W tej sekcji

| Strona | Czego dotyczy |
|---|---|
| [Strona rejestrów](registries/list.html) | Lista rejestrów, jej kolumny i okno, które dodaje nowy |
| [Strona rejestru](registries/registry-page.html) | Karty rejestru, środowiska uruchomieniowe, które go wskazują, Testuj połączenie i Usuń |

---

## Jak to działa

Od wersji 7.9.0 **rejestr** jest osobnym połączeniem, dodawanym w **Połączenia > Rejestry**, tuż pod **Repozytoria**.
Ma te pola:

| Pole | Co to jest |
|---|---|
| Nazwa | Nazwa, którą podaje `registry` środowiska uruchomieniowego, aby być do niego wypchniętym, np. `ghcr` |
| Opis | Do czego służy, opcjonalny |
| Adres | Host rejestru, z portem i ścieżką, jeśli je ma: `ghcr.io/myorg`, `registry.example.com:5000` |
| Kontrola TLS | Domyślnie włączona: certyfikat rejestru jest sprawdzany. Wyłączona dla rejestru z certyfikatem samopodpisanym |
| Poświadczenie | Opcjonalne: poświadczenie z [Połączenia > Poświadczenia](credentials.html) typu **Rejestr kontenerów**. Brak dla rejestru publicznego |
| Włączone | Domyślnie włączone. Po wyłączeniu nic nie jest do niego budowane ani z niego pobierane, zobacz [Wyłączanie rejestru](#turning-a-registry-off) |

Z rejestrem zawsze łączy się przez https. Adres wpisany z `https://` jest zapisywany bez tego przedrostka, a każdy inny schemat, łącznie z `http://`,
jest odrzucany. Gdy **Kontrola TLS** jest wyłączona, [builder](rte/builder.html) wypycha obraz i podpisuje go bez sprawdzania certyfikatu
rejestru, a **Testuj połączenie** również go nie sprawdza.

Poświadczenie **Rejestr kontenerów** to wyłącznie login: użytkownik i jego hasło lub token, bez adresu. Adres przechowuje rejestr,
więc jeden login może obsługiwać kilka rejestrów tej samej usługi. Rejestr nie ma własnego sekretu.

[Środowisko uruchomieniowe](rte/images.html#build-it-in-the-designer) wskazuje swój rejestr po nazwie, ze ścieżką obrazu w nim i jego tagiem:

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Budowanie wypycha obraz pod adres rejestru loginem jego poświadczenia i przekazuje builderowi jego kontrolę TLS. Zadanie formularza,
który wskazuje to środowisko uruchomieniowe (`executionEnvironment`), pobiera obraz z tego samego rejestru, tym samym loginem.

---

## Wyłączanie rejestru

Wyłączony rejestr zostaje bez zmian, ale nic go nie używa, dopóki nie zostanie ponownie włączony.

Wyłącz go przez **Wyłącz** w menu jego wiersza, od razu, albo przełącznikiem **Włączone** na końcu karty **Szczegóły**, zapisywanym przez
**Zapisz**. Gdy jest wyłączony, budowanie środowiska uruchomieniowego, które go wskazuje, zadanie, którego obraz jest z niego pobierany, i jego
**Testuj połączenie** są odrzucane, każde z komunikatem `The registry '<name>' is disabled`. Inny rejestr nigdy nie jest podstawiany w jego miejsce.

---

## Poświadczenia w użyciu

Poświadczenie, którym loguje się rejestr, jest w użyciu, tak jak to, którym łączy się baza danych.

Nie można go usunąć ani przemianować, dopóki wskazuje je rejestr, a karta **Używane przez** na jego stronie wymienia rejestry (zobacz
[Poświadczenia w użyciu](credentials.html#credentials-in-use)). Usunięcie rejestru pozostawia jego poświadczenie bez zmian.

Samego rejestru nie można usunąć, dopóki wskazuje go środowisko uruchomieniowe: odmowa wymienia każde z nich. Najpierw wskaż tam inny rejestr.

---

## Kto zarządza rejestrami

Rejestry podlegają tym samym opcjom roli co pozostałe połączenia.

Lista, strona rejestru i jego API wymagają opcji roli `showSettings` lub `showConnectionsSettings`. Poświadczenie **Rejestr kontenerów**
może zmieniać i wskazywać tylko admin, tak jak poświadczenie runnera (zobacz
[Kto może zmienić poświadczenie](credentials.html#who-may-change-a-credential)): tylko admin może sprawić, że rejestr loguje się takim
poświadczeniem, albo zmienić adres rejestru, który je wskazuje, bo jego login trafiłby wtedy pod ten adres. Inny użytkownik może ponownie
zapisać rejestr z poświadczeniem, które już wskazuje.

Rejestr zadeklarowany w [config seed](seed/) jest na swojej stronie tylko do odczytu: zmień go zamiast tego w pliku seed.

---

## Config seed

Seed deklaruje swoje rejestry w sekcji `registries:`, stosowanej po poświadczeniach, które wskazują.

Każdy element ma `name` i `url`, a opcjonalnie `description`, `credential` typu registry, `tls_verify` (włączone, o ile nie podano inaczej)
oraz `enabled` (`false` go wyłącza). Poświadczenie może pochodzić z sekcji `credentials` tego samego seeda albo być utworzone w aplikacji:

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

Zobacz pełny [przykład](seed/example.html) i [Obiekty zarządzane](seed/managed-objects.html), aby dowiedzieć się, jak seed zarządza tym, co deklaruje.

---

## W repozytorium git

Repozytorium z użyciem **Rejestry** (`use_for_registries`) przechowuje rejestry, tak jak inne połączenia, które może przechowywać.

Każdy wpis listy `controller_registries:`, w dowolnym pliku YAML tego repozytorium, jest elementem sekcji `registries:` seeda.
Wpis, którego poświadczenia jeszcze nie ma, czeka i jest odczytywany ponownie przy następnym pobraniu poświadczeń. Wpisu, który nadal
wskazuje środowisko uruchomieniowe, nie można usunąć. Zobacz [Konfiguracja w git](repositories/config-as-code.html#registries).

---

## REST API

Skrypty zarządzają rejestrami przez [REST API](api/), pod `/api/v2/registry`, z tymi samymi opcjami roli co strona.

| Wywołanie | Co robi |
|---|---|
| `GET /api/v2/registry` | Wyświetla rejestry, każdy z liczbą środowisk uruchomieniowych, które go wskazują (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Pobiera rejestr o tej nazwie |
| `GET /api/v2/registry/<id>` | Pobiera jeden rejestr, ze środowiskami uruchomieniowymi, które go wskazują (`used_by`) |
| `POST /api/v2/registry` | Dodaje rejestr: jego `name` i `url`, a opcjonalnie `description`, `credential`, `tls_verify` i `enabled` |
| `PUT /api/v2/registry/<id>` | Zmienia rejestr |
| `DELETE /api/v2/registry/<id>` | Usuwa rejestr, odrzucane, dopóki wskazuje go środowisko uruchomieniowe; jego poświadczenie zostaje |
| `POST /api/v2/registry/<id>/check` | Testuje go: loguje się do jego API v2 loginem jego poświadczenia |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Nieprawidłowy adres albo `credential`, które nie istnieje lub nie jest typu registry, jest odrzucane z kodem `400`.
