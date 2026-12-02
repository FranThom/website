---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# De RTE Runner in Go
{: .no_toc }

Een Runner in Go die elke job in een eigen container draait
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat de RTE Runner is, hoe hij verschilt van de Node-RTE, en waar je hem draait.

| Pagina | Wat er aan bod komt |
|---|---|
| [Docker en Podman](docker.html) | Hem draaien op een containerhost, vanuit zijn image of als statische binary |
| [Kubernetes](kubernetes.html) | Hem draaien in een cluster, elke job in een eigen pod, en de Role die hij nodig heeft |
| [Instellingen](settings.html) | Elke omgevingsvariabele die hij leest, en haar standaardwaarde |

---

## Wat het is

De RTE Runner is een product op zich, [ansibleforms/runner](https://github.com/ansibleforms/runner): de RTE overgezet naar Go.

Hij wordt lid van de controller zoals een RTE dat doet en draait de playbooks en workflows die de controller hem geeft. Anders dan de Node-RTE
draait hij geen playbook in zijn eigen container: elke job draait in een nieuwe, eigen container, op Docker, Podman of Kubernetes, die wordt
verwijderd zodra de job eindigt.

Hij spreekt alleen de socketmodi: `outbound` en `inbound` (zie [Modi](../modes.html)). De verouderde databasemodus blijft tot 8.0 op de
Node-RTE. Een RTE die nog in databasemodus draait, gaat eerst naar een socketmodus, zoals [Database (verouderd)](../modes.html#database-deprecated) laat zien.

---

## Hoe het werkt

De controller geeft elke job aan een van zijn Runners, met de bestanden van het playbook en de referenties van de job voor hem verzegeld.

1. **De container van de job** : de Runner start een container van [`RTE_IMAGE`](settings.html) voor de job, en schrijft de job op
   zijn stdin: zijn bestanden, extra vars en geheimen
2. **De run** : in die container draait de eigen binary van de Runner het playbook met de ansible-core van het image, met zijn inventaris,
   referenties, limit en extra vars
3. **De uitvoer** : de uitvoer, de events en het einde van de job komen terug als genummerde regels, die de Runner leest als de logs van de
   container en naar de controller stuurt, met zijn geheimen gemaskeerd
4. **Het einde** : de container wordt verwijderd zodra de job eindigt. Een afbreking stopt de container

Niets wordt gedeeld op het netwerk of op een schijf tussen de Runner en zijn jobs. Een herstarte Runner vindt de containers van zijn jobs terug
en leest verder waar hij stopte, en wat de controller nog niet had opgeslagen, wordt na een herverbinding opnieuw gestuurd.

---

## Pauzeren en hervatten

Vanaf Runner 7.10.0 kan een playbookjob gepauzeerd en hervat worden op Docker, Podman en Kubernetes, zoals op de Node-RTE.

Een pauze laat het playbook de taak afmaken die het draait en houdt het vast voor de volgende, met zijn proces in leven, tot een hervatting
het laat doorgaan. De Runner bewaart zijn pauzes over een herstart heen, en een playbook waarvan een herstart de container verloor, hervat bij
zijn eerste onafgemaakte taak.

Een pauze bereikt niet elke job:

- Op Kubernetes kan een job die vóór de upgrade van de Runner naar 7.10.0 startte, niet gepauzeerd worden
- Een pauze die een job niet kan bereiken, wordt door de Runner gelogd, en de job draait door

---

## Modi en engines

Twee instellingen bepalen een Runner: hoe hij de controller ontmoet, en wat de containers van zijn jobs draait.

| `RTE_MODE` | Hoe hij lid wordt |
|---|---|
| `outbound` (standaard) | Hij belt de controller en houdt één socket open: geen poort te openen aan de kant van de Runner |
| `inbound` | De controller belt hem: voor een Runner die de controller kan bereiken, maar niet andersom |

| `RTE_ENGINE` | Wat de Runner nodig heeft |
|---|---|
| `docker` | De Docker-socket gekoppeld (`RTE_ENGINE_SOCKET` of `DOCKER_HOST` als hij elders staat) |
| `podman` | De Podman-socket gekoppeld (`RTE_ENGINE_SOCKET` of `CONTAINER_HOST` als hij elders staat) |
| `kubernetes` | Een pod waarvan het serviceaccount de [Role](kubernetes.html#the-role) heeft die hij nodig heeft |

Zonder `RTE_ENGINE` kiest hij `kubernetes` als hij in een pod draait, anders `docker`.

Een Runner wordt lid zoals een RTE: hij vraagt om lid te worden en wacht op de goedkeuring van een admin, of een [jointoken](../../runners/registration.html#join-tokens)
keurt hem meteen goed (zie [Registratie](../../runners/registration.html)).

---

## Het image van de jobs

Een job draait in het image dat `RTE_IMAGE` noemt, standaard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, tenzij zijn formulier een ander noemt.

Het image brengt python en ansible-core mee, en de collecties en bibliotheken die de playbooks gebruiken. De Runner zelf brengt geen van beide:
hij is één kleine binary, zonder Node.js of Python. Een ander van de [RTE-images](../images.html), of een eigen image met python en
ansible-core, werkt ook: bouw het zoals [Je eigen RTE bouwen](../images.html#build-your-own-rte) laat zien.

---

## Een image per job

Vanaf 7.9.0 mag een job in een ander image draaien, dat de controller met de job meestuurt en dat de Runner ophaalt voordat hij de job start.

Het image is het image dat zijn formulier noemt met `executionEnvironment`, anders het **Standaardimage** van de runner op
[zijn pagina](../../runners/runner-page.html#an-rtes-settings), anders `RTE_IMAGE`. De controller biedt alleen zijn toegestane images aan: een
formulier noemt `rte-full`, `rte-core` of een runtime-omgeving van de Designer met een geslaagde build (zie
[Zijn runtime-omgeving](../../forms/ansible.html#its-runtime-environment)).

Twee instellingen van de Runner kiezen en beperken de images waarin zijn jobs draaien:

| Variabele | Wat ze doet |
|---|---|
| `RTE_IMAGE` | Het image van een job die er geen noemt (het **Standaardimage** van de runnerpagina wint ervan) |
| `RTE_IMAGES_ALLOWED` | Patronen van de images die een job mag noemen, gescheiden door komma's, `*` voor elke tekst (`ghcr.io/myteam/*`); leeg: alle |

De Runner vertrouwt de controller met de playbooks die hij draait, dus standaard neemt hij elk image dat de controller stuurt. `RTE_IMAGES_ALLOWED`
voegt een controle toe aan de kant van de Runner, voor een controller die gedeeld of minder vertrouwd is: een patroon moet het hele image
dekken, slashes inbegrepen, en de Runner weigert een job waarvan geen patroon het image dekt, met de naam van het image.

Een privé-image wordt opgehaald met de aanmelding van zijn [registry](../../registries.html), verzegeld meegestuurd met de job, gebruikt voor
die ene pull en nooit aan de job gegeven. Op Kubernetes halen de pods van de jobs het op met de secrets die `RTE_IMAGE_PULL_SECRETS` noemt.

---

## Naast de Node-RTE

Voor de controller zijn het allebei runners van het type RTE, en een controller kan van elk enkele hebben.

| | Node-RTE | RTE Runner |
|---|---|---|
| Geschreven in | Node.js, de AnsibleForms-server met `AF_ROLE=rte` | Go, één statische binary |
| Modi | `outbound`, `inbound` en `database` (verouderd) | `outbound` en `inbound` |
| Waar een playbook draait | In de eigen container van de RTE, als kindproces | In een nieuwe container per job, van `RTE_IMAGE` |
| Wat hij nodig heeft | python en ansible in zijn eigen image | Een Docker- of Podman-socket, of een Role op Kubernetes |
| Pauzeren en hervatten | Ja | Ja, vanaf 7.10.0, op Docker, Podman en Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` of `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Releases

De versie van de Runner volgt die van AnsibleForms: elke release van de app heeft een Runner van dezelfde versie, vanaf 7.8.0.

Elke release publiceert het image `ghcr.io/ansibleforms/ansibleforms-rte-runner` voor amd64 en arm64, en statische Linux-binary's voor
amd64 en arm64 met hun `SHA256SUMS`, op de [releases](https://github.com/ansibleforms/runner/releases) van ansibleforms/runner.
De wijzigingen staan in zijn [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Een Runner werkt met elke controller met hetzelfde socketcontract, welke release die ook heeft.
