---
layout: default
title: Instellingen
parent: AnsibleForms-runner
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# De instellingen van de runner
{: .no_toc }

Elke omgevingsvariabele die de Runner leest, en haar standaardwaarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De controller

Deze bepalen hoe de Runner de controller ontmoet; alleen `RTE_TOKEN` is altijd verplicht.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_MODE` | `outbound` (standaard): hij belt de controller. `inbound`: de controller belt hem |
| `CONTROLLER_URL` | Het adres van de controller zoals mensen het openen: het adres dat hij belt (uitgaand) of waar hij zich registreert (inkomend) |
| `CONTROLLER_TLS_VERIFY` | `1` (standaard) controleert het certificaat van de controller. `0` accepteert een zelfondertekend, alleen in één vertrouwd netwerk |
| `RTE_TOKEN` | Zijn eigen token, minstens 16 tekens: de controller bewaart het voor hem zodra hij lid is |
| `RTE_JOIN_TOKEN` | Een [jointoken](../../runners/list.html#join-tokens) (`afj_...`) dat hem de eerste keer meteen goedkeurt; anders keurt een admin hem goed |
| `RTE_NAME` | Zijn naam bij de runners van de controller (standaard `rte-<hostname>-<port>`) |
| `RTE_URL` | Inkomend: zijn eigen adres, het adres dat de controller belt |

Een uitgaande Runner heeft `CONTROLLER_URL` nodig. Een inkomende met `CONTROLLER_URL` vraagt om lid te worden en heeft ook `RTE_URL` nodig; zonder `CONTROLLER_URL` wacht hij tot de controller hem belt.

---

## De jobs

Deze bepalen waar en hoe zijn jobs draaien.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_MAX_JOBS` | Hoeveel jobs hij tegelijk draait, standaard `10` (`0`: geen limiet) |
| `RTE_FILES` | `transfer` (standaard): de controller stuurt de bestanden van elke job. `local`: ze zijn gekoppeld op de Runner |
| `RTE_CACHE_MB` | Hoeveel zijn cache van jobbestanden maximaal op schijf inneemt, in MB, standaard `1024` (`0`: geen cache) |
| `RTE_DRAIN_SECONDS` | Standaard `25`. Aangenomen omdat de runnerpagina het instelt, en ongebruikt: de container van een job loopt door een herstart heen door |
| `RTE_IMAGE` | Het image dat de container van elke job draait, met python en ansible-core erin (standaard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`) |
| `RTE_ENGINE` | `docker`, `podman` of `kubernetes`: wat de containers van de jobs draait (standaard `kubernetes` in een pod, anders `docker`) |
| `RTE_ENGINE_SOCKET` | De socket van de engine (standaard `DOCKER_HOST` of `CONTAINER_HOST`, anders `/var/run/docker.sock` of `/run/podman/podman.sock`) |
| `RTE_IMAGES_ALLOWED` | De images die een job mag noemen, patronen gescheiden door komma's, `*` voor elke tekst (leeg: elk image dat de controller stuurt; zie [Een image per job](../job-image.html)) |
| `RTE_JOB_MOUNTS` | Mappen of bestanden die de container van elke job krijgt, `source:container[:ro\|rw]` gescheiden door komma's, alleen-lezen tenzij `rw`. De bron is het eigen pad van de Runner: zie [Hostmappen in de jobs](docker.html#host-folders-in-the-jobs), en op Kubernetes [De volumes van de Runner in de jobs](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | Gezet op de Runner bereikt het ook elke job: voor python-bibliotheken die met `RTE_JOB_MOUNTS` gekoppeld zijn |

`RTE_MAX_JOBS`, `RTE_FILES`, `RTE_CACHE_MB` en `RTE_DRAIN_SECONDS` kunnen ook op de runnerpagina ingesteld worden, op het tabblad Instellingen, zoals voor de Node-runner: een waarde daar wint van de variabele (zie [Het tabblad Instellingen](../../runners/runner-page.html#the-settings-tab)).

---

## Kubernetes

Deze worden alleen gelezen op de engine `kubernetes`.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_NAMESPACE` | De namespace van de pods van de jobs (standaard: die van de Runner zelf) |
| `RTE_RUNNER_IMAGE` | Het eigen image van de Runner, waarvan de binary in de pod van elke job gekopieerd wordt (standaard: het image van zijn versie) |
| `RTE_IMAGE_PULL_SECRETS` | De image pull secrets van de pods van de jobs, gescheiden door komma's |
| `POD_NAME` | De eigen pod van de Runner, waarvan `RTE_JOB_MOUNTS` de volumes leest, gezet via de downward API (standaard: zijn hostnaam) |
| `RTE_JOB_NODE_SELECTOR` | De `nodeSelector` van de pods van de jobs, een JSON-object van strings (zie [De pods van de jobs plaatsen](kubernetes.html#placing-the-jobs-pods)) |
| `RTE_JOB_TOLERATIONS` | De `tolerations` van de pods van de jobs, een JSON-array van objecten |
| `RTE_JOB_AFFINITY` | De `affinity` van de pods van de jobs, een JSON-object; een claim ReadWriteOnce van `RTE_JOB_MOUNTS` pint ze nog steeds vast op de node van de Runner |
| `RTE_JOB_PRIORITY_CLASS_NAME` | De priority class van de pods van de jobs |
| `RTE_JOB_RESOURCES` | De `resources` van de container van een job en van zijn init container `agent`, een JSON-object van `requests` en `limits` (standaard: geen, zodat een LimitRange zijn standaardwaarden geeft) |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | Hoe lang de attach van de pod van een job opnieuw geprobeerd wordt zolang de API er 5xx op antwoordt, zoals op een net toegevoegde node (zie [Een job op een net toegevoegde node](kubernetes.html#a-job-on-a-node-just-added)), hele seconden van 0 tot 3600, 0 voor geen nieuwe poging (standaard: 120) |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | De langste wachttijd tussen twee pogingen van die attach, hele seconden van 1 tot 60 (standaard: 2) |

---

## De Runner zelf

Deze stellen zijn mappen, zijn poort en zijn log in.

| Variabele | Wat ze instelt |
|---|---|
| `RTE_SPOOL_PATH` | Waar de regels van elke job wachten tot de controller ze opgeslagen heeft (standaard `/app/dist/persistent/rte-spool`) |
| `RTE_CACHE_PATH` | Waar de bestanden die de controller stuurde, bewaard worden (standaard `/app/dist/persistent/rte-files`) |
| `PORT` | Zijn `/live` en `/ready`, en de socket van de controller in inkomende modus (standaard `8000`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (standaard), `warning` of `error` |

De [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) van de Runner somt deze instellingen op met een voorbeeldwaarde.
