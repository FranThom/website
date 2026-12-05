---
layout: default
title: Wstrzymywanie zadań
parent: Zadania
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Wstrzymywanie zadań
{: .no_toc }

Zatrzymaj działające zadanie między dwoma krokami i pozwól mu działać dalej później
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Od wersji 7.10.0 zadanie można wstrzymać i wznowić, a playbook przetrwa restart swojego runnera.

---

## Co robi wstrzymanie

Wstrzymanie nigdy nie przerywa zadania w połowie: to, co działa, kończy się, a zadanie czeka przed następnym krokiem.

| Zadanie | Wstrzymuje się | W czasie wstrzymania |
|---|---|---|
| Playbook na runnerze AnsibleForms | Przed następnym taskiem | Jego proces czeka, żywy, i zajmuje miejsce na swoim runnerze |
| Workflow | Gdy działające węzły się skończą, przed następnym węzłem | Nic nie działa; wznowi go dowolny węzeł kontrolera |

Workflow wstrzymuje się w całości: węzeł z playbookiem kończy go, a żaden węzeł nie jest wstrzymywany sam.

Inne zadania nie mogą się wstrzymać i oferują tylko **Przerwij**:

* zadania AWX, AAP i Ascender, a także Semaphore, Rundeck i Jenkins;
* zadanie multistep (przestarzałe).

Wyjście podaje `Paused by` i `Resumed by` z użytkownikiem, a czas trwania pomija czas wstrzymania.

---

## Kto może wstrzymać zadanie

Wstrzymywanie i wznawianie wymagają tych samych uprawnień co przerwanie, bez własnej opcji roli:

| Użytkownik | Może wstrzymywać i wznawiać |
|---|---|
| Właściciel zadania | Swoje własne zadania |
| Administrator (rola `admin`) lub opcja roli `manageAllJobs` | Każde zadanie |

`showAllJobLogs` pokazuje zadania innych użytkowników, ale nie pozwala ich wstrzymać.

---

## Wstrzymywanie i wznawianie

Zadanie, które można wstrzymać, ma pomarańczowy przycisk na stronie, między **Uruchomione** a **Przerwij**, i w formularzu:

* **Wstrzymaj po bieżącym tasku** dla playbooka;
* **Wstrzymaj po bieżącym kroku** dla workflow.

Po żądaniu przycisk pokazuje **Zażądano pauzy**, aż zadanie dojdzie do wstrzymania. Ma ono wtedy stan `paused`, jego czas stoi, a jego strona otwiera się na końcu wyjścia, z pomarańczowym **Wznów** i polem **Czas wstrzymania**.

Wiersz tytułu strony zadania oferuje też **Wstrzymaj zadanie** i **Wznów zadanie**. W API są to `POST /api/v2/job/{id}/pause` i `POST /api/v2/job/{id}/resume`; wznowienie wysłane przed dojściem do pauzy cofa ją.

---

## Lista Wstrzymane

Menu **Zadania** pokazuje je w **Bieżące** jako **Wstrzymane** (`/jobs/paused`), z pomarańczowym licznikiem, gdy jakieś czeka. Zaznaczone zadania wznawia się razem przyciskiem **Wznów** albo przerywa przyciskiem **Przerwij**, który najpierw pyta. Menu wiersza (⋮) wstrzymanego zadania oferuje też **Wznów** i **Przerwij**, a kliknięcie otwiera jego stronę.

---

## Limit czasu wstrzymania

Zadanie wstrzymane zbyt długo jest przerywane: wstrzymany playbook zajmuje miejsce na runnerze, pamięć i połączenia.

| Ustawienie | Domyślnie | Co ustawia |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Godziny, przez które zadanie może być wstrzymane; `0` nigdy nie przerywa |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Kiedy działa sprawdzenie |

[Proces systemowy](system-tasks.html) **Przerwij wygasłe pauzy zadań** co 5 minut sprawdza wstrzymane zadania i przerywa te, które przekroczyły limit, co podaje ich wyjście. Limit ustawia się w **Ustawienia > System > Ogólne**, na karcie **Zadania**.

---

## Wznawianie po restarcie runnera

Playbook zapisuje punkty kontrolne w trakcie działania, aby restart jego runnera nie kończył go jako porzuconego. Po każdym tasku runner zapisuje facts każdego hosta, zarejestrowane wyniki, wartości `set_fact` i `include_vars` oraz pierwszy niedokończony task, zaszyfrowane w bazie danych, nigdy niepokazywane i usuwane po zakończeniu zadania.

Gdy runner wrócił po restarcie bez playbooka, zadanie jest wstrzymywane zamiast porzucone, a wyjście mówi, gdzie stanęło. **Wznów** uruchamia je od pierwszego niedokończonego taska, z jego facts i zmiennymi, bez nieudanych hostów.

Playbook dobrze się wznawia, gdy:

* każdy task ma `name` bez Jinja, którego nie używa żaden inny task playbooka;
* używa `import_tasks` i `import_role`, bez `include_tasks`, `include_role`, `add_host` czy `group_by`;
* taski są idempotentne: task działający przy zatrzymaniu runnera rusza znów na każdym hoście;
* jego plays działają ze strategią `linear`, bez `serial` i `vars_prompt`.

Wznowienie jest odrzucane tam, gdzie nic nie da się odtworzyć, np. w bloku z `rescue` lub `always`, albo gdy powiadomiony handler jeszcze nie zadziałał. Strona ukrywa wtedy **Wznów**, wyjście podaje powód, a zostaje tylko **Przerwij**.

---

## Które runnery mogą wstrzymywać

Wstrzymanie playbooka wymaga runnera w wersji 7.10.0 lub nowszej, a jego punkty kontrolne runnera w trybie gniazda:

| Runner | Wstrzymanie i wznowienie | Wznowienie po restarcie |
|---|---|---|
| [Runner Node](../rte/run.html), tryb `outbound` lub `inbound` | Tak | Tak |
| Runner Node, przestarzały tryb `database` | Tak | Nie: zadanie kończy się jako porzucone |
| [Runner](../rte/runner/#pause-and-resume) w Go | Tak, na Docker, Podman i Kubernetes | Tak |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Nie | Nie |

Na Kubernetes zadania, które Runner uruchomił przed aktualizacją do 7.10.0, nie można wstrzymać: zapisuje on pauzę w logu, a zadanie działa dalej. Playbook uruchomiony przed 7.10.0 nie ma punktów kontrolnych i nie może zostać wznowiony po restarcie.
