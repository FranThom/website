---
layout: default
title: Several runners
parent: AnsibleForms runner
nav_order: 5
---

# Several runners
{: .no_toc }

How many jobs a runner runs, more runners, and when one stops or dies
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Several jobs on one runner

One runner runs up to [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks side by side, 10 by default (`0` sets no limit). A job for a full runner is not claimed. In a socket mode the controller does not send it while the runner's last health report shows no free slot, and a runner that is full or stopping answers `refused` as busy; in database mode the runner answers `503`. Either way the controller writes `Waiting for a free slot on runner <name>` once in the output and offers the job again every 10 seconds, for [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) at most (60 by default). Then the job fails with *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. A job aborted while it waits ends `aborted` without ever reaching the runner.

---

## Several runners

The controller does not spread jobs over runners by itself: every job goes to one runner, the one the form names or the default. More runner containers help in two ways:

* **As runners of their own** : each has its own `RTE_NAME` and its own entry under **Connections > Runners**: it asks to join and an admin approves it, or it presents a join token (see [Asking to join](../runners/list.html#asking-to-join)). A form picks one with `runner: <name>`, for example a runner with the VMware collections, or one in another network zone; the others run on the default runner
* **As replicas behind one address** (database mode only) : several runner containers with the same `RTE_URL` and the same `RTE_TOKEN`, such as the pods behind a Kubernetes Service, share one runner, and the address spreads the calls over them. A full replica answers `503`, and the next try may land on another one. The controller follows a job through the database, so it does not matter which replica answers its status calls

In a socket mode (see [Modes](modes.html)) an entry under **Connections > Runners** holds one socket, to one runner: a second runner that signs in with the same `RTE_NAME` takes the socket over from the first. Give each runner a name of its own, and let forms pick between them with `runner:`.

Every runner in database mode writes a heartbeat in the database every 10 seconds, and one that registers itself checks its runner row every 30 seconds. For a runner in a socket mode, the controller node that holds its socket writes the heartbeat for it every 20 seconds, while the socket is open. The **Status** page lists every runner with its version. The worker removes the entry a runner in database mode registered itself once that runner has written no heartbeat for 10 minutes, and when the default is such an entry whose runner stopped, the next runner that checks takes the default. A runner from the config seed, added by hand or joined over a socket is never removed that way.

---

## When a runner stops or dies

**When a runner stops.** On `SIGTERM` (`docker stop`, a rolling update, a scale down) the runner stops taking jobs: `/ready` answers `503`, and a new job is refused as busy (`503` in database mode), so the controller waits, or in database mode the address sends it to another replica. The running playbooks get [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) to finish, 25 by default, then the runner exits. **When a runner dies.** A killed Node runner (out of memory, a lost node, the end of the stop timeout) takes its playbooks with it: nothing moves them to another runner, and nothing runs them again. Their jobs are ended as `abandoned`, by the runner itself or by the controller when it comes back under the same id, which a restarted container keeps (`rte-<hostname>-<port>`), or by the worker, once the runner's heartbeat is two minutes old in database mode, or [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) old in a socket mode (60 by default). A playbook that kept [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart) is paused instead. Check on the managed hosts what the playbook did before you launch it again.

A [Runner](runner/) in Go runs its jobs in containers of their own, which go on without it: restarted, it finds them and reads on where it stopped. A job's container that is killed ends its job as `abandoned` in the same way.

**While a runner is down.** In a socket mode a new job for it waits for its socket, up to `RTE_QUEUE_MINUTES` and one more minute, then fails with *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. In database mode it fails at once with *the runner at ... is unreachable*, unless another replica answers at its address.
