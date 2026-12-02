---
layout: default
title: Docker i Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# RTE Runner na Dockerze i Podmanie
{: .no_toc }

Uruchom Runnera na hoście kontenerów, a jego zadania w kontenerach obok niego
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Zanim zaczniesz

Runner uruchamia kontener na zadanie przez API silnika, więc potrzebuje gniazda silnika i niczego więcej z hosta.

1. Wybierz dla niego token o co najmniej 16 znakach jako `RTE_TOKEN`: kontroler przechowa go dla niego, gdy dołączy.
2. Opcjonalnie przygotuj [token dołączenia](../../runners/registration.html#join-tokens) (`afj_...`) jako `RTE_JOIN_TOKEN`: zatwierdza on
   Runnera od razu, za pierwszym razem. Bez niego zatwierdza go admin w **Połączenia > Runnery** (zobacz
   [Zatwierdzanie RTE](../../runners/registration.html#approving-an-rte)).
3. Nadaj mu nazwę przez `RTE_NAME`: bez niej nazywa się `rte-<hostname>-<port>`, co zmienia się z kontenerem.

Kontener każdego zadania uruchamia obraz wskazany przez `RTE_IMAGE`, domyślnie `ghcr.io/ansibleforms/ansibleforms-rte-core:7`: host pobiera go,
gdy go nie ma.

---

## Docker

Zamontuj gniazdo Dockera i daj użytkownikowi Runnera (uid 1000) grupę gniazda, aby mógł je otworzyć.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Wolumen na `/app/dist/persistent` przechowuje jego spool i pamięć podręczną plików: zachowaj go, aby zrestartowany Runner czytał dalej od miejsca, w którym przerwał.
Nic nie musi łączyć się z Runnerem wychodzącym: nie publikuj żadnego portu.

---

## Docker Compose

To samo jako usługa, ze stanem na nazwanym wolumenie.

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

Ustaw `RTE_ENGINE=podman` i zamontuj gniazdo Podmana tam, gdzie szuka go Runner, w `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Runner działa jako uid 1000, więc ten użytkownik musi móc otworzyć gniazdo. Gniazdo Podmana bez roota jest w
`$XDG_RUNTIME_DIR/podman/podman.sock`: zamontuj zamiast tego to. Gniazdo zamontowane gdzie indziej wskazuje się przez `RTE_ENGINE_SOCKET`.

---

## Przychodzący

Runner przychodzący nasłuchuje na swoim `PORT`, a kontroler łączy się z nim tam.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Z `CONTROLLER_URL` prosi o dołączenie, a `RTE_URL` to adres, z którym łączy się kontroler. Bez `CONTROLLER_URL` nie wykonuje żadnego wywołania:
dodaj jego runner w **Połączenia > Runnery**, typ RTE, tryb **Przychodzący**, jak pokazuje [Przychodzący](../modes.html#inbound).

---

## Foldery hosta w zadaniach

Od 7.9.0, jak „Paths to expose to isolated jobs” w AWX, `RTE_JOB_MOUNTS` daje kontenerowi każdego zadania foldery lub pliki hosta.

To lista `host:container[:ro|rw]` oddzielona przecinkami, obie ścieżki bezwzględne i tylko do odczytu, chyba że `rw`, dla `ansible.cfg`, ról,
kolekcji lub pakietów pythona trzymanych na hoście. Runner z błędnym wpisem nie startuje i mówi, który to wpis:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Pierwsza ścieżka jest ścieżką Runnera. W kontenerze tego samego silnika odnajduje on swoje montowania przy pierwszym zadaniu i daje zadaniu
folder hosta za montowaniem, pod którym leży ta ścieżka: powyżej foldery wolumenu `af-runner`. Uruchomiony bezpośrednio na hoście, jak
[binarka](#the-binary), Runner ma ścieżki hosta.

`PYTHONPATH`, gdy jest ustawiony na Runnerze, też dociera do każdego zadania, dla pakietów pythona zamontowanych w ten sposób. Na Kubernetesie to samo ustawienie
montuje zamiast tego wolumeny poda Runnera (zobacz [Wolumeny Runnera w zadaniach](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## Binarka

Każde wydanie [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) ma statyczne binarki Linuksa dla amd64 i arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Odczytuje te same [ustawienia](settings.html) ze swojego środowiska i nadal uruchamia każde zadanie w kontenerze, więc host potrzebuje Dockera
lub Podmana, a użytkownik binarki dostępu do gniazda. Kopiuje się do kontenera każdego zadania. Jego spool i pamięć podręczna plików
domyślnie leżą w folderach pod `/app/dist/persistent`: na hoście wskaż `RTE_SPOOL_PATH` i `RTE_CACHE_PATH` na własne foldery.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` wypisuje jego wersję, a `ansibleforms-rte-runner health` sprawdza, czy działający Runner nasłuchuje na swoim `PORT`.
