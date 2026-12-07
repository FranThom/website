---
layout: default
title: An image per job
parent: Execution environments
nav_order: 5
---

# An image per job
{: .no_toc }

Which image a job runs in, the images a runner allows, private images
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: from 7.9.0 the [Runner](runner/) runs each job in the image of an execution environment, chosen per job.

---

## The jobs' image

A job runs in the image `RTE_IMAGE` names, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` by default, unless its form names another. The image brings python and ansible-core, and the collections and libraries the playbooks use. The runner itself brings neither: it is one small binary, without Node.js or Python. Another of the [published images](images.html), or one of your own with python and ansible-core, works too: build it as [Build your own RTE](images.html#build-your-own-rte) shows, or in the [Designer](designer.html).

---

## Which image

From 7.9.0 a job may run in another image, which the controller sends with the job and the runner pulls before it starts the job. The image is the one its form names with `executionEnvironment`, else the runner's **Default image** on [its page](../runners/runner-page.html#the-settings-tab), else `RTE_IMAGE`. The controller offers only its allowed images: a form names `rte-full`, `rte-core` or an execution environment of the Designer with a successful build (see [Its execution environment](../forms/ansible.html#its-execution-environment)).

A Node runner runs every job in its own image, so a job that names an image fails there, saying so.

---

## Allowed images

Two settings of the runner choose and limit the images its jobs run in:

| Variable | What it does |
|---|---|
| `RTE_IMAGE` | The image of a job that names none (the runner page's **Default image** wins over it) |
| `RTE_IMAGES_ALLOWED` | Patterns of the images a job may name, separated by commas, `*` for any text (`ghcr.io/myteam/*`); empty: any |

The runner trusts the controller with the playbooks it runs, so by default it takes any image the controller sends. `RTE_IMAGES_ALLOWED` adds a check on the runner's side, for a controller that is shared or less trusted: a pattern matches the whole image, slashes included, and the runner refuses a job whose image no pattern matches, naming the image.

---

## Private images

A private image is pulled with the login of its [registry](../registries.html), sent sealed with the job. That login is used for that one pull and never given to the job. On Kubernetes the jobs' pods pull with the secrets `RTE_IMAGE_PULL_SECRETS` names instead (see [Kubernetes](runner/kubernetes.html)).
