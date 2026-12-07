---
layout: default
title: Entorns d'execució
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: bfd4c28e6c0250418a4209ac60312993f59b5454
---

# Entorns d'execució
{: .no_toc }

Les imatges de les tasques: python, ansible-core i les teves col·leccions
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors i autors de formularis: què conté la imatge d'una tasca, com fer-ne una de pròpia, i on es desa.

---

## En aquesta secció

Cada pàgina cobreix una part de la vida d'un entorn d'execució, des del que conté fins a la tasca que s'hi executa:

| Pàgina | Què hi trobaràs |
|---|---|
| [Què hi ha dins](rte/images.html) | Les tres imatges publicades, construir-ne una de pròpia, i el contracte que parla un runner |
| [Al Dissenyador](rte/designer.html) | Definir un entorn d'execució al Dissenyador, desat a git, i compilar-lo |
| [Builder](rte/builder.html) | El builder que construeix, puja i signa els entorns d'execució del Dissenyador |
| [Registres](registries.html) | Els registres de contenidors on es pugen les imatges i d'on es baixen |
| [Una imatge per tasca](rte/job-image.html) | En quina imatge s'executa una tasca, les imatges que permet un runner, i les imatges privades |

---

## Com funciona

Un entorn d'execució és només el que hi ha dins de la imatge on s'executa una tasca, mai el runner que l'executa.

| Pas | Què passa |
|---|---|
| Definit | Publicat per AnsibleForms (`rte-base`, `rte-core`, `rte-full`), construït per tu, o descrit al Dissenyador |
| Construït | Un [builder](rte/builder.html) construeix un entorn d'execució del Dissenyador, el puja a un [registre](registries.html) i el signa |
| Nomenat | Un formulari en nomena un amb `executionEnvironment`, o s'aplica la **Imatge per defecte** del seu runner o `RTE_IMAGE` |
| Baixat | El [Runner](rte/runner/) baixa la imatge per a la tasca i executa la tasca en un contenidor d'aquesta imatge, que s'elimina en acabar |

El runner de Node, obsolet, no té una imatge per tasca: la seva pròpia imatge és l'entorn d'execució de cada tasca que executa.
