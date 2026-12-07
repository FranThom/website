---
layout: default
title: Execution environments
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
---

# Execution environments
{: .no_toc }

The images jobs run in: python, ansible-core and your collections
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators and form authors: what a job's image holds, how to make one of your own, and where it is kept.

---

## In this section

Each page covers one part of an execution environment's life, from what is in it to the job that runs in it:

| Page | What it covers |
|---|---|
| [What's in one](rte/images.html) | The three published images, building one of your own, and the contract a runner speaks |
| [In the Designer](rte/designer.html) | Defining an execution environment in the Designer, kept in git, and building it |
| [Builder](rte/builder.html) | The builder that builds, pushes and signs the Designer's execution environments |
| [Registries](registries.html) | The container registries the images are pushed to and pulled from |
| [An image per job](rte/job-image.html) | Which image a job runs in, the images a runner allows, and private images |

---

## How it works

An execution environment is only what is inside the image a job runs in, never the runner that runs it.

| Step | What happens |
|---|---|
| Defined | Published by AnsibleForms (`rte-base`, `rte-core`, `rte-full`), built by you, or described in the Designer |
| Built | A [builder](rte/builder.html) builds a Designer's execution environment, pushes it to a [registry](registries.html) and signs it |
| Named | A form names one with `executionEnvironment`, or its runner's **Default image** or `RTE_IMAGE` applies |
| Pulled | The [Runner](rte/runner/) pulls the image for the job and runs the job in a container of it, removed at its end |

The Node runner, deprecated, has no image per job: its own image is the execution environment of every job it runs.
