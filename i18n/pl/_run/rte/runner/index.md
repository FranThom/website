---
layout: default
title: Runner AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# Runner AnsibleForms
{: .no_toc }

Własny runner AnsibleForms, w Go: każde zadanie we własnym kontenerze
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: czym jest własny runner AnsibleForms, gdzie działa i czego może dotykać.

| Strona | Co omawia |
|---|---|
| [Tryby](../modes.html) | Wychodzący, przychodzący lub bazy danych: kto otwiera połączenie, spool, pliki zadania |
| [Ustawienia](settings.html) | Każda zmienna środowiskowa, którą odczytuje, i jej wartość domyślna |
| [Docker i Podman](docker.html) | Uruchamianie go na hoście kontenerów, z jego obrazu lub jako statycznej binarki |
| [Kubernetes](kubernetes.html) | Uruchamianie go w klastrze, każde zadanie we własnym podzie, i Role, której potrzebuje |
| [Kilka runnerów](../several.html) | Pojemność, kilka runnerów i co się dzieje, gdy któryś się zatrzyma lub padnie |
| [Inne centrum danych](../another-datacenter.html) | Runbook: dodanie runnera w drugim centrum danych, od pustego hosta do pierwszego zadania |
| [Runner Node](../run.html) | Pierwszy runner, napisany w Node.js: przestarzały i usunięty w 8.0 |

---

## Czym jest

AnsibleForms nie uruchamia żadnego playbooka w kontenerze kontrolera: zadanie formularza `ansible` lub workflow trafia do [runnera](../../runners.html) typu AnsibleForms. Tym runnerem jest Runner, osobny produkt, [ansibleforms/runner](https://github.com/ansibleforms/runner), napisany w Go. Dołącza do kontrolera i uruchamia playbooki i workflowy, które przekazuje mu kontroler, każde w nowym, własnym kontenerze, na Dockerze, Podmanie lub Kubernetesie, usuwanym po zakończeniu zadania. Kontener uruchamia obraz [środowiska uruchomieniowego](../../runtime-environments.html).

Komunikuje się z kontrolerem przez jeden WebSocket i nie ma żadnych poświadczeń do bazy danych ([`RTE_MODE`](settings.html#the-controller) `outbound` lub `inbound`, zobacz [Tryby](../modes.html)). Przestarzały tryb bazy danych zostaje na [runnerze Node](../run.html) do 8.0: runner wciąż w trybie bazy danych najpierw przechodzi na tryb gniazda, jak pokazuje [Baza danych (przestarzały)](../modes.html#database-deprecated).

---

## Kto go uruchamia

Runner to długo działający kontener lub usługa, którą uruchamiasz sam, obok kontrolera lub w innej sieci.

| Jak uruchamiasz AnsibleForms | Kto uruchamia runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | Usługa `rte` w `docker-compose.yml`, obok `app` i `mysqldb`. Jej config seed deklaruje ją jako domyślny runner `rte`, w trybie przychodzącym, pod `http://rte:8000` |
| [Chart Helm](../../installation/kubernetes.html) | Kubernetes, w podzie kontrolera (`containers.rte`). Kontroler łączy się z nim na `127.0.0.1`, w trybie przychodzącym, a seed chartu deklaruje go jako domyślny runner (zobacz [Kubernetes](kubernetes.html#with-helm)) |
| [Instalator](../../installation/installer.html) | Docker Compose lub chart Helm jak wyżej albo własny runner na serwerze, który prosi o dołączenie i czeka na zatwierdzenie przez admina |
| `docker run` lub `podman run` | Ty, jak pokazuje [Docker i Podman](docker.html), na dowolnym hoście, który dociera do kontrolera albo do którego dociera kontroler |

Silnik kontenerów należy do Ciebie: Docker lub Podman na hoście albo Twój klaster Kubernetes, instalowane i aktualizowane przez Ciebie. Kontroler nigdy się z nim nie komunikuje: robi to tylko runner, przez gniazdo silnika lub API Kubernetes, aby uruchamiać kontenery swoich zadań.

---

## Jak działa

Kontroler przekazuje każde zadanie jednemu ze swoich runnerów, z plikami playbooka i poświadczeniami zadania zapieczętowanymi dla niego.

1. **Kontener zadania** : runner uruchamia kontener z obrazu zadania (zobacz [Obraz dla zadania](#an-image-per-job)) i zapisuje zadanie na jego stdin: jego pliki, extra vars i sekrety
2. **Uruchomienie** : w tym kontenerze własna binarka runnera uruchamia playbook za pomocą ansible-core obrazu, z jego inwentarzem, poświadczeniami, limitem i extra vars
3. **Wynik** : wynik, zdarzenia i zakończenie zadania wracają jako numerowane linie, które runner czyta jako logi kontenera i wysyła do kontrolera, z zamaskowanymi sekretami
4. **Koniec** : kontener jest usuwany po zakończeniu zadania. Przerwanie zatrzymuje kontener

Runner i jego zadania nie współdzielą niczego w sieci ani na dysku. Zrestartowany runner odnajduje kontenery swoich zadań i czyta dalej od miejsca, w którym przerwał, a to, czego kontroler jeszcze nie zapisał, jest wysyłane ponownie po ponownym połączeniu.

---

## Wstrzymanie i wznowienie

Od Runnera 7.10.0 zadanie playbooka można wstrzymać i wznowić na Dockerze, Podmanie i Kubernetesie, tak jak na runnerze Node. Wstrzymanie pozwala playbookowi dokończyć bieżący task i zatrzymuje go przed następnym, z żywym procesem, aż wznowienie pozwoli mu działać dalej. Runner zachowuje wstrzymania przez restart, a playbook, którego kontener restart utracił, wznawia się od pierwszego niedokończonego taska.

Wstrzymanie nie dociera do każdego zadania:

- Na Kubernetesie zadania uruchomionego przed aktualizacją runnera do 7.10.0 nie można wstrzymać
- Wstrzymanie, które nie może dotrzeć do zadania, runner zapisuje w logu, a zadanie działa dalej

Kto może wstrzymać zadanie i co wstrzymanie robi z workflowem, opisuje strona [Wstrzymywanie zadań](../../jobs/pausing.html).

---

## Tryby i silniki

Dwa ustawienia kształtują runner: jak spotyka się z kontrolerem i co uruchamia kontenery jego zadań.

| `RTE_MODE` | Jak dołącza |
|---|---|
| `outbound` (domyślnie) | Łączy się z kontrolerem i trzyma otwarte jedno gniazdo: po stronie runnera nie trzeba otwierać żadnego portu |
| `inbound` | Kontroler łączy się z nim: dla runnera, do którego kontroler może się połączyć, ale nie odwrotnie |

| `RTE_ENGINE` | Czego potrzebuje runner |
|---|---|
| `docker` | Zamontowanego gniazda Dockera (`RTE_ENGINE_SOCKET` lub `DOCKER_HOST`, gdy jest gdzie indziej) |
| `podman` | Zamontowanego gniazda Podmana (`RTE_ENGINE_SOCKET` lub `CONTAINER_HOST`, gdy jest gdzie indziej) |
| `kubernetes` | Poda, którego konto usługi ma [Role](kubernetes.html#the-role), której potrzebuje |

Bez `RTE_ENGINE` wybiera `kubernetes`, gdy działa w podzie, a w przeciwnym razie `docker`.

Runner prosi o dołączenie i czeka na zatwierdzenie przez admina albo [token dołączenia](../../runners/list.html#join-tokens) zatwierdza go od razu (zobacz [Prośba o dołączenie](../../runners/list.html#asking-to-join)).

---

## Obraz dla zadania

Zadanie działa w obrazie środowiska uruchomieniowego, `RTE_IMAGE`, chyba że jego formularz lub strona runnera wskazuje inny. Obraz zawiera pythona, ansible-core i kolekcje; sam runner to jedna mała binarka, bez Node.js i Pythona. [Obraz dla zadania](../job-image.html) opisuje, jak wybierany jest obraz, jak `RTE_IMAGES_ALLOWED` ogranicza obrazy, które przyjmuje runner, i jak pobierany jest obraz prywatny.

---

## Granica bezpieczeństwa

Runner uruchamia kod napisany przez autorów formularzy, więc jest zbudowany tak, by przechowywać jak najmniej:

* **Tylko jego token** : runner nie ma poświadczeń do bazy danych ani `ENCRYPTION_SECRET`. Nie przyjmuje żadnych wywołań poza gniazdem kontrolera, z jego tokenem, i nie ma użytkowników, logowania ani stron WWW. Przez gniazdo może tylko uruchamiać zadania, które wysyła mu kontroler, raportować o nich i prosić o ich pliki: nie może utworzyć zadania, odczytać innego zadania ani rozdawać poświadczeń
* **Zapieczętowane sekrety** : runner nigdy nie czyta tabeli poświadczeń ani magazynu sekretów. Dostaje sekrety zadań, które uruchamia, zapieczętowane tylko dla swojego tokenu i id tego zadania, więc paczka przeznaczona dla innego runnera lub innego zadania się nie otwiera, a zmieniony bajt jest odrzucany
* **Sprawdzane połączenie** : w trybie wychodzącym runner sprawdza certyfikat kontrolera. W trybie przychodzącym przez HTTPS kontroler przypina własny certyfikat runnera, gdy ten dołącza, i łączy się z nim tylko wtedy, gdy przedstawia właśnie ten (zobacz [Tryby](../modes.html#inbound)). Runner przychodzący przez zwykłe HTTP powinien być w sieci prywatnej, takiej jak sieć projektu Docker Compose
* **Bez szablonów od użytkowników** : {% raw %}wartość formularza, która zawiera `{{`, `{%` lub `{#`, trafia do playbooka jako niebezpieczny ciąg (unsafe){% endraw %}, którego ansible nigdy nie przetwarza jako szablonu, chyba że formularz ustawia `allowJinjaInExtravars`, a żadna powłoka nigdy nie uruchamia wiersza poleceń
* **Nie jako root** : runner i jego zadania działają jako uid 1000, więc playbook może robić w swoim kontenerze to, co może ten użytkownik, i nic więcej

Traktuj jego kontener, gniazdo silnika, które trzyma, jego obrazy i środowisko z taką samą starannością jak kontener kontrolera.

---

## Obok runnera Node

Dla kontrolera oba są runnerami typu AnsibleForms, a kontroler może mieć po kilka każdego z nich.

| | Runner Node | Runner |
|---|---|---|
| Napisany w | Node.js, kontroler z `AF_ROLE=rte` | Go, jedna statyczna binarka |
| Tryby | `outbound`, `inbound` i `database` (przestarzały) | `outbound` i `inbound` |
| Gdzie działa playbook | We własnym kontenerze runnera, jako proces potomny | W nowym kontenerze na zadanie, z obrazu zadania |
| Czego potrzebuje | Pythona i ansible we własnym obrazie | Gniazda Dockera lub Podmana albo Role na Kubernetesie |
| Wstrzymanie i wznowienie | Tak | Tak, od 7.10.0, na Dockerze, Podmanie i Kubernetesie |
| Obraz | `ansibleforms-rte-base`, `-core` lub `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

Runner Node jest przestarzały i zostanie usunięty w 8.0 razem z trybem bazy danych: do tego czasu opisuje go strona [Runner Node](../run.html).

---

## Wydania

Wersja runnera podąża za wersją AnsibleForms: od 7.8.0 każde wydanie aplikacji ma runner w tej samej wersji. Każde wydanie publikuje obraz `ghcr.io/ansibleforms/ansibleforms-rte-runner` dla amd64 i arm64 oraz statyczne binarki Linuksa dla amd64 i arm64 z ich `SHA256SUMS`, w [wydaniach](https://github.com/ansibleforms/runner/releases) ansibleforms/runner. Jego zmiany są w jego [changelogu](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Runner działa z każdym kontrolerem o tym samym kontrakcie gniazda, niezależnie od jego wydania.
