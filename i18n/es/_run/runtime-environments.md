---
layout: default
title: Entornos de ejecución
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: bfd4c28e6c0250418a4209ac60312993f59b5454
---

# Entornos de ejecución
{: .no_toc }

Las imágenes de los trabajos: python, ansible-core y tus colecciones
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores y autores de formularios: qué contiene la imagen de un trabajo, cómo hacer una propia y dónde se guarda.

---

## En esta sección

Cada página cubre una parte de la vida de un entorno de ejecución, desde lo que contiene hasta el trabajo que se ejecuta en él:

| Página | Qué trata |
|---|---|
| [Qué contiene](rte/images.html) | Las tres imágenes publicadas, construir una propia, y el contrato que habla un runner |
| [En el Diseñador](rte/designer.html) | Definir un entorno de ejecución en el Diseñador, guardado en git, y construirlo |
| [Builder](rte/builder.html) | El builder que construye, sube y firma los entornos de ejecución del Diseñador |
| [Registros](registries.html) | Los registros de contenedores a los que se suben las imágenes y de los que se descargan |
| [Una imagen por trabajo](rte/job-image.html) | En qué imagen se ejecuta un trabajo, las imágenes que permite un runner, e imágenes privadas |

---

## Cómo funciona

Un entorno de ejecución es solo lo que hay dentro de la imagen en la que se ejecuta un trabajo, nunca el runner que lo ejecuta.

| Paso | Qué ocurre |
|---|---|
| Definido | Publicado por AnsibleForms (`rte-base`, `rte-core`, `rte-full`), construido por ti, o descrito en el Diseñador |
| Construido | Un [builder](rte/builder.html) construye un entorno de ejecución del Diseñador, lo sube a un [registro](registries.html) y lo firma |
| Nombrado | Un formulario nombra uno con `executionEnvironment`, o se aplica la **Imagen predeterminada** de su runner o `RTE_IMAGE` |
| Descargado | El [Runner](rte/runner/) descarga la imagen para el trabajo y lo ejecuta en un contenedor de ella, que se elimina al terminar |

El runner de Node, obsoleto, no tiene una imagen por trabajo: su propia imagen es el entorno de ejecución de cada trabajo que ejecuta.
