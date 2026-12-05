---
layout: default
title: Dodawanie repozytorium
parent: Repozytoria git
nav_order: 1
translated_from: 1a9675b7d6f448fc564170d122cedda1da002d71
---

# Dodawanie repozytorium
{: .no_toc }

Strona Repozytoria, każde pole repozytorium i deklarowanie go w config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Strona Repozytoria

Repozytoriami zarządza się w **Ustawienia > Połączenia > Repozytoria**, co wymaga [opcji roli](../repositories/roles.html#role-options) `showSettings` lub, od wersji 7.3.0, `showConnectionsSettings`. Niektóre zmiany może wprowadzać tylko administrator, zobacz [niżej](#who-may-change-a-repository).

![Repozytoria](../assets/screenshots/git.jpg)

Lista pokazuje **Włączone** (od 7.9.0), **Nazwa**, **Gałąź**, **Head** (skrócony hash wybranego commita), **Opis**, **Pull** i **Push**. Karta **Szczegóły** repozytorium pokazuje te same odznaki Pull i Push nad jego head:

| Kolumna | Co oznacza |
|---|---|
| **Pull** | Ostatnie klonowanie, pull lub reset: **Uruchomione**, gdy git pracuje, potem **Zakończone powodzeniem** lub **Nieudane**; myślnik przed pierwszym |
| **Push** | **Nieudane**, gdy ostatni push się nie powiódł; **Oczekujące zmiany**, gdy zmiany zapisane tutaj, przez projektanta, nie zostały jeszcze wypchnięte do repozytorium zdalnego; **Zakończone powodzeniem**, gdy nic nie czeka; myślnik przed pierwszym pushem |

**Zakończone powodzeniem** w kolumnie Push oznacza tylko, że nic nie czeka na wypchnięcie: repozytorium zdalne może nadal zawierać nowsze commity, które przyniesie pull. Menu każdego wiersza zawiera następujące akcje:

| Akcja | Co robi |
|---|---|
| **Edytuj** | Zmiana poniższych pól |
| **Pull** | Klonuje repozytorium lub wykonuje pull, gdy kopia robocza już istnieje |
| **Push** | Commituje i wypycha kopię roboczą; tylko w repozytoriach z zaznaczonym typem zastosowania i aktywne tylko wtedy, gdy są jeszcze niewypchnięte zmiany |
| **Resetuj** | Usuwa kopię roboczą i klonuje ją ponownie, co odrzuca lokalne zmiany |
| **Zmień poświadczenia** | Otwiera kartę **Poświadczenia** repozytorium, aby wybrać poświadczenie używane przez git |
| **Włącz** lub **Wyłącz** | Włącza lub wyłącza go od razu, zależnie od stanu (od 7.9.0), zobacz [Wyłączanie repozytorium](#turning-a-repository-off) |
| **Pokaż wynik ostatniego pull** | Pokazuje wynik git z ostatniego klonowania, pull lub resetu, z zamaskowanym hasłem |
| **Pokaż wynik ostatniego push** | Pokazuje wynik git z ostatniego pushu, z zamaskowanym hasłem |
| **Usuń** | Usuwa rekord i jego kopię roboczą w `REPO_PATH`; tylko administrator |

**Pull wszystkich** nad listą wykonuje pull wszystkich repozytoriów naraz, z pominięciem wyłączonych. Od wersji 7.9.0 każdy wiersz ma pole wyboru: zaznaczone wiersze są usuwane razem, z wyjątkiem repozytorium, które zawiera obiekty aplikacji, bo jego usunięcie zadaje własne pytanie z jego wiersza.

Na repozytorium działa naraz tylko jedna operacja git. Druga jest odrzucana z komunikatem `Repository '<name>' not found or already running, try again later`.

---

## Dodawanie repozytorium

Kliknij **Dodaj repozytorium**: kreator prosi o pola w czterech krokach (**Repozytorium**, **Poświadczenia**, **Zastosowanie**, **Harmonogram pull**), a AnsibleForms rozpoczyna klonowanie w tle, gdy tylko zapiszesz.

![Edycja repozytorium](../assets/screenshots/git-edit.jpg)

| Pole | Wymagane | Znaczenie |
|---|---|---|
| **Nazwa** | tak | Nazwa folderu w `REPO_PATH`; litery, cyfry, myślnik, podkreślenie i kropka |
| **Gałąź** | tak | Gałąź do klonowania, pull i push, na przykład `main`; wymagana od wersji 7.3.0. Tylko repozytorium z config seed może ją pominąć, aby sklonować domyślną gałąź repozytorium zdalnego |
| **Folder** | nie | Od wersji 7.10.0, np. `prod`. Wszystko jest czytane od tego folderu w dół. Pusty: całe repozytorium. Zobacz [Jeden folder jako katalog główny](#one-folder-as-the-root) |
| **Poświadczenie** | nie | Poświadczenie z [Połączenia > Poświadczenia](../credentials.html) z hasłem lub tokenem, którego używa git, użytkownik opcjonalny; **Dodaj poświadczenie** tworzy nowe |
| **Uri** | tak | Repozytorium zdalne, `https://...` lub SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Włącz zaplanowany pull** | nie | Wykonuje pull repozytorium według harmonogramu |
| **Harmonogram pull** | nie | Kiedy wykonywać pull, jako wyrażenie cron; widoczne po włączeniu zaplanowanego pull |
| **Opis** | tak | Dowolny opis tekstowy |
| **Zastosowanie** | nie | Typy zastosowania, czyli co zawiera repozytorium: po jednym polu wyboru, pod sześcioma nagłówkami, zobacz [Konfiguracja w git](config-as-code.html#the-usage-types) |
| **Pull przy starcie aplikacji** | nie | Klonuje repozytorium lub wykonuje jego pull przy każdym starcie AnsibleForms |
| **Włączone** | nie | Od 7.9.0, na końcu **Szczegółów** jego strony, domyślnie włączone: zobacz [Wyłączanie repozytorium](#turning-a-repository-off) |

Zmiana nazwy repozytorium przenosi jego kopię roboczą do nowego folderu, a razem z nią jego harmonogram pull. Repozytorium sprzed wersji 7, które nadal ma własnego użytkownika, informuje o tym na swojej karcie **Poświadczenia**: wybierz poświadczenie, które go zastąpi.

---

## Jeden folder jako katalog główny

Od wersji 7.10.0 repozytorium może czytać jeden ze swoich folderów tak, jakby był całym repozytorium: jego pole **Folder** (`path` w seedzie).

Dzięki temu kilka instancji współdzieli jedno repozytorium konfiguracji i jedną gałąź, a każda czyta swój folder. Na przykład instancja dev i prod, każda z własnym runnerem, poświadczeniami, dostawcą SSO, etykietą i harmonogramami:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

Repozytorium instancji dev ma folder `dev`, repozytorium instancji prod `prod`. Promocja to wtedy zwykły pull request, który kopiuje zmianę z `dev/` do `prod/`, bez gałęzi dla każdego środowiska. Z ustawionym folderem:

| Co | Jak to działa |
|---|---|
| **Odczyt** | Formularze, playbooki, inwentarze, workflowy, role, kategorie, stałe i obiekty każdego typu użycia są czytane tylko z folderu; pliki poza nim są pomijane, więc dwa foldery mogą mieć obiekt o tej samej nazwie |
| **Zapis** | To, co aplikacja zapisuje z powrotem, trafia do folderu: zapisy projektanta, obiekty utworzone lub edytowane w aplikacji i pliki pokazywane przez [eksploratory projektanta](designer.html), wszystkie względem niego |
| **Push** | Dodaje do indeksu i commituje tylko folder: aplikacja nigdy nie commituje innego folderu repozytorium |
| **Git** | Klonowanie, pull, reset i historia pliku nadal działają na całym repozytorium, którego kopia robocza zostaje w `REPO_PATH/<name>` |
| **Brak folderu** | Pull gałęzi bez tego folderu kończy się błędem, opisanym w wyniku pull; nic nie jest czytane, a obiekty, które zawiera, zostają bez zmian |
| **Zmiana folderu** | Czyta repozytorium ponownie z nowego folderu, jak reset: obiekt, który daje nowy folder, zostaje przejęty, a brakujący odłączony i zachowany w aplikacji. Odrzucana, dopóki repozytorium ma niewypchnięte zmiany |

Folder jest względny wobec repozytorium: `dev` lub `envs/prod`, litery, cyfry, kropki, myślniki i podkreślenia, bez `/` na początku, `..`, `//` ani ukrytych folderów. Końcowy `/` jest usuwany. Tak jak **Uri** i **Gałąź**, zmienia go tylko admin.

Folder musi już istnieć w gałęzi: aplikacja go nie tworzy, więc najpierw zrób jego commit w git.

---

## Wyłączanie repozytorium

Od wersji 7.9.0 wyłączone repozytorium zachowuje swoje ustawienia i kopię roboczą, ale aplikacja ani nie wykonuje jego pull, ani go nie czyta.

Wyłącz je przez **Wyłącz** w menu jego wiersza, od razu, albo przełącznikiem **Włączone** na końcu karty **Szczegóły**, zapisywanym przez **Zapisz**. Gdy jest wyłączone:

- nie jest pobierane: ani według harmonogramu, ani przy starcie, ani przez **Pull wszystkich**, a jego **Pull**, **Push** lub **Resetuj** są odrzucane z komunikatem `The repository '<name>' is disabled`;
- nic się z niego nie czyta: jego formularze, playbooki, inwentarze, workflowy, role, kategorie, stałe, środowiska uruchomieniowe i obiekty jego typów zastosowania są pomijane, jakby go nie było;
- nic się do niego nie zapisuje: zapis projektanta lub obiektu, który zawiera, jest odrzucany z taką informacją.

Po ponownym włączeniu jest od razu pobierane w tle lub klonowane, jeśli nigdy nie było. Repozytorium dodane jako wyłączone nie jest klonowane, dopóki go nie włączysz.

---

## Kto może zmieniać repozytorium

Zawartość repozytorium staje się tym, co AnsibleForms ładuje i uruchamia, więc od wersji 7.3.0 użytkownik bez roli `admin` nie może już:

- dodawać ani usuwać repozytorium;
- zmieniać jego **Uri**, **Gałąź** ani, od wersji 7.10.0, **Folder**;
- zaznaczać ani odznaczać żadnego z jego typów zastosowania.

Nadal może zmieniać jego opis, harmonogram pull i poświadczenie oraz wykonywać jego pull, push lub reset. Poświadczenia używanego przez runner, połączenie lub logowanie nie może wybrać; odmowa wskazuje je z nazwy i nie mówi nic o jego zawartości.

---

## Deklarowanie repozytoriów w config seed

Repozytoria można też zadeklarować w [config seed](../seed/), aby nowa instancja sklonowała je przy pierwszym starcie.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Pola są takie same jak na stronie, łącznie z `credential` (poświadczenie z seed lub z aplikacji), `rebase_on_start` (**Pull przy starcie aplikacji**) i `cron` (harmonogram pull); `user` i `password` są nadal akceptowane zamiast poświadczenia. Repozytorium z seed jest w interfejsie tylko do odczytu i jest ponownie klonowane przy starcie, gdy brakuje jego kopii roboczej; zobacz [Obiekty zarządzane](../seed/managed-objects.html).

Od wersji 7.10.0 `path` to **Folder**. Z folderem seed jest wszystkim, co instancja trzyma poza repozytorium. Instancja prod z przykładu powyżej deklaruje:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Repozytorium z `enabled: false` jest wyłączone, a wpis `controller_repositories:` repozytorium zapisuje to, gdy jest wyłączone. Każdy typ zastosowania to flaga `use_for_<type>`, na przykład `use_for_credentials`. Od wersji 7.8.0 `use_for_config` jest przestarzałym aliasem `use_for_roles`, `use_for_categories` i `use_for_constants`, nadal odczytywanym z ostrzeżeniem i usuniętym w 8.0.
