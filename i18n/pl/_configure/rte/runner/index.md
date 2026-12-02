---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# RTE Runner w Go
{: .no_toc }

Runner w Go, który uruchamia każde zadanie we własnym kontenerze
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: czym jest RTE Runner, czym różni się od Node RTE i gdzie go uruchomić.

| Strona | Co omawia |
|---|---|
| [Docker i Podman](docker.html) | Uruchamianie go na hoście kontenerów, z jego obrazu lub jako statycznej binarki |
| [Kubernetes](kubernetes.html) | Uruchamianie go w klastrze, każde zadanie we własnym podzie, i Role, której potrzebuje |
| [Ustawienia](settings.html) | Każda zmienna środowiskowa, którą odczytuje, i jej wartość domyślna |

---

## Czym jest

RTE Runner to osobny produkt, [ansibleforms/runner](https://github.com/ansibleforms/runner): RTE przeniesione do Go.

Dołącza do kontrolera tak jak RTE i uruchamia playbooki i workflowy, które przekazuje mu kontroler. W odróżnieniu od Node RTE nie uruchamia
żadnego playbooka we własnym kontenerze: każde zadanie działa w nowym, własnym kontenerze na Dockerze, Podmanie lub Kubernetesie, usuwanym po zakończeniu zadania.

Obsługuje tylko tryby gniazda: `outbound` i `inbound` (zobacz [Tryby](../modes.html)). Przestarzały tryb bazy danych zostaje na
Node RTE do 8.0. RTE wciąż w trybie bazy danych najpierw przechodzi na tryb gniazda, jak pokazuje [Baza danych (przestarzały)](../modes.html#database-deprecated).

---

## Jak działa

Kontroler przekazuje każde zadanie jednemu ze swoich Runnerów, z plikami playbooka i poświadczeniami zadania zapieczętowanymi dla niego.

1. **Kontener zadania** : Runner uruchamia dla zadania kontener z [`RTE_IMAGE`](settings.html) i zapisuje zadanie na jego
   stdin: jego pliki, extra vars i sekrety
2. **Uruchomienie** : w tym kontenerze własna binarka Runnera uruchamia playbook za pomocą ansible-core obrazu, z jego inwentarzem,
   poświadczeniami, limitem i extra vars
3. **Wynik** : wynik, zdarzenia i zakończenie zadania wracają jako numerowane linie, które Runner czyta jako logi kontenera i
   wysyła do kontrolera, z zamaskowanymi sekretami
4. **Koniec** : kontener jest usuwany po zakończeniu zadania. Przerwanie zatrzymuje kontener

Runner i jego zadania nie współdzielą niczego w sieci ani na dysku. Zrestartowany Runner odnajduje kontenery swoich zadań i czyta
dalej od miejsca, w którym przerwał, a to, czego kontroler jeszcze nie zapisał, jest wysyłane ponownie po ponownym połączeniu.

---

## Wstrzymanie i wznowienie

Od Runnera 7.10.0 zadanie playbooka można wstrzymać i wznowić na Dockerze, Podmanie i Kubernetesie, tak jak na Node RTE.

Wstrzymanie pozwala playbookowi dokończyć bieżący task i zatrzymuje go przed następnym, z żywym procesem, aż wznowienie pozwoli mu działać dalej.
Runner zachowuje wstrzymania przez restart, a playbook, którego kontener restart utracił, wznawia się od pierwszego niedokończonego taska.

Wstrzymanie nie dociera do każdego zadania:

- Na Kubernetesie zadania uruchomionego przed aktualizacją Runnera do 7.10.0 nie można wstrzymać
- Wstrzymanie, które nie może dotrzeć do zadania, Runner zapisuje w logu, a zadanie działa dalej

---

## Tryby i silniki

Dwa ustawienia kształtują Runnera: jak spotyka się z kontrolerem i co uruchamia kontenery jego zadań.

| `RTE_MODE` | Jak dołącza |
|---|---|
| `outbound` (domyślnie) | Łączy się z kontrolerem i trzyma otwarte jedno gniazdo: po stronie Runnera nie trzeba otwierać żadnego portu |
| `inbound` | Kontroler łączy się z nim: dla Runnera, do którego kontroler może się połączyć, ale nie odwrotnie |

| `RTE_ENGINE` | Czego potrzebuje Runner |
|---|---|
| `docker` | Zamontowanego gniazda Dockera (`RTE_ENGINE_SOCKET` lub `DOCKER_HOST`, gdy jest gdzie indziej) |
| `podman` | Zamontowanego gniazda Podmana (`RTE_ENGINE_SOCKET` lub `CONTAINER_HOST`, gdy jest gdzie indziej) |
| `kubernetes` | Poda, którego konto usługi ma [Role](kubernetes.html#the-role), której potrzebuje |

Bez `RTE_ENGINE` wybiera `kubernetes`, gdy działa w podzie, a w przeciwnym razie `docker`.

Runner dołącza tak jak RTE: prosi o dołączenie i czeka na zatwierdzenie przez admina albo [token dołączenia](../../runners/registration.html#join-tokens)
zatwierdza go od razu (zobacz [Rejestracja](../../runners/registration.html)).

---

## Obraz zadań

Zadanie działa w obrazie wskazanym przez `RTE_IMAGE`, domyślnie `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, chyba że formularz wskazuje inny.

Obraz zawiera pythona i ansible-core oraz kolekcje i biblioteki, których używają playbooki. Sam Runner nie wnosi żadnego z nich: to
jedna mała binarka, bez Node.js i Pythona. Inny z [obrazów RTE](../images.html) albo Twój własny z pythonem i ansible-core
też działa: zbuduj go tak, jak pokazuje [Zbuduj własne RTE](../images.html#build-your-own-rte).

---

## Obraz na zadanie

Od 7.9.0 zadanie może działać w innym obrazie, który kontroler wysyła z zadaniem, a Runner pobiera przed uruchomieniem zadania.

Obraz to ten, który formularz wskazuje przez `executionEnvironment`, w przeciwnym razie **Obraz domyślny** runnera na
[jego stronie](../../runners/runner-page.html#an-rtes-settings), a w przeciwnym razie `RTE_IMAGE`. Kontroler oferuje tylko dozwolone obrazy: formularz
wskazuje `rte-full`, `rte-core` lub środowisko uruchomieniowe Projektanta z udanym buildem (zobacz
[Jego środowisko uruchomieniowe](../../forms/ansible.html#its-runtime-environment)).

Dwa ustawienia Runnera wybierają i ograniczają obrazy, w których działają jego zadania:

| Zmienna | Co robi |
|---|---|
| `RTE_IMAGE` | Obraz zadania, które żadnego nie wskazuje (**Obraz domyślny** strony runnera wygrywa z nim) |
| `RTE_IMAGES_ALLOWED` | Wzorce obrazów, które zadanie może wskazać, oddzielone przecinkami, `*` dla dowolnego tekstu (`ghcr.io/myteam/*`); puste: dowolny |

Runner ufa kontrolerowi co do playbooków, które uruchamia, więc domyślnie przyjmuje każdy obraz, który wysyła kontroler. `RTE_IMAGES_ALLOWED`
dodaje sprawdzenie po stronie Runnera, dla kontrolera współdzielonego lub mniej zaufanego: wzorzec pasuje do całego obrazu, łącznie z ukośnikami,
a Runner odrzuca zadanie, którego obraz nie pasuje do żadnego wzorca, podając nazwę obrazu.

Prywatny obraz jest pobierany loginem swojego [rejestru](../../registries.html), wysłanym z zadaniem w zapieczętowanej postaci, użytym do tego jednego
pobrania i nigdy nie przekazanym zadaniu. Na Kubernetesie pody zadań pobierają zamiast tego z sekretami wskazanymi przez `RTE_IMAGE_PULL_SECRETS`.

---

## Obok Node RTE

Dla kontrolera oba są runnerami typu RTE, a kontroler może mieć po kilka każdego z nich.

| | Node RTE | RTE Runner |
|---|---|---|
| Napisany w | Node.js, serwer AnsibleForms z `AF_ROLE=rte` | Go, jedna statyczna binarka |
| Tryby | `outbound`, `inbound` i `database` (przestarzały) | `outbound` i `inbound` |
| Gdzie działa playbook | We własnym kontenerze RTE, jako proces potomny | W nowym kontenerze na zadanie, z `RTE_IMAGE` |
| Czego potrzebuje | Pythona i ansible we własnym obrazie | Gniazda Dockera lub Podmana albo Role na Kubernetesie |
| Wstrzymanie i wznowienie | Tak | Tak, od 7.10.0, na Dockerze, Podmanie i Kubernetesie |
| Obraz | `ansibleforms-rte-base`, `-core` lub `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Wydania

Wersja Runnera podąża za wersją AnsibleForms: od 7.8.0 każde wydanie aplikacji ma Runnera w tej samej wersji.

Każde wydanie publikuje obraz `ghcr.io/ansibleforms/ansibleforms-rte-runner` dla amd64 i arm64 oraz statyczne binarki Linuksa dla
amd64 i arm64 z ich `SHA256SUMS`, w [wydaniach](https://github.com/ansibleforms/runner/releases) ansibleforms/runner.
Jego zmiany są w jego [changelogu](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Runner działa z każdym kontrolerem o tym samym kontrakcie gniazda, niezależnie od jego wydania.
