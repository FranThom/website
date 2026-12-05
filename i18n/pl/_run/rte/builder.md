---
layout: default
title: Builder
parent: Środowiska uruchomieniowe
nav_order: 3
translated_from: 31fa3cec73747c3f3771eee1f028a7b19d96faf7
---

# Builder RTE
{: .no_toc }

Uruchom builder, który buduje środowiska uruchomieniowe Projektanta
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Czym jest

Builder RTE to mały, osobny produkt, [ansibleforms/builder](https://github.com/ansibleforms/builder), wydawany z każdym wydaniem AnsibleForms w tej samej wersji. Dodaje się go tak jak runner, w **Ustawienia > Połączenia > Buildery**, a on łączy się z kontrolerem swoją nazwą i tokenem. Gdy ktoś buduje środowisko uruchomieniowe, kontroler zapisuje jego Dockerfile i przekazuje budowanie builderowi, który jest online, z loginem rejestru i kluczem podpisu zapieczętowanymi dla tego buildera. Builder buduje obraz za pomocą BuildKit, wypycha go, podpisuje, gdy o to poproszono, i przesyła log budowania jako zadanie na stronie **Zadania**.

Wypycha do rejestru, który wskazuje środowisko uruchomieniowe, jednego z [Połączenia > Rejestry](../registries.html), pod adres tego rejestru i loginem jego poświadczenia. Gdy **Kontrola TLS** rejestru jest wyłączona, wypycha i podpisuje bez sprawdzania certyfikatu rejestru, dla certyfikatu z podpisem własnym.

Builder potrzebuje kontrolera ze środowiskami uruchomieniowymi, AnsibleForms 7.9.0 lub nowszego. Nigdy nie czyta bazy danych kontrolera ani jego repozytoriów i nie uruchamia żadnego playbooka.

---

## Instalacja

Builder łączy się z kontrolerem i z rejestrami, do których wypycha; nic nie musi łączyć się z nim. Zainstaluj go na jeden z trzech sposobów:

| Jak | Gdzie jest opisany |
|---|---|
| Instalator | [Builder](../installation/installer.html#a-builder): `--role builder`, na Dockerze, Podmanie, Kubernetesie lub bezpośrednio na serwerze, z BuildKit jako usługą roota |
| Chart Helm | [Builder na Kubernetesie](../installation/kubernetes.html#a-builder-on-kubernetes): tryb builder chartu, `builder.enabled` |
| Ręcznie | [Docker](#docker), [Docker Compose](#docker-compose) lub [Podman](#podman) poniżej |

Instalator i chart dają builderowi własny token i pozwalają mu poprosić o dołączenie albo dołączyć tokenem dołączenia: zobacz [Dołączanie do kontrolera](#joining-the-controller).

---

## Dołączanie do kontrolera

Kontroler wpuszcza builder na jeden z trzech sposobów, tak jak [Runner](../runners/list.html#asking-to-join).

| Sposób | Jak |
|---|---|
| Najpierw dodany | Otwórz **Ustawienia > Połączenia > Buildery** i kliknij **Nowy**: nadaj mu nazwę i poświadczenie tokenu RTE (**Dodaj poświadczenie** pod listą tworzy je, z tokenem o co najmniej 16 znakach). Uruchom builder z tą nazwą jako `RTE_NAME` i tokenem poświadczenia jako `RTE_TOKEN`: łączy się od razu |
| Zatwierdzony przez admina | Uruchomiony z nazwą i własnym tokenem builder prosi o dołączenie i czeka. Admin zatwierdza go w powiadomieniu nad listą w **Buildery**, po sprawdzeniu, że pokazany odcisk jest tym, który wypisał instalator |
| Tokenem dołączenia | [Token dołączenia](../runners/list.html#join-tokens), utworzony przez `POST /api/v2/runner/jointoken` (`maxUses: 1` dla jednego buildera), podany jako `RTE_JOIN_TOKEN`: zatwierdza builder za pierwszym razem. Potem loguje się on własnym `RTE_TOKEN` |

Po zatwierdzeniu builder loguje się własnym `RTE_TOKEN`, który kontroler trzyma w jego poświadczeniu: zachowaj ten token przy builderze.

---

## Docker

Builder uruchamia własny BuildKit bez roota, który potrzebuje dwóch opcji bezpieczeństwa, aby tworzyć przestrzenie nazw użytkownika.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Builderowi, który prosi o dołączenie, daj własny token o co najmniej 16 znakach jako `RTE_TOKEN`, a `RTE_JOIN_TOKEN`, aby został zatwierdzony od razu. [README](https://github.com/ansibleforms/builder#readme) buildera zawiera to samo polecenie.

---

## Docker Compose

To samo jako usługa, z folderem roboczym na wolumenie, aby pamięć podręczna BuildKit przetrwała restart.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman jako root uruchamia builder tym samym poleceniem co Docker, z `podman run` zamiast `docker run`. Podman bez roota potrzebuje jeszcze dwóch opcji: `--user 0` i `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Kontener bez roota działa już w przestrzeni nazw użytkownika, w której rootlesskit nie może ponownie zmapować podrzędnych id obrazu. Dlatego builder działa jako root kontenera i uruchamia swój buildkitd bezpośrednio. Ten root to własne nieuprzywilejowane id użytkownika hosta, a `--privileged` daje uprawnienia tylko w przestrzeni nazw tego użytkownika: kontener nie dostaje na hoście więcej, niż ma już użytkownik, który go uruchamia. Jego buildkitd używa wtedy snapshottera `overlayfs` na wolumenie roboczym; `BUILDKIT_SNAPSHOTTER` wskazuje inny (`native` działa wszędzie, ale wolno, `fuse-overlayfs` wymaga `--device /dev/fuse`). [Instalator](../installation/installer.html#a-builder) sam zapisuje te opcje pod Podmanem bez roota.

---

## amd64 i arm64

`arch` środowiska uruchomieniowego mówi, dla czego jest budowane: `all` (domyślnie) tworzy jeden obraz dla amd64 i arm64. Builder buduje architekturę swojego hosta natywnie; drugą emuluje przez QEMU, które host musi raz zarejestrować:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Uruchom to ponownie po restarcie hosta albo uruchamiaj razem z hostem. Emulowane budowanie jest wolniejsze, często kilkakrotnie, gdy pip kompiluje pakiet, który nie ma wheela dla tej architektury. Bez QEMU budowanie, które go potrzebuje, zatrzymuje się i to mówi: ustaw `arch` środowiska uruchomieniowego na architekturę hosta albo zarejestruj QEMU. Na Kubernetesie zarejestruj je na węzłach, na których działa builder. [Natywny Builder](../installation/installer.html#a-native-builder) nie potrzebuje niczego z tego: jego BuildKit ma własne emulatory QEMU.

---

## Kubernetes

Tryb builder chartu Helm uruchamia jeden builder na wydanie: zobacz [Builder na Kubernetesie](../installation/kubernetes.html#a-builder-on-kubernetes). Jego pod potrzebuje przestrzeni nazw na poziomie Pod Security **privileged**, dla swoich przestrzeni nazw użytkownika. Gdzie to niedozwolone, uruchom BuildKit jako osobną usługę (chart Helm lub manifesty projektu BuildKit) i wskaż go builderowi przez `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): builder nie potrzebuje wtedy żadnej specjalnej opcji, a jego pod działa tak, jak wymaga poziom **restricted**.

---

## Ustawienia

Każde ustawienie to zmienna środowiskowa kontenera buildera; wymagane są tylko pierwsze trzy.

| Zmienna | Co ustawia |
|---|---|
| `CONTROLLER_URL` | Adres kontrolera, pod którym otwierają go ludzie |
| `RTE_NAME` | Jego nazwa w **Buildery** (domyślnie `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Token jego poświadczenia, co najmniej 16 znaków |
| `RTE_JOIN_TOKEN` | Tylko dla buildera niedodanego przez **Nowy**: token dołączenia, który zatwierdza go za pierwszym razem |
| `CONTROLLER_TLS_VERIFY` | `0` akceptuje certyfikat kontrolera z podpisem własnym, tylko wewnątrz jednej zaufanej sieci |
| `BUILDKIT_HOST` | Inny BuildKit do budowania; puste: własny bez roota |
| `BUILDKIT_SNAPSHOTTER` | Tylko pod Podmanem bez roota: snapshotter jego buildkitd (`overlayfs`), `native` lub `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Jego spool, pliki jego budowań i pamięć podręczna BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | Proxy, przez które łączy się z kontrolerem |
| `PORT` | Jego `/live` i `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (domyślnie), `warning` lub `error` |

---

## Rozwiązywanie problemów

Log buildera mówi, dlaczego nie może wystartować ani dołączyć; własne błędy budowania są w logu jego zadania.

| Co widzisz | Co sprawdzić |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Uruchom go z dwiema opcjami bezpieczeństwa albo ustaw `BUILDKIT_HOST`. Pod Podmanem bez roota dodaj `--user 0 --privileged` |
| `violates PodSecurity`, żaden pod nie startuje | Jego przestrzeń nazw nie jest na poziomie **privileged**: oznacz ją etykietą albo ustaw `builder.buildkitHost` |
| Połączenie odrzucone z 401 | Jego `RTE_NAME` lub `RTE_TOKEN` to nie nazwa buildera i token jego poświadczenia, albo token dołączenia jest zużyty, wygasł lub został unieważniony |
| Połączenie odrzucone z 409 | Jego nazwę ma runner, a nie builder: ustaw inne `RTE_NAME` |
| `waiting for an admin to approve it` | Zatwierdź go w **Ustawienia > Połączenia > Buildery** |
| Wypychanie mówi `unauthorized` | Użytkownik, hasło lub token poświadczenia rejestru: sprawdza je **Testuj połączenie** na rejestrze |
| Wypychanie mówi `x509: certificate signed by unknown authority` | Rejestr ma certyfikat z podpisem własnym: wyłącz jego **Kontrolę TLS** |
| `server gave HTTP response to HTTPS client` | Rejestr odpowiada przez zwykłe http: z rejestrem łączy się tylko przez https |
| **Zbuduj** mówi `The registry '<name>' is disabled` | Rejestr jest wyłączony: włącz go w **Połączenia > Rejestry** |
| Podpisywanie kończy się błędem `decrypt` | Hasło poświadczenia klucza podpisu nie jest hasłem klucza; obraz jest wypchnięty, bez podpisu |
