---
layout: default
title: Environnements d'exécution
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: 354ee79a0dee885108798c20af3037bb81f6530c
---

# Environnements d'exécution
{: .no_toc }

Les images où tournent les jobs : python, ansible-core et vos collections
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs et les auteurs de formulaires : ce que contient l'image d'un job, comment créer la vôtre, et où elle est conservée.

---

## Dans cette section

Chaque page couvre une partie de la vie d'un environnement d'exécution, de son contenu au job qui s'y exécute :

| Page | Ce qu'elle couvre |
|---|---|
| [Ce qu'il contient](rte/images.html) | Les trois images publiées, la création de la vôtre, et le contrat que suit un runner |
| [Dans le concepteur](rte/designer.html) | Définir un environnement d'exécution dans le concepteur, conservé dans git, et le construire |
| [Builder](rte/builder.html) | Le builder qui construit, pousse et signe les environnements d'exécution du concepteur |
| [Registres](registries.html) | Les registres de conteneurs vers lesquels les images sont poussées et depuis lesquels elles sont tirées |
| [Une image par job](rte/job-image.html) | L'image dans laquelle s'exécute un job, les images qu'un runner autorise, et les images privées |

---

## Fonctionnement

Un environnement d'exécution n'est que le contenu de l'image dans laquelle s'exécute un job, jamais le runner qui l'exécute.

| Étape | Ce qui se passe |
|---|---|
| Défini | Publié par AnsibleForms (`rte-base`, `rte-core`, `rte-full`), construit par vous, ou décrit dans le concepteur |
| Construit | Un [builder](rte/builder.html) construit l'environnement d'exécution d'un concepteur, le pousse vers un [registre](registries.html) et le signe |
| Nommé | Un formulaire en nomme un avec `executionEnvironment`, sinon l'**Image par défaut** de son runner ou `RTE_IMAGE` s'applique |
| Tiré | Le [Runner](rte/runner/) tire l'image pour le job et exécute le job dans un conteneur de celle-ci, supprimé à sa fin |

Le runner Node, déprécié, n'a pas d'image par job : sa propre image est l'environnement d'exécution de chaque job qu'il exécute.
