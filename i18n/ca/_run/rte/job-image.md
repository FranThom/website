---
layout: default
title: Una imatge per tasca
parent: Entorns d'execució
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Una imatge per tasca
{: .no_toc }

La imatge d'una tasca, les que permet un runner, les imatges privades
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: des de la 7.9.0 el [Runner](runner/) executa cada tasca a la imatge d'un entorn d'execució, triada per a cada tasca.

---

## La imatge de les tasques

Una tasca s'executa a la imatge que nomena `RTE_IMAGE`, per defecte `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, tret que el formulari en nomeni una altra. La imatge porta python i ansible-core, i les col·leccions i biblioteques que fan servir els playbooks. El runner mateix no porta cap de les dues coses: és un petit binari, sense Node.js ni Python. Una altra de les [imatges publicades](images.html), o una de pròpia amb python i ansible-core, també funciona: construeix-la com mostra [Construir el teu propi RTE](images.html#build-your-own-rte), o al [Dissenyador](designer.html).

---

## Quina imatge

Des de la 7.9.0 una tasca pot executar-se en una altra imatge, que el controlador envia amb la tasca i el runner baixa abans d'iniciar-la. La imatge és la que el seu formulari nomena amb `executionEnvironment`, si no la **Imatge per defecte** del runner a [la seva pàgina](../runners/runner-page.html#the-settings-tab), si no `RTE_IMAGE`. El controlador només ofereix les imatges permeses: un formulari nomena `rte-full`, `rte-core` o un entorn d'execució del Dissenyador amb una compilació correcta (vegeu [El seu entorn d'execució](../forms/ansible.html#its-execution-environment)).

Un runner de Node executa cada tasca en la seva pròpia imatge, així que una tasca que nomena una imatge hi falla, i ho diu.

---

## Imatges permeses

Dos ajustos del runner trien i limiten les imatges on s'executen les seves tasques:

| Variable | Què fa |
|---|---|
| `RTE_IMAGE` | La imatge d'una tasca que no en nomena cap (la **Imatge per defecte** de la pàgina del runner hi té preferència) |
| `RTE_IMAGES_ALLOWED` | Patrons de les imatges que una tasca pot nomenar, separats per comes, `*` per a qualsevol text (`ghcr.io/myteam/*`); buit: qualsevol |

El runner confia en el controlador pel que fa als playbooks que executa, així que per defecte accepta qualsevol imatge que el controlador envia. `RTE_IMAGES_ALLOWED` afegeix una comprovació a la banda del runner, per a un controlador compartit o de menys confiança: un patró coincideix amb tota la imatge, barres incloses, i el runner rebutja una tasca la imatge de la qual no coincideix amb cap patró, i nomena la imatge.

---

## Imatges privades

Una imatge privada es baixa amb l'accés del seu [registre](../registries.html), enviat segellat amb la tasca. Aquest accés es fa servir només per a aquella baixada i mai no es dona a la tasca. A Kubernetes els pods de les tasques baixen la imatge amb els secrets que nomena `RTE_IMAGE_PULL_SECRETS` (vegeu [Kubernetes](runner/kubernetes.html)).
