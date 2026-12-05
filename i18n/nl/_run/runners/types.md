---
layout: default
title: Typen runners
parent: Runners
nav_order: 1
translated_from: 409524a9a00e8a60fc9d439b2ced32c792c1f722
---

# Typen runners
{: .no_toc }

De producten die een runner kan zijn, hun adres en aanmelding
{: .fs-6 .fw-300 }

De stap **Type** biedt één keuze per product, elk met een hint; die van AnsibleForms luidt *De eigen runner van AnsibleForms, voor playbooks en workflows*. AAP en Ascender worden opgeslagen als een runner van het type `awx` met een variant (`aap` of `ascender`), wat ook de configuratie-seed gebruikt:

| Type | Voorbeeld-uri | Project | Authenticatie |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | Het `RTE_TOKEN` van de runner |
| AAP | `https://aap.example.com/api/controller/v2` | | Een API-token, of een gebruiker en wachtwoord |
| Ascender | `https://ascender.example.com/api/v2` | | Een API-token, of een gebruiker en wachtwoord |
| AWX | `https://awx.example.com/api/v2` | | Een API-token, of een gebruiker en wachtwoord |
| Jenkins | `https://jenkins.example.com` | De map waarin de jobs staan (optioneel) | Een gebruiker en het API-token van die gebruiker |
| Rundeck | `https://rundeck.example.com` | De projectnaam | Het API-token van een gebruiker |
| Semaphore | `https://semaphore.example.com` | Het project-id, het getal in `/project/<id>` | Het API-token van een gebruiker |

Een adres van AWX, AAP of Ascender bevat het API-pad: `/api/v2`, of `/api/controller/v2` voor AAP 2.5 en later. Een AnsibleForms-runner, opgeslagen als type `rte`, is de eigen runner van AnsibleForms: de [Runner](../rte/runner/), geschreven in Go, die elke job in een eigen container draait, of de verouderde [Node-runner](../rte/run.html), de AnsibleForms-image gestart met `AF_ROLE=rte`.
