---
layout: default
title: Kilka runnerów
parent: Runner AnsibleForms
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Kilka runnerów
{: .no_toc }

Ile zadań uruchamia runner, więcej runnerów i gdy któryś stanie lub padnie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Kilka zadań na jednym runnerze

Jeden runner uruchamia obok siebie do [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooków, domyślnie 10 (`0` oznacza brak limitu). Zadanie dla pełnego runnera nie zostaje przejęte. W trybie gniazda kontroler go nie wysyła, dopóki ostatni raport stanu runnera nie pokazuje wolnego miejsca, a runner, który jest pełny lub się zatrzymuje, odpowiada `refused` jako zajęty; w trybie bazy danych runner odpowiada `503`. W obu przypadkach kontroler zapisuje raz w wyniku `Waiting for a free slot on runner <name>` i oferuje zadanie ponownie co 10 sekund, najwyżej przez [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (domyślnie 60). Potem zadanie kończy się błędem *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Zadanie przerwane w trakcie oczekiwania kończy się jako `aborted`, nigdy nie docierając do runnera.

---

## Kilka runnerów

Kontroler sam nie rozkłada zadań na runnery: każde zadanie trafia do jednego runnera, tego wskazanego przez formularz albo domyślnego. Więcej kontenerów runnera pomaga na dwa sposoby:

* **Jako osobne runnery** : każdy ma własne `RTE_NAME` i własny wpis w **Połączenia > Runnery**: prosi o dołączenie, a admin go zatwierdza, albo przedstawia token dołączenia (zobacz [Prośba o dołączenie](../runners/list.html#asking-to-join)). Formularz wybiera jeden przez `runner: <name>`, np. runner z kolekcjami VMware albo runner w innej strefie sieci; pozostałe działają na domyślnym runnerze
* **Jako repliki za jednym adresem** (tylko tryb bazy danych) : kilka kontenerów runnera z tym samym `RTE_URL` i tym samym `RTE_TOKEN`, np. pody za Service Kubernetes, współdzieli jeden runner, a adres rozkłada na nie wywołania. Pełna replika odpowiada `503`, a następna próba może trafić na inną. Kontroler śledzi zadanie przez bazę danych, więc nie ma znaczenia, która replika odpowiada na wywołania o jego status

W trybie gniazda (zobacz [Tryby](modes.html)) wpis w **Połączenia > Runnery** trzyma jedno gniazdo, do jednego runnera: drugi runner, który loguje się tym samym `RTE_NAME`, przejmuje gniazdo od pierwszego. Daj każdemu runnerowi własną nazwę i pozwól formularzom wybierać między nimi przez `runner:`.

Każdy runner w trybie bazy danych zapisuje sygnał życia w bazie danych co 10 sekund, a taki, który sam się rejestruje, sprawdza swój wiersz runnera co 30 sekund. Dla runnera w trybie gniazda sygnał życia co 20 sekund zapisuje za niego węzeł kontrolera, który trzyma jego gniazdo, dopóki gniazdo jest otwarte. Strona **Stan** wyświetla każdy runner z jego wersją. Worker usuwa wpis, który runner w trybie bazy danych sam zarejestrował, gdy ten runner nie zapisał sygnału życia przez 10 minut, a gdy domyślny jest takim wpisem, którego runner się zatrzymał, następny runner, który sprawdzi, przejmuje rolę domyślnego. Runner z config seed, dodany ręcznie lub dołączony przez gniazdo, nigdy nie jest usuwany w ten sposób.

---

## Gdy runner się zatrzyma lub padnie

**Gdy runner się zatrzymuje.** Po `SIGTERM` (`docker stop`, aktualizacja krocząca, zmniejszenie skali) runner przestaje przyjmować zadania: `/ready` odpowiada `503`, a nowe zadanie jest odrzucane jako zajęte (`503` w trybie bazy danych), więc kontroler czeka albo, w trybie bazy danych, adres wysyła je do innej repliki. Działające playbooki dostają [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) na zakończenie, domyślnie 25, po czym runner kończy działanie. **Gdy runner pada.** Zabity runner Node (brak pamięci, utracony węzeł, koniec limitu czasu zatrzymania) zabiera ze sobą swoje playbooki: nic nie przenosi ich do innego runnera i nic nie uruchamia ich ponownie. Ich zadania są kończone jako `abandoned`, przez sam runner albo przez kontroler, gdy wraca pod tym samym id, które zrestartowany kontener zachowuje (`rte-<hostname>-<port>`), albo przez worker, gdy sygnał życia runnera ma dwie minuty w trybie bazy danych lub [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) w trybie gniazda (domyślnie 60). Playbook, który zachował [punkty kontrolne](../jobs/pausing.html#resuming-after-a-runner-restart), jest zamiast tego wstrzymywany. Zanim uruchomisz playbook ponownie, sprawdź na zarządzanych hostach, co zrobił.

[Runner](runner/) w Go uruchamia swoje zadania we własnych kontenerach, które działają dalej bez niego: po restarcie odnajduje je i czyta dalej tam, gdzie skończył. Zabity kontener zadania kończy swoje zadanie jako `abandoned` w ten sam sposób.

**Gdy runner nie działa.** W trybie gniazda nowe zadanie dla niego czeka na jego gniazdo, do `RTE_QUEUE_MINUTES` i jeszcze jednej minuty, a potem kończy się błędem *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. W trybie bazy danych kończy się błędem od razu, z *the runner at ... is unreachable*, chyba że pod jego adresem odpowie inna replika.
