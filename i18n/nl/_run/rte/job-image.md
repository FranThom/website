---
layout: default
title: Een image per job
parent: Uitvoeringsomgevingen
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Een image per job
{: .no_toc }

In welk image een job draait, de images die een runner toestaat, privé-images
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: vanaf 7.9.0 draait de [Runner](runner/) elke job in het image van een uitvoeringsomgeving, per job gekozen.

---

## Het image van de jobs

Een job draait in het image dat `RTE_IMAGE` noemt, standaard `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, tenzij zijn formulier een ander noemt. Het image brengt python en ansible-core mee, en de collecties en bibliotheken die de playbooks gebruiken. De runner zelf brengt geen van beide: hij is één kleine binary, zonder Node.js of Python. Een ander van de [gepubliceerde images](images.html), of een eigen image met python en ansible-core, werkt ook: bouw het zoals [Je eigen RTE bouwen](images.html#build-your-own-rte) laat zien, of in de [Designer](designer.html).

---

## Welk image

Vanaf 7.9.0 mag een job in een ander image draaien, dat de controller met de job meestuurt en dat de runner ophaalt voordat hij de job start. Het image is het image dat zijn formulier noemt met `executionEnvironment`, anders het **Standaardimage** van de runner op [zijn pagina](../runners/runner-page.html#the-settings-tab), anders `RTE_IMAGE`. De controller biedt alleen zijn toegestane images aan: een formulier noemt `rte-full`, `rte-core` of een uitvoeringsomgeving van de Designer met een geslaagde build (zie [Zijn uitvoeringsomgeving](../forms/ansible.html#its-execution-environment)).

Een Node-runner draait elke job in zijn eigen image, dus een job die een image noemt, mislukt daar, met een melding die dat zegt.

---

## Toegestane images

Twee instellingen van de runner kiezen en beperken de images waarin zijn jobs draaien:

| Variabele | Wat ze doet |
|---|---|
| `RTE_IMAGE` | Het image van een job die er geen noemt (het **Standaardimage** van de runnerpagina wint ervan) |
| `RTE_IMAGES_ALLOWED` | Patronen van de images die een job mag noemen, gescheiden door komma's, `*` voor elke tekst (`ghcr.io/myteam/*`); leeg: alle |

De runner vertrouwt de controller met de playbooks die hij draait, dus standaard neemt hij elk image dat de controller stuurt. `RTE_IMAGES_ALLOWED` voegt een controle toe aan de kant van de runner, voor een controller die gedeeld of minder vertrouwd is: een patroon moet het hele image dekken, slashes inbegrepen, en de runner weigert een job waarvan geen patroon het image dekt, met de naam van het image.

---

## Privé-images

Een privé-image wordt opgehaald met de aanmelding van zijn [registry](../registries.html), verzegeld meegestuurd met de job. Die aanmelding wordt gebruikt voor die ene pull en nooit aan de job gegeven. Op Kubernetes halen de pods van de jobs het op met de secrets die `RTE_IMAGE_PULL_SECRETS` noemt (zie [Kubernetes](runner/kubernetes.html)).
