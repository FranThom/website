---
layout: default
title: Ambienti di esecuzione
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: 354ee79a0dee885108798c20af3037bb81f6530c
---

# Ambienti di esecuzione
{: .no_toc }

Le immagini in cui girano i job: python, ansible-core e le tue collection
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori e gli autori dei moduli: cosa contiene l'immagine di un job, come crearne una tua, e dove viene conservata.

---

## In questa sezione

Ogni pagina copre una parte della vita di un ambiente di esecuzione, da cosa contiene al job che vi gira:

| Pagina | Cosa tratta |
|---|---|
| [Cosa contiene](rte/images.html) | Le tre immagini pubblicate, costruirne una tua, e il contratto che parla un runner |
| [Nel Designer](rte/designer.html) | Definire un ambiente di esecuzione nel Designer, conservato in git, e costruirlo |
| [Builder](rte/builder.html) | Il builder che costruisce, invia e firma gli ambienti di esecuzione del Designer |
| [Registri](registries.html) | I registri di container in cui le immagini vengono inviate e da cui vengono scaricate |
| [Un'immagine per job](rte/job-image.html) | In quale immagine gira un job, le immagini che un runner consente, e le immagini private |

---

## Come funziona

Un ambiente di esecuzione è solo ciò che sta dentro l'immagine in cui gira un job, mai il runner che lo esegue.

| Passo | Cosa succede |
|---|---|
| Definito | Pubblicato da AnsibleForms (`rte-base`, `rte-core`, `rte-full`), costruito da te, o descritto nel Designer |
| Costruito | Un [builder](rte/builder.html) costruisce un ambiente di esecuzione del Designer, lo invia a un [registro](registries.html) e lo firma |
| Nominato | Un modulo ne nomina uno con `executionEnvironment`, altrimenti vale l'**Immagine predefinita** del suo runner o `RTE_IMAGE` |
| Scaricato | Il [Runner](rte/runner/) scarica l'immagine per il job ed esegue il job in un suo container, rimosso alla fine |

Il runner Node, deprecato, non ha un'immagine per job: la sua immagine è l'ambiente di esecuzione di ogni job che esegue.
