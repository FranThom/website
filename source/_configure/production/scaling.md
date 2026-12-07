---
layout: default
title: Scaling
parent: Running in production
nav_order: 4
---

# Scaling
{: .no_toc }

Several controller nodes and a worker, next to one or more runners
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Roles

Every AnsibleForms container runs the same server code, and [`AF_ROLE`](../customization/server.html#env_AF_ROLE) decides what it does:

| `AF_ROLE` | Image | Runs | How many |
|---|---|---|---|
| `all` (unset) | `ansibleforms` | The controller's web interface and API, and the worker, in one process: the default | 1 |
| `controller` | `ansibleforms` | The web interface and the API | As many as you like, behind a load balancer |
| `worker` | `ansibleforms` | The background work: the database schema and its upgrades, the config seed, the schedules, the nightly backup, the repository syncs and the cleanups | One at work; more wait and take over |
| `rte` | `ansibleforms-rte-full` (or `-rte-core`, `-rte-base`) | The deprecated [Node runner](../rte/run.html): the playbooks, in its own container | As many as you like |

The smallest installation is one container without `AF_ROLE` next to one runner: this is what the [Docker Compose project](../installation/docker-compose.html) and the [Helm chart](../installation/kubernetes.html) run. Any other value of `AF_ROLE` stops the process at its start.

Up to 7.7, the `controller` role was called `app`. Since 7.8.0 `AF_ROLE=app` is deprecated and removed in 8.0: it still runs as `controller`, with a warning in the log at start, and the node keeps its `app-` name, so it finds its own jobs again after the upgrade.

---

## The runner

The runner that runs the playbooks has its own section: [AnsibleForms runner](../rte/runner/). AnsibleForms' own runner is the Runner, in Go, a product of its own with its own image (`ansibleforms-rte-runner`), not a role of this server. It starts each job in a container of its own, a pod on Kubernetes, of a [execution environment](../runtime-environments.html)'s image, so the jobs' CPU and memory are taken on its container host or cluster, not in the runner's container. The section covers [its modes](../rte/modes.html), [several runners](../rte/several.html), [another datacenter](../rte/another-datacenter.html), and [the Node runner](../rte/run.html), the deprecated `rte` role above, which runs every playbook inside its own container.

---

## Several controller nodes

To serve more users, or to survive the loss of one node, split it into `controller` nodes behind a load balancer and a `worker`.

### What the nodes share
{: .no_toc }

The nodes agree with each other through the database and a shared volume:

* **The database** : the jobs, the worker lock, the designer lock, the list of nodes, the runner leases (which controller node holds the socket of each runner) and the change notices that keep every node's caches current. A credential, a runner or a schedule edited on one node is in force on all of them within 5 seconds
* **The persistent volume** (`/app/dist/persistent`) : forms, the config, repositories, uploads, backups and the managed `.env`. Every controller node and the worker mount the same one, read-write
* **The ssh folder** (`/home/node/.ssh`) : the key and the known hosts for git over ssh; the worker creates the key at its first start
* **[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET)** : the same on every controller node, or a token signed by one node is refused by the next. A controller node refuses to start without it
* **[`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET)** : the same on every controller node and worker, or a credential stored by one cannot be read by another. A runner in a socket mode never reads it; only a Node runner in the deprecated database mode that registers itself needs it

Give every container the same database user, too: a waiting worker can end the session of a dead one only when it is its own.

### The worker lock
{: .no_toc }

Only one worker works at a time. It holds the database lock `ansibleforms_worker`; when it stops, the database releases the lock and a waiting worker takes it within 10 seconds. When the worker's host dies without a goodbye, the database could keep the lock for hours, so a waiting worker ends that session once no worker has written a heartbeat for two minutes, and takes over.

A worker that loses the lock to another one stops, and its container restarts as the one waiting. A worker whose start fails stops too, so it never holds the lock doing nothing. Galera and group replication do not share the lock between database nodes: point every worker at the same database node.

### Jobs and nodes
{: .no_toc }

Every container names itself `<role>-<hostname>-<port>`, with nothing to set, and the **Status** page lists them all with their role and version, which one is the worker, and a warning when they run different versions.

A job running on an AnsibleForms runner belongs to that runner, and carries on when the controller node that started it goes. Any other job (a template job on AWX or another runner, a workflow job, or the steps of a deprecated multistep form) belongs to the controller node that started it. A container that restarts ends its own unfinished jobs, and the worker ends the jobs of a container that stopped answering for two minutes, such as a replaced pod.

A `SIGHUP` sent to any node re-applies the [config seed](../seed/): a controller node asks the worker to do it.

### Upgrading
{: .no_toc }

Upgrade the **worker first**, then the controller nodes. The worker patches the schema, and a controller node of the new version waits until the schema is patched and logs what it waits for. Controller nodes upgraded first stay unready until the worker follows, while the old ones keep serving. Runners can follow at any time, as long as they speak the same contract.

### Limits
{: .no_toc }

A few things stay with one node:

* **The chat assistant** keeps its conversations in the memory of one controller node: use sticky sessions on the load balancer (nginx `ip_hash`), or a single controller node
* **Logs** stay in each container. Set [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) off the shared volume, because several processes rotating one file lose lines. The log viewer shows the log of the node that answers, so collect the logs centrally
* **Settings** changed on the settings pages are written to the managed `.env` on the shared volume and apply on every node; the ones that need a restart need it on every node

---

## Example layout

The docker repository has a complete starting point in [scale](https://github.com/ansibleforms/docker/tree/main/scale):

| Service | Image | Role |
|---|---|---|
| `db` | `mariadb:11` | The database, with a user that has rights on the `AnsibleForms` schema only |
| `controller1`, `controller2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=controller`, behind the load balancer |
| `worker1`, `worker2` | `ghcr.io/ansibleforms/ansibleforms:7` | `AF_ROLE=worker`: the second one waits and takes over |
| `rte` | `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | The [Node runner](../rte/run.html), `RTE_MODE=inbound` and `RTE_FILES=local`: the controller dials it |
| `lb` | `nginx:stable` | Terminates HTTPS on port 8443 and spreads the browsers over the controller nodes with `ip_hash` |

The runner `rte` and the credential it signs in with (its address `http://rte:8000` and `RTE_TOKEN`) are declared in the [config seed](../seed/) `seed.yaml`, which the worker applies at every start; the runner sets no `RTE_URL` and is not published on the host.

The controller nodes and the workers share one `.env`, with the database user, `ENCRYPTION_SECRET`, `ACCESS_TOKEN_SECRET`, `RTE_TOKEN`, `CONFIG_SEED_PATH`, `HTTPS=0` behind the load balancer and a `LOG_PATH` off the shared volume. The runner has no `env_file`: it gets only `RTE_TOKEN` from `compose.yaml`, so it holds no database password. The controller nodes, the workers and the runner mount the same persistent and ssh volumes:

```bash
cp .env.example .env   # and fill in the secrets
docker compose up -d   # then https://localhost:8443
```

The example's `rte` service is still the deprecated Node runner. To run the Runner in Go instead, give it the image `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` and the container engine's socket, as [Docker and Podman](../rte/runner/docker.html#docker-compose) shows.
