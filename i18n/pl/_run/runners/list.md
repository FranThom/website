---
layout: default
title: Dodawanie runnera
parent: Runnery
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Dodawanie runnera
{: .no_toc }

Kto może dodać runner, lista i zatwierdzanie runnera proszącego o dołączenie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Kto może go dodać

Runner otrzymuje poświadczenia każdego zadania, które uruchamia, więc runnerami zarządza tylko rola **admin**. Admin dodaje, zmienia, włącza, wyłącza i usuwa runnery oraz zatwierdza lub odrzuca runner, który poprosił o dołączenie. Użytkownicy z dostępem do ustawień je widzą i mogą je testować, ale nie mogą ich zmieniać. Runner zadeklarowany w [config seed](../seed/) jest na swojej stronie tylko do odczytu: zmień go zamiast tego w pliku seed.

---

## Lista

Strona w **Połączenia > Runnery** wyświetla każdy runner z tymi kolumnami:

| Kolumna | Znaczenie |
|---|---|
| Włączony | Czy przyjmuje zadania. Wyłączony runner nie dostaje żadnych zadań, nawet jako domyślny dla swojego typu. |
| Nazwa | Jak odwołują się do niego formularze, przez `runner: <name>`. |
| Typ | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck lub Jenkins. Domyślny runner swojego typu ma po nim pigułkę **Domyślne**. |
| Opis | Do czego służy. |

**Kolumny** dodaje dwie kolejne, domyślnie wyłączone: **Tryb**, czyli tryb runnera AnsibleForms (Wychodzący, Przychodzący lub Baza danych (przestarzały), zobacz [Tryby](../rte/modes.html)), oraz **Połączenie**, czyli czy węzeł kontrolera trzyma gniazdo do runnera w trybie gniazda: **Połączony** lub **Niepołączony**.

Od wersji 7.3.0 runnery czekające na zatwierdzenie nie są na liście, tylko w powiadomieniu nad nią, zobacz [Zatwierdzanie runnera](#approving-a-runner). **Dodaj runner** otwiera okno w krokach: **Runner** (nazwa i opis), **Typ** i **Poświadczenia**. Runner AnsibleForms ma po **Typ** dwa kolejne: **Tryb** (Wychodzący, domyślny dla nowego, Przychodzący lub Baza danych (przestarzały)) i **Obraz**, obraz, który uruchamia jego kontener, aby go z niego uruchomić. W kroku **Typ** każdy produkt ma podpowiedź: podpowiedź AnsibleForms brzmi *Własny runner AnsibleForms, dla playbooków i workflowów*. Wiersz otwiera własną stronę runnera, a jego menu oferuje:

| Akcja | Co robi |
|---|---|
| Edytuj | Otwiera jego stronę |
| Testuj połączenie | Sprawdza, czy odpowiada i akceptuje swoje poświadczenie, zobacz [Testuj połączenie](runner-page.html#test-connection) |
| Włącz, Wyłącz | Włącza go lub wyłącza, zależnie od stanu |
| Zmień poświadczenia | Otwiera kartę Poświadczenia na jego stronie |
| Usuń | Usuwa go |

---

## Domyślny i Włączony

Domyślny runner każdego typu to miejsce, w którym działają formularze tego typu, gdy nie wskazują żadnego runnera:

| Domyślny dla | Gdzie działają te formularze, gdy nie wskazują runnera |
|---|---|
| Formularze playbooków i workflowy | Formularze `ansible` i workflowy, na runnerze AnsibleForms |
| Formularze AWX, AAP i Ascender | Formularze `awx`, `aap` i `ascender`, na runnerze AWX |
| Formularze Semaphore | Formularze `semaphore` |
| Formularze Rundeck | Formularze `rundeck` |
| Formularze Jenkins | Formularze `jenkins` |

Pierwszy runner danego typu staje się domyślnym, więc pojedynczy runner na typ nie wymaga dodatkowego kroku. Aby ustawić inny runner jako domyślny, włącz przełącznik **Domyślne** na jego stronie (zobacz [Ustawienia runnera](runner-page.html)).

Wyłączony runner zostaje na liście ze swoimi ustawieniami, ale nie trafia do niego żadne zadanie, także jako domyślnego dla swojego typu. Zadanie dla niego kończy się błędem *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Włączaj go i wyłączaj przez **Włącz** lub **Wyłącz** w menu jego wiersza albo przełącznikiem **Włączony** na jego stronie. Nowy runner jest włączony, a runnery istniejące przed wersją 7.3.0 są po aktualizacji włączone. [Config seed](../seed/example.html) może wyłączyć runner przez `enabled: false`.

---

## Prośba o dołączenie

Od wersji 7.3.0 runner AnsibleForms w trybie gniazda (`outbound` lub `inbound`), którego kontroler jeszcze nie zna, prosi o dołączenie. Zgłasza się z własnym `RTE_TOKEN` i swoim `RTE_NAME`: runner wychodzący przy pierwszym połączeniu z kontrolerem, przychodzący w swoim jednym wywołaniu rejestracji. Bez tokenu dołączenia kontroler wtedy:

1. Zapisuje `RTE_TOKEN` runnera w nowym poświadczeniu typu AnsibleForms o nazwie `<name>-rte` (z dodaną liczbą, gdy ta nazwa jest zajęta), a dla runnera przychodzącego także jego adres, `RTE_URL`
2. Dodaje runner nazwany według `RTE_NAME`, typu AnsibleForms, w jego trybie, logujący się tym poświadczeniem, oznaczony jako **Czeka na zatwierdzenie** i wyłączony. Jego opis podaje host, z którego przyszła prośba

Runner wychodzący pozostaje połączony, gdy czeka, ale nie dostaje żadnych zadań. Kontroler nie łączy się z przychodzącym, dopóki nie zostanie zatwierdzony. Oba zapisują w dzienniku, że czekają na zatwierdzenie przez admina w **Połączenia > Runnery**, z odciskiem swojego tokenu.

Runner przychodzący z `RTE_URL` w postaci `https://` wysyła też swój certyfikat, gdy prosi o dołączenie, a kontroler go przypina: od tej pory kontroler łączy się z tym runnerem tylko wtedy, gdy przedstawia on ten sam certyfikat, więc samopodpisany działa bez CA (zobacz [Przychodzący](../rte/modes.html#inbound)).

Naraz na zatwierdzenie może czekać najwyżej 20 runnerów: kolejne są odrzucane, dopóki część nie zostanie zatwierdzona lub odrzucona. Prośbę, której nikt nie obsłuży w ciągu 24 godzin, worker usuwa razem z jej poświadczeniem.

Runner nazwany tak jak runner, który kontroler już zna, ale z innym tokenem, jest odrzucany i nie prosi o dołączenie. Daj mu token tego runnera albo usuń runner, żeby poprosił o dołączenie. [Token dołączenia](#join-tokens) pomaga tylko wtedy, gdy ten runner nadal czeka na zatwierdzenie.

---

## Zatwierdzanie runnera

Runnery czekające na zatwierdzenie znikają z listy w **Połączenia > Runnery** i trafiają do pomarańczowego powiadomienia nad nią, np. **2 Runnery czekają na zatwierdzenie**, z wierszem dla każdego runnera: jego nazwą, hostem, adresem IP, trybem, adresem i odciskiem. Dzwonek w nagłówku je liczy, dla użytkowników, którzy widzą runnery (zobacz [dzwonek](../jobs/#the-jobs-page)). Kliknięcie powiadomienia otwiera okno **Rozpatrz zatwierdzenie** dla każdego runnera po kolei; kliknięcie nazwy otwiera tylko ten jeden. Jego strona pokazuje te same informacje w żółtym polu, **Ten runner poprosił o dołączenie**. Zanim go zatwierdzisz, sprawdź, czy to runner, który sam uruchomiłeś:

| Pole | Co pokazuje |
|---|---|
| Odcisk | Pierwsze 8 cyfr szesnastkowych SHA-256 jego `RTE_TOKEN`, jako `abcd-ef12`. Runner zapisuje go przy starcie, a [instalator](../installation/installer.html#a-runner) wypisuje go na końcu. Musi być taki sam |
| Odcisk certyfikatu | W oknie, dla runnera przychodzącego przez HTTPS: pierwsze 8 cyfr szesnastkowych SHA-256 certyfikatu, który przypina kontroler (jego bajtów DER), jako `abcd-ef12`. Runner zapisuje go przy starcie, a [instalator](../installation/installer.html#a-runner) wypisuje go na końcu. Musi być taki sam |
| Host | Host, na którym działa |
| Adres IP | Adres, z którego wywołał kontroler |
| Tryb | Wychodzący lub Przychodzący |
| Uri | Adres runnera przychodzącego, pod który łączy się kontroler |
| Wersja | Jego wydanie |
| Poproszono | Kiedy poprosił o dołączenie |

**Zatwierdź** i **Odrzuć**, w oknie lub w polu na jego stronie, rozstrzygają:

| Akcja | Co się dzieje |
|---|---|
| Zatwierdź | Runner jest włączany i od teraz przyjmuje zadania. Staje się domyślnym dla swojego typu, gdy takiego nie ma |
| Odrzuć | Runner jest usuwany razem z poświadczeniem, a jego gniazdo jest zamykane. Może ponownie poprosić o dołączenie; wtedy znów czeka na zatwierdzenie |

Tylko admin zatwierdza lub odrzuca runner.

---

## Tokeny dołączenia

Token dołączenia od razu zatwierdza runner, dla instalacji bez nadzoru: runner uruchomiony z [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) albo zainstalowany z opcją `--join` instalatora przedstawia go raz i jest dodawany jako włączony, bez czekania. Tokeny dołączenia nie mają strony w interfejsie: admin tworzy je przez [REST API](../api/), pod `/api/v2/runner`:

| Wywołanie | Co robi |
|---|---|
| `POST /api/v2/runner/jointoken` | Tworzy token dołączenia. Ciało zawiera jego `name` i opcjonalnie `expiresInHours` (brak: nigdy nie wygasa) oraz `maxUses` (brak: dowolna liczba runnerów) |
| `GET /api/v2/runner/jointoken` | Wyświetla tokeny dołączenia, od najnowszego, z ich użyciami i informacją, czy nadal są ważne; nigdy samych tokenów |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Unieważnia go: nie dodaje już żadnego runnera i zostaje na liście |
| `DELETE /api/v2/runner/jointoken/<id>` | Usuwa go |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

Odpowiedź zawiera token, który zaczyna się od `afj_`, ten jeden raz: przechowywany jest tylko jego SHA-256. Runner, który go przedstawi, dostaje to samo poświadczenie i runner co taki, który [prosi o dołączenie](#asking-to-join), włączony, a jego opis wskazuje token dołączenia. Od tej pory runner loguje się własnym tokenem, więc token dołączenia może wygasnąć lub zostać unieważniony bez wpływu na niego. Unieważnienie lub usunięcie tokenu dołączenia zostawia runnery, które dodał.

Token dołączenia nigdy nie daje zatwierdzonemu runnerowi nowego tokenu. Gdy runner AnsibleForms o tej nazwie już istnieje:

| Runner | Co się dzieje |
|---|---|
| Czeka na zatwierdzenie | Dostaje nowy token w swoim poświadczeniu i nadal czeka na zatwierdzenie przez admina |
| Jest zatwierdzony | Odrzucenie z `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. Token dołączenia nie zostaje zużyty |
| Pochodzi z [config seed](../seed/) | Odrzucenie: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Runner zainstalowany ponownie z nowym tokenem loguje się więc tokenem ze swojego poświadczenia albo admin zmienia ten token w **Połączenia > Poświadczenia**, albo usuwa runner, żeby dołączył jako nowy.

---

## Rejestracja w trybie bazy danych

Runner Node w trybie bazy danych, przestarzałym od wersji 7.3.0, domyślnie sam się rejestruje, pod swoim `RTE_URL`, a w przeciwnym razie pod własnym adresem i portem. Worker usuwa taki runner, gdy nie zapisał sygnału życia przez 10 minut. Runner dodany ręcznie, przez config seed lub przez runner w trybie gniazda nigdy nie jest usuwany w ten sposób. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), który włącza lub wyłącza tę rejestrację, jest przestarzały w 7.3.0 razem z trybem bazy danych: runner w trybie gniazda prosi o dołączenie albo dołącza tokenem dołączenia. Aby w międzyczasie samemu zarządzać takimi runnerami, uruchom runner z `RTE_REGISTER=0` i dodaj go tutaj z typem AnsibleForms, trybem **Baza danych (przestarzały)** i poświadczeniem AnsibleForms z jego adresem i tym samym tokenem. Aby przenieść go do trybu gniazda, zobacz [Tryby](../rte/modes.html#database-deprecated).
