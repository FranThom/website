---
layout: default
title: Docker und Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# Der RTE Runner auf Docker und Podman
{: .no_toc }

Den Runner auf einem Container-Host betreiben, seine Jobs in Containern daneben
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Bevor Sie beginnen

Der Runner startet über die API der Engine einen Container pro Job, daher braucht er den Socket der Engine und sonst nichts vom Host.

1. Wählen Sie ein Token für ihn, mindestens 16 Zeichen, als `RTE_TOKEN`: Der Controller bewahrt es für ihn auf, sobald er beitritt.
2. Optional halten Sie ein [Beitrittstoken](../../runners/registration.html#join-tokens) (`afj_...`) als `RTE_JOIN_TOKEN` bereit: Es gibt den
   Runner beim ersten Mal sofort frei. Ohne eines gibt ihn ein Admin unter **Verbindungen > Runner** frei (siehe
   [Eine RTE freigeben](../../runners/registration.html#approving-an-rte)).
3. Geben Sie ihm mit `RTE_NAME` einen Namen: Ohne heißt er `rte-<hostname>-<port>`, was sich mit dem Container ändert.

Der Container jedes Jobs führt das Image aus, das `RTE_IMAGE` nennt, standardmäßig `ghcr.io/ansibleforms/ansibleforms-rte-core:7`: Der Host
zieht es, wenn er es nicht hat.

---

## Docker

Hängen Sie den Docker-Socket ein und geben Sie dem Benutzer des Runners (uid 1000) die Gruppe des Sockets, damit er ihn öffnen darf.

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Das Volume auf `/app/dist/persistent` enthält seinen Spool und seinen Datei-Cache: Behalten Sie es, damit ein neu gestarteter Runner dort
weiterliest, wo er aufgehört hat. Einen ausgehenden Runner muss nichts erreichen: Veröffentlichen Sie keinen Port.

---

## Docker Compose

Dasselbe als Dienst, sein Zustand auf einem benannten Volume.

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

Setzen Sie `RTE_ENGINE=podman` und hängen Sie den Podman-Socket dort ein, wo der Runner ihn sucht: `/run/podman/podman.sock`.

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Der Runner läuft als uid 1000, daher muss dieser Benutzer den Socket öffnen können. Der Socket eines rootless Podman liegt unter
`$XDG_RUNTIME_DIR/podman/podman.sock`: Hängen Sie stattdessen diesen ein. Einen anderswo eingehängten Socket nennt `RTE_ENGINE_SOCKET`.

---

## Eingehend

Ein eingehender Runner lauscht auf seinem `PORT`, und der Controller verbindet sich dort zu ihm.

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Mit `CONTROLLER_URL` bittet er um Beitritt, und `RTE_URL` ist die Adresse, zu der sich der Controller verbindet. Ohne `CONTROLLER_URL` ruft er
nichts auf: Fügen Sie seinen Runner unter **Verbindungen > Runner** hinzu, Typ RTE, Modus **Eingehend**, wie [Eingehend](../modes.html#inbound) zeigt.

---

## Host-Ordner in den Jobs

Ab 7.9.0 gibt `RTE_JOB_MOUNTS`, wie „Paths to expose to isolated jobs“ in AWX, dem Container jedes Jobs Ordner oder Dateien des Hosts.

Es ist eine durch Kommas getrennte Liste von `host:container[:ro|rw]`, beide Pfade absolut und schreibgeschützt außer mit `rw`, für eine `ansible.cfg`,
Rollen, Collections oder Python-Pakete, die auf dem Host liegen. Ein Runner mit einem falschen Eintrag startet nicht und sagt, welcher es ist:

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

Der erste Pfad ist der des Runners. In einem Container derselben Engine findet er beim ersten Job seine eigenen Mounts und gibt dem Job den
Host-Ordner hinter dem Mount, unter dem dieser Pfad liegt: oben die Ordner des Volumes `af-runner`. Direkt auf einem Host betrieben, wie
[die Binärdatei](#the-binary), sind die Pfade des Runners die des Hosts.

`PYTHONPATH` erreicht, wenn es auf dem Runner gesetzt ist, ebenfalls jeden Job, für so eingehängte Python-Pakete. Auf Kubernetes hängt dieselbe
Einstellung stattdessen Volumes des Runner-Pods ein (siehe [Die Volumes des Runners in den Jobs](kubernetes.html#the-runners-volumes-in-the-jobs)).

---

## Die Binärdatei

Jedes Release von [ansibleforms/runner](https://github.com/ansibleforms/runner/releases) enthält statische Linux-Binärdateien für amd64 und arm64.

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

Sie liest dieselben [Einstellungen](settings.html) aus ihrer Umgebung und führt jeden Job weiterhin in einem Container aus, daher braucht der Host
Docker oder Podman, und der Benutzer der Binärdatei braucht Zugriff auf den Socket. Sie kopiert sich selbst in den Container jedes Jobs. Ihr Spool
und ihr Datei-Cache liegen standardmäßig unter `/app/dist/persistent`: Auf einem Host richten Sie `RTE_SPOOL_PATH` und `RTE_CACHE_PATH` auf eigene Ordner.

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` gibt ihre Version aus, und `ansibleforms-rte-runner health` prüft, ob eine laufende auf ihrem `PORT` lauscht.
