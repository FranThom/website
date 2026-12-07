---
layout: default
title: AnsibleForms-runner
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 858da0c23524425d32845356861b035336d071eb
---

# De AnsibleForms-runner
{: .no_toc }

De eigen runner van AnsibleForms, in Go: elke job in een eigen container
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat de eigen runner van AnsibleForms is, waar hij draait, en waar hij aan mag komen.

| Pagina | Wat er aan bod komt |
|---|---|
| [Modi](../modes.html) | Uitgaand, inkomend of database: wie de verbinding opent, de spool, de bestanden van de job |
| [Instellingen](settings.html) | Elke omgevingsvariabele die hij leest, en haar standaardwaarde |
| [Docker en Podman](docker.html) | Hem draaien op een containerhost, vanuit zijn image of als statische binary |
| [Kubernetes](kubernetes.html) | Hem draaien in een cluster, elke job in een eigen pod, en de Role die hij nodig heeft |
| [Meerdere runners](../several.html) | Capaciteit, meerdere runners, en wat er gebeurt als er een stopt of uitvalt |
| [Een ander datacenter](../another-datacenter.html) | Een runbook: een runner toevoegen in een tweede datacenter, van een kale host tot de eerste job |
| [De Node-runner](../run.html) | De eerste runner, geschreven in Node.js: verouderd, en verwijderd in 8.0 |

---

## Wat het is

AnsibleForms draait geen playbook in de controller-container: de job van een `ansible`-formulier of een workflow gaat naar een [runner](../../runners.html) van het type AnsibleForms. Die runner is de Runner, een product op zich, [ansibleforms/runner](https://github.com/ansibleforms/runner), geschreven in Go. Hij wordt lid van de controller en draait de playbooks en workflows die de controller hem geeft, elk in een nieuwe, eigen container, op Docker, Podman of Kubernetes, die wordt verwijderd zodra de job eindigt. De container draait het image van een [uitvoeringsomgeving](../../runtime-environments.html).

Hij praat met de controller over één WebSocket en bevat geen databasereferenties ([`RTE_MODE`](settings.html#the-controller) `outbound` of `inbound`, zie [Modi](../modes.html)). De verouderde databasemodus blijft tot 8.0 op de [Node-runner](../run.html): een runner die nog in databasemodus draait, gaat eerst naar een socketmodus, zoals [Database (verouderd)](../modes.html#database-deprecated) laat zien.

---

## Wie hem start

De runner is een langdraaiende container of service die je zelf draait, naast de controller of in een ander netwerk.

| Hoe je AnsibleForms draait | Wie de runner start |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | De service `rte` van `docker-compose.yml`, naast `app` en `mysqldb`. De configuratie-seed declareert hem als de standaardrunner `rte`, inkomend, op `http://rte:8000` |
| [Helm-chart](../../installation/kubernetes.html) | Kubernetes, in de pod van de controller (`containers.rte`). De controller belt hem op `127.0.0.1`, inkomend, en de seed van de chart declareert hem als de standaardrunner (zie [Kubernetes](kubernetes.html#with-helm)) |
| [Het installatieprogramma](../../installation/installer.html) | Docker Compose of de Helm-chart zoals hierboven, of een eigen runner op een server, die vraagt om lid te worden en wacht op de goedkeuring van een admin |
| `docker run` of `podman run` | Jij, zoals [Docker en Podman](docker.html) laat zien, op elke host die de controller bereikt, of die de controller bereikt |

De container-engine is van jou: Docker of Podman op de host, of je Kubernetes-cluster, door jou geïnstalleerd en bijgehouden. De controller praat er nooit mee: alleen de runner doet dat, via de socket van de engine of de Kubernetes-API, om de containers van zijn jobs te starten.

---

## Hoe het werkt

De controller geeft elke job aan een van zijn runners, met de bestanden van het playbook en de referenties van de job voor hem verzegeld.

1. **De container van de job** : de runner start een container van het image van de job (zie [Een image per job](#an-image-per-job)), en schrijft de job op zijn stdin: zijn bestanden, extra vars en geheimen
2. **De run** : in die container draait de eigen binary van de runner het playbook met de ansible-core van het image, met zijn inventaris, referenties, limit en extra vars
3. **De uitvoer** : de uitvoer, de events en het einde van de job komen terug als genummerde regels, die de runner leest als de logs van de container en naar de controller stuurt, met zijn geheimen gemaskeerd
4. **Het einde** : de container wordt verwijderd zodra de job eindigt. Een afbreking stopt de container

Niets wordt gedeeld op het netwerk of op een schijf tussen de runner en zijn jobs. Een herstarte runner vindt de containers van zijn jobs terug en leest verder waar hij stopte, en wat de controller nog niet had opgeslagen, wordt na een herverbinding opnieuw gestuurd.

---

## Pauzeren en hervatten

Vanaf Runner 7.10.0 kan een playbookjob gepauzeerd en hervat worden op Docker, Podman en Kubernetes, zoals op de Node-runner. Een pauze laat het playbook de taak afmaken die het draait en houdt het vast voor de volgende, met zijn proces in leven, tot een hervatting het laat doorgaan. De runner bewaart zijn pauzes over een herstart heen, en een playbook waarvan een herstart de container verloor, hervat bij zijn eerste onafgemaakte taak.

Een pauze bereikt niet elke job:

- Op Kubernetes kan een job die vóór de upgrade van de runner naar 7.10.0 startte, niet gepauzeerd worden
- Een pauze die een job niet kan bereiken, wordt door de runner gelogd, en de job draait door

Wie een job mag pauzeren, en wat een pauze met een workflow doet, staat beschreven in [Jobs pauzeren](../../jobs/pausing.html).

---

## Modi en engines

Twee instellingen bepalen een runner: hoe hij de controller ontmoet, en wat de containers van zijn jobs draait.

| `RTE_MODE` | Hoe hij lid wordt |
|---|---|
| `outbound` (standaard) | Hij belt de controller en houdt één socket open: geen poort te openen aan de kant van de runner |
| `inbound` | De controller belt hem: voor een runner die de controller kan bereiken, maar niet andersom |

| `RTE_ENGINE` | Wat de runner nodig heeft |
|---|---|
| `docker` | De Docker-socket gekoppeld (`RTE_ENGINE_SOCKET` of `DOCKER_HOST` als hij elders staat) |
| `podman` | De Podman-socket gekoppeld (`RTE_ENGINE_SOCKET` of `CONTAINER_HOST` als hij elders staat) |
| `kubernetes` | Een pod waarvan het serviceaccount de [Role](kubernetes.html#the-role) heeft die hij nodig heeft |

Zonder `RTE_ENGINE` kiest hij `kubernetes` als hij in een pod draait, anders `docker`.

Een runner vraagt om lid te worden en wacht op de goedkeuring van een admin, of een [jointoken](../../runners/list.html#join-tokens) keurt hem meteen goed (zie [Vragen om lid te worden](../../runners/list.html#asking-to-join)).

---

## Een image per job

Een job draait in het image van een uitvoeringsomgeving, `RTE_IMAGE` tenzij zijn formulier of de pagina van de runner een ander noemt. Het image brengt python, ansible-core en de collecties mee; de runner zelf is één kleine binary, zonder Node.js of Python. [Een image per job](../job-image.html) beschrijft hoe het image wordt gekozen, hoe `RTE_IMAGES_ALLOWED` de images beperkt die een runner aanneemt, en hoe een privé-image wordt opgehaald.

---

## De beveiligingsgrens

De runner draait code die formulierauteurs hebben geschreven, dus hij is gebouwd om zo weinig mogelijk te bevatten:

* **Alleen zijn token** : de runner bevat geen databasereferenties en geen `ENCRYPTION_SECRET`. Hij neemt geen aanroep aan behalve de socket van de controller, met zijn token, en heeft geen gebruikers, geen aanmelding en geen webpagina's. Over de socket kan hij alleen de jobs draaien die de controller hem stuurt, erover rapporteren en om hun bestanden vragen: hij kan geen job aanmaken, geen andere job lezen en geen referenties uitdelen
* **Verzegelde geheimen** : de runner leest nooit de tabel met referenties of een secret store. Hij krijgt de geheimen van de jobs die hij draait, verzegeld voor alleen zijn token en dat job-id, zodat een bundel die voor een andere runner of een andere job bedoeld is niet opengaat, en een gewijzigde byte wordt geweigerd
* **Een gecontroleerde verbinding** : bij uitgaand controleert de runner het certificaat van de controller. Bij inkomend via HTTPS pint de controller het eigen certificaat van de runner wanneer die lid wordt, en belt hem alleen als hij dat certificaat presenteert (zie [Modi](../modes.html#inbound)). Een inkomende runner via gewone HTTP hoort op een privénetwerk, zoals dat van het Docker Compose-project
* **Geen templates van gebruikers** : {% raw %}een formulierwaarde die `{{`, `{%` of `{#` bevat, bereikt het playbook als een unsafe string{% endraw %} die ansible nooit templatet, tenzij het formulier `allowJinjaInExtravars` instelt, en geen enkele shell draait ooit de opdrachtregel
* **Niet root** : de runner en zijn jobs draaien als uid 1000, dus een playbook kan doen wat die gebruiker in zijn container kan, en niets meer

Behandel zijn container, de engine-socket die hij vasthoudt, zijn images en zijn omgeving met dezelfde zorg als die van de controller.

---

## Naast de Node-runner

Voor de controller zijn het allebei runners van het type AnsibleForms, en een controller kan van elk enkele hebben.

| | Node-runner | Runner |
|---|---|---|
| Geschreven in | Node.js, de controller met `AF_ROLE=rte` | Go, één statische binary |
| Modi | `outbound`, `inbound` en `database` (verouderd) | `outbound` en `inbound` |
| Waar een playbook draait | In de eigen container van de runner, als kindproces | In een nieuwe container per job, van het image van de job |
| Wat hij nodig heeft | python en ansible in zijn eigen image | Een Docker- of Podman-socket, of een Role op Kubernetes |
| Pauzeren en hervatten | Ja | Ja, vanaf 7.10.0, op Docker, Podman en Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` of `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

De Node-runner is verouderd, en wordt in 8.0 samen met de databasemodus verwijderd: [De Node-runner](../run.html) beschrijft hem tot dan.

---

## Releases

De versie van de runner volgt die van AnsibleForms: elke release van de app heeft een runner van dezelfde versie, vanaf 7.8.0. Elke release publiceert het image `ghcr.io/ansibleforms/ansibleforms-rte-runner` voor amd64 en arm64, en statische Linux-binary's voor amd64 en arm64 met hun `SHA256SUMS`, op de [releases](https://github.com/ansibleforms/runner/releases) van ansibleforms/runner. De wijzigingen staan in zijn [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Een runner werkt met elke controller met hetzelfde socketcontract, welke release die ook heeft.
