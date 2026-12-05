---
layout: default
title: Runner types
parent: Runners
nav_order: 1
---

# Runner types
{: .no_toc }

The products a runner can be, their address and login
{: .fs-6 .fw-300 }

The **Type** step offers one choice per product, each with a hint; AnsibleForms' reads *AnsibleForms' own runner, for playbooks and workflows*. AAP and Ascender are stored as a runner of type `awx` with a flavour (`aap` or `ascender`), which the config seed uses too:

| Type | Uri example | Project | Authentication |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | The `RTE_TOKEN` of the runner |
| AAP | `https://aap.example.com/api/controller/v2` | | An API token, or a user and password |
| Ascender | `https://ascender.example.com/api/v2` | | An API token, or a user and password |
| AWX | `https://awx.example.com/api/v2` | | An API token, or a user and password |
| Jenkins | `https://jenkins.example.com` | The folder the jobs are in (optional) | A user and that user's API token |
| Rundeck | `https://rundeck.example.com` | The project name | A user's API token |
| Semaphore | `https://semaphore.example.com` | The project id, the number in `/project/<id>` | A user's API token |

An AWX, AAP or Ascender address carries its API path: `/api/v2`, or `/api/controller/v2` for AAP 2.5 and later. An AnsibleForms runner, stored as type `rte`, is AnsibleForms' own: the [Runner](../rte/runner/), written in Go, which runs each job in a container of its own, or the deprecated [Node runner](../rte/run.html), the AnsibleForms image started with `AF_ROLE=rte`.
