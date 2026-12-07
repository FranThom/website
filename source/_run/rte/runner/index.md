---
layout: default
title: AnsibleForms runner
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
---

# The AnsibleForms runner
{: .no_toc }

AnsibleForms' own runner, in Go: each job in a container of its own
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: what AnsibleForms' own runner is, where it runs, and what it may touch.

| Page | What it covers |
|---|---|
| [Modes](../modes.html) | Outbound, inbound or database: who opens the connection, the spool, the job's files |
| [Settings](settings.html) | Every environment variable it reads, and its default |
| [Docker and Podman](docker.html) | Run it on a container host, from its image or as a static binary |
| [Kubernetes](kubernetes.html) | Run it in a cluster, each job in a pod of its own, and the Role it needs |
| [Several runners](../several.html) | Capacity, several runners, and what happens when one stops or dies |
| [Another datacenter](../another-datacenter.html) | A runbook: add a runner in a second datacenter, from a bare host to its first job |
| [The Node runner](../run.html) | The first runner, written in Node.js: deprecated, and removed in 8.0 |

---

## What it is

AnsibleForms runs no playbook in the controller container: the job of an `ansible` form or a workflow goes to a [runner](../../runners.html) of type AnsibleForms. That runner is the Runner, a product of its own, [ansibleforms/runner](https://github.com/ansibleforms/runner), written in Go. It joins the controller and runs the playbooks and workflows the controller hands it, each in a fresh container of its own, on Docker, Podman or Kubernetes, removed once the job ends. The container runs the image of a [execution environment](../../runtime-environments.html).

It talks to the controller over one WebSocket and holds no database credentials ([`RTE_MODE`](settings.html#the-controller) `outbound` or `inbound`, see [Modes](../modes.html)). The deprecated database mode stays on the [Node runner](../run.html) until 8.0: a runner still in database mode moves to a socket mode first, as [Database (deprecated)](../modes.html#database-deprecated) shows.

---

## Who starts it

The runner is a long-running container or service you run yourself, next to the controller or in another network.

| How you run AnsibleForms | Who starts the runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | The `rte` service of `docker-compose.yml`, next to `app` and `mysqldb`. Its config seed declares it as the default runner `rte`, inbound, at `http://rte:8000` |
| [Helm chart](../../installation/kubernetes.html) | Kubernetes, in the controller's pod (`containers.rte`). The controller dials it on `127.0.0.1`, inbound, and the chart's seed declares it as the default runner (see [Kubernetes](kubernetes.html#with-helm)) |
| [The installer](../../installation/installer.html) | Docker Compose or the Helm chart as above, or a runner of its own on a server, which asks to join and waits for an admin's approval |
| `docker run` or `podman run` | You, as [Docker and Podman](docker.html) shows, on any host that reaches the controller, or that the controller reaches |

The container engine is yours: Docker or Podman on the host, or your Kubernetes cluster, installed and kept up to date by you. The controller never talks to it: only the runner does, through the engine's socket or the Kubernetes API, to start its jobs' containers.

---

## How it works

The controller hands each job to one of its runners, with the playbook's files and the job's credentials sealed for it.

1. **The job's container** : the runner starts a container of the job's image (see [An image per job](#an-image-per-job)), and writes the job on its stdin: its files, extra vars and secrets
2. **The run** : in that container the runner's own binary runs the playbook with the image's ansible-core, with its inventory, credentials, limit and extra vars
3. **The output** : the job's output, events and end come back as numbered lines, which the runner reads as the container's logs and sends to the controller, its secrets masked
4. **The end** : the container is removed once the job ends. An abort stops the container

Nothing is shared on the network or on a disk between the runner and its jobs. A restarted runner finds its jobs' containers and reads on where it stopped, and what the controller did not store yet is sent again after a reconnect.

---

## Pause and resume

From Runner 7.10.0 a playbook job can be paused and resumed on Docker, Podman and Kubernetes, as on the Node runner. A pause lets the playbook finish the task it runs and holds it before its next one, its process alive, until a resume lets it go on. The runner keeps its pauses over a restart, and a playbook whose container a restart lost resumes at its first unfinished task.

A pause does not reach every job:

- On Kubernetes, a job started before the runner's upgrade to 7.10.0 cannot be paused
- A pause that cannot reach a job is logged by the runner, and the job runs on

Who may pause a job, and what a pause does to a workflow, is described in [Pausing jobs](../../jobs/pausing.html).

---

## Modes and engines

Two settings shape a runner: how it meets the controller, and what runs its jobs' containers.

| `RTE_MODE` | How it joins |
|---|---|
| `outbound` (default) | It dials the controller and keeps one socket open: no port to open on the runner's side |
| `inbound` | The controller dials it: for a runner the controller can reach, but not the other way round |

| `RTE_ENGINE` | What the runner needs |
|---|---|
| `docker` | The Docker socket mounted (`RTE_ENGINE_SOCKET` or `DOCKER_HOST` when it is elsewhere) |
| `podman` | The Podman socket mounted (`RTE_ENGINE_SOCKET` or `CONTAINER_HOST` when it is elsewhere) |
| `kubernetes` | A pod whose service account has the [Role](kubernetes.html#the-role) it needs |

Without `RTE_ENGINE` it picks `kubernetes` when it runs in a pod, else `docker`.

A runner asks to join and waits for an admin's approval, or a [join token](../../runners/list.html#join-tokens) approves it at once (see [Asking to join](../../runners/list.html#asking-to-join)).

---

## An image per job

A job runs in the image of an execution environment, `RTE_IMAGE` unless its form or the runner's page names another. The image brings python, ansible-core and the collections; the runner itself is one small binary, without Node.js or Python. [An image per job](../job-image.html) describes how the image is chosen, how `RTE_IMAGES_ALLOWED` limits the images a runner takes, and how a private one is pulled.

---

## The security boundary

The runner runs code that form authors wrote, so it is built to hold as little as possible:

* **Its token only** : the runner holds no database credentials and no `ENCRYPTION_SECRET`. It takes no call but the controller's socket, with its token, and has no users, no login and no web pages. Over the socket it can only run the jobs the controller sends it, report on them and ask for their files: it cannot create a job, read another job or hand out credentials
* **Sealed secrets** : the runner never reads the credentials table nor a secret store. It gets the secrets of the jobs it runs, sealed for its token and that job id only, so a bundle meant for another runner or another job does not open, and a changed byte is refused
* **A checked connection** : outbound, the runner checks the controller's certificate. Inbound over HTTPS, the controller pins the runner's own certificate when it joins, and dials it only when it presents that one (see [Modes](../modes.html#inbound)). An inbound runner over plain HTTP belongs on a private network, such as the Docker Compose project's
* **No templates from users** : {% raw %}a form value that holds `{{`, `{%` or `{#` reaches the playbook as an unsafe string{% endraw %} that ansible never templates, unless the form sets `allowJinjaInExtravars`, and no shell ever runs the command line
* **Not root** : the runner and its jobs run as uid 1000, so a playbook can do what that user can in its container, and no more

Treat its container, the engine socket it holds, its images and its environment with the same care as the controller's.

---

## Next to the Node runner

Both are runners of type AnsibleForms to the controller, and a controller may have some of each.

| | Node runner | Runner |
|---|---|---|
| Written in | Node.js, the controller with `AF_ROLE=rte` | Go, one static binary |
| Modes | `outbound`, `inbound`, and `database` (deprecated) | `outbound` and `inbound` |
| Where a playbook runs | In the runner's own container, as a child process | In a fresh container per job, of the job's image |
| What it needs | python and ansible in its own image | A Docker or Podman socket, or a Role on Kubernetes |
| Pause and resume | Yes | Yes, from 7.10.0, on Docker, Podman and Kubernetes |
| Image | `ansibleforms-rte-base`, `-core` or `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

The Node runner is deprecated, and removed in 8.0 with database mode: [The Node runner](../run.html) describes it until then.

---

## Releases

The runner's version follows AnsibleForms': each release of the app has a runner of the same version, from 7.8.0 on. Each release publishes the image `ghcr.io/ansibleforms/ansibleforms-rte-runner` for amd64 and arm64, and static Linux binaries for amd64 and arm64 with their `SHA256SUMS`, on the [releases](https://github.com/ansibleforms/runner/releases) of ansibleforms/runner. Its changes are in its [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

A runner works with any controller of the same socket contract, whatever its release.
