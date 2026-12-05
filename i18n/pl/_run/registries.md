---
layout: default
title: Rejestry
parent: Środowiska uruchomieniowe
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: f8bf225eaa93fda3e1690b13b81d269ab51fddc3
---

# Rejestry
{: .no_toc }

Gdzie obrazy środowisk uruchomieniowych są wypychane i skąd są pobierane
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: od 7.9.0 nazwij rejestry kontenerów, do których środowiska uruchomieniowe Projektanta są wypychane i z których są pobierane.

---

## Jak to działa

Od wersji 7.9.0 **rejestr** jest osobnym połączeniem, dodawanym w **Połączenia > Rejestry**, tuż pod **Repozytoria**. Ma te pola:

| Pole | Co to jest |
|---|---|
| Nazwa | Nazwa, którą podaje `registry` środowiska uruchomieniowego, aby być do niego wypchniętym, np. `ghcr` |
| Opis | Do czego służy, opcjonalny |
| Adres | Host rejestru, z portem i ścieżką, jeśli je ma: `ghcr.io/myorg`, `registry.example.com:5000` |
| Kontrola TLS | Domyślnie włączona: certyfikat rejestru jest sprawdzany. Wyłączona dla rejestru z certyfikatem samopodpisanym |
| Poświadczenie | Opcjonalne: poświadczenie z [Połączenia > Poświadczenia](credentials.html) typu **Rejestr kontenerów**. Brak dla rejestru publicznego |
| Włączone | Domyślnie włączone. Po wyłączeniu nic nie jest do niego budowane ani z niego pobierane, zobacz [Wyłączanie rejestru](#turning-a-registry-off) |

Z rejestrem zawsze łączy się przez https. Adres wpisany z `https://` jest zapisywany bez tego przedrostka, a każdy inny schemat, łącznie z `http://`, jest odrzucany. Gdy **Kontrola TLS** jest wyłączona, [builder](rte/builder.html) wypycha obraz i podpisuje go bez sprawdzania certyfikatu rejestru, a **Testuj połączenie** również go nie sprawdza.

Poświadczenie **Rejestr kontenerów** to wyłącznie login: użytkownik i jego hasło lub token, bez adresu. Adres przechowuje rejestr, więc jeden login może obsługiwać kilka rejestrów tej samej usługi. Rejestr nie ma własnego sekretu.

[Środowisko uruchomieniowe](rte/designer.html) wskazuje swój rejestr po nazwie, ze ścieżką obrazu w nim i jego tagiem:

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Budowanie wypycha obraz pod adres rejestru loginem jego poświadczenia i przekazuje builderowi jego kontrolę TLS. Zadanie formularza, który wskazuje to środowisko uruchomieniowe (`executionEnvironment`), pobiera obraz z tego samego rejestru, tym samym loginem.

---

## Lista

Strona w **Połączenia > Rejestry** wyświetla każdy rejestr z tymi kolumnami:

| Kolumna | Znaczenie |
|---|---|
| Włączone | Czy budowania i zadania mogą go używać, zobacz [Wyłączanie rejestru](#turning-a-registry-off) |
| Nazwa | Jak odwołuje się do niego środowisko uruchomieniowe, przez `registry: { name: <name> }` |
| Adres | Jego host, z portem i ścieżką, jeśli je ma |
| Opis | Do czego służy |

**Kolumny** dodaje **Używane przez**, domyślnie wyłączoną: ile środowisk uruchomieniowych go wskazuje (zobacz [Używane przez](#used-by)). Żadna kolumna nie pokazuje użytkownika ani hasła: login należy do jego poświadczenia, w **Połączenia > Poświadczenia**.

---

## Dodawanie rejestru

**Dodaj rejestr** otwiera okno w trzech krokach, tak jak okno runnera.

| Krok | Pola |
|---|---|
| Rejestr | **Nazwa** i **Opis**. Nazwa jest wymagana i unikalna |
| Połączenie | **Adres**, wymagany: `registry.example.com`, `ghcr.io/myorg`. **Kontrola TLS**, włączona: wyłącz ją dla certyfikatu samopodpisanego |
| Poświadczenia | **Poświadczenie**, opcjonalne: poświadczenie typu **Rejestr kontenerów**. Tylko takie są proponowane; brak dla rejestru publicznego |

W kroku **Poświadczenia** **Dodaj poświadczenie** otwiera okno nowego poświadczenia typu **Rejestr kontenerów** (zobacz [Strona poświadczeń](credentials/list.html)) i wybiera je po zapisaniu, więc rejestr i jego login można dodać za jednym razem. To poświadczenie prosi o użytkownika i jego **Hasło lub token**, bez adresu.

---

## Menu wiersza

Wiersz otwiera własną stronę rejestru, a jego menu oferuje:

| Akcja | Co robi |
|---|---|
| Edytuj | Otwiera jego stronę |
| Testuj połączenie | Loguje się do API v2 rejestru loginem jego poświadczenia i mówi, czy się udało |
| Włącz lub Wyłącz | Włącza go lub wyłącza od razu, zależnie od stanu |
| Usuń | Usuwa rejestr po potwierdzeniu. Odrzucane, dopóki wskazuje go środowisko uruchomieniowe; jego poświadczenie zostaje |

---

## Strona rejestru

Strona rejestru pokazuje kroki jego okna jako karty, a do tego środowiska uruchomieniowe, które go wskazują:

| Karta | Co zawiera |
|---|---|
| Szczegóły | **Nazwę**, tę, którą podaje `registry` środowiska uruchomieniowego, **Opis**, **Adres** i **Kontrolę TLS**, a potem **Włączone** |
| Poświadczenia | **Poświadczenie**, którym się loguje, czyli poświadczenie z Połączenia > Poświadczenia typu **Rejestr kontenerów**, albo brak dla rejestru publicznego |
| Używane przez | Środowiska uruchomieniowe do niego wypychane, z liczbą na karcie, zobacz [Używane przez](#used-by) |

Każda karta ma własny adres, np. `/settings/registries/<id>/used-by`, więc link lub zakładka ją otwiera. Wyszukiwanie w wierszu tytułu zawęża wszystkie karty naraz. Rejestr przechowywany w [repozytorium git](repositories/config-as-code.html) pokazuje to repozytorium na górze karty **Szczegóły**.

**Włączone** i **Kontrola TLS** są polami jak pozostałe: oznaczają stronę jako zmienioną i są zapisywane przez **Zapisz**. Na karcie **Poświadczenia** **Dodaj poświadczenie** tworzy nowe poświadczenie typu **Rejestr kontenerów** i je wybiera. Hasło lub token po zapisaniu nigdy nie jest już pokazywane: zmień je na poświadczeniu.

---

## Używane przez

Karta **Używane przez** wymienia środowiska uruchomieniowe Projektanta, których `registry` wskazuje ten rejestr. Wiersz otwiera to środowisko uruchomieniowe w Projektancie. Gdy nie ma żadnego, karta mówi **Żadne środowisko uruchomieniowe nie jest wypychane do tego rejestru**. Dopóki wymienia choć jedno, rejestru nie można usunąć.

---

## Testuj połączenie i Usuń

Przyciski w prawym górnym rogu działają na rejestrze w zapisanej postaci. **Testuj połączenie** wysyła żądanie do API v2 rejestru, `https://<host>/v2/`, z użytkownikiem i hasłem lub tokenem jego poświadczenia. Od rejestru, który prosi o token, najpierw pobierany jest token tym loginem. Bez poświadczenia wystarczy, że rejestr odpowiada na swoim API. Komunikat mówi **&lt;name&gt;: połączenie działa poprawnie** albo podaje, dlaczego się nie udało: `the registry refused the login` lub `the registry needs a login: choose its credential`. Gdy **Kontrola TLS** jest wyłączona, certyfikat nie jest sprawdzany.

**Usuń** najpierw pyta, potem usuwa rejestr i wraca do listy. Jest odrzucane, dopóki wskazuje go środowisko uruchomieniowe, i wymienia każde z nich. Jego poświadczenie zostaje w **Połączenia > Poświadczenia**. Obok nich **Zapisz** zapisuje karty Szczegóły i Poświadczenia.

---

## Wyłączanie rejestru

Wyłączony rejestr zostaje bez zmian, ale nic go nie używa, dopóki nie zostanie ponownie włączony. Wyłącz go przez **Wyłącz** w menu jego wiersza, od razu, albo przełącznikiem **Włączone** na końcu karty **Szczegóły**, zapisywanym przez **Zapisz**. Gdy jest wyłączony, budowanie środowiska uruchomieniowego, które go wskazuje, zadanie, którego obraz jest z niego pobierany, i jego **Testuj połączenie** są odrzucane, każde z komunikatem `The registry '<name>' is disabled`. Inny rejestr nigdy nie jest podstawiany w jego miejsce.

---

## Poświadczenia w użyciu

Poświadczenie, którym loguje się rejestr, jest w użyciu, tak jak to, którym łączy się baza danych. Nie można go usunąć ani przemianować, dopóki wskazuje je rejestr, a karta **Używane przez** na jego stronie wymienia rejestry (zobacz [Poświadczenia w użyciu](credentials.html#credentials-in-use)). Usunięcie rejestru pozostawia jego poświadczenie bez zmian.

Samego rejestru nie można usunąć, dopóki wskazuje go środowisko uruchomieniowe: odmowa wymienia każde z nich. Najpierw wskaż tam inny rejestr.

---

## Kto zarządza rejestrami

Rejestry podlegają tym samym opcjom roli co pozostałe połączenia. Lista, strona rejestru i jego API wymagają opcji roli `showSettings` lub `showConnectionsSettings`. Poświadczenie **Rejestr kontenerów** może zmieniać i wskazywać tylko admin, tak jak poświadczenie runnera (zobacz [Kto może zmienić poświadczenie](credentials.html#who-may-change-a-credential)): tylko admin może sprawić, że rejestr loguje się takim poświadczeniem, albo zmienić adres rejestru, który je wskazuje, bo jego login trafiłby wtedy pod ten adres. Inny użytkownik może ponownie zapisać rejestr z poświadczeniem, które już wskazuje.

Rejestr zadeklarowany w [config seed](seed/) jest na swojej stronie tylko do odczytu: zmień go zamiast tego w pliku seed.

---

## Config seed

Seed deklaruje swoje rejestry w sekcji `registries:`, stosowanej po poświadczeniach, które wskazują. Każdy element ma `name` i `url`, a opcjonalnie `description`, `credential` typu registry, `tls_verify` (włączone, o ile nie podano inaczej) oraz `enabled` (`false` go wyłącza). Poświadczenie może pochodzić z sekcji `credentials` tego samego seeda albo być utworzone w aplikacji:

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

Repozytorium z użyciem **Rejestry** (`use_for_registries`) przechowuje rejestry, tak jak inne połączenia, które może przechowywać. Każdy wpis listy `controller_registries:`, w dowolnym pliku YAML tego repozytorium, jest elementem sekcji `registries:` seeda. Wpis, którego poświadczenia jeszcze nie ma, czeka i jest odczytywany ponownie przy następnym pobraniu poświadczeń. Wpisu, który nadal wskazuje środowisko uruchomieniowe, nie można usunąć. Zobacz [Konfiguracja w git](repositories/config-as-code.html#registries).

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
