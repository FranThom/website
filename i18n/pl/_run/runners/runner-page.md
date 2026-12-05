---
layout: default
title: "Ustawienia runnera"
parent: Runnery
nav_order: 3
translated_from: 75712fa0b088e7661ffd9e8e74c9780e269888bd
---

# Ustawienia runnera
{: .no_toc }

Jego karty, ustawienia runnera AnsibleForms oraz Testuj połączenie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Karty

Strona runnera pokazuje kroki jego okna jako karty, a do tego to, co na nim działa:

| Karta | Co zawiera |
|---|---|
| Szczegóły | Nazwę i opis, przełącznik **Domyślne** i przełącznik **Włączony**, takie same dla każdego typu runnera |
| Typ | Produkt, jak w oknie. Dla runnera AnsibleForms także jego **Tryb**: **Baza danych (przestarzały)**, **Przychodzący** lub **Wychodzący**, czyli `RTE_MODE`, z którym działa (zobacz [Tryby](../rte/modes.html)) |
| Ustawienia | Tylko dla runnera AnsibleForms: jego **Tryb** opisany słowami, a w trybie gniazda także jego **Połączenie**, ustawienia (zobacz [Karta Ustawienia](#the-settings-tab)), jego **Obraz domyślny** i jego **Obraz** |
| Poświadczenia | **Poświadczenie**, którym się loguje, czyli poświadczenie z Połączenia > Poświadczenia typu runnera, które zawiera jego token lub login i adres jego serwera. Poświadczenie runnera AnsibleForms zawiera jego `RTE_TOKEN` i jego adres, chyba że jest w trybie wychodzącym. **Projekt** dla Semaphore, Rundeck i Jenkins |
| Formularze | Formularze, które na nim działają, i w jaki sposób: **Wskazuje go** lub **Jako domyślny runner**. Wiersz otwiera formularz |
| Zadania | Ostatnie 100 zadań, które na nim działały, z ich statusem, startem, końcem i czasem trwania. Wiersz otwiera zadanie |

Każda karta ma własny adres, np. `/settings/runners/<id>/rte` dla Ustawień, więc link lub zakładka ją otwiera. Runner bez danej karty otwiera się na Szczegóły.

Oba przełączniki karty Szczegóły są polami jak inne, zapisywanymi przez **Zapisz**. **Domyślne** ustawia runner jako domyślny dla jego typu; wyłącza się go, ustawiając inny runner jako domyślny. **Włączony** włącza lub wyłącza runner: wyłączony nie dostaje żadnych zadań, także jako domyślny dla swojego typu (zobacz [Domyślny i Włączony](list.html#default-and-enabled)).

Runner, który poprosił o dołączenie, otwiera się z żółtym polem, **Ten runner poprosił o dołączenie**, z jego odciskiem i tym, co o sobie podał, oraz z **Zatwierdź** i **Odrzuć** (zobacz [Zatwierdzanie runnera](list.html#approving-a-runner)). Runner z [config seed](../seed/) informuje o tym u góry swojej strony i jest tylko do odczytu.

---

## Karta Ustawienia

Karta Ustawienia pozwala zarządzać runnerem AnsibleForms z kontrolera, bez edytowania jego środowiska tam, gdzie działa. **Połączenie.** Runner w trybie gniazda pokazuje plakietkę: **Połączony** lub **Niepołączony**. Po najechaniu **Połączony** pokazuje węzeł kontrolera, który trzyma jego gniazdo, wydanie runnera i ile jego zadań działa. **Niepołączony** oznacza, że żaden węzeł kontrolera nie trzyma do niego gniazda: sprawdź, czy runner działa, jego adres lub `CONTROLLER_URL` oraz jego token.

**Ustawienia.** Runner w trybie wychodzącym lub przychodzącym ma cztery ustawienia, domyślnie puste:

| Ustawienie | Odpowiada | Co robi |
|---|---|---|
| Maks. równoczesnych zadań | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Ile playbooków uruchamia naraz, domyślnie `10`; `0` oznacza brak limitu |
| Pamięć podręczna plików | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Ile plików zadań wysłanych przez kontroler przechowuje, w MB, domyślnie `1024`; `0` nie przechowuje żadnych |
| Czas oczekiwania przy zatrzymaniu | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Jak długo zatrzymywany runner czeka na działające playbooki, domyślnie `25` sekund |
| Pliki zadań | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfer**: kontroler wysyła pliki zadania razem z zadaniem. **Lokalnie**: działa z własnych zamontowanych folderów |

**Która wartość wygrywa.** Wartość na stronie wygrywa z tą samą zmienną ustawioną na runnerze. Pole pozostawione puste używa własnej zmiennej runnera, a w przeciwnym razie wartości domyślnej. Pod każdym polem strona mówi, która to: **Zastępuje RTE_MAX_JOBS ustawioną na runnerze (3)** albo **Puste: runner używa własnej RTE_MAX_JOBS, 3**; tekst zastępczy pokazuje wartość, którą oznacza puste pole.

**Jak docierają do runnera.** Ustawienia są przechowywane razem z runnerem w bazie danych kontrolera. Kontroler wysyła je przez gniazdo runnera, gdy się on połączy i przy każdym ich zapisaniu, a runner od razu je stosuje: mniejsza pamięć podręczna jest przycinana, nowy limit liczy się od następnego zadania. Runner trzyma je tylko w pamięci i nie zapisuje żadnego pliku: po restarcie dostaje je ponownie przy połączeniu, przed pierwszym zadaniem.

Runner Node w trybie bazy danych (przestarzałym) nie ma gniazda: odczytuje te ustawienia z własnych zmiennych, o czym informuje karta.

**Obraz domyślny.** Od wersji 7.9.0 podłączony [Runner](../rte/runner/), który uruchamia każde zadanie w osobnym kontenerze, ma na tej karcie **Obraz domyślny**: obraz, w którym działają jego zadania, gdy ich formularz żadnego nie wskazuje. Oferuje `rte-full`, `rte-core` i środowiska uruchomieniowe Projektanta z udanym buildem. Przy **Własny obraz (RTE_IMAGE)** zadania działają w `RTE_IMAGE` Runnera. Formularz wskazuje własny przez `executionEnvironment` (zobacz [Jego środowisko uruchomieniowe](../forms/ansible.html#its-runtime-environment)). Runner Node uruchamia każde zadanie we własnym obrazie, więc jego karta nie ma takiego pola.

---

## Testuj połączenie

Przyciski w prawym górnym rogu działają na runnerze w zapisanej postaci. Obok **Zapisz** są **Testuj połączenie** i **Usuń**, a na karcie Poświadczenia **Dodaj poświadczenie**, które tworzy poświadczenie typu runnera i je wybiera. Token ani hasło po zapisaniu nigdy nie są już pokazywane: zmieniaj je w poświadczeniu.

**Testuj połączenie** sprawdza, czy runner odpowiada i akceptuje swój token lub login, i mówi o tym w komunikacie: **Runner connection is OK** albo dlaczego się nie udało. Nie uruchamia żadnego zadania. Dla runnera AnsibleForms sprawdza też kontrakt, którym mówi runner (zobacz [Kontrakt](../rte/images.html#the-contract)):

| Tryb | Co odczytuje test | Kiedy się nie udaje |
|---|---|---|
| Wychodzący lub przychodzący | Kto trzyma jego gniazdo, według zapisu każdego węzła kontrolera, i co runner podał przy połączeniu. Niczego nie wywołuje | Żaden węzeł kontrolera nie trzyma do niego gniazda: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, a dla przychodzącego *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Albo runner mówi innym kontraktem niż 3 |
| Baza danych (przestarzały) | `/rte/v1/health` runnera, wywoływane z jego tokenem | Runner nie odpowiada pod swoim adresem, odrzuca token lub mówi innym kontraktem niż 2 |

Plakietka **Połączenie** na karcie Ustawienia pokazuje ten sam stan gniazda bez testu.
