---
layout: default
title: Una imagen por trabajo
parent: Entornos de ejecución
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Una imagen por trabajo
{: .no_toc }

Qué imagen ejecuta un trabajo, las que permite un runner, las privadas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: desde la 7.9.0 el [Runner](runner/) ejecuta cada trabajo en la imagen de un entorno de ejecución, elegida por trabajo.

---

## La imagen de los trabajos

Un trabajo se ejecuta en la imagen que nombra `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por defecto, salvo que su formulario nombre otra. La imagen trae python y ansible-core, y las colecciones y librerías que usan los playbooks. El runner no trae ninguno de los dos: es un único binario pequeño, sin Node.js ni Python. Otra de las [imágenes publicadas](images.html), o una tuya con python y ansible-core, también sirve: constrúyela como muestra [Construir tu propio RTE](images.html#build-your-own-rte), o en el [Diseñador](designer.html).

---

## Qué imagen

Desde la 7.9.0 un trabajo puede ejecutarse en otra imagen, que el controlador envía con el trabajo y el runner descarga antes de arrancarlo. La imagen es la que nombra su formulario con `executionEnvironment`, si no la **Imagen predeterminada** del runner en [su página](../runners/runner-page.html#the-settings-tab), y si no `RTE_IMAGE`. El controlador solo ofrece sus imágenes permitidas: un formulario nombra `rte-full`, `rte-core` o un entorno de ejecución del Diseñador con una construcción correcta (consulta [Su entorno de ejecución](../forms/ansible.html#its-execution-environment)).

Un runner de Node ejecuta cada trabajo en su propia imagen, así que un trabajo que nombra una imagen falla allí, y lo indica.

---

## Imágenes permitidas

Dos ajustes del runner eligen y limitan las imágenes en las que se ejecutan sus trabajos:

| Variable | Qué hace |
|---|---|
| `RTE_IMAGE` | La imagen de un trabajo que no nombra ninguna (la **Imagen predeterminada** de la página del runner tiene prioridad) |
| `RTE_IMAGES_ALLOWED` | Patrones de las imágenes que puede nombrar un trabajo, separados por comas, `*` para cualquier texto (`ghcr.io/myteam/*`); vacío: cualquiera |

El runner confía al controlador los playbooks que ejecuta, así que por defecto acepta cualquier imagen que el controlador envíe. `RTE_IMAGES_ALLOWED` añade una comprobación en el lado del runner, para un controlador compartido o de menos confianza: un patrón coincide con la imagen entera, barras incluidas, y el runner rechaza un trabajo cuya imagen no coincide con ningún patrón, nombrando la imagen.

---

## Imágenes privadas

Una imagen privada se descarga con el inicio de sesión de su [registro](../registries.html), enviado sellado con el trabajo. Ese inicio de sesión se usa solo para esa descarga y nunca se entrega al trabajo. En Kubernetes los pods de los trabajos descargan en su lugar con los secretos que nombra `RTE_IMAGE_PULL_SECRETS` (consulta [Kubernetes](runner/kubernetes.html)).
