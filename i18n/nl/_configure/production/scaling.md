---
layout: default
title: Schalen
parent: Draaien in productie
nav_order: 4
translated_from: ea5062d7a9984bc8ad62ec4d30e19024906911f6
---

# Schalen
{: .no_toc }

Meerdere controller-nodes en een worker, naast een of meer runners
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Rollen

Elke AnsibleForms-container draait dezelfde servercode, en [`AF_ROLE`](../customization/server.html#env_AF_ROLE) bepaalt wat hij doet:

| `AF_ROLE` | Image | Draait | Hoeveel |
|---|---|---|---|
| `all` (niet ingesteld) | `ansibleforms` | De webinterface en de API van de controller, en de worker, in één proces: de standaard | 1 |
| `controller` | `ansibleforms` | De webinterface en de API | Zoveel als je wilt, achter een load balancer |
| `worker` | `ansibleforms` | Het achtergrondwerk: het databaseschema en de upgrades ervan, de configuratie-seed, de planningen, de nachtelijke back-up, de synchronisaties van repositories en de opschoningen | Eén aan het werk; meer wachten en nemen het over |
| `rte` | `ansibleforms-rte-full` (of `-rte-core`, `-rte-base`) | De verouderde [Node-runner](../rte/run.html): de playbooks, in zijn eigen container | Zoveel als je wilt |

De kleinste installatie is één container zonder `AF_ROLE` naast één runner: dat is wat het [Docker Compose-project](../installation/docker-compose.html) en de [Helm-chart](../installation/kubernetes.html) draaien. Elke andere waarde van `AF_ROLE` stopt het proces bij de start.

Tot en met 7.7 heette de rol `controller` nog `app`. Sinds 7.8.0 is `AF_ROLE=app` verouderd en verdwijnt het in 8.0: het draait nog als `controller`, met een waarschuwing in het log bij de start, en de node houdt zijn naam `app-`, zodat hij na de upgrade zijn eigen jobs terugvindt.

---

## De runner

De runner die de playbooks draait heeft een eigen sectie: [AnsibleForms-runner](../rte/runner/). De eigen runner van AnsibleForms is de Runner, in Go, een product op zich met een eigen image (`ansibleforms-rte-runner`), geen rol van deze server. Hij start elke job in een eigen container, een pod op Kubernetes, van het image van een [uitvoeringsomgeving](../runtime-environments.html), zodat de CPU en het geheugen van de jobs op zijn containerhost of cluster worden genomen, niet in de container van de runner. De sectie behandelt [zijn modi](../rte/modes.html), [meerdere runners](../rte/several.html), [een ander datacenter](../rte/another-datacenter.html) en [de Node-runner](../rte/run.html), de verouderde rol `rte` hierboven, die elk playbook in zijn eigen container draait.

---

## Meerdere controller-nodes

Om meer gebruikers te bedienen, of het verlies van één node te overleven, splits je het op in `controller`-nodes achter een load balancer en een `worker`.

### Wat de nodes delen
{: .no_toc }

De nodes stemmen met elkaar af via de database en een gedeeld volume:

* **De database** : de jobs, de workervergrendeling, de designer-vergrendeling, de lijst met nodes, de runnerleases (welke controller-node de socket van elke runner vasthoudt) en de wijzigingsberichten die de caches van elke node actueel houden. Een referentie, een runner of een planning die op één node is bewerkt, geldt binnen 5 seconden op alle nodes
* **Het persistente volume** (`/app/dist/persistent`) : formulieren, de configuratie, repositories, uploads, back-ups en de beheerde `.env`. Elke controller-node en de worker koppelen hetzelfde volume, met lees- en schrijfrechten
* **De ssh-map** (`/home/node/.ssh`) : de sleutel en de known hosts voor git over ssh; de worker maakt de sleutel bij zijn eerste start aan
* **[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET)** : hetzelfde op elke controller-node, anders wordt een token dat door de ene node is ondertekend door de volgende geweigerd. Een controller-node weigert zonder dit geheim te starten
* **[`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET)** : hetzelfde op elke controller-node en worker, anders kan een referentie die door de ene is opgeslagen door de andere niet worden gelezen. Een runner in een socketmodus leest het nooit; alleen een Node-runner in de verouderde databasemodus die zichzelf registreert, heeft het nodig

Geef elke container ook dezelfde databasegebruiker: een wachtende worker kan de sessie van een dode worker alleen beëindigen als het zijn eigen sessie is.

### De workervergrendeling
{: .no_toc }

Er werkt steeds maar één worker. Die houdt de databasevergrendeling `ansibleforms_worker` vast; als hij stopt, geeft de database de vergrendeling vrij en neemt een wachtende worker haar binnen 10 seconden over. Als de host van de worker zonder afscheid uitvalt, zou de database de vergrendeling uren kunnen vasthouden, dus beëindigt een wachtende worker die sessie zodra geen enkele worker twee minuten lang een heartbeat heeft geschreven, en neemt hij het over.

Een worker die de vergrendeling aan een andere verliest, stopt, en zijn container herstart als de wachtende. Een worker waarvan de start mislukt, stopt ook, zodat hij de vergrendeling nooit vasthoudt zonder iets te doen. Galera en group replication delen de vergrendeling niet tussen databasenodes: laat elke worker naar dezelfde databasenode wijzen.

### Jobs en nodes
{: .no_toc }

Elke container noemt zichzelf `<role>-<hostname>-<port>`, zonder dat je iets hoeft in te stellen, en de pagina **Status** toont ze allemaal met hun rol en versie, welke de worker is, en een waarschuwing als ze verschillende versies draaien.

Een job die op een AnsibleForms-runner draait, hoort bij die runner, en loopt door als de controller-node die hem startte wegvalt. Elke andere job (een templatejob op AWX of een andere runner, een workflowjob, of de stappen van een verouderd multistep-formulier) hoort bij de controller-node die hem startte. Een container die herstart, beëindigt zijn eigen onvoltooide jobs, en de worker beëindigt de jobs van een container die twee minuten lang niet antwoordde, zoals een vervangen pod.

Een `SIGHUP` die naar een willekeurige node wordt gestuurd, past de [configuratie-seed](../seed/) opnieuw toe: een controller-node vraagt de worker dat te doen.

### Upgraden
{: .no_toc }

Upgrade **eerst de worker**, daarna de controller-nodes. De worker patcht het schema, en een controller-node van de nieuwe versie wacht tot het schema is gepatcht en logt waarop hij wacht. Controller-nodes die eerst zijn geüpgraded, blijven niet gereed totdat de worker volgt, terwijl de oude blijven bedienen. Runners kunnen op elk moment volgen, zolang ze hetzelfde contract spreken.

### Beperkingen
{: .no_toc }

Een paar dingen blijven bij één node:

* **De chat-assistent** bewaart zijn gesprekken in het geheugen van één controller-node: gebruik sticky sessions op de load balancer (nginx `ip_hash`), of één enkele controller-node
* **Logs** blijven in elke container. Zet [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) buiten het gedeelde volume, omdat meerdere processen die één bestand roteren regels verliezen. De logviewer toont het log van de node die antwoordt, dus verzamel de logs centraal
* **Instellingen** die op de instellingenpagina's worden gewijzigd, worden naar de beheerde `.env` op het gedeelde volume geschreven en gelden op elke node; de instellingen die een herstart vereisen, vereisen die op elke node

---

## Voorbeeldopzet

De docker-repository heeft een compleet startpunt in [scale](https://github.com/ansibleforms/docker/tree/main/scale):

| Service | Image | Rol |
|---|---|---|
| `db` | `mariadb:11` | De database, met een gebruiker die alleen rechten heeft op het schema `AnsibleForms` |
| `controller1`, `controller2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=controller`, achter de load balancer |
| `worker1`, `worker2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=worker`: de tweede wacht en neemt het over |
| `rte` | `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | De [Node-runner](../rte/run.html), `RTE_MODE=inbound` en `RTE_FILES=local`: de controller belt hem aan |
| `lb` | `nginx:stable` | Handelt HTTPS af op poort 8443 en verdeelt de browsers over de controller-nodes met `ip_hash` |

De runner `rte` en de referentie waarmee hij zich aanmeldt (zijn adres `http://rte:8000` en `RTE_TOKEN`) worden gedeclareerd in de [configuratie-seed](../seed/) `seed.yaml`, die de worker bij elke start toepast; de runner stelt geen `RTE_URL` in en wordt niet op de host gepubliceerd.

De controller-nodes en de workers delen één `.env`, met de databasegebruiker, `ENCRYPTION_SECRET`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, `CONFIG_SEED_PATH`, `HTTPS=0` achter de load balancer en een `LOG_PATH` buiten het gedeelde volume. De runner heeft geen `env_file`: hij krijgt alleen `RTE_TOKEN` uit `compose.yaml`, dus hij bevat geen databasewachtwoord. De controller-nodes, de workers en de runner koppelen dezelfde persistente en ssh-volumes:

```bash
cp .env.example .env   # and fill in the secrets
docker compose up -d   # then https://localhost:8443
```

De service `rte` van het voorbeeld is nog de verouderde Node-runner. Om in plaats daarvan de Runner in Go te draaien, geef je hem het image `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` en de socket van de container-engine, zoals [Docker en Podman](../rte/runner/docker.html#docker-compose) laat zien.
