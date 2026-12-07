---
layout: default
title: Uitvoeringsomgevingen
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: bfd4c28e6c0250418a4209ac60312993f59b5454
---

# Uitvoeringsomgevingen
{: .no_toc }

De images waarin jobs draaien: python, ansible-core en je collecties
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en formulierauteurs: wat het image van een job bevat, hoe je er zelf een maakt, en waar het wordt bewaard.

---

## In deze sectie

Elke pagina behandelt een deel van het leven van een uitvoeringsomgeving, van wat erin zit tot de job die erin draait:

| Pagina | Wat er aan bod komt |
|---|---|
| [Wat erin zit](rte/images.html) | De drie gepubliceerde images, er zelf een bouwen, en het contract dat een runner spreekt |
| [In de Designer](rte/designer.html) | Een uitvoeringsomgeving definiëren in de Designer, bewaard in git, en hem bouwen |
| [Builder](rte/builder.html) | De builder die de uitvoeringsomgevingen van de Designer bouwt, pusht en ondertekent |
| [Registries](registries.html) | De containerregistries waarnaar de images worden gepusht en waarvandaan ze worden gepulld |
| [Een image per job](rte/job-image.html) | In welk image een job draait, de images die een runner toestaat, en privé-images |

---

## Hoe het werkt

Een uitvoeringsomgeving is alleen wat er in het image zit waarin een job draait, nooit de runner die hem draait.

| Stap | Wat er gebeurt |
|---|---|
| Gedefinieerd | Gepubliceerd door AnsibleForms (`rte-base`, `rte-core`, `rte-full`), door jou gebouwd, of beschreven in de Designer |
| Gebouwd | Een [builder](rte/builder.html) bouwt de uitvoeringsomgeving van de Designer, pusht hem naar een [registry](registries.html) en ondertekent hem |
| Genoemd | Een formulier noemt er een met `executionEnvironment`, of het **Standaardimage** of `RTE_IMAGE` van zijn runner geldt |
| Gepulld | De [Runner](rte/runner/) pullt het image voor de job en draait de job in een container ervan, die aan het einde wordt verwijderd |

De Node-runner, verouderd, heeft geen image per job: zijn eigen image is de uitvoeringsomgeving van elke job die hij draait.
