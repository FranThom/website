---
layout: default
title: Builder
parent: Ausführungsumgebungen
nav_order: 3
translated_from: 6bd1f25c91c0152b5b1d050675436461d19aa43a
---

# Der RTE-Builder
{: .no_toc }

Den Builder betreiben, der die Ausführungsumgebungen des Designers baut
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was er ist

Der RTE-Builder ist ein kleines eigenes Produkt, [ansibleforms/builder](https://github.com/ansibleforms/builder), mit jedem AnsibleForms-Release in derselben Version veröffentlicht. Er wird wie ein Runner unter **Einstellungen > Verbindungen > Builder** hinzugefügt und verbindet sich mit Name und Token zum Controller. Wenn jemand eine Ausführungsumgebung baut, schreibt der Controller ihr Dockerfile und übergibt den Build einem Builder, der online ist, mit dem Registry-Login und dem Signaturschlüssel für diesen Builder versiegelt. Der Builder baut sein Image mit BuildKit, pusht es, signiert es auf Wunsch und streamt das Log des Builds als Job auf die Seite **Jobs** zurück.

Er pusht in die Registry, die die Ausführungsumgebung nennt, eine aus [Verbindungen > Registries](../registries.html), mit der Adresse dieser Registry und dem Login ihrer Anmeldedaten. Mit ausgeschalteter **TLS-Prüfung** der Registry pusht und signiert er, ohne das Zertifikat der Registry zu prüfen, für ein selbstsigniertes.

Ein Builder braucht einen Controller mit Ausführungsumgebungen, AnsibleForms 7.9.0 oder neuer. Er liest weder die Datenbank noch die Repositories des Controllers und führt kein Playbook aus.

---

## Installation

Ein Builder verbindet sich zum Controller und zu den Registries, in die er pusht; nichts muss ihn erreichen. Es gibt drei Wege:

| Wie | Wo es beschrieben ist |
|---|---|
| Das Installationsprogramm | [Ein Builder](../installation/installer.html#a-builder): `--role builder`, auf Docker, Podman, Kubernetes oder direkt auf dem Server, mit BuildKit als Root-Dienst |
| Das Helm-Chart | [Ein Builder auf Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): der Builder-Modus des Charts, `builder.enabled` |
| Von Hand | [Docker](#docker), [Docker Compose](#docker-compose) oder [Podman](#podman) unten |

Das Installationsprogramm und das Chart geben dem Builder ein eigenes Token und lassen ihn um Beitritt bitten oder mit einem Beitrittstoken beitreten: siehe [Dem Controller beitreten](#joining-the-controller).

---

## Dem Controller beitreten

Der Controller lässt einen Builder auf einem von drei Wegen zu, wie einen [Runner](../runners/list.html#asking-to-join).

| Weg | Wie |
|---|---|
| Zuerst hinzugefügt | Öffnen Sie **Einstellungen > Verbindungen > Builder** und klicken Sie auf **Neu**: Geben Sie einen Namen und RTE-Token-Anmeldedaten an (**Anmeldedaten hinzufügen** unter der Liste legt sie an, mit einem Token von mindestens 16 Zeichen). Starten Sie den Builder mit diesem Namen als `RTE_NAME` und dem Token der Anmeldedaten als `RTE_TOKEN`: Er verbindet sich sofort |
| Von einem Admin freigegeben | Mit einem Namen und einem eigenen Token gestartet, bittet der Builder um Beitritt und wartet. Ein Admin gibt ihn im Hinweis über der Liste unter **Builder** frei, nachdem er geprüft hat, dass der angezeigte Fingerabdruck der vom Installationsprogramm ausgegebene ist |
| Mit einem Beitrittstoken | Ein [Beitrittstoken](../runners/list.html#join-tokens), erstellt mit `POST /api/v2/runner/jointoken` (`maxUses: 1` für einen Builder), als `RTE_JOIN_TOKEN` übergeben: Es gibt den Builder beim ersten Mal frei. Danach meldet er sich mit seinem eigenen `RTE_TOKEN` an |

Einmal freigegeben, meldet sich der Builder mit seinem eigenen `RTE_TOKEN` an, das der Controller in seinen Anmeldedaten aufbewahrt: Bewahren Sie dieses Token beim Builder auf.

---

## Docker

Der Builder betreibt sein eigenes rootless BuildKit, das zwei Sicherheitsoptionen braucht, um seine User-Namespaces anzulegen.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Einem Builder, der um Beitritt bittet, geben Sie ein eigenes Token von mindestens 16 Zeichen als `RTE_TOKEN`, und `RTE_JOIN_TOKEN`, um ihn sofort freizugeben. Das [README](https://github.com/ansibleforms/builder#readme) des Builders enthält denselben Befehl.

---

## Docker Compose

Dasselbe als Dienst, sein Arbeitsordner auf einem Volume, damit der Cache von BuildKit einen Neustart übersteht.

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

Podman als root startet den Builder mit demselben Befehl wie Docker, `podman run` statt `docker run`. Rootless Podman braucht zwei weitere Optionen: `--user 0` und `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Ein rootless Container lebt bereits in einem User-Namespace, in dem rootlesskit die untergeordneten IDs des Images nicht erneut abbilden kann. Deshalb läuft der Builder als root des Containers und startet sein buildkitd direkt. Dieser root ist die eigene, unprivilegierte ID des Host-Benutzers, und `--privileged` gewährt Capabilities nur im Namespace dieses Benutzers: Der Container erhält auf dem Host nicht mehr, als der Benutzer, der ihn startet, ohnehin hat. Sein buildkitd nutzt dann den Snapshotter `overlayfs` auf dem Arbeits-Volume; `BUILDKIT_SNAPSHOTTER` nennt einen anderen (`native` funktioniert überall, ist aber langsam, `fuse-overlayfs` braucht `--device /dev/fuse`). Das [Installationsprogramm](../installation/installer.html#a-builder) schreibt diese Optionen unter rootless Podman selbst.

---

## amd64 und arm64

Das `arch` einer Ausführungsumgebung sagt, wofür sie gebaut wird: `all` (der Standard) erzeugt ein Image für amd64 und arm64. Der Builder baut die Architektur seines Hosts nativ; die andere wird mit QEMU emuliert, das auf dem Host einmal registriert sein muss:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Führen Sie es nach einem Neustart des Hosts erneut aus, oder starten Sie es mit dem Host. Emulierte Builds sind langsamer, oft um ein Vielfaches, wenn pip ein Paket kompiliert, das für diese Architektur kein Wheel hat. Ohne QEMU hält ein Build, der es braucht, an und sagt es: Setzen Sie das `arch` der Ausführungsumgebung auf das des Hosts, oder registrieren Sie QEMU. Auf Kubernetes registrieren Sie es auf den Nodes, auf denen der Builder läuft. Ein [nativer Builder](../installation/installer.html#a-native-builder) braucht nichts davon: Sein BuildKit bringt eigene QEMU-Emulatoren mit.

---

## Kubernetes

Der Builder-Modus des Helm-Charts betreibt einen Builder pro Release: siehe [Ein Builder auf Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Sein Pod braucht für seine User-Namespaces einen Namespace auf der Pod-Security-Stufe **privileged**. Wo das nicht erlaubt ist, betreiben Sie BuildKit als eigenen Dienst (mit dem Helm-Chart oder den Manifesten des BuildKit-Projekts) und verweisen den Builder mit `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`) darauf: Der Builder braucht dann keine besondere Option, und sein Pod läuft so, wie es die Stufe **restricted** verlangt.

---

## Einstellungen

Jede Einstellung ist eine Umgebungsvariable des Builder-Containers; nur die ersten drei sind Pflicht.

| Variable | Was sie festlegt |
|---|---|
| `CONTROLLER_URL` | Die Adresse des Controllers, wie die Benutzer ihn öffnen |
| `RTE_NAME` | Sein Name unter **Builder** (Standard `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Das Token seiner Anmeldedaten, mindestens 16 Zeichen |
| `RTE_JOIN_TOKEN` | Nur für einen Builder, der nicht über **Neu** hinzugefügt wurde: ein Beitrittstoken, das ihn beim ersten Mal freigibt |
| `CONTROLLER_TLS_VERIFY` | `0` akzeptiert das selbstsignierte Zertifikat des Controllers, nur in einem vertrauenswürdigen Netz |
| `BUILDKIT_HOST` | Ein anderes BuildKit zum Bauen; leer: sein eigenes rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | Nur unter rootless Podman: der Snapshotter seines buildkitd (`overlayfs`), `native` oder `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Sein Spool, die Dateien seiner Builds und der Cache von BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | Der Proxy, über den er sich zum Controller verbindet |
| `PORT` | Sein `/live` und `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (Standard), `warning` oder `error` |

---

## Fehlerbehebung

Das Log des Builders sagt, warum er nicht starten oder beitreten kann; die Fehler eines Builds stehen im Log seines Jobs.

| Was Sie sehen | Was Sie prüfen |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Starten Sie ihn mit den zwei Sicherheitsoptionen, oder setzen Sie `BUILDKIT_HOST`. Unter rootless Podman fügen Sie `--user 0 --privileged` hinzu |
| `violates PodSecurity`, kein Pod startet | Sein Namespace ist nicht auf der Stufe **privileged**: Labeln Sie ihn, oder setzen Sie `builder.buildkitHost` |
| Eine Verbindung mit 401 abgewiesen | Sein `RTE_NAME` oder `RTE_TOKEN` ist nicht der Name des Builders und das Token seiner Anmeldedaten, oder das Beitrittstoken ist aufgebraucht, abgelaufen oder widerrufen |
| Eine Verbindung mit 409 abgewiesen | Ein Runner, kein Builder, trägt seinen Namen: Setzen Sie einen anderen `RTE_NAME` |
| `waiting for an admin to approve it` | Geben Sie ihn unter **Einstellungen > Verbindungen > Builder** frei |
| Ein Push meldet `unauthorized` | Benutzer, Passwort oder Token der Anmeldedaten der Registry: **Verbindung testen** auf der Registry prüft sie |
| Ein Push meldet `x509: certificate signed by unknown authority` | Die Registry hat ein selbstsigniertes Zertifikat: Schalten Sie ihre **TLS-Prüfung** aus |
| `server gave HTTP response to HTTPS client` | Die Registry antwortet über reines http: Eine Registry wird nur über https erreicht |
| **Bauen** meldet `The registry '<name>' is disabled` | Die Registry ist ausgeschaltet: Schalten Sie sie unter **Verbindungen > Registries** ein |
| Das Signieren scheitert mit `decrypt` | Das Passwort der Signaturschlüssel-Anmeldedaten ist nicht das des Schlüssels; das Image ist gepusht, unsigniert |
