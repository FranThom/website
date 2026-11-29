---
layout: default
title: Projektant
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 15ee9e7ed707905ec0b9c4004cd241952e1afcb9
---

# Projektant
{: .no_toc }

Edycja formularzy, playbooków, inwentarzy i workflowów w przeglądarce
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla autorów formularzy: sekcje projektanta i to, co pokazuje każda z ich kart.

Projektant wymaga [opcji roli](../config/roles.html#role-options) `showDesigner`. Edytuje jeden element naraz,
formularz, playbook lub plik workflow, a jego sekcje są w lewym menu. Każdy rodzaj pliku wymaga też własnej opcji, wszystkie
domyślnie włączone: `allowPlaybookDesign` dla **Playbooki**, `allowWorkflowDesign` dla **Przepływy pracy**,
`allowInventoryDesign` dla **Inwentarze** i `allowVarsFileDesign` dla **Pliki zmiennych**. Bez niej sekcja jest
tylko do odczytu, a serwer odmawia zapisywania, tworzenia, usuwania i wypychania jej plików; formularze i workflowy nadal mogą je wybierać.
**Formularze**, **Kategorie** i **Stałe** w ten sam sposób wymagają `allowFormDesign`: bez niej są tylko do odczytu, a serwer
odmawia ich zapisywania, pobierania (pull) i wypychania (push). Edytować może tylko jedna osoba naraz: zobacz [Blokada projektanta](lock.html).
Rola może też ukryć formularze, playbooki i workflowy innych zespołów: zobacz [Ograniczeni projektanci](#limited-designers).

---

## Sekcje

Każda sekcja edytuje jeden rodzaj pliku, przechowywany lokalnie lub w [repozytorium](../repositories/):

| Sekcja | Co edytuje |
|---|---|
| **Formularze** | Pliki formularzy |
| **Kategorie** | Kategorie, w jednym pliku lub rozłożone na kilka (zobacz [Role, kategorie i stałe](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Stałe** | Stałe, w jednym pliku lub rozłożone na kilka, tak jak kategorie |
| **Pliki zmiennych** | Pliki zmiennych ładowane przez formularze |
| **Playbooki** | Playbooki uruchamiane przez formularze i workflowy: te z pierwszego repozytorium playbooków, a potem każde inne w folderze nazwanym jak ono |
| **Inwentarze** | Inwentarze: `inventory.yaml`, `group_vars` i `host_vars` |
| **Przepływy pracy** | Pliki [workflow](../workflows/) |
| **Środowiska uruchomieniowe** | [Środowiska uruchomieniowe](../rte/images.html#build-it-in-the-designer), które buduje builder, od 7.9.0 |

Każda sekcja wyświetla swoje pliki w eksploratorze plików obok edytora i otwiera pierwszy z nich; sekcja, która nie ma jeszcze plików, informuje o tym.

---

## Eksploratory plików

Od wersji 7.9.0 eksplorator plików każdej sekcji działa tak samo, z tymi samymi przyciskami w nagłówku.

| Przycisk | Co robi |
|---|---|
| **>** | Zwija eksplorator, aby dać edytorowi miejsce; ten sam przycisk go przywraca |
| **Zwiń wszystko** | Zwija każdy folder, a gdy wszystkie są zwinięte, rozwija je znowu |
| **Szukaj** | Lupa otwiera pole, które filtruje pliki po nazwie |
| **Nowy folder**, **Nowy plik** | Folder lub plik pod wpisaną ścieżką. W sekcjach Formularze, Kategorie, Stałe, Playbooki, Pliki zmiennych i Przepływy pracy |

Edytor otwiera kliknięty plik, a plik usuwa się czerwonym **×** w jego wierszu, po pytaniu z jego nazwą. Folder zostaje, gdy zapisano w
nim plik. Inwentarze wyświetlają każdy inwentarz z jego plikami `group_vars` i `host_vars`, a Środowiska uruchomieniowe każdą definicję, z
przyciskiem **Nowe środowisko uruchomieniowe** w nagłówku.

Pole wyszukiwania w wierszu tytułu znajduje tekst w otwartym YAML: zaznacza każde miejsce, w którym się pojawia. Działa na
karcie **YAML**, gdy blokada projektanta należy do ciebie.

---

## Karty

Każda sekcja ma te same trzy karty, wszystkie na tym samym YAML: zmiana w jednej jest widoczna w pozostałych, a **Zapisz** ją zapisuje.

- **YAML** to plik w takiej postaci, w jakiej jest zapisany.
- **Wizualny** edytuje go za pomocą pól. Zmieniają się tylko klucze, których dotyczy edycja, więc komentarze i reszta pozostają bez zmian.
- **Podgląd** pokazuje, co plik robi, i niczego nie edytuje.

Co pokazują karty Wizualny i Podgląd w poszczególnych sekcjach:

| Sekcja | Wizualny | Podgląd |
|---|---|---|
| **Formularze** | Ustawienia formularza i jego pola, z listami playbooków (i ich repozytorium), inwentarzy i workflowów projektanta | Formularz w obecnej postaci, łącznie z niezapisanymi zmianami; jego wysłanie niczego nie uruchamia |
| **Kategorie** | Kategorie jako tabela, do edycji | Menu strony Formularze, zbudowane z nich |
| **Stałe** | Stałe jako konspekt, do edycji (klucz przesuwa się klawiszami strzałek) | Każda stała z odwołaniem do niej, `$(NAME)`, do skopiowania, oraz formularze, które jej używają |
| **Pliki zmiennych** | Zmienne, do edycji | Każda zmienna z odwołaniem do niej w playbooku, {% raw %}`{{ name }}`{% endraw %}, do skopiowania, oraz formularze, które ładują plik |
| **Playbooki** | Play: nazwa, hosty, **Become**, **Zbieraj fakty** i role każdego play oraz jego zadania, każde z modułem i argumentami | Konspekt playbooka: jego play z hostami, rolami i zadaniami oraz importowane przez niego playbooki |
| **Inwentarze** | Grupy, ich grupy podrzędne, ich hosty i zmienne ustawiane przez każde z nich | Inwentarz jako drzewo, z jego `group_vars` i `host_vars` |
| **Przepływy pracy** | Graf workflow, do [edycji](../workflows/designer.html) | [Próbne uruchomienie](../workflows/designer.html#trying-it-out): kliknij węzeł, aby zakończył się błędem |

Gdy YAML nie da się odczytać, karty Wizualny i Podgląd podają przyczynę, z przyciskiem **Pokaż w YAML**, który otwiera YAML w odpowiednim wierszu.

---

## Pasek narzędzi

Od wersji 7.9.0 każda sekcja ma ten sam pasek narzędzi: ta sama akcja ma tę samą ikonę, w tym samym miejscu, w każdej sekcji.

Przycisk, który sekcja ma, jest zawsze widoczny i wyszarzony, gdy nie może działać, np. **Push**, zanim jest cokolwiek do wypchnięcia.

| Przycisk | Co robi |
|---|---|
| **Nowy plik** | Pierwszy na każdym pasku: nowy plik formularzy, nowy plik kategorii lub stałych, playbook, plik zmiennych. W Inwentarzach to **Nowy inwentarz**, w Przepływach pracy **Nowy workflow**, w Środowiskach uruchomieniowych **Nowe środowisko uruchomieniowe** |
| **Importuj** | Wczytuje treść z pliku na twoim komputerze, zobacz [Import](#import) |
| **Weryfikuj** | Sprawdza otwartą treść. W Formularzach, Kategoriach i Stałych całą konfigurację, jak dawniej; w każdym pliku YAML (playbooki, pliki zmiennych, inwentarze, workflowy, środowiska uruchomieniowe) jego YAML: `The YAML is valid.` lub dlaczego nie |
| **Zapisz** | Zapisuje zmiany; **Zapisz (lokalnie)** w sekcji z repozytorium |
| **Push** | Commituje i wypycha repozytorium, pomarańczowy, gdy czekają na to zapisane zmiany. Treść jeszcze w żadnym repozytorium pyta, dokąd trafi, zobacz [Wypychanie treści lokalnej](../repositories/designer.html#pushing-local-content) |
| **Przywróć** | Przywraca wcześniejszą wersję, zobacz [Przywróć wcześniejszą wersję](#restore-an-earlier-version) |
| **Dodaj** | Na karcie Wizualny: pole, kategoria, stała lub zmienna otwartego pliku zmiennych |
| **Wczytaj ponownie** | Jeden w każdej sekcji. Formularze, Kategorie i Stałe najpierw wykonują pull swoich repozytoriów, gdy są (**Wczytaj (repozytorium)**), w przeciwnym razie czytają się od nowa; pozostałe sekcje czytają swoje pliki od nowa |
| **Przywróć ostatni zapisany stan** | Z powrotem do pliku, jaki był przy ostatnim zapisie |

Karta YAML dodaje we wszystkich sekcjach, także w Środowiskach uruchomieniowych, przyciski edytora tekstu: cofnij, ponów, wytnij, kopiuj,
wklej, formatuj, znajdź i zamień, zmiany od ostatniego zapisu oraz **Pobierz YAML**.

---

## Import

Od wersji 7.9.0 każda sekcja ma przycisk **Importuj**, wyszarzony, gdy sekcja nie może zapisywać.

| Sekcja | Co importuje |
|---|---|
| **Formularze** | Formularze z pliku YAML, zaznaczone na liście, do wybranego pliku formularzy; zajęta nazwa jest importowana pod nową |
| **Kategorie**, **Stałe**, **Środowiska uruchomieniowe** | Wpisy z pliku YAML, zaznaczone na liście. Kategorie i stałe trafiają do otwartego pliku, środowisko uruchomieniowe jest zapisywane jako nowe; nazwa, która już istnieje, jest oznaczona **już istnieje** i pomijana |
| **Playbooki**, **Pliki zmiennych**, **Przepływy pracy** | Jeden plik z twojego komputera jako nowy plik, pod podaną ścieżką, sprawdzaną w trakcie pisania. Plik zmiennych lub workflow musi być YAML |
| **Inwentarze** | Plik YAML lub INI jako nowy [inwentarz lokalny](#local-inventories): jego `inventory.yaml` lub `inventory.ini`, pod podaną nazwą, sprawdzaną tak jak w **Nowy inwentarz** |

---

## Przywróć wcześniejszą wersję

Od wersji 7.9.0 każda sekcja może w jednym oknie przywrócić wcześniejszą wersję otwartej treści.

| Sekcja | Wyświetlane wersje |
|---|---|
| **Playbooki**, **Pliki zmiennych**, **Inwentarze**, **Przepływy pracy** | Plik w repozytorium: jego historia git, ostatnie 30 commitów, ze śledzeniem zmian nazw. Plik lokalny: migawka każdego zapisu, czyli tekst, który zapis zastąpił, ostatnie 10 na plik |
| **Środowiska uruchomieniowe** | Historia git pliku z definicją, każda wersja pokazuje wpis tej definicji |
| **Formularze**, **Kategorie**, **Stałe** | Kopie zapasowe konfiguracji, jak dawniej (tylko bez repozytorium formularzy lub z konfiguracją w bazie danych) |

**Przywróć wcześniejszą wersję** wyświetla wersje, od najnowszej. Wybrana wersja pokazuje, czym różni się od otwartego tekstu, pod
**Co zmienia Przywróć**; **Przywróć** wstawia ją do edytora, niezapisaną, więc **Zapisz** ją zachowuje, a **Przywróć ostatni zapisany stan** ją odrzuca. Wersja pliku
środowiska uruchomieniowego bez jego wpisu pokazuje cały plik i nie można jej przywrócić. Migawki lokalne są trzymane w
ukrytym folderze [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Inwentarze lokalne

Od wersji 7.9.0 **Nowy inwentarz** tworzy inwentarz najpierw w lokalnym folderze inwentarzy, więc do rozpoczęcia nie trzeba repozytorium.

Najpierw pyta o nazwę inwentarza, sprawdzaną w trakcie pisania: litery, cyfry, kropki, myślniki i podkreślenia oraz brak inwentarza o tej
nazwie. Inwentarz jest wtedy folderem w [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) z jego
`inventory.yaml` i `group_vars/all.yaml`, a formularz wskazuje go przez `inventory:` jak każdy inny.

Jego **Push**, pomarańczowy po zapisie, zapisuje go w git: każde repozytorium inwentarzy to jeden inwentarz, więc zawsze trafia do nowego
repozytorium. Otwiera się okno **Nowe** repozytoriów, nazwane jak inwentarz i z zaznaczonym zastosowaniem **Inwentarze**; po sklonowaniu
repozytorium inwentarz przechodzi do niego i jest wypychany. Wymaga to `allowInventoryDesign` i dostępu do
**Ustawienia > Repozytoria**.

---

## Ograniczeni projektanci

Od 7.5.0 trzy opcje roli ograniczają, które formularze, playbooki i workflowy pokazuje projektant, tak aby każdy zespół projektował własne.
Wszystkie trzy są domyślnie włączone i zawsze włączone dla adminów:

| Opcja | Gdy jest wyłączona, projektant pokazuje tylko |
|---|---|
| `designAllForms` (**Edytować Wszystkie Formularze**) | Formularze, których `roles` zawierają jedną z ról użytkownika, oraz podformularze, których nie używa żaden ukryty formularz |
| `designAllPlaybooks` (**Edytować Wszystkie Playbooki**) | Playbooki uruchamiane przez formularze użytkownika oraz te, których nie używa jeszcze żaden formularz |
| `designAllWorkflows` (**Edytować Wszystkie Przepływy pracy**) | Pliki workflow uruchamiane przez formularze użytkownika, łącznie z zagnieżdżonymi, oraz te, których nie używa jeszcze żaden formularz |

Formularz uruchamia playbook przez swój `playbook`, swoje kroki ansible i workflowy, które uruchamia, liczony razem z
repozytorium, które wskazuje (`playbookRepository`, od 7.8.0, przy czym `__self__` to repozytorium, w którym jest formularz): `playbooks/site.yml` jednego repozytorium to nie `site.yml`
innego. Zobacz [Repozytorium we własnym układzie Ansible](../repositories/ansible-layout.html). Czego ograniczony projektant
nie może zrobić:

- **Zobaczyć ukrytego pliku.** Nigdy nie jest wyświetlany na liście ani wymieniany: otwarcie go odpowiada jak brakujący plik, a nowy plik o jego
  nazwie jak plik, który już istnieje.
- **Wskazać na niego.** Formularz, który wymienia ukryty formularz jako podformularz, nic z niego nie pokazuje, a formularz lub plik workflow,
  który wymienia ukryty playbook lub workflow, zostaje odrzucony.
- **Zmienić wspólnego podformularza.** Podformularz, którego używa też ukryty formularz, jest tylko do odczytu, a zapisany formularz musi
  zachować jedną z ról użytkownika.
- **Ruszyć ukrytych formularzy pliku.** Plik z kilkoma formularzami zachowuje przy zapisie ukryte bez zmian, a przywrócenie kopii zapasowej
  formularzy zostaje odrzucone.
- **Dodać kodu, który uruchamia serwer.** Zapisany formularz nie może zyskać wyrażenia ani zapytania uruchamianego przez serwer, a podgląd
  formularza jeszcze niezapisanego nie uruchamia żadnego własnego wyrażenia.
- **Czytać nazw plików w wyjściu git.** Wyjście pull lub push pomija wiersze, które wymieniają pliki.

`allowFormDesign`, `allowPlaybookDesign` i `allowWorkflowDesign` nadal decydują, czy pokazane pliki można zmieniać.
Inwentarze, pliki zmiennych, kategorie i stałe pozostają widoczne dla każdego projektanta. Użytkownik z tylko częścią ustawień widzi tylko
własne formularze i pliki workflow na kartach **Formularze** stron ustawień i na karcie **Używane przez** poświadczenia.
