---
layout: default
title: Meerdere runners
parent: AnsibleForms-runner
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Meerdere runners
{: .no_toc }

Hoeveel jobs een runner draait, meer runners, en als er een stopt of uitvalt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Meerdere jobs op één runner

Eén runner draait tot [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks naast elkaar, standaard 10 (`0` stelt geen limiet in). Een job voor een volle runner wordt niet geclaimd. In een socketmodus verstuurt de controller hem niet zolang het laatste gezondheidsrapport van de runner geen vrije plek toont, en een runner die vol is of stopt, antwoordt `refused` als bezet; in databasemodus antwoordt de runner `503`. In beide gevallen schrijft de controller één keer `Waiting for a free slot on runner <name>` in de uitvoer en biedt de job elke 10 seconden opnieuw aan, maximaal [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) lang (standaard 60). Daarna mislukt de job met *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Een job die tijdens het wachten wordt afgebroken, eindigt als `aborted` zonder ooit de runner te bereiken.

---

## Meerdere runners

De controller verdeelt jobs niet zelf over runners: elke job gaat naar één runner, degene die het formulier noemt of de standaard. Meer runnercontainers helpen op twee manieren:

* **Als eigen runners** : elk heeft een eigen `RTE_NAME` en een eigen item onder **Verbindingen > Runners**: hij vraagt om lid te worden en een admin keurt hem goed, of hij presenteert een jointoken (zie [Vragen om lid te worden](../runners/list.html#asking-to-join)). Een formulier kiest er een met `runner: <name>`, bijvoorbeeld een runner met de VMware-collecties, of een in een andere netwerkzone; de andere draaien op de standaardrunner
* **Als replica's achter één adres** (alleen databasemodus) : meerdere runnercontainers met dezelfde `RTE_URL` en hetzelfde `RTE_TOKEN`, zoals de pods achter een Kubernetes Service, delen één runner, en het adres verdeelt de aanroepen over ze. Een volle replica antwoordt `503`, en de volgende poging kan op een andere uitkomen. De controller volgt een job via de database, dus het maakt niet uit welke replica zijn statusaanroepen beantwoordt

In een socketmodus (zie [Modi](modes.html)) houdt een item onder **Verbindingen > Runners** één socket vast, naar één runner: een tweede runner die zich met dezelfde `RTE_NAME` aanmeldt, neemt de socket van de eerste over. Geef elke runner een eigen naam, en laat formulieren met `runner:` tussen ze kiezen.

Elke runner in databasemodus schrijft elke 10 seconden een heartbeat in de database, en een runner die zichzelf registreert, controleert zijn runnerrij elke 30 seconden. Voor een runner in een socketmodus schrijft de controller-node die zijn socket vasthoudt de heartbeat elke 20 seconden voor hem, zolang de socket open is. De pagina **Status** toont elke runner met zijn versie. De worker verwijdert het item dat een runner in databasemodus zelf heeft geregistreerd zodra die runner 10 minuten lang geen heartbeat heeft geschreven, en als de standaard zo'n item is waarvan de runner is gestopt, neemt de volgende runner die controleert de standaard over. Een runner uit de configuratie-seed, met de hand toegevoegd of via een socket lid geworden, wordt nooit op die manier verwijderd.

---

## Als een runner stopt of uitvalt

**Als een runner stopt.** Bij `SIGTERM` (`docker stop`, een rolling update, een scale down) neemt de runner geen jobs meer aan: `/ready` antwoordt `503`, en een nieuwe job wordt geweigerd als bezet (`503` in databasemodus), dus de controller wacht, of in databasemodus stuurt het adres hem naar een andere replica. De lopende playbooks krijgen [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) om af te ronden, standaard 25, daarna sluit de runner af. **Als een runner uitvalt.** Een afgeschoten Node-runner (geheugen vol, een verloren node, het einde van de stoptime-out) neemt zijn playbooks mee: niets verplaatst ze naar een andere runner, en niets draait ze opnieuw. Hun jobs worden beëindigd als `abandoned`, door de runner zelf of door de controller wanneer hij terugkomt onder hetzelfde id, dat een herstarte container behoudt (`rte-<hostname>-<port>`), of door de worker, zodra de heartbeat van de runner twee minuten oud is in databasemodus, of [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) oud in een socketmodus (standaard 60). Een playbook dat [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) bijhield, wordt in plaats daarvan gepauzeerd. Controleer op de beheerde hosts wat het playbook deed voordat je het opnieuw start.

Een [Runner](runner/) in Go draait zijn jobs in eigen containers, die zonder hem doorgaan: na een herstart vindt hij ze terug en leest hij verder waar hij stopte. Een container van een job die wordt afgeschoten, beëindigt zijn job op dezelfde manier als `abandoned`.

**Terwijl een runner onbereikbaar is.** In een socketmodus wacht een nieuwe job voor hem op zijn socket, tot `RTE_QUEUE_MINUTES` plus nog een minuut, en mislukt dan met *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. In databasemodus mislukt hij meteen met *the runner at ... is unreachable*, tenzij een andere replica op zijn adres antwoordt.
