---
layout: default
title: Inne centrum danych
parent: Runner AnsibleForms
nav_order: 6
translated_from: d5b9dd3a9ee230f5206fa2cec9a3b4f8e266471e
---

# Runner w innym centrum danych
{: .no_toc }

Runbook: od pustego hosta w drugim centrum danych do jego pierwszego zadania
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Dla administratorów: gdy do zarządzanych hostów drugiego centrum danych trzeba docierać z runnera w tym centrum danych, a nie z pierwszego.

{: .note }
> **Prosta droga.** [Instalator](../installation/installer.html#a-runner) wykonuje wszystkie poniższe kroki na hoście runnera jednym poleceniem:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Dodaj `--join afj_...`, żeby od razu go zatwierdzić. Ten runbook robi to samo ręcznie z Docker lub Podman, żeby można było zobaczyć każdą część i dostosować ją do swojego centrum danych.

---

## Co otrzymasz na końcu

Kontroler, jego worker i jego baza danych zostają tam, gdzie są, w centrum danych 1. Centrum danych 2 dostaje host, na którym działa [runner AnsibleForms](runner/) w trybie wychodzącym (`RTE_MODE=outbound`, zobacz [Tryby](modes.html#outbound)): łączy się z kontrolerem przez HTTPS, utrzymuje jeden otwarty WebSocket, dołącza jako osobny runner i uruchamia każde zadanie formularzy, które go wskazują, we własnym świeżym kontenerze, na zarządzanych hostach centrum danych 2.

| Gdzie | Co tam działa | Z czym się komunikuje |
|---|---|---|
| Centrum danych 1 | Węzły kontrolera, worker, baza danych (jak dziś) | Nic nowego: przyjmuje gniazdo runnera pod swoim zwykłym adresem HTTPS |
| Centrum danych 2, host runnera | Docker lub Podman i kontener runnera | Z kontrolerem pod `CONTROLLER_URL` przez HTTPS i z gniazdem silnika na tym hoście |
| Centrum danych 2, kontener zadania | Jeden na zadanie, z obrazu [środowiska uruchomieniowego](../runtime-environments.html), usuwany na jego końcu | Z zarządzanymi hostami centrum danych 2 |

Runner nie ma poświadczeń do bazy danych ani `ENCRYPTION_SECRET`, tylko własny token. Nic się z nim nie łączy, więc nie potrzebuje otwartego portu, nazwy DNS ani certyfikatu. Kontroler wysyła playbooki, inwentarze i poświadczenia zadania, zapieczętowane, z każdym zadaniem (`RTE_FILES=transfer`, domyślnie), więc host nie potrzebuje ich kopii ani współdzielonego dysku.

Każde poniższe polecenie uruchamiasz na hoście runnera jako użytkownik z `sudo`, chyba że napisano inaczej. Zajmuje to około 20 minut.

---

## 0. Zanim zaczniesz

Zbierz te informacje:

| Co | Skąd pochodzi |
|---|---|
| Adres kontrolera | `CONTROLLER_URL`: adres, który ludzie otwierają w przeglądarce, np. `https://forms.example.com`, ze ścieżką bazową, jeśli ją ma |
| Certyfikat kontrolera | Podpisany przez publiczne CA, prywatne CA (potrzebujesz jego certyfikatu, krok 5) lub samopodpisany |
| Proxy | `HTTPS_PROXY`, którego to centrum danych używa, żeby dotrzeć do centrum danych 1, jeśli jest |
| Nazwa runnera | Jego nazwa w **Połączenia > Runnery**, którą formularze wskazują przez `runner:`, np. `rte-dc2`: litery, cyfry i `_ . : @ -` |
| Token dołączenia | Opcjonalnie: [token dołączenia](../runners/list.html#join-tokens) (`afj_...`) zatwierdza runner od razu. Bez niego zatwierdza go admin (krok 8) |
| Logowanie ssh | Poświadczenie SSH w **Połączenia > Poświadczenia** z kluczem, którym logują się playbooki (krok 3) |
| Obrazy | Skąd ten host je bierze: `ghcr.io`, własny rejestr albo przeniesione pliki (krok 4) |

Użyj kontrolera w wersji 7.9.0 lub nowszej: od tego wydania wybiera on obraz każdego zadania (zobacz [Obraz dla zadania](job-image.html)). Aby utworzyć token dołączenia dla tego jednego runnera, admin raz wywołuje API (zobacz [Tokeny dołączenia](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Przygotuj host

Runner uruchamia kontener dla każdego zadania przez gniazdo silnika, więc host potrzebuje silnika kontenerów i niczego więcej.

| Potrzeba | Dlaczego |
|---|---|
| Linux na **x86_64** (amd64) lub **aarch64** (arm64) | Obraz runnera i obrazy RTE są publikowane dla obu |
| 2 CPU i 4 GB pamięci lub więcej | Naraz działa do [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) zadań (10), każde w kontenerze ze swoimi forkami: dobierz rozmiar pod nie |
| 20 GB wolnego miejsca na dysku | Obraz `-rte-full` ma około 3,3 GB, do tego nowy obraz w trakcie aktualizacji, pliki zadań wysyłane przez kontroler i kontenery zadań |
| Docker lub Podman z jego gniazdem | Runner uruchamia przez nie kontenery zadań |
| Czas ustawiany przez NTP | Czasy zadań są porównywane z czasem kontrolera |

Python i ansible nie są potrzebne na hoście: są w obrazie środowiska uruchomieniowego, a runner to jedna binarka Go.

**Docker**, na Ubuntu lub Debian (inne dystrybucje: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, na RHEL, Rocky lub Alma Linux, z gniazdem, przez które komunikuje się runner:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Z Podman pisz `sudo podman` zamiast `docker` i `sudo podman-compose` zamiast `docker compose` w każdym poniższym poleceniu: runner używa Podmana roota przez `/run/podman/podman.sock`, a więc obrazów, które ma Podman roota. Krok 6 pokazuje, co jeszcze się zmienia.

---

## 2. Sieć i zapora

Runner i jego zadania same otwierają każde połączenie. Nic nie dociera do hosta z zewnątrz:

| Skąd | Dokąd | Port | Dlaczego |
|---|---|---|---|
| Kontener runnera | Kontroler, pod `CONTROLLER_URL` (przez `HTTPS_PROXY`, jeśli ustawione) | Port kontrolera, `443` za większością proxy | Gniazdo, którym przechodzą zadania, ich pliki i ich wynik |
| Kontenery zadań, przez host | Zarządzane hosty centrum danych 2 | ssh (`22`), WinRM, ich API | Playbooki działają stąd |
| Docker lub Podman na hoście | `ghcr.io` albo własny rejestr | `443` | Do pobrania obrazów, chyba że pochodzą z pliku (krok 4) |

Nie otwieraj żadnego portu przychodzącego dla runnera. Jego `PORT` (`8000`) udostępnia tylko `/live` i `/ready`, dla sond na tym hoście. Pobieranie obrazów robi sam silnik, nie runner: proxy dla niego ustawia się w Dockerze lub Podmanie, nie w ustawieniach runnera.

Runner łączy się z `CONTROLLER_URL` z dopisanym `/api/v2/rte/socket`, jako WebSocket. Reverse proxy przed kontrolerem musi przekazywać upgrade dla tej ścieżki (zobacz [WebSockety runnerów](../production/reverse-proxy.html#runner-websockets)). Sprawdź stąd, czy kontroler odpowiada:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Foldery

Wszystko znajduje się w `/opt/af-rte`. Runner działa jako użytkownik `node` (uid 1000), więc jego dane należą do tego uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Folder | W runnerze | Zawiera |
|---|---|---|
| `data/` | `/app/dist/persistent` | Spool (`rte-spool`: wynik i zakończenie każdego zadania, dopóki kontroler ich nie zapisze), pliki zadań wysłane przez kontroler (`rte-files`), prywatne CA |
| `data/ssh/` | `/home/node/.ssh` w każdym zadaniu | `known_hosts` playbooków i plik klucza, jeśli go używają |
| `data/ansible/` | `/etc/ansible/roles` i `/etc/ansible/collections` w każdym zadaniu | Własne role i kolekcje, montowane zamiast wbudowanych w obraz |

Trzymaj `data/` na hoście: zrestartowany runner nadal wysyła to, czego kontroler nie zapisał, i zachowuje swoją pamięć podręczną plików zadań. Zadania dostają foldery `ssh` i `ansible` przez [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), ustawione w kroku 5.

**Klucz ssh.** Kontener zadania startuje pusty, więc klucz przychodzi z zadaniem: poświadczenie SSH logujące się **Kluczem prywatnym**, wskazane w `ansibleCredentials` formularza, trafia tylko do playbooka tego zadania (zobacz [Klucz prywatny poświadczenia SSH](../credentials/types.html#an-ssh-credentials-private-key)). Przekaż jego publiczną część zarządzanym hostom i trzymaj tutaj ich klucze hosta, żeby ssh im ufał:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Klucz trzymany jako plik, tak jak miał go runner Node, też trafia do `data/ssh/`, a każde zadanie znajduje go w `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Następnie przekaż wszystko uid 1000, z kluczem czytelnym tylko dla właściciela:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. Obrazy

Host potrzebuje dwóch obrazów: własnego obrazu runnera i środowiska uruchomieniowego, w którym działają jego zadania.

| Obraz | Czym jest |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | Runner: jedna binarka Go na Alpine, bez pythona i ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Środowisko uruchomieniowe: python, ansible-core i kolekcje, których używają playbooki (zobacz [Co jest w środku](images.html)) |

Przed każdym zadaniem runner każe silnikowi pobrać obraz zadania, tylko gdy hostowi go brakuje: obraz, który już jest na hoście, jest używany taki, jaki jest. Obrazem zadania jest ten wskazany przez formularz, w przeciwnym razie **Obraz domyślny** strony runnera, a w ostateczności `RTE_IMAGE` runnera (krok 5).

### Opcja A: publikowane obrazy
{: .no_toc }

Oba są w GitHub Container Registry, publiczne, bez logowania. Weź to samo środowisko uruchomieniowe co w centrum danych 1. `:7` podąża za najnowszym wydaniem 7, tak jak `:7` kontrolera:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Host bez dostępu do internetu dostaje oba z hosta, który je ma, w jednym pliku:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Załaduj też każdy obraz, który wskazują formularze centrum danych 2: `rte-core` formularza to `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, a zadanie, którego obrazu brakuje hostowi, kończy się błędem, gdy silnik nie może go pobrać. Albo wypchnij obrazy raz do własnego rejestru przez `docker tag` i `docker push` i używaj tych nazw w kolejnych krokach.

### Opcja B: własne środowisko uruchomieniowe
{: .no_toc }

Gdy playbooki centrum danych 2 potrzebują kolekcji lub bibliotek pythona, których brakuje w publikowanych obrazach (np. VMware dla vCenter tego centrum danych), zbuduj środowisko uruchomieniowe i wypchnij je do rejestru, do którego ten host dociera. Są dwa sposoby:

| Sposób | Jak | Jak dostaje je zadanie |
|---|---|---|
| W Projektancie | Opisz je w **Środowiska uruchomieniowe**; [builder](builder.html) buduje je i wypycha do [rejestru](../registries.html) | Formularz wskazuje je przez `executionEnvironment` albo robi to **Obraz domyślny** strony runnera. Runner pobiera je z loginem rejestru, wysłanym zapieczętowanym z zadaniem |
| Dockerfile | Zbuduj na `ansibleforms-rte-core:7`, jak poniżej, i wypchnij do własnego rejestru | Jego nazwa jako `RTE_IMAGE` (krok 5), dla każdego zadania tego runnera, którego formularz nie wskazuje obrazu |

Dockerfile z kolekcjami i bibliotekami pythona tego centrum danych:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

Runner pobiera `RTE_IMAGE` bez własnego logowania: z prywatnego rejestru wykonaj raz na tym hoście `docker login` i `docker pull`, i ponownie po każdej przebudowie. Offline użyj `docker save` i `docker load`, jak w opcji A. Resztę opisują strony [W Projektancie](designer.html) i [Obrazy prywatne](job-image.html#private-images).

---

## 5. Ustawienia

Nowy, własny [`RTE_TOKEN`](runner/settings.html#the-controller), co najmniej 16 znaków. To hasło tego runnera: kontroler przechowuje je w poświadczeniu AnsibleForms runnera i pieczętuje nim sekrety każdego zadania.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| Zmienna | Znaczenie |
|---|---|
| `RTE_MODE` | `outbound`, domyślnie: runner łączy się z kontrolerem |
| `CONTROLLER_URL` | Adres kontrolera, `http://` lub `https://`, ze ścieżką bazową, jeśli jest |
| `RTE_NAME` | Nazwa jego runnera. Nieustawiona: `rte-<hostname>-<port>`, które zmienia się z kontenerem |
| `RTE_TOKEN` | Jego własny token, co najmniej 16 znaków. Zachowaj go: od tej pory runner loguje się nim |
| `RTE_JOIN_TOKEN` | Opcjonalnie: token dołączenia, używany tylko wtedy, gdy jego runner jeszcze nie istnieje lub czeka na zatwierdzenie |
| `RTE_IMAGE` | Obraz zadania, dla którego formularz i strona runnera nie wskazują żadnego. Nieustawiona: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Wzorce obrazów, które zadanie może wskazać, oddzielone przecinkami. Pusta: każdy obraz, który wysyła kontroler |
| `RTE_JOB_MOUNTS` | Foldery, które dostaje każde zadanie, `runner path:job path`, tylko do odczytu, chyba że `:rw`. Runner znajduje folder hosta za swoją ścieżką |

Dodaj te zmienne, gdy wymaga tego sieć:

| Zmienna | Kiedy |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | Runner dociera do kontrolera przez proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Z hostem wymienionym w `NO_PROXY` (oddzielane przecinkami, `.example.com` dla domeny) łączy się bezpośrednio |
| `NODE_EXTRA_CA_CERTS` | Certyfikat kontrolera pochodzi z prywatnego CA: umieść certyfikat CA w `/opt/af-rte/data/certificates/ca.pem` i ustaw `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` akceptuje każdy certyfikat kontrolera, także samopodpisany. Tylko wewnątrz jednej zaufanej sieci: lepiej użyj `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | Domyślnie `notice`, `debug` podczas szukania problemu, `warning` lub `error`, aby widzieć mniej |

Każde ustawienie odczytywane przez runner opisuje strona [Ustawienia](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` i `RTE_FILES` można też ustawić później na jego stronie runnera, podobnie jak jego **Obraz domyślny**: wartość tam wygrywa ze zmienną (zobacz [Karta Ustawienia](../runners/runner-page.html#the-settings-tab)).

---

## 6. Uruchom je

Plik compose trzyma całą definicję obok ustawień. Runner dostaje gniazdo Dockera i jego grupę, aby móc je otworzyć:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

Docker uruchamia go ponownie po restarcie hosta (`unless-stopped`), a obraz sprawdza się sam przez `ansibleforms-rte-runner health`. Gniazdo daje runnerowi uprawnienia Dockera na tym hoście: traktuj kontener runnera z taką samą ostrożnością jak kontener kontrolera.

Z Podman ten sam plik z tymi zmianami (zobacz [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` w `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` zamiast gniazda Dockera
- `DOCKER_GID` z `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman nie ma demona, który uruchomiłby go po restarcie
- Z SELinux w trybie enforcing: `:Z` na `./data` i `security_opt: [label=disable]` dla gniazda

Bez compose ten sam kontener jednym poleceniem:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Sprawdź je na hoście

Stan kontenera, jego dziennik i jego gotowość mówią, czy runner dotarł do kontrolera:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Dziennik pokazuje, jak runner startuje, łączy się z kontrolerem i nawiązuje połączenie, każdy wiersz po swoim czasie:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Bez tokenu dołączenia jeszcze jeden wiersz mówi, że czeka, z odciskiem jego tokenu. Zanotuj ten odcisk: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` odpowiada `503` z `not connected to the controller`, dopóki gniazdo nie jest otwarte. Healthcheck mówi tylko, że proces nasłuchuje.

---

## 8. Zatwierdź je

Bez tokenu dołączenia runner poprosił o dołączenie: **Połączenia > Runnery** pokazuje nad listą pomarańczowe powiadomienie, **1 Runner czeka na zatwierdzenie**. Otwórz je, sprawdź, czy **Odcisk** jest tym z dziennika runnera, a **Tryb** mówi Wychodzący, a potem **Zatwierdź** (zobacz [Zatwierdzanie runnera](../runners/list.html#approving-a-runner)). Prośba, której nikt nie obsłuży w ciągu 24 godzin, jest usuwana, a runner prosi ponownie przy następnym połączeniu z kontrolerem.

Z tokenem dołączenia runner jest zatwierdzany od razu, a jego opis wskazuje token dołączenia. W obu przypadkach kontroler przechowuje token runnera w nowym poświadczeniu AnsibleForms, `rte-dc2-rte`, a runner od tej pory loguje się własnym `RTE_TOKEN`: `RTE_JOIN_TOKEN` nie jest już używany i możesz go usunąć z `runner.env`.

---

## 9. Sprawdź je w AnsibleForms

Wpis runnera w **Połączenia > Runnery** pokazuje, czy jest połączony i w jakich obrazach działają jego zadania:

1. **Połączenia > Runnery** wyświetla runner `rte-dc2`, typ AnsibleForms. Włącz **Kolumny > Połączenie**, aby zobaczyć na liście **Połączony**
2. Otwórz go. Jego karta **Ustawienia** pokazuje **Tryb** Wychodzący i plakietkę **Połączenie** z **Połączony**; po najechaniu pokazuje węzeł kontrolera, który trzyma gniazdo, wydanie runnera i ile jego zadań działa
3. Na tej samej karcie **Obraz domyślny** pozostaje na **Własny obraz (RTE_IMAGE)** albo wskazuje inny obraz dla zadań tego runnera
4. Kliknij **Testuj połączenie**: pokazuje **Połączenie z runnerem działa poprawnie**. Niczego nie wywołuje: odczytuje, który węzeł kontrolera trzyma gniazdo runnera (`runner_leases`), i sprawdza kontrakt, którym runner mówił przy połączeniu
5. Nadaj mu opis, np. *Centrum danych 2*
6. Zostaw **Domyślne** na runnerze centrum danych 1, chyba że każdy formularz playbooka bez `runner:` ma działać w centrum danych 2

Strona **Stan** wyświetla nowy runner z jego wersją, obok pozostałych.

---

## 10. Pierwsze zadanie

Sprawdź całą ścieżkę playbookiem, który niczego nie zmienia. Dodaj `ping-dc2.yaml` do playbooków kontrolera, jak w centrum danych 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Następnie dodaj w projektancie formularz, który wskazuje nowy runner i poświadczenie SSH z kroku 3:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

Uruchom go. Wynik zaczyna się od `ok: [Running on runner rte-dc2 (outbound)]`, pokazuje `pong` dla każdego hosta, a zadanie kończy się sukcesem; jego strona pokazuje **Obraz**, w którym działało. Gdy działa, `docker ps --filter label=ansibleforms.job` na hoście wyświetla kontener zadania, a runner usuwa ten kontener, gdy zadanie się zakończy.

Kontroler wysyła folder playbooków i inwentarz z zadaniem, a runner przechowuje je według hasha, więc niezmieniony folder nigdy nie jest wysyłany dwa razy. Folder większy niż [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (domyślnie 512) nie jest wysyłany: zadanie kończy się błędem i o tym informuje.

---

## 11. Kieruj do niego formularze

Formularz działa na runnerze, który wskazuje, więc dodaj ten sam wiersz do każdego formularza dla centrum danych 2, a także jego środowisko uruchomieniowe, jeśli go potrzebuje:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: a runtime environment of the Designer (step 4, option B)
```

Domyślny runner i pozostałe typy runnerów opisuje strona [Runnery](../runners.html).

---

## Gdy coś zawiedzie

Runner zapisuje do `docker logs` od poziomu `notice` w górę, także nieudane połączenie z jego przyczyną, powtarzane co 5 minut, dopóki trwa. Aby zobaczyć więcej, ustaw `LOG_LEVEL=debug` w `runner.env` i ponownie uruchom `docker compose up -d`.

| Co widzisz | Gdzie | Co zrobić |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | Brakuje `RTE_TOKEN` w `runner.env` lub jest za krótki |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Ustaw `CONTROLLER_URL` w `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` musi zaczynać się od `https://` (lub `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Każdy wpis `RTE_JOB_MOUNTS` to `runner path:job path`, z opcjonalnym `:ro` lub `:rw` |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | Sieć z kroku 2: `curl` do kontrolera z tego hosta, jego nazwa DNS, proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Wskaż prywatne CA przez `NODE_EXTRA_CA_CERTS` (krok 5) |
| `no runner socket at this address (HTTP 404 ...)` lub `the socket was not let through (HTTP 400 ...)` | `docker logs` | Reverse proxy nie przepuszcza WebSocketu na `/api/v2/rte/socket` albo w `CONTROLLER_URL` brakuje ścieżki bazowej kontrolera |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Podaj je w `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Istnieje runner `rte-dc2` z innym tokenem: daj runnerowi ten token (hasło z jego poświadczenia) albo usuń runner, żeby poprosił o dołączenie. Albo token dołączenia jest nieznany, odwołany, wygasły lub wykorzystany: utwórz nowy albo usuń `RTE_JOIN_TOKEN` i zatwierdź runner (krok 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | Runner `rte-dc2` istnieje i jest zatwierdzony, a token dołączenia nie może dać mu nowego tokenu: użyj tokenu z jego poświadczenia albo poproś admina o jego zmianę |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Następuje po odmowie. Usuń jej przyczynę, a potem `docker restart af-runner-dc2` zamiast czekać |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Zatwierdź je (krok 8). Jest połączone, ale do tego czasu nie przyjmuje zadań |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | Kontroler i runner działają w wydaniach z innym [kontraktem](images.html#the-contract): zaktualizuj runner do wydania kontrolera (zobacz Aktualizacja) |
| **Niepołączony** albo **Testuj połączenie** mówi *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | Kontroler | Żaden węzeł kontrolera nie trzyma jego gniazda: runner jest zatrzymany lub nie może dotrzeć do kontrolera. Przeczytaj jego `docker logs` |
| Zadanie czeka, a potem kończy się błędem *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | Wynik zadania | Runner nie był połączony, gdy zadanie czekało |
| `[ERROR]: the job's container could not start: ... permission denied` | Wynik zadania | Runner nie może otworzyć gniazda silnika: daj mu grupę gniazda (`DOCKER_GID`, krok 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | Wynik zadania | Silnik nie dociera do rejestru: załaduj obraz na hoście (krok 4), ustaw proxy silnika albo zaloguj się do rejestru |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | Wynik zadania | Dodaj wzorzec dla tego obrazu do `RTE_IMAGES_ALLOWED` albo wskaż obraz, na który zezwala |
| `[ERROR]: Failed to get ansible credentials` | Wynik zadania | `ansibleCredentials` formularza wskazuje poświadczenie, które nie istnieje albo którego użytkownik nie może używać |
| `UNREACHABLE` dla zarządzanych hostów | Wynik zadania | ssh z tego hosta: klucz poświadczenia na hostach, `known_hosts` w `data/ssh` (krok 3), zapora w stronę hostów |

Po stronie kontrolera odrzucony runner widać w dzienniku kontrolera jako `Refused a runner socket from <address>: <why>`.

---

## Aktualizacja

Gdy kontroler przechodzi na nowe wydanie, zaktualizuj też ten host. Runner z tym samym kontraktem w międzyczasie działa dalej; gdy wydanie zmienia kontrakt, mówią o tym jego informacje o wydaniu (zobacz [Kontrakt](images.html#the-contract)). Z `:7` w `compose.yml` i `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Działające zadanie w międzyczasie trwa dalej w swoim kontenerze: nowy kontener runnera, z tą samą nazwą hosta, znajduje je i znów za nim podąża (`job <n>'s container is still there: following it again`). Offline wykonaj `docker load` nowych obrazów (krok 4) przed `docker compose up -d`. Przy każdym wydaniu przebuduj też własne środowisko uruchomieniowe: **Przebuduj je** w Projektancie albo ponownie `docker build` i `docker push`.

---

## Wycofanie

Zatrzymaj runner i usuń kontenery pozostawione przez jego zadania, jeśli są:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

Gniazdo się zamyka, a runner od razu pokazuje **Niepołączony**: żaden węzeł kontrolera nie trzyma już jego gniazda (`runner_leases`). Host, który znika, nie zamykając go, pokazuje **Niepołączony** w ciągu około minuty, gdy węzeł kontrolera przestanie cokolwiek słyszeć na gnieździe. Runner zostaje: runner, który dołączył przez gniazdo, nigdy nie jest usuwany samoczynnie. Usuń go w **Połączenia > Runnery**, a jego poświadczenie `rte-dc2-rte` w **Połączenia > Poświadczenia**. Najpierw usuń wiersz `runner:` z formularzy, które go wskazywały: do tego czasu ich zadania czekają na runner, do `RTE_QUEUE_MINUTES`, i kończą się błędem.

---

## Więcej pojemności w centrum danych 2

Powtórz kroki od 1 do 9 na kolejnych hostach centrum danych 2, każdy z własnym `RTE_NAME` i `RTE_TOKEN`, np. `rte-dc2-b`: każdy dołącza jako osobny runner i uruchamia do [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) zadań na własnym silniku. Formularz wybiera jeden przez `runner:`. Dwa runnery z tym samym `RTE_NAME` nie dzielą się pracą: drugi przejmuje gniazdo od pierwszego (zobacz [Kilka runnerów](several.html#several-runners)).

---

## Nadal na runnerze Node

Przed runnerem AnsibleForms ten runbook konfigurował runner Node: sam obraz `ansibleforms-rte-full:7`, uruchamiany z `rte.env`, z playbookami działającymi w tym kontenerze. Działa przez całe 7.x i zostanie usunięty w 8.0: opisuje go strona [Runner Node](run.html).

Aby przenieść taki host, poczekaj, aż nie działa na nim żaden playbook, zatrzymaj go przez `docker compose down` w `/opt/af-rte`, a potem wykonaj kroki od 4 do 7 w tym samym folderze, z `RTE_NAME` i `RTE_TOKEN` z jego `rte.env`: runner zachowuje swój wpis i nie potrzebuje nowego zatwierdzenia. Runner Node nadal w trybie bazy danych najpierw przechodzi na tryb wychodzący, jak pokazuje [Baza danych (przestarzały)](modes.html#database-deprecated).
