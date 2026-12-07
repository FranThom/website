---
layout: default
title: Wat erin zit
parent: Uitvoeringsomgevingen
nav_order: 1
translated_from: 6686272f7c16252d1a155a5af656b522f5c77a71
---

# Wat er in een uitvoeringsomgeving zit
{: .no_toc }

De drie gepubliceerde images, je eigen, en het contract van een runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De EE-images

Een uitvoeringsomgeving is het image waarin een job draait: python, ansible-core, en de collecties en bibliotheken die de playbooks gebruiken. Er worden er drie in lagen gepubliceerd, elk gebouwd op de vorige, met dezelfde tags als de controller (zie [Image-tags](../installation/#image-tags)):

| Image | Wat erin zit | Gebruik het |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js en de controller (de [Node-runner](run.html)), git, ssh en sshpass. Geen python en geen ansible, dus op zichzelf draait het geen playbook | Om een image te bouwen met je eigen versies van python en ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | De base, plus python 3.14, ansible-core en een paar gangbare bibliotheken (`jmespath`, `netaddr`, `requests`, `paramiko`). Geen collecties | Om een kleiner image te bouwen met alleen de collecties en bibliotheken die je playbooks gebruiken |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | De core, plus het pakket `ansible` op dezelfde ansible-core, en wat de image van AnsibleForms 6.5 had: de collecties van NetApp, AWS en community, `pandas`, `pyvmomi`, `boto3`, de mariadb-client, ytt en een paar os-tools | Draai het zoals het is: playbooks van 6.5 vinden wat ze gebruikten |

De [Runner](runner/) draait elke job in een container van een ervan, `rte-core` tenzij anders ingesteld, en de Node-runner draait zelf in een ervan. Elke laag draait als de gebruiker `node` (uid 1000), en de playbooks draaien ook als die gebruiker.

Vanaf 7.6.0 wordt elke laag onder dezelfde tag gepubliceerd voor `linux/amd64` en `linux/arm64`. Een image dat je zelf bouwt, is gebouwd voor de architectuur van de machine die het bouwt: voor arm64-hosts bouw je het dus op zo'n arm64-host zelf, of op een andere machine met `docker buildx build --platform linux/arm64`.

---

## Je eigen RTE bouwen

Bouw op `ansibleforms-rte-core` en voeg de collecties en python-bibliotheken van je playbooks toe, zoals dit NetApp-Dockerfile:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

De python-omgeving en de map met collecties zijn van `node`, dus deze installaties hebben geen root nodig. Een laag die os-pakketten installeert, schakelt daarvoor over naar `USER root` en aan het einde terug naar `USER node`. Bouw op `ansibleforms-rte-base`, dat geen van beide heeft, om je eigen python en ansible mee te brengen.

Houd de image op de release van de controller: `:7` volgt de `:7` van de controller. Collecties en rollen kunnen ook worden gekoppeld in plaats van ingebakken, op `/etc/ansible/collections` en `/etc/ansible/roles`. Dan is er per wijziging geen nieuwe build nodig, maar hangt wat er draait af van dat volume; python-bibliotheken gaan altijd in de image. Alles inbakken is reproduceerbaar en start snel, en is daarom de manier voor productie.

De Designer kan zo'n image ook definiëren en voor je bouwen: zie [In de Designer](designer.html).

---

## Het contract

Wat de controller en een AnsibleForms-runner moeten delen, is hun contract, een nummer dat beide melden. Een runner van een oudere release blijft werken met een nieuwere controller zolang beide hetzelfde contract spreken; als een release het wijzigt, zeggen de release notes dat de runners moeten worden bijgewerkt. Elke modus heeft een eigen contract:

| Modus | Contract | Bij een verschil |
|---|---|---|
| Uitgaand, Inkomend | 3, nieuw in 7.3.0 | De controller sluit de socket van de runner met de code `4409` en logt *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Een uitgaande runner logt *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Een job die met een ander contract wordt gestuurd, wordt geweigerd |
| Database (verouderd) | 2, sinds 7.0.0 | De runner weigert de jobs van de controller |

**Verbinding testen** op de runner zegt welk contract hij spreekt en welk de controller nodig heeft (zie [Verbinding testen](../runners/runner-page.html#test-connection)), en de rij **Runners** van de pagina **Status** voert dezelfde controle uit.
