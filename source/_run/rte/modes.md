---
layout: default
title: Modes
parent: AnsibleForms runner
nav_order: 1
---

# How a runner talks to the controller
{: .no_toc }

Outbound, inbound or database: who dials whom, and what goes over it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: since 7.3.0 a runner talks to the controller over one WebSocket and holds no database credentials. Pick the mode that fits the network between them: who may open a connection to whom, and through which proxies and firewalls it passes.

---

## The three modes

[`RTE_MODE`](../customization/server.html#env_RTE_MODE) on the runner says how it reaches the controller; its entry under **Connections > Runners** has the same **Mode**:

| Mode | Who opens the connection | What the runner holds | For |
|---|---|---|---|
| `outbound` | The runner dials the controller at [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) and keeps one WebSocket open | Its `RTE_TOKEN`, no database credentials | A DMZ, NAT, or a zone that allows no incoming connections: nothing reaches the runner from outside |
| `inbound` | The controller dials the runner at its credential's address and keeps one WebSocket open | Its `RTE_TOKEN`, no database credentials | A network where the central side opens every connection, a compose project, a pod |
| `database` (deprecated) | The controller calls the runner's API over HTTP, and the runner reads and writes the controller's database itself | The database's credentials (`DB_*`) and `ENCRYPTION_SECRET` | The behaviour of 7.0 to 7.2, removed in 8.0.0 |

A runner without `RTE_MODE` runs in database mode all through 7.x, and logs a `[DEPRECATED] This runner runs in database mode` warning at its start. A runner added before 7.3.0 has the mode **Database (deprecated)**; set it to the mode the runner runs in when you move it over.

---

## Outbound

The runner opens the connection, so it works from a network that accepts no incoming connection at all:

* **The socket** : the runner dials `CONTROLLER_URL` with `/api/v2/rte/socket` added, over `wss://` (`ws://` for an `http://` address), with its `RTE_TOKEN` and its runner's name, [`RTE_NAME`](../customization/server.html#env_RTE_NAME). It redials when the socket drops
* **The first time** : it asks to join, and its runner waits for an admin's approval under **Connections > Runners**, connected but without jobs (see [Asking to join](../runners/list.html#asking-to-join)). A join token, [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), approves it at once. From then on it signs in with its own token
* **The network** : only from the runner's zone to the controller, on the controller's port, through a proxy when `HTTPS_PROXY` says so. A reverse proxy in front of the controller must let the WebSocket through on that path (see [Runner WebSockets](../production/reverse-proxy.html#runner-websockets))
* **The certificate** : the controller's certificate is checked. Name a private CA with `NODE_EXTRA_CA_CERTS`, or, inside one trusted network only, turn the check off with [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY)
* **The runner** : it needs no address, so its AnsibleForms credential holds the token only
* **Ready** : `/ready` answers `503` until the socket to the controller is open

With several controller nodes behind a load balancer, the node the runner reaches holds its socket. Any node may launch a job: the node that holds the socket sends it to the runner, within two seconds when the job was launched on another node.

---

## Inbound

The runner listens on its `PORT`, and the controller dials it at its credential's address, with `/rte/v1/socket` added and the runner's token. With several controller nodes, one at a time holds the socket of each inbound runner; when that node stops, another one takes over and dials again. The controller needs the runner's entry under **Connections > Runners** before it can dial it: type AnsibleForms, mode **Inbound**, and an AnsibleForms credential with the runner's address and its `RTE_TOKEN`. It gets there in one of two ways:

| How | What to set |
|---|---|
| The runner asks to join | `CONTROLLER_URL` and [`RTE_URL`](../customization/server.html#env_RTE_URL) (the address the controller dials). The runner makes one call, `POST /api/v2/rte/register`, and waits for an admin's approval: the controller dials it once it is approved (see [Asking to join](../runners/list.html#asking-to-join)). With `RTE_JOIN_TOKEN` it is approved at once. An inbound runner with `CONTROLLER_URL` but no `RTE_URL` refuses to start |
| You add the runner | No `CONTROLLER_URL`: add the runner under **Connections > Runners**, or in the [config seed](../seed/), as in [The Node runner](run.html#start-it) |

The Docker Compose project, the Helm chart and the installer's controller run their own runner this way, inbound, declared by the seed.

**Over HTTPS.** With [`HTTPS=1`](../customization/server.html#env_HTTPS) the runner serves its socket over TLS, with the key and certificate of [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) and [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) (`key.pem` and `cert.pem` in its `certificates` folder by default). A runner with an `https://` `RTE_URL` sends that certificate when it asks to join, and the controller pins it: it dials the runner only when it presents the same certificate, so a self-signed one works without a CA. The runner logs the certificate's fingerprint at its start (the first 8 hexadecimal digits of the SHA-256 of its DER bytes, as `abcd-ef12`), and the approval dialog shows the one the controller received: check that they match before you approve it. The [installer](../installation/installer.html#a-runner) sets up its inbound Runners this way, with a certificate of their own address.

---

## Database (deprecated)

The runner of 7.0 to 7.2: the controller calls its API over HTTP, and the runner claims the job in the database, writes the output there and keeps its own runner row up to date, with [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER). [Database mode](run.html#database-mode-deprecated) says how its steps differ. It still works in 7.x, with a warning at every start, and is removed in 8.0.0. To move such a runner to a socket mode, keep its entry under **Connections > Runners** and its token:

1. A runner of the [config seed](../seed/): set `rte_mode: outbound` or `rte_mode: inbound` for it in the seed first (inbound: with the address the controller dials in its credential's `url`). The runner cannot change a seeded entry itself
2. On the runner, set `RTE_MODE=outbound` with `CONTROLLER_URL`, or `RTE_MODE=inbound` (with `CONTROLLER_URL` and `RTE_URL` to make its one registration call), and set [`RTE_NAME`](../customization/server.html#env_RTE_NAME) to the name its runner has under **Connections > Runners**. Keep its `RTE_TOKEN`
3. Remove `DB_*` and `ENCRYPTION_SECRET` from its environment, and `RTE_REGISTER`, which only database mode reads, then restart it

When the upgraded runner signs in with its entry's name and token, the controller moves that entry to the runner's mode at once, without an approval, and logs *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*. The entry is no longer a row the runner registered, so the worker never removes it when the old container stops answering. A runner of the config seed still in database mode is refused instead, with *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*. Do not use a join token for this: a join token is refused for a runner that is already approved. An inbound runner without `CONTROLLER_URL` makes no call: set its **Mode** to **Inbound** under **Connections > Runners** instead, and the controller dials it. The [installer](../installation/installer.html#a-72-runner) upgrades a 7.2 Runner this way.

---

## What goes over the socket

In both socket modes, the controller sends the runner each job with everything the runner used to read in the database, and stores what comes back, the output, the events, the job log and the end, exactly once. The controller also sends the end notifications. **The spool.** Every output batch, event batch, log, start and end is numbered and written to the job's spool file ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) before it is sent, and kept until the controller says it stored it. After a reconnect, to the same controller node or another, the runner sends again what was not acknowledged, and the controller skips what it stored already: nothing is lost, and nothing is stored twice. Keep the spool on a volume, so a runner that restarts still sends what it had not delivered. A playbook that was running when the runner restarted cannot go on: its job ends as abandoned.

**Capacity.** The runner runs up to [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks at once, or the value set on its [runner page](../runners/runner-page.html#the-settings-tab), and tells the controller every 20 seconds how many run. A job for a full runner waits, as described in [Several runners](several.html#several-jobs-on-one-runner).

**The job's files.** [`RTE_FILES`](../customization/server.html#env_RTE_FILES), or the **Job files** setting of its runner page, says where the runner gets the playbooks and the inventories:

| `RTE_FILES` | Where the files come from |
|---|---|
| `transfer` (default) | The controller sends the playbooks folder and the inventories with the job, each packed and named by a hash of its content. The runner keeps them packed under [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH), those used last up to [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) (1024 MB by default), and asks only for a hash it does not have: an unchanged folder is never sent twice. The runner needs no shared disk and no access to the repositories |
| `local` | The runner runs from its own folders, as a database-mode runner: mount the playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)) and the repositories ([`REPO_PATH`](../customization/paths.html#env_REPO_PATH)) on it |

With `transfer`, each job unpacks its files in a private folder of its own, removed when the job ends: no job sees what another one wrote, and no inventory or extravars file stays unpacked on the runner's disk. Runners may share one `RTE_CACHE_PATH`; each keeps its jobs in a folder of its own, and the folder of a runner that stopped (killed mid-job, or recreated with another hostname) is removed by the others after 10 minutes. A folder bigger than [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 by default, read by the controller, applied without a restart) is not sent: the job fails and says to mount the folder on the runner instead. The ssh folder is never sent: the runner keeps its own private key and `known_hosts` in `/home/node/.ssh`.

**Hosts and tasks.** Since 7.3.0, a runner in any mode records a playbook's structured events next to its text output: each play, task and host result, and the recap, written by its `af_events` callback plugin. The job page shows them under **Hosts and tasks** (see [Following a job](../jobs/following.html#hosts-and-tasks)).

---

## Network

What to open between the controller, the runner and the managed hosts, per mode:

| Mode | From | To | Port |
|---|---|---|---|
| Outbound | The runner | The controller, at `CONTROLLER_URL` | The controller's port (`443` behind most proxies) |
| Inbound | The controller nodes | The runner, at its credential's address | The runner's `PORT` (`8000`) |
| Database (deprecated) | The runner, and the controller nodes and the worker | The database, and the runner | `3306`, and the runner's `PORT` |
| Every mode | The runner | The managed hosts | ssh (`22`), WinRM, their APIs |

In a socket mode the runner never connects to the database. Its API answers the socket and the probes only: `/live`, `/ready`, `/metrics`.
