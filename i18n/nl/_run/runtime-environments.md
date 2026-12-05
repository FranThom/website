---
layout: default
title: Runtime-omgevingen
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: 354ee79a0dee885108798c20af3037bb81f6530c
---

# Runtime-omgevingen
{: .no_toc }

De images waarin jobs draaien: python, ansible-core en je collecties
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en formulierauteurs: wat het image van een job bevat, hoe je er zelf een maakt, en waar het wordt bewaard.

---

## In deze sectie

Elke pagina behandelt een deel van het leven van een runtime-omgeving, van wat erin zit tot de job die erin draait:

| Pagina | Wat er aan bod komt |
|---|---|
| [Wat erin zit](rte/images.html) | De drie gepubliceerde images, er zelf een bouwen, en het contract dat een runner spreekt |
| [In de Designer](rte/designer.html) | Een runtime-omgeving definiëren in de Designer, bewaard in git, en hem bouwen |
| [Builder](rte/builder.html) | De builder die de runtime-omgevingen van de Designer bouwt, pusht en ondertekent |
| [Registries](registries.html) | De containerregistries waarnaar de images worden gepusht en waarvandaan ze worden gepulld |
| [Een image per job](rte/job-image.html) | In welk image een job draait, de images die een runner toestaat, en privé-images |

---

## Hoe het werkt

Een runtime-omgeving is alleen wat er in het image zit waarin een job draait, nooit de runner die hem draait.

| Stap | Wat er gebeurt |
|---|---|
| Gedefinieerd | Gepubliceerd door AnsibleForms (`rte-base`, `rte-core`, `rte-full`), door jou gebouwd, of beschreven in de Designer |
| Gebouwd | Een [builder](rte/builder.html) bouwt de runtime-omgeving van de Designer, pusht hem naar een [registry](registries.html) en ondertekent hem |
| Genoemd | Een formulier noemt er een met `executionEnvironment`, of het **Standaardimage** of `RTE_IMAGE` van zijn runner geldt |
| Gepulld | De [Runner](rte/runner/) pullt het image voor de job en draait de job in een container ervan, die aan het einde wordt verwijderd |

De Node-runner, verouderd, heeft geen image per job: zijn eigen image is de runtime-omgeving van elke job die hij draait.
