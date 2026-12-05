---
layout: default
title: Skalowanie
parent: Środowisko produkcyjne
nav_order: 4
translated_from: 0e20314a45328f50a54861741bd05c614de0fda0
---

# Skalowanie
{: .no_toc }

Kilka węzłów kontrolera i worker, obok jednego lub kilku runnerów
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Role

Każdy kontener AnsibleForms uruchamia ten sam kod serwera, a [`AF_ROLE`](../customization/server.html#env_AF_ROLE) decyduje, co robi:

| `AF_ROLE` | Obraz | Uruchamia | Ile |
|---|---|---|---|
| `all` (nieustawiona) | `ansibleforms` | Interfejs WWW i API kontrolera oraz worker w jednym procesie: domyślnie | 1 |
| `controller` | `ansibleforms` | Interfejs WWW i API | Ile chcesz, za load balancerem |
| `worker` | `ansibleforms` | Pracę w tle: schemat bazy danych i jego aktualizacje, config seed, harmonogramy, nocną kopię zapasową, synchronizacje repozytoriów i porządki | Jeden pracuje; kolejne czekają i przejmują pracę |
| `rte` | `ansibleforms-rte-full` (lub `-rte-core`, `-rte-base`) | Przestarzały [runner Node](../rte/run.html): playbooki, w jego własnym kontenerze | Ile chcesz |

Najmniejsza instalacja to jeden kontener bez `AF_ROLE` obok jednego runnera: tak działają [projekt Docker Compose](../installation/docker-compose.html) i [chart Helm](../installation/kubernetes.html). Każda inna wartość `AF_ROLE` zatrzymuje proces przy starcie.

Do wersji 7.7 rola `controller` nazywała się `app`. Od wersji 7.8.0 `AF_ROLE=app` jest przestarzałe i zostanie usunięte w 8.0: nadal działa jako `controller`, z ostrzeżeniem w dzienniku przy starcie, a węzeł zachowuje nazwę `app-`, więc po aktualizacji znów odnajduje swoje zadania.

---

## Runner

Runner, który uruchamia playbooki, ma własną sekcję: [Runner AnsibleForms](../rte/runner/). Własnym runnerem AnsibleForms jest Runner, w Go, osobny produkt z własnym obrazem (`ansibleforms-rte-runner`), a nie rola tego serwera. Uruchamia każde zadanie w osobnym kontenerze, w Kubernetes w podzie, z obrazu [środowiska uruchomieniowego](../runtime-environments.html), więc CPU i pamięć zadań są zużywane na jego hoście kontenerów lub w klastrze, a nie w kontenerze runnera. Sekcja opisuje [jego tryby](../rte/modes.html), [kilka runnerów](../rte/several.html), [inne centrum danych](../rte/another-datacenter.html) oraz [runner Node](../rte/run.html), przestarzałą rolę `rte` z tabeli wyżej, która uruchamia każdy playbook we własnym kontenerze.

---

## Kilka węzłów kontrolera

Aby obsłużyć więcej użytkowników albo przetrwać utratę jednego węzła, podziel go na węzły `controller` za load balancerem i `worker`.

### Co współdzielą węzły
{: .no_toc }

Węzły uzgadniają się ze sobą przez bazę danych i współdzielony wolumen:

* **Baza danych** : zadania, blokada workera, blokada projektanta, lista węzłów, dzierżawy runnerów (który węzeł kontrolera trzyma gniazdo każdego runnera) i powiadomienia o zmianach, które utrzymują aktualność pamięci podręcznych każdego węzła. Poświadczenie, runner lub harmonogram edytowany na jednym węźle obowiązuje na wszystkich w ciągu 5 sekund
* **Wolumen trwały** (`/app/dist/persistent`) : formularze, konfiguracja, repozytoria, przesłane pliki, kopie zapasowe i zarządzany `.env`. Każdy węzeł kontrolera i worker montują ten sam, do odczytu i zapisu
* **Folder ssh** (`/home/node/.ssh`) : klucz i znane hosty dla gita przez ssh; worker tworzy klucz przy pierwszym starcie
* **[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET)** : taki sam na każdym węźle kontrolera, inaczej token podpisany przez jeden węzeł zostanie odrzucony przez następny. Węzeł kontrolera odmawia startu bez niego
* **[`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET)** : taki sam na każdym węźle kontrolera i workerze, inaczej poświadczenia zapisanego przez jeden nie da się odczytać na innym. Runner w trybie gniazda nigdy go nie odczytuje; potrzebuje go tylko runner Node w przestarzałym trybie bazy danych, który sam się rejestruje

Daj też każdemu kontenerowi tego samego użytkownika bazy danych: czekający worker może zakończyć sesję martwego tylko wtedy, gdy jest to jego własna sesja.

### Blokada workera
{: .no_toc }

Naraz pracuje tylko jeden worker. Trzyma blokadę bazy danych `ansibleforms_worker`; gdy się zatrzyma, baza danych zwalnia blokadę, a czekający worker przejmuje ją w ciągu 10 sekund. Gdy host workera padnie bez pożegnania, baza danych mogłaby trzymać blokadę godzinami, więc czekający worker kończy tę sesję, gdy żaden worker nie zapisał sygnału życia przez dwie minuty, i przejmuje pracę.

Worker, który straci blokadę na rzecz innego, zatrzymuje się, a jego kontener uruchamia się ponownie jako czekający. Worker, którego start się nie powiódł, też się zatrzymuje, więc nigdy nie trzyma blokady, nic nie robiąc. Galera i replikacja grupowa nie współdzielą blokady między węzłami bazy danych: skieruj każdy worker na ten sam węzeł bazy danych.

### Zadania i węzły
{: .no_toc }

Każdy kontener nazywa się `<role>-<hostname>-<port>`, bez żadnych ustawień, a strona **Stan** wyświetla je wszystkie z ich rolą i wersją, informacją, który jest workerem, oraz ostrzeżeniem, gdy działają w różnych wersjach.

Zadanie działające na runnerze AnsibleForms należy do tego runnera i trwa dalej, gdy węzeł kontrolera, który je uruchomił, zniknie. Każde inne zadanie (zadanie szablonu na AWX lub innym runnerze, zadanie workflow lub kroki przestarzałego formularza wieloetapowego) należy do węzła kontrolera, który je uruchomił. Kontener, który się restartuje, kończy własne niezakończone zadania, a worker kończy zadania kontenera, który przestał odpowiadać przez dwie minuty, np. zastąpionego poda.

`SIGHUP` wysłany do dowolnego węzła ponownie stosuje [config seed](../seed/): węzeł kontrolera prosi o to worker.

### Aktualizacja
{: .no_toc }

Aktualizuj **najpierw worker**, potem węzły kontrolera. Worker łata schemat, a węzeł kontrolera nowej wersji czeka, aż schemat zostanie załatany, i zapisuje w dzienniku, na co czeka. Węzły kontrolera zaktualizowane jako pierwsze pozostają niegotowe, dopóki worker ich nie dogoni, a stare nadal obsługują ruch. Runnery mogą dołączyć w dowolnym momencie, o ile mówią tym samym kontraktem.

### Ograniczenia
{: .no_toc }

Kilka rzeczy pozostaje przy jednym węźle:

* **Asystent czatu** trzyma swoje rozmowy w pamięci jednego węzła kontrolera: użyj sticky sessions na load balancerze (nginx `ip_hash`) albo jednego węzła kontrolera
* **Dzienniki** zostają w każdym kontenerze. Ustaw [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) poza współdzielonym wolumenem, bo kilka procesów rotujących jeden plik gubi wiersze. Przeglądarka dziennika pokazuje dziennik węzła, który odpowiada, więc zbieraj dzienniki centralnie
* **Ustawienia** zmienione na stronach ustawień są zapisywane w zarządzanym `.env` na współdzielonym wolumenie i obowiązują na każdym węźle; te, które wymagają restartu, wymagają go na każdym węźle

---

## Przykładowy układ

Repozytorium docker ma kompletny punkt wyjścia w [scale](https://github.com/ansibleforms/docker/tree/main/scale):

| Usługa | Obraz | Rola |
|---|---|---|
| `db` | `mariadb:11` | Baza danych, z użytkownikiem, który ma uprawnienia tylko do schematu `AnsibleForms` |
| `controller1`, `controller2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=controller`, za load balancerem |
| `worker1`, `worker2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=worker`: drugi czeka i przejmuje pracę |
| `rte` | `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | [Runner Node](../rte/run.html), `RTE_MODE=inbound` i `RTE_FILES=local`: kontroler się z nim łączy |
| `lb` | `nginx:stable` | Terminuje HTTPS na porcie 8443 i rozkłada przeglądarki na węzły kontrolera przez `ip_hash` |

Runner `rte` i poświadczenie, którym się loguje (jego adres `http://rte:8000` i `RTE_TOKEN`), są zadeklarowane w [config seed](../seed/) `seed.yaml`, który worker stosuje przy każdym starcie; runner nie ustawia `RTE_URL` i nie jest publikowany na hoście.

Węzły kontrolera i workery współdzielą jeden `.env`, z użytkownikiem bazy danych, `ENCRYPTION_SECRET`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, `CONFIG_SEED_PATH`, `HTTPS=0` za load balancerem i `LOG_PATH` poza współdzielonym wolumenem. Runner nie ma `env_file`: dostaje tylko `RTE_TOKEN` z `compose.yaml`, więc nie zna hasła do bazy danych. Węzły kontrolera, workery i runner montują te same wolumeny trwały i ssh:

```bash
cp .env.example .env   # and fill in the secrets
docker compose up -d   # then https://localhost:8443
```

Usługa `rte` w przykładzie to wciąż przestarzały runner Node. Aby zamiast niego uruchomić Runner w Go, daj mu obraz `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` i gniazdo silnika kontenerów, jak pokazuje [Docker i Podman](../rte/runner/docker.html#docker-compose).
