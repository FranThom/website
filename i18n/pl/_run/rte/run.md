---
layout: default
title: Runner Node
parent: Runner AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# Runner Node
{: .no_toc }

Runner w Node.js: przestarzały, usunięty w 8.0 razem z trybem bazy danych
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów: runner Node działa przez całą serię 7.x, ale nowy runner to [Runner](runner/) w Go, każde zadanie w kontenerze.

---

## Czym jest

Runner Node to kontroler uruchomiony z `AF_ROLE=rte`, obok pythona i ansible, bez interfejsu WWW. To pierwszy runner AnsibleForms 7 i jedyny, który mówi przestarzałym trybem bazy danych. Jego obraz jest samym środowiskiem uruchomieniowym: jednym z [publikowanych obrazów](images.html), `ansibleforms-rte-base`, `-core` lub `-full`, albo zbudowanym na nich, a każdy playbook działa w jego kontenerze jako proces potomny. Jest przestarzały i zostanie usunięty w 8.0 razem z trybem bazy danych.

---

## Jak uruchamia zadanie

Runner Node to kontener, który uruchamiasz sam, obok kontrolera lub w innej sieci: AnsibleForms nigdy go nie tworzy. Poniżej opisano, co współdzieli z kontrolerem i co dzieje się w nim od chwili uruchomienia formularza, aż proces playbooka zniknie:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Jak runner Node uruchamia playbook</title>
<desc id="afr-desc">Na hoście kontenerów lub w klastrze Kubernetes, oba zarządzane przez operatora, kontener kontrolera i jeden lub więcej kontenerów runnera Node utrzymują każdy po jednym WebSockecie między sobą, otwieranym przez kontroler (przychodzący) lub przez runner (wychodzący). Tylko kontroler rozmawia z bazą danych. 1: przeglądarka uruchamia formularz w kontrolerze. 2: kontroler zapisuje zadanie w bazie danych, wybiera runner i pieczętuje dla niego sekrety zadania. 3: kontroler wysyła zadanie przez gniazdo. 4: runner je przejmuje i pobiera pliki zadania, ze swojej pamięci podręcznej lub z kontrolera. 5: runner uruchamia ansible-playbook jako proces potomny, jeden na zadanie, do RTE_MAX_JOBS. 6: playbook łączy się z zarządzanymi hostami. 7: runner zapisuje wynik, zdarzenia i zakończenie w swoim spoolu i wysyła je przez gniazdo; kontroler zapisuje je w bazie danych i potwierdza odbiór. 8: przeglądarka śledzi zadanie przez kontroler. Wolumen kontrolera jest montowany w runnerze tylko przy RTE_FILES=local.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2} .afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8} .afr-solid{fill:var(--body-background-color)} .afr-back{stroke-opacity:.45} .afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5} .afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1} .afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1} .afr-opt{stroke-dasharray:5 4} .afr-t{fill:currentColor;font-size:13px;font-weight:600} .afr-p{fill:currentColor;font-size:12px;font-weight:600} .afr-s{fill:var(--af-muted);font-size:11px} .afr-h{fill:var(--link-color);font-size:14px;font-weight:700} .afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none} .afr-ws{stroke:var(--link-color);stroke-width:2;fill:none} .afr-n{fill:var(--link-color)} .afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Host kontenerów lub klaster Kubernetes</text>
<text class="afr-s" x="181" y="61">zarządzany przez Ciebie; wychodzący runner może być w innej sieci</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Przeglądarka</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formularze, zadanie</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Kontroler</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">WWW, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runnery</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">pieczętują sekrety</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub runnerów</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">zapisuje, potwierdza</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Pliki zadania</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">w cache wg hasha</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">do RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">do potwierdzenia</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">jeden</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Zarządzane hosty</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, API</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Wolumen aplikacji</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooki, inwentarze</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">tylko RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">tylko dla kontrolera</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

Diagram pokazuje jedno gniazdo na runner, niezależnie od tego, która strona je otworzyła: kontroler łączy się z runnerem przychodzącym, runner wychodzący łączy się z kontrolerem (zobacz [Tryby](modes.html)). Gdy gniazdo jest otwarte, te same komunikaty płyną w obie strony, a bazę danych czyta i zapisuje tylko kontroler.

**Co jest w środku.** Jeden kontener, z tym, co potrzebne do uruchomienia playbooka, i niczym więcej:

* **Serwer** : ten sam serwer Node.js co kontroler, uruchomiony z `AF_ROLE=rte` (ustawionym w obrazie) pod `tini`
* **Pominięte** : interfejs WWW, logowanie, harmonogram, worker i wszystkie moduły bazy danych, których ta rola nie ładuje
* **Na czym nasłuchuje** : na swoim `PORT` (`8000`): `/live` i `/ready` dla sond oraz `/metrics` dla Prometheus, a w trybie przychodzącym gniazdo, z którym łączy się kontroler, `/rte/v1/socket`. Runner wychodzący nie przyjmuje żadnego połączenia od kontrolera
* **Python i ansible** : dostarczane przez wybraną warstwę obrazu (zobacz [Obrazy RTE](images.html#the-rte-images))
* **Użytkownik** : serwer i każdy playbook działają jako `node` (uid 1000), nigdy jako root

**Co współdzieli z kontrolerem.** Swój token, a przy `RTE_FILES=local` pliki kontrolera. Przy `RTE_FILES=transfer`, domyślnym, playbooki i inwentarze przychodzą z każdym zadaniem, a runner nie potrzebuje współdzielonego dysku:

| Współdzielone z kontrolerem | Co runner z tym robi |
|---|---|
| `RTE_TOKEN` | Przedstawia go, gdy łączy się z kontrolerem (tryb wychodzący), lub sprawdza, gdy kontroler łączy się z nim (tryb przychodzący). Kontroler ma tę samą wartość w poświadczeniu AnsibleForms runnera, a sekrety zadania są nim pieczętowane |
| Wolumen trwały, `/app/dist/persistent`, tylko przy `RTE_FILES=local` | Folder playbooków ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) lub repozytorium playbooków sklonowane przez worker w [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), inwentarze ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) i repozytoria inwentarzy) oraz przesłane pliki. Runner zapisuje pliki extravars zadania w folderze playbooka, więc montuj go do odczytu i zapisu |
| Folder ssh, `/home/node/.ssh` | Klucz prywatny i `known_hosts`, których używają połączenia ssh playbooka: zamontuj folder kontrolera, zarządzany na jego stronach ustawień, albo daj runnerowi własny |

Runner niczego nie klonuje: repozytorium dociera do niego w plikach zadania lub na wolumenie współdzielonym z kontrolerem. Kolekcje, role i `ansible.cfg` pochodzą z obrazu, z folderów `/etc/ansible/collections`, `/etc/ansible/roles` i z `/etc/ansible/ansible.cfg`, gdy je tam zamontujesz (projekt Docker Compose to robi), albo z `ansible.cfg` obok playbooków.

**Życie zadania.** Poniższe numery to numery z diagramu, dla formularza playbooka uruchomionego z przeglądarki lub przez API:

1. **Uruchomienie** : kontroler sprawdza formularz i jego wartości, buduje extravars i zapisuje zadanie ze statusem `running`. Formularz z [zatwierdzeniem](../forms/approval.html) zatrzymuje się tutaj, dopóki zatwierdzający go nie zaakceptuje, i wcześniej nie trafia do żadnego runnera
2. **Wybór runnera** : kontroler bierze runner, który formularz wskazuje przez `runner: <name>`, a w przeciwnym razie domyślny runner AnsibleForms, i zapisuje jego nazwę w zadaniu. Rozwiązuje poświadczenia zadania z bazy danych lub [magazynu sekretów](../secret-stores/), jego login ansible i hasło vault, i pieczętuje je algorytmem AES-256-GCM kluczem wyprowadzonym z tokenu tego runnera i id zadania
3. **Przekazanie** : węzeł kontrolera, który trzyma gniazdo runnera, wysyła mu zadanie: extravars, opcje formularza, zapieczętowane sekrety i hashe plików zadania. Zadanie może uruchomić dowolny węzeł kontrolera; ten, który trzyma gniazdo, wysyła je w ciągu dwóch sekund. Pełny runner albo niepołączony sprawia, że zadanie czeka, do [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Przejęcie** : runner odpowiada `claimed` albo `refused`, gdy jest pełny, się zatrzymuje, nie może otworzyć sekretów lub zadanie przychodzi z innym [kontraktem](images.html#the-contract) niż jego własny. Przy `RTE_FILES=transfer` bierze playbooki i inwentarze ze swojej pamięci podręcznej według hasha, prosi kontroler o hash, którego nie ma, i rozpakowuje je w osobnym folderze zadania
5. **Start** : w folderze playbooka (plus `playbookSubPath` formularza, który musi istnieć) zapisuje dwa pliki: `extravars_<id>.json` z wartościami formularza i poświadczeniami oraz ukryty plik z loginem ansible. Następnie uruchamia `ansible-playbook` jako własny proces potomny, bez powłoki, we własnej grupie procesów, z `-e @` tymi plikami, jednym `-i` na każdy inwentarz oraz tagami, limitem, check, diff i szczegółowością formularza. Hasło vault trafia przez stdin, nigdy do pliku ani do wiersza poleceń, a proces działa jako `node` z odfiltrowanym środowiskiem (zobacz niżej)
6. **Wykonanie** : playbook łączy się z zarządzanymi hostami z kontenera runnera, przez ssh z kluczem i `known_hosts` z `/home/node/.ssh`, z `sshpass` dla logowania hasłem, albo przez API wywoływane przez jego moduły. To runner, a nie kontroler, musi do nich docierać
7. **Wynik i zakończenie** : runner grupuje stdout i stderr co pół sekundy lub co 64 KB, z zamaskowanymi poświadczeniami, i numeruje każdą paczkę. Każdy element zapisuje w spoolu zadania na swoim dysku, zanim go wyśle: wynik, zdarzenia, dziennik zadania z `.joblogs/job_log_<id>.log` (co 2 sekundy), start i zakończenie z końcowym statusem (`success`, `failed` lub `aborted`). Kontroler zapisuje każdy element raz i potwierdza go, a runner usuwa spool, gdy zakończenie zostanie zapisane. Po przekroczeniu [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bajtów na strumieniu (domyślnie 50 MB) nie wysyła już nic, a playbook działa dalej. Następnie kontroler wysyła [powiadomienia](../forms/notifications.html) formularza
8. **Śledzenie** : przeglądarka nigdy nie komunikuje się z runnerem: strona formularza co 2 sekundy ponownie odczytuje zadanie przez kontroler, a strona Zadania śledzi je na żywo, w miarę jak kontroler zapisuje kolejne elementy

**Zerwane gniazdo.** Playbook działa dalej. Runner łączy się ponownie (tryb wychodzący) albo węzeł kontrolera łączy się z nim ponownie (tryb przychodzący) i wysyła ponownie to, czego kontroler nie potwierdził: kontroler pomija to, co już zapisał, więc żaden wiersz nie ginie ani nie jest zapisany dwukrotnie. Działa to, dopóki gniazdo wróci w ciągu [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), domyślnie 60: kontroler zapisuje sygnał życia runnera tylko wtedy, gdy jego gniazdo jest otwarte, a gdy ten sygnał jest starszy, worker kończy działające zadania runnera jako porzucone, nawet jeśli ich playbooki nadal działają, i wstrzymuje te, które zachowały [punkty kontrolne](../jobs/pausing.html#resuming-after-a-runner-restart). Trzymaj spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) na wolumenie, żeby zrestartowany runner nadal wysłał to, co zachowało. Playbook, który działał, gdy jego runner się zrestartował, nie może kontynuować: kontroler kończy jego zadanie jako porzucone, gdy runner wraca bez niego.

**Przerwanie.** Przerwanie ustawia flagę przerwania zadania, a węzeł kontrolera, który trzyma gniazdo runnera, w ciągu dwóch sekund wysyła `cancel`. Runner wysyła `SIGTERM` do grupy procesów playbooka, więc `ansible-playbook` i każdy fork, który uruchomił, zatrzymują się razem, a zadanie kończy się jako `aborted`. Anulowanie, które dotrze przed swoim zadaniem, jest przechowywane przez minutę, a zadanie startuje wtedy już przerwane.

**Sprzątanie.** Gdy tylko proces się zakończy, niezależnie od wyniku, runner usuwa oba pliki extravars (formularz z `keepExtravars` zachowuje widoczny, nigdy ukryty), plik artefaktów w `/tmp`, plik dziennika zadania i osobny folder plików zadania. Zakończenie jest zapisywane raz: drugi zapisujący, np. kontroler oznaczający jako nieudane zadanie, które runner już zakończył, niczego nie zmienia.

**Jeden proces na zadanie, a nie jeden kontener na zadanie.** AWX i AAP przy każdym zadaniu uruchamiają nowy pod lub kontener z obrazu execution environment. Runner Node niczego nie uruchamia: jego kontener już działa, a każde zadanie jest w nim procesem potomnym. Zadanie startuje bez pobierania obrazu i planowania poda, a AnsibleForms nie potrzebuje żadnych uprawnień do Twojego silnika kontenerów ani klastra. W zamian playbooki działające na jednym runnerze Node dzielą jego CPU, pamięć, `/tmp`, folder domowy i pythona: daj kontenerowi wystarczająco zasobów na `RTE_MAX_JOBS` playbooków z ich forkami. Aby zmienić to, czego może używać playbook, zmień obraz, a nie zadanie.

---

## Ustawienia

To, czego potrzebuje runner, zależy od jego trybu (zobacz [Tryby](modes.html)). Każdy runner odczytuje te zmienne:

| Zmienna | Znaczenie |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Od wersji 7.3.0: `outbound` (łączy się z kontrolerem), `inbound` (kontroler łączy się z nim) lub `database` (przestarzały, domyślny w całej serii 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Token między kontrolerem a runnerem, co najmniej 16 znaków; bez niego runner odmawia startu |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Ile playbooków uruchamia naraz, domyślnie `10` (`0` oznacza brak limitu). Zadanie dla pełnego runnera czeka, aż jakiś playbook się zakończy |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Przy zatrzymaniu: jak długo czeka na działające playbooki, domyślnie `25`; te, które wtedy nadal działają, kończą się jako porzucone |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Odczytywane przez węzły kontrolera i worker, nie przez runner: jak długo zadanie czeka na pełny lub zatrzymujący się runner, domyślnie `60` |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | Folder playbooków i limit wyniku: odczytywane przez runner, więc ustaw je w jego środowisku |
| `LISTEN_HOST` | Od wersji 7.3.0: adres, na którym nasłuchuje, domyślnie każdy interfejs; `127.0.0.1`, gdy nic nie łączy się z nim z zewnątrz (runner wychodzący) |

Runner w trybie gniazda, `outbound` lub `inbound`, odczytuje też te zmienne, a nie odczytuje żadnych `DB_*` ani `ENCRYPTION_SECRET`:

| Zmienna | Znaczenie |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | Adres kontrolera, pod którym otwierają go ludzie, np. `https://forms.example.com`. Wychodzący: adres, z którym się łączy. Przychodzący: adres jego jednego wywołania rejestracji |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (domyślnie): certyfikat kontrolera musi być ważny. `0` akceptuje każdy, tylko wewnątrz jednej zaufanej sieci |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | Nazwa jego runnera, którą formularze wskazują przez `runner:`. Nieustawiona: jego id węzła, `rte-<hostname>-<port>`, które zmienia się z kontenerem: ustaw ją w produkcji |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Opcjonalny, tylko za pierwszym razem: token dołączenia, utworzony przez API, który od razu zatwierdza jego runner, zamiast czekać na admina (zobacz [Tokeny dołączenia](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | W trybie przychodzącym, gdy prosi o dołączenie: adres, pod który łączy się kontroler, np. `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (domyślnie): kontroler wysyła playbooki i inwentarze z zadaniem. `local`: działa z własnych zamontowanych folderów |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Gdzie wynik, zdarzenia i zakończenie każdego zadania czekają, aż kontroler je zapisze, domyślnie `<persistent>/rte-spool`: trzymaj to na wolumenie |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Przy `transfer`: gdzie przechowywane są foldery wysłane przez kontroler, domyślnie `<persistent>/rte-files` |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Przy `transfer`: ile mogą zajmować te foldery, domyślnie `1024`; najdawniej używane idą pierwsze, a `0` nie zachowuje żadnych |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Odczytywane przez kontroler, nie przez runner: największy folder, jaki wysyła przy `transfer`, domyślnie `512` |

`CONTROLLER_URL` i `CONTROLLER_TLS_VERIFY` są nowe w wersji 7.8.0: runner ze starszego wydania odczytuje `APP_URL` i `APP_TLS_VERIFY`. Stare nazwy są przestarzałe od wersji 7.8.0 i zostaną usunięte w 8.0. Runner nadal odczytuje starą nazwę, gdy nowa nie jest ustawiona, z ostrzeżeniem przy starcie, a gdy ustawione są obie, wygrywa nowa nazwa.

Na runnerze w trybie gniazda `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` i `RTE_CACHE_MB` można też ustawić na jego stronie runnera, na karcie Ustawienia: wartość tam wygrywa ze zmienną, która wtedy wypełnia tylko pole pozostawione puste (zobacz [Karta Ustawienia](../runners/runner-page.html#the-settings-tab)). Wartość spoza zakresu jest sprowadzana do swojego limitu, a runner mówi o tym przy starcie.

Runner w trybie bazy danych (przestarzałym) odczytuje zamiast tego ustawienia bazy danych i sam się rejestruje:

| Zmienna | Znaczenie |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Te same wartości co w kontrolerze: runner czyta swoje zadania z bazy danych i zapisuje tam ich wynik |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Adres, pod którym kontroler wywołuje runner, np. `http://rte:8000`. Runner jest nazywany od swojego hosta (`rte`), więc formularze mogą używać `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Przestarzałe w 7.3.0, razem z trybem bazy danych: runner w trybie gniazda dołącza zamiast tego tokenem dołączenia. `1` (domyślnie): runner przy starcie dodaje się w **Połączenia > Runnery**, a pierwszy staje się domyślnym runnerem. `0`: dodaj go tam sam albo w [config seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Ta sama wartość co w kontrolerze, potrzebna tylko do samodzielnej rejestracji (token runnera jest przechowywany w postaci zaszyfrowanej); pomiń ją przy `RTE_REGISTER=0` |

W trybie bazy danych, bez `RTE_URL`, runner rejestruje swój adres IP i port pod nazwą `rte-<hostname>-<port>`, które zmieniają się, gdy kontener zostanie odtworzony: ustaw `RTE_URL` w produkcji. Worker usuwa runner, który sam zarejestrował, 10 minut po jego ostatnim sygnale życia.

---

## Uruchom go

Runner uruchamia playbooki, więc potrzebuje swojego folderu ssh, z kluczem prywatnym i `known_hosts`, których używają playbooki, oraz trwałego folderu na swój spool i pliki wysyłane przez kontroler. Wybierz tryb:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Wychodzący</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Przychodzący</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Baza danych (przestarzały)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Uruchom runner na dowolnym hoście, który dociera do kontrolera, z własnym tokenem i nazwą, pod którą będzie widoczny na liście:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Łączy się z kontrolerem i prosi o dołączenie: **Połączenia > Runnery** pokazuje runner `rte-dmz` jako czekający na zatwierdzenie, a jego dziennik pokazuje odcisk jego tokenu. Sprawdź, czy rozpatrzenie pokazuje ten sam odcisk, a potem go **Zatwierdź** (zobacz [Zatwierdzanie runnera](../runners/list.html#approving-a-runner)): od tej pory dostaje zadania, logując się własnym `RTE_TOKEN`. Dla startu bez nadzoru dodaj `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, który od razu go zatwierdza. Nic nie musi docierać do tego hosta: nie publikuj żadnego portu. Na jego `PORT` nasłuchują tylko `/live`, `/ready` i `/metrics`, dla sond.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Uruchom runner tam, gdzie dociera do niego kontroler. Ten działa obok kontrolera i uruchamia playbooki z jego folderów (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Następnie daj kontrolerowi jego runner: w [config seed](../seed/) poświadczenie AnsibleForms i runner w trybie przychodzącym, który się nim loguje:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Albo dodaj te same dwa elementy ręcznie: poświadczenie w **Połączenia > Poświadczenia**, typ AnsibleForms, i runner w **Połączenia > Runnery**, typ AnsibleForms, tryb **Przychodzący**, z tym poświadczeniem. Aby zamiast tego runner poprosił o dołączenie, uruchom go z `CONTROLLER_URL` i `RTE_URL` i zatwierdź go w **Połączenia > Runnery** (zobacz [Przychodzący](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Przestarzałe od wersji 7.3.0 i usunięte w 8.0.0. Runner uruchamia playbooki z własnego dysku, więc zamontuj na nim też trwały wolumen kontrolera (playbooki, repozytoria, przesłane pliki) i jego folder ssh. Przykład Docker, z kontrolerem osiągalnym jako `ansibleforms` w tej samej sieci:

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Trzymaj runner przychodzący poza siecią publiczną: jego gniazdo odpowiada każdemu, kto ma token. `docker stop` czeka tylko 10 sekund, zanim zabije kontener, więc daj runnerowi dłuższy limit czasu zatrzymania (`--stop-timeout` lub `stop_grace_period` w compose) albo obniż `RTE_DRAIN_SECONDS`. Kubernetes domyślnie czeka 30 sekund.

[Instalator](../installation/installer.html) konfiguruje runner na osobnym serwerze, [Runner](runner/) z Docker lub Podman albo runner Node [bez kontenerów](../installation/native.html), i wypisuje odcisk, po którym należy go zatwierdzić. Aby ręcznie skonfigurować runner w innym centrum danych, postępuj zgodnie z [Inne centrum danych](another-datacenter.html).

---

## Tryb bazy danych (przestarzały)

Runner Node z wersji 7.0 do 7.2, bez `RTE_MODE`, działa przez całą serię 7.x i zostanie usunięty w 8.0.0. Różni się od powyższych kroków na cztery sposoby:

* **Ma dostęp do bazy danych** : swoje ustawienia `DB_*` oraz `ENCRYPTION_SECRET`, gdy sam się rejestruje ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **Przekazanie to wywołanie HTTP** : kontroler wywołuje `POST <address>/rte/v1/jobs` z tokenem i zapieczętowanymi sekretami, a runner przejmuje zadanie, zapisując w nim swoją nazwę w bazie danych (kroki 3 i 4)
* **Sam zapisuje wynik** : w bazie danych, paczkami, bez spoola (krok 7). Przerwanie dociera do niego przez flagę przerwania zadania, którą odczytuje co 2 sekundy, oraz przez wywołanie `/cancel`
* **Czyta pliki z wolumenu kontrolera** : potrzebuje tego samego dysku co kontroler, jak przy `RTE_FILES=local`

Jego strona nie ma żadnego z pól [karty Ustawienia](../runners/runner-page.html#the-settings-tab): odczytuje własne zmienne. Aby przenieść go do trybu gniazda, zobacz [Tryby](modes.html#database-deprecated).
