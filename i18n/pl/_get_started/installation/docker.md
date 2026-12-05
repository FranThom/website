---
layout: default
title: Docker
parent: Instalacja
nav_order: 3
translated_from: eea3057f4f07c8768faf7d07b1f41c4a776c8b2e
---

# Docker
{: .no_toc }

Aplikacja i jej runner w Docker lub Podman, z własnym serwerem MySQL
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Możesz uruchomić AnsibleForms w Docker lub Podman jako dwa kontenery, aplikację i [runner](../rte/runner/), który uruchamia kontener dla każdego zadania, połączone z bazą danych MySQL.

---

## Wymagania wstępne

Zanim zaczniesz, potrzebujesz:

* **Docker lub Podman** : jedno z nich zainstalowane i uruchomione
* **MySQL** : zainstalowany i uruchomiony

---

## Instalacja MySQL

Zainstaluj MySQL 8+ lub MariaDB na serwerze Linux, do którego kontener ma dostęp:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

Ubuntu dostarcza MySQL 8:

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl enable --now mysql
sudo mysql_secure_installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

Debian dostarcza MariaDB zamiast MySQL, którą AnsibleForms również obsługuje:

```bash
sudo apt-get update
sudo apt-get install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

RHEL 8 i nowsze oraz jego klony dostarczają MySQL 8 w AppStream:

```bash
sudo dnf install -y mysql-server
sudo systemctl enable --now mysqld
sudo mysql_secure_installation
```

</div>
</div>

AnsibleForms łączy się z bazą danych przez sieć, jako `DB_USER` z `DB_PASSWORD`. Daj mu osobnego użytkownika, z uprawnieniami tylko do schematu `AnsibleForms`, a nie roota:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

To wszystko, czego AnsibleForms potrzebuje: z tymi uprawnieniami tworzy i aktualizuje swój schemat oraz wykonuje kopie zapasowe. Strona **Stan** i dziennik ostrzegają, gdy użytkownik ma uprawnienia do wszystkich baz danych. Na Ubuntu i Debianie serwer nasłuchuje tylko na localhost: ustaw `bind-address` w jego konfiguracji, aby kontenery mogły się z nim połączyć.

---

## Przygotowanie folderów

AnsibleForms 7 działa w dwóch kontenerach: aplikacji i [Runnera](../rte/runner/), który uruchamia każde zadanie we własnym kontenerze. Oba montują folder na Twoją konfigurację, formularze, playbooki, dzienniki i certyfikaty oraz folder na klucz SSH. Obrazy działają jako użytkownik `node` (uid 1000), więc przekaż temu użytkownikowi oba foldery:

```bash
sudo mkdir -p /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh
```

Umieść ustawienia aplikacji w pliku środowiska: połączenie z bazą danych, [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET), zanim zapiszesz jakiekolwiek poświadczenie, token współdzielony przez aplikację i runner ([`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), co najmniej 16 znaków) oraz config seed, który deklaruje runner:

```bash
sudo tee /srv/apps/ansibleforms/ansibleforms.env > /dev/null <<'END'
DB_HOST=192.168.0.1
DB_PORT=3306
DB_USER=ansibleforms
DB_PASSWORD=<password>
ENCRYPTION_SECRET=<a long random string>
RTE_TOKEN=<at least 16 characters>
CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml
END
sudo chmod 600 /srv/apps/ansibleforms/ansibleforms.env
```

Runner dostaje własny plik, bez ustawień bazy danych. Aplikacja łączy się z nim i utrzymuje otwarty jeden WebSocket (`RTE_MODE=inbound`, zobacz [Tryby](../rte/modes.html)), a zadania dostają playbooki z tych samych folderów (`RTE_FILES=local`). Każde zadanie działa w kontenerze [`ansibleforms-rte-full`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms-rte-full) (`RTE_IMAGE`), który dostaje też klucz SSH (`RTE_JOB_MOUNTS`, zobacz [Ustawienia runnera](../rte/runner/settings.html#the-jobs)):

```bash
sudo tee /srv/apps/ansibleforms/rte.env > /dev/null <<'END'
RTE_MODE=inbound
RTE_TOKEN=<the same token>
RTE_FILES=local
PORT=8000
HTTPS=0
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
RTE_JOB_MOUNTS=/home/node/.ssh:/home/node/.ssh:rw
END
sudo chmod 600 /srv/apps/ansibleforms/rte.env
```

[Config seed](../seed/) deklaruje poświadczenie AnsibleForms z adresem runnera i jego tokenem oraz domyślny runner `rte`, który się nim loguje:

```bash
sudo tee /srv/apps/ansibleforms/persistent/seed.yaml > /dev/null <<'END'
version: 1
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
END
sudo chown 1000:1000 /srv/apps/ansibleforms/persistent/seed.yaml
```

---

## Uruchomienie kontenerów

Uruchom opublikowane obrazy z GitHub Container Registry (zobacz [Tagi obrazów](./#image-tags)): [`ghcr.io/ansibleforms/ansibleforms`](https://github.com/ansibleforms/ansibleforms/pkgs/container/ansibleforms) dla aplikacji i [`ghcr.io/ansibleforms/ansibleforms-rte-runner`](https://github.com/ansibleforms/runner/pkgs/container/ansibleforms-rte-runner) dla runnera. Seed dodaje runner w **Połączenia > Runnery** jako `rte`, domyślny, więc formularze playbooków działają na nim bez dalszej konfiguracji. Runner uruchamia kontener każdego zadania przez gniazdo silnika, więc montuje to gniazdo i dołącza do jego grupy. Aplikacja tworzy schemat przy pierwszym uruchomieniu i łączy się z runnerem, gdy oba działają:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker network create ansibleforms

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Po uruchomieniu oba kontenery są widoczne na liście:

```bash
docker ps
CONTAINER ID   IMAGE                                            COMMAND                  CREATED          STATUS                    PORTS                    NAMES
5c0e2a91d7f4   ghcr.io/ansibleforms/ansibleforms-rte-runner:7   "/sbin/tini -- ansib…"   10 seconds ago   Up 9 seconds (healthy)                             rte
d91f7b05b67e   ghcr.io/ansibleforms/ansibleforms:7              "/usr/bin/tini -- no…"   2 minutes ago    Up 2 minutes (healthy)    0.0.0.0:8000->8000/tcp   ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman przyjmuje te same opcje i nie wymaga usługi, ale runner potrzebuje jego gniazda API (`sudo systemctl enable --now podman.socket`) i `RTE_ENGINE=podman`:

```bash
podman network create ansibleforms

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Po uruchomieniu oba kontenery są widoczne na liście:

```bash
podman ps
```

Z Podmanem rootless zamontuj zamiast tego `$XDG_RUNTIME_DIR/podman/podman.sock` jako `/run/podman/podman.sock` i zastąp `--group-add` przez `--user 0`: w kontenerze rootless root to użytkownik, który uruchamia Podmana.

</div>
</div>

Aplikacja nasłuchuje na porcie `8000`, przez HTTP, chyba że ustawisz `HTTPS=1`. Runner nie jest publikowany na hoście: łączy się z nim tylko aplikacja, wewnątrz sieci. Kontener zadania działa dalej podczas restartu runnera, który czyta dalej od miejsca, w którym przerwał.

Gniazdo silnika daje runnerowi pełne prawa tego silnika na hoście: przeznacz ten serwer na AnsibleForms. Więcej opisuje [Runner na Dockerze i Podmanie](../rte/runner/docker.html). Jeśli Twoje playbooki potrzebują więcej kolekcji lub bibliotek Pythona, zbuduj własny obraz i ustaw go jako `RTE_IMAGE` (zobacz [Zbuduj własne RTE](../rte/images.html#build-your-own-rte)).

---

## Test aplikacji

Gdy kontenery działają, otwórz AnsibleForms w przeglądarce:

* Otwórz `http://your_ip:8000` (lub HTTPS, jeśli ustawiłeś `HTTPS=1`)
* Zaloguj się jako `admin` / `AnsibleForms!123` (lub hasłem ustawionym przez `ADMIN_PASSWORD`) i wybierz nowe hasło
* Sprawdź w **Połączenia > Runnery**, czy runner jest wymieniony jako `rte`, domyślny runner, i czy jego strona pokazuje **Połączenie** jako **Połączony**
* Następne kroki:
  * Twórz formularze, dodając pliki YAML do folderu `forms` lub korzystając z wbudowanego projektanta
  * Dodaj swoje playbooki do folderu `playbooks` w zamontowanym folderze trwałym
  * Dodaj połączenie LDAP
  * Dodaj użytkowników i grupy
  * Dodaj runnery dla formularzy szablonów: AWX, AAP lub Ascender, Semaphore, Rundeck lub Jenkins
  * Dodaj poświadczenia do połączeń zewnętrznych, na przykład z innymi serwerami MySQL lub API REST, albo do przekazywania do playbooków Ansible
