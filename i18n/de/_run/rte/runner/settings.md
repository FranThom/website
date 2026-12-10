---
layout: default
title: Einstellungen
parent: AnsibleForms-Runner
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# Die Einstellungen des Runners
{: .no_toc }

Jede Umgebungsvariable, die der Runner liest, und ihr Standardwert
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Der Controller

Diese legen fest, wie der Runner den Controller trifft; nur `RTE_TOKEN` ist immer Pflicht.

| Variable | Was sie festlegt |
|---|---|
| `RTE_MODE` | `outbound` (Standard): Er verbindet sich zum Controller. `inbound`: Der Controller verbindet sich zu ihm |
| `CONTROLLER_URL` | Die Adresse des Controllers, wie die Benutzer ihn öffnen: zu der er sich verbindet (ausgehend) oder bei der er sich registriert (eingehend) |
| `CONTROLLER_TLS_VERIFY` | `1` (Standard) prüft das Zertifikat des Controllers. `0` akzeptiert ein selbstsigniertes, nur in einem vertrauenswürdigen Netz |
| `RTE_TOKEN` | Sein eigenes Token, mindestens 16 Zeichen: Der Controller bewahrt es für ihn auf, sobald er beitritt |
| `RTE_JOIN_TOKEN` | Ein [Beitrittstoken](../../runners/list.html#join-tokens) (`afj_...`), das ihn beim ersten Mal sofort freigibt; sonst gibt ihn ein Admin frei |
| `RTE_NAME` | Sein Name unter den Runnern des Controllers (Standard `rte-<hostname>-<port>`) |
| `RTE_URL` | Eingehend: seine eigene Adresse, zu der sich der Controller verbindet |

Ein ausgehender Runner braucht `CONTROLLER_URL`. Ein eingehender mit `CONTROLLER_URL` bittet um Beitritt und braucht auch `RTE_URL`; ohne `CONTROLLER_URL` wartet er, bis der Controller sich zu ihm verbindet.

---

## Die Jobs

Diese legen fest, wo und wie seine Jobs laufen.

| Variable | Was sie festlegt |
|---|---|
| `RTE_MAX_JOBS` | Wie viele Jobs er gleichzeitig ausführt, standardmäßig `10` (`0`: keine Grenze) |
| `RTE_FILES` | `transfer` (Standard): Der Controller sendet die Dateien jedes Jobs. `local`: Sie sind auf dem Runner eingehängt |
| `RTE_CACHE_MB` | Wie viel sein Cache der Job-Dateien höchstens auf der Platte belegt, in MB, standardmäßig `1024` (`0`: kein Cache) |
| `RTE_DRAIN_SECONDS` | Standardmäßig `25`. Angenommen, weil die Runner-Seite ihn setzt, und ungenutzt: Der Container eines Jobs läuft über einen Neustart weiter |
| `RTE_IMAGE` | Das Image, das der Container jedes Jobs ausführt, mit Python und ansible-core darin (Standard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` oder `kubernetes`: was die Container der Jobs ausführt (Standard `kubernetes` in einem Pod, sonst `docker`) |
| `RTE_ENGINE_SOCKET` | Der Socket der Engine (Standard `DOCKER_HOST` oder `CONTAINER_HOST`, sonst `/var/run/docker.sock` oder `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | Die Images, die ein Job nennen darf, Muster durch Kommas getrennt, `*` für beliebigen Text (leer: jedes, das der Controller sendet; siehe [Ein Image pro Job](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Ordner oder Dateien, die der Container jedes Jobs erhält, `source:container[:ro\|rw]` durch Kommas getrennt, schreibgeschützt außer mit `rw`. Die Quelle ist der Pfad des Runners: siehe [Host-Ordner in den Jobs](docker.html#host-folders-in-the-jobs) und auf Kubernetes [Die Volumes des Runners in den Jobs](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Auf dem Runner gesetzt, erreicht es auch jeden Job: für Python-Bibliotheken, die mit `RTE_JOB_MOUNTS` eingehängt sind |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` und `RTE_DRAIN_SECONDS` lassen sich auch auf der Runner-Seite im Tab Einstellungen setzen, wie beim Node-Runner: Ein Wert dort hat Vorrang vor der Variable (siehe [Der Tab Einstellungen](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Diese werden nur bei der Engine `kubernetes` gelesen.

| Variable | Was sie festlegt |
|---|---|
| `RTE_NAMESPACE` | Der Namespace der Pods der Jobs (Standard: der des Runners) |
| `RTE_RUNNER_IMAGE` | Das eigene Image des Runners, dessen Binärdatei in den Pod jedes Jobs kopiert wird (Standard: das Image seiner Version) |
| `RTE_IMAGE_PULL_SECRETS` | Die Image-Pull-Secrets der Pods der Jobs, durch Kommas getrennt |
| `POD_NAME` | Der eigene Pod des Runners, dessen Volumes `RTE_JOB_MOUNTS` liest, gesetzt über die Downward-API (Standard: sein Hostname) |
| `RTE_JOB_NODE_SELECTOR` | Der `nodeSelector` der Pods der Jobs, ein JSON-Objekt aus Strings (siehe [Die Pods der Jobs platzieren](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | Die `tolerations` der Pods der Jobs, ein JSON-Array von Objekten |
| `RTE_JOB_AFFINITY` | Die `affinity` der Pods der Jobs, ein JSON-Objekt; ein Claim ReadWriteOnce von `RTE_JOB_MOUNTS` bindet sie weiterhin an den Node des Runners |
| `RTE_JOB_PRIORITY_CLASS_NAME` | Die Priority Class der Pods der Jobs |
| `RTE_JOB_RESOURCES` | Die `resources` des Containers eines Jobs und seines Init-Containers `agent`, ein JSON-Objekt aus `requests` und `limits` (Standard: keine, sodass ein LimitRange seine Standardwerte vorgibt) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Wie lange das Attach an den Pod eines Jobs erneut versucht wird, solange die API es mit 5xx beantwortet, wie auf einem gerade hinzugefügten Node (siehe [Ein Job auf einem gerade hinzugefügten Node](kubernetes.html#a-job-on-a-node-just-added)), ganze Sekunden von 0 bis 3600, 0 für keinen erneuten Versuch (Standard: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | Die längste Wartezeit zwischen zwei Versuchen dieses Attach, ganze Sekunden von 1 bis 60 (Standard: 2) |

---

## Der Runner selbst

Diese legen seine Ordner, seinen Port und sein Log fest.

| Variable | Was sie festlegt |
|---|---|
| `RTE_SPOOL_PATH` | Wo die Zeilen jedes Jobs warten, bis der Controller sie gespeichert hat (Standard `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Wo die Dateien aufbewahrt werden, die der Controller gesendet hat (Standard `/app/dist/persistent/rte-files`) |
| `PORT` | Sein `/live` und `/ready` sowie der Socket des Controllers im eingehenden Modus (Standard `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (Standard), `warning` oder `error` |

Die [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) des Runners listet diese Einstellungen mit einem Beispielwert auf.
