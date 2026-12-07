---
layout: default
title: The Node runner
parent: AnsibleForms runner
nav_order: 7
---

# The Node runner
{: .no_toc }

The runner in Node.js: deprecated, removed in 8.0 with database mode
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the Node runner runs all through 7.x, but a new runner is the [Runner](runner/) in Go, each job in a container.

---

## What it is

The Node runner is the controller started with `AF_ROLE=rte`, next to python and ansible, without a web interface. It is the first runner of AnsibleForms 7, and the only one that speaks the deprecated database mode. Its image is the execution environment itself: one of the [published images](images.html), `ansibleforms-rte-base`, `-core` or `-full`, or one built on them, and every playbook runs inside its container as a child process. It is deprecated, and removed in 8.0 together with database mode.

---

## How it runs a job

The Node runner is a container you run yourself, next to the controller or in another network: AnsibleForms never creates one. This walks through what it shares with the controller, and what happens inside it from the moment a form is launched until the playbook's process is gone:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">How the Node runner runs a playbook</title>
<desc id="afr-desc">On a container host or in a Kubernetes cluster, both run by the operator, the controller container and one or more Node runner containers each hold one WebSocket between them, opened by the controller (inbound) or by the runner (outbound). Only the controller talks to the database. 1: the browser launches a form on the controller. 2: the controller stores the job in the database, chooses the runner and seals the job's secrets for it. 3: the controller sends the job over the socket. 4: the runner claims it and gets the job's files, from its cache or from the controller. 5: the runner starts ansible-playbook as a child process, one per job, up to RTE_MAX_JOBS. 6: the playbook reaches the managed hosts. 7: the runner writes the output, the events and the end to its spool and sends them over the socket; the controller stores them in the database and acknowledges them. 8: the browser follows the job through the controller. The controller's volume is mounted in the runner only with RTE_FILES=local.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Container host or Kubernetes cluster</text>
<text class="afr-s" x="181" y="61">run by you; an outbound runner may sit in another network</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Browser</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">forms, job page</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controller</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web app, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">seal the secrets</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Runner hub</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">stores, then acks</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Node runner</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Job files</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">cached by hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">up to RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">kept until acked</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">one</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Managed hosts</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">App's volume</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventories</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">RTE_FILES=local only</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">the controller's only</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

The diagram shows one socket per runner whichever side opened it: the controller dials an inbound runner, an outbound runner dials the controller (see [Modes](modes.html)). The same messages go both ways once it is open, and only the controller reads and writes the database.

**What is inside.** One container, with what it takes to run a playbook and nothing more:

* **The server** : the same Node.js server as the controller, started with `AF_ROLE=rte` (set in the image) under `tini`
* **Left out** : the web interface, the login, the scheduler, the worker and every database module, which this role does not load
* **What it listens on** : its `PORT` (`8000`): `/live` and `/ready` for probes and `/metrics` for Prometheus, and inbound the socket the controller dials, `/rte/v1/socket`. An outbound runner takes no connection from the controller
* **Python and ansible** : brought by the image layer you pick (see [The EE images](images.html#the-ee-images))
* **The user** : the server and every playbook run as `node` (uid 1000), never as root

**What it shares with the controller.** Its token, and with `RTE_FILES=local` the controller's files. With `RTE_FILES=transfer`, the default, the playbooks and inventories come with each job, and the runner needs no shared disk:

| Shared with the controller | What the runner does with it |
|---|---|
| `RTE_TOKEN` | Presents it when it dials the controller (outbound), or checks it when the controller dials it (inbound). The controller holds the same value in the runner's AnsibleForms credential, and the job's secrets are sealed with it |
| The persistent volume, `/app/dist/persistent`, with `RTE_FILES=local` only | The playbooks folder ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), or the playbooks repository the worker cloned under [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), the inventories ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) and the inventory repositories) and the uploads. The runner writes the job's extravars files into the playbook folder, so mount it read-write |
| The ssh folder, `/home/node/.ssh` | The private key and the `known_hosts` the playbook's ssh connections use: mount the controller's, managed on its settings pages, or give the runner its own |

The runner clones nothing: a repository reaches it in a job's files, or on the volume it shares with the controller. Collections, roles and `ansible.cfg` come from the image, from the folders `/etc/ansible/collections`, `/etc/ansible/roles` and `/etc/ansible/ansible.cfg` when you mount them there (the Docker Compose project does), or from an `ansible.cfg` next to the playbooks.

**The life of a job.** The numbers below are the numbers in the diagram, for a playbook form launched from the browser or the API:

1. **Launch** : the controller checks the form and its values, builds the extravars and stores the job with status `running`. A form with an [approval](../forms/approval.html) stops here until an approver accepts it, and reaches no runner before that
2. **Choose the runner** : the controller takes the runner the form names with `runner: <name>`, else the default AnsibleForms runner, and stores its name on the job. It resolves the job's credentials from the database or a [secret store](../secret-stores/), its ansible login and its vault password, and seals them with AES-256-GCM under a key derived from that runner's token and the job id
3. **Hand-over** : the controller node that holds the runner's socket sends it the job: the extravars, the form's options, the sealed secrets and the hashes of the job's files. Any controller node may launch the job; the one holding the socket sends it within two seconds. A full runner, or one not connected, makes the job wait, up to [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Claim** : the runner answers `claimed`, or `refused` when it is full, stopping, cannot open the secrets, or the job comes with another [contract](images.html#the-contract) than its own. With `RTE_FILES=transfer` it takes the playbooks and the inventories from its cache by their hash, asks the controller for a hash it does not have, and unpacks them in a folder of the job's own
5. **Start** : in the playbook folder (plus the form's `playbookSubPath`, which must exist) it writes two files: `extravars_<id>.json` with the form's values and the credentials, and a hidden one with the ansible login. Then it starts `ansible-playbook` as its own child process, without a shell, in a process group of its own, with `-e @` those files, one `-i` per inventory, and the tags, limit, check, diff and verbosity of the form. The vault password goes in on stdin, never in a file or on the command line, and the process runs as `node` with a filtered environment (see below)
6. **Run** : the playbook connects to the managed hosts from the runner's container, over ssh with the key and the `known_hosts` of `/home/node/.ssh`, with `sshpass` for a password login, or over the APIs its modules call. The runner, not the controller, needs to reach them
7. **Output and end** : the runner batches stdout and stderr every half second or 64 KB, with the credentials masked, and numbers each batch. It writes every item to the job's spool on its disk before it sends it: the output, the events, the job log of `.joblogs/job_log_<id>.log` (every 2 seconds), the start and the end with the final status (`success`, `failed` or `aborted`). The controller stores each item once and acknowledges it, and the runner drops the spool once the end is stored. Past [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bytes on a stream (50 MB by default) it sends no more, and the playbook goes on. The controller then sends the form's [notifications](../forms/notifications.html)
8. **Follow** : the browser never talks to the runner: the form page re-reads the job through the controller every 2 seconds, and the Jobs page follows it live as the controller stores each item

**A dropped socket.** The playbook goes on. The runner redials (outbound), or a controller node dials it again (inbound), and sends again what the controller had not acknowledged: the controller skips what it stored already, so no line is lost or stored twice. That holds while the socket is back within [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 by default: the controller writes the runner's heartbeat only while its socket is open, and once that heartbeat is older than that the worker ends the runner's running jobs as abandoned, even if their playbooks still run, and pauses those that kept [checkpoints](../jobs/pausing.html#resuming-after-a-runner-restart). Keep the spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) on a volume, so a restarted runner still sends what it had kept. A playbook that was running when its runner restarted cannot go on: the controller ends its job as abandoned when the runner comes back without it.

**Abort.** An abort sets the job's abort flag, and the controller node that holds the runner's socket sends `cancel` within two seconds. The runner sends `SIGTERM` to the playbook's process group, so `ansible-playbook` and every fork it started stop together, and the job ends `aborted`. A cancel that arrives before its job is kept for a minute, and the job then starts aborted.

**Clean-up.** As soon as the process exits, whatever the outcome, the runner removes both extravars files (a form with `keepExtravars` keeps the visible one, never the hidden one), the artifacts file in `/tmp`, the job log file and the job's own folder of files. The end is stored once: a second writer, such as the controller failing a job the runner already ended, changes nothing.

**One process per job, not one container per job.** AWX and AAP start a new pod or container from an execution environment image for every job. The Node runner starts nothing: its container is already running, and each job is a child process inside it. A job starts without pulling an image or scheduling a pod, and AnsibleForms needs no rights on your container engine or cluster. In return, the playbooks running on one Node runner share its CPU, memory, `/tmp`, home folder and python: give the container enough resources for `RTE_MAX_JOBS` playbooks with their forks. To change what a playbook can use, change the image, not the job.

---

## Settings

What a runner needs depends on its mode (see [Modes](modes.html)). Every runner reads these:

| Variable | Meaning |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Since 7.3.0: `outbound` (it dials the controller), `inbound` (the controller dials it) or `database` (deprecated, the default throughout 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | The token between the controller and the runner, at least 16 characters; the runner refuses to start without it |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | How many playbooks it runs at once, `10` by default (`0` sets no limit). A job for a full runner waits until a playbook ends |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | On a stop, how long it waits for its running playbooks, `25` by default; the ones still running then end as abandoned |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Read by the controller nodes and the worker, not the runner: how long a job waits for a full or stopping runner, `60` by default |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | The playbooks folder and the output limit: read by the runner, so set them in its environment |
| `LISTEN_HOST` | Since 7.3.0: the address its listeners bind, every interface by default; `127.0.0.1` when nothing dials it from outside (an outbound runner) |

A runner in a socket mode, `outbound` or `inbound`, also reads these, and no `DB_*` and no `ENCRYPTION_SECRET`:

| Variable | Meaning |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | The controller's address as people open it, such as `https://forms.example.com`. Outbound: the address it dials. Inbound: the address of its one registration call |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (default): the controller's certificate must be valid. `0` accepts any, inside one trusted network only |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | Its runner's name, which forms name with `runner:`. Not set: its node id, `rte-<hostname>-<port>`, which changes with the container: set it in production |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Optional, the first time only: a join token, made through the API, which approves its runner at once instead of waiting for an admin (see [Join tokens](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Inbound, when it asks to join: the address the controller dials, such as `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (default): the controller sends the playbooks and inventories with the job. `local`: it runs from its own mounted folders |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Where each job's output, events and end wait until the controller stored them, `<persistent>/rte-spool` by default: keep it on a volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | With `transfer`: where the folders the controller sent are kept, `<persistent>/rte-files` by default |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | With `transfer`: how much those folders may take, `1024` by default; the ones used longest ago go first, and `0` keeps none |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Read by the controller, not the runner: the largest folder it sends with `transfer`, `512` by default |

`CONTROLLER_URL` and `CONTROLLER_TLS_VERIFY` are new in 7.8.0: a runner of an older release reads `APP_URL` and `APP_TLS_VERIFY`. The old names are deprecated since 7.8.0 and removed in 8.0. A runner still reads one when its new name is not set, with a warning at its start, and the new name wins when both are set.

On a runner in a socket mode, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` and `RTE_CACHE_MB` can also be set on its runner page, under the Settings tab: a value there wins over the variable, which then only fills a field left empty (see [The Settings tab](../runners/runner-page.html#the-settings-tab)). A value out of range is brought to its limit, and the runner says so when it starts.

A runner in database mode (deprecated) reads the database settings instead, and registers itself:

| Variable | Meaning |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | The controller's own values: the runner reads its jobs from the database and writes their output there |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | The address the controller calls the runner on, such as `http://rte:8000`. The runner is named after its host (`rte`), so forms can use `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Deprecated in 7.3.0, with database mode: a socket-mode runner joins with a join token instead. `1` (default): the runner adds itself under **Connections > Runners** at its start, and the first one becomes the default runner. `0`: add it there yourself, or in the [config seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | The controller's own value, needed only to register itself (the runner's token is stored encrypted); leave it out with `RTE_REGISTER=0` |

In database mode, without `RTE_URL` the runner registers its IP address and port under the name `rte-<hostname>-<port>`, which change when the container is recreated: set `RTE_URL` in production. The worker removes a runner it registered itself 10 minutes after its last heartbeat.

---

## Start it

The runner runs the playbooks, so it needs its ssh folder, with the private key and the `known_hosts` the playbooks use, and a persistent folder for its spool and the files the controller sends. Pick the mode:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Outbound</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Inbound</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Database (deprecated)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Start the runner on any host that reaches the controller, with its own token and the name it is listed under:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

It dials the controller and asks to join: **Connections > Runners** shows the runner `rte-dmz` as waiting for approval, and its log shows the fingerprint of its token. Check that its review shows the same fingerprint, then **Approve** it (see [Approving a runner](../runners/list.html#approving-a-runner)): it takes jobs from then on, signing in with its own `RTE_TOKEN`. For an unattended start, add `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, which approves it at once. Nothing needs to reach this host: publish no port. Only `/live`, `/ready` and `/metrics` listen on its `PORT`, for the probes.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Start the runner where the controller reaches it. This one runs next to the controller and runs the playbooks from its folders (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Then give the controller its runner: in the [config seed](../seed/), an AnsibleForms credential and an inbound runner that signs in with it:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Or add the same two by hand: the credential under **Connections > Credentials**, type AnsibleForms, and the runner under **Connections > Runners**, type AnsibleForms, mode **Inbound**, with that credential. To let the runner ask to join instead, start it with `CONTROLLER_URL` and `RTE_URL`, and approve it under **Connections > Runners** (see [Inbound](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Deprecated since 7.3.0 and removed in 8.0.0. The runner runs the playbooks from its own disk, so mount the controller's persistent volume (playbooks, repositories, uploads) and its ssh folder on it too. A Docker example, with the controller reachable as `ansibleforms` on the same network:

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Keep an inbound runner off the public network: its socket answers any caller that has the token. `docker stop` waits only 10 seconds before it kills a container, so give the runner a longer stop timeout (`--stop-timeout`, or `stop_grace_period` in compose) or lower `RTE_DRAIN_SECONDS`. Kubernetes waits 30 seconds by default.

The [installer](../installation/installer.html) sets up a runner on a server of its own, the [Runner](runner/) with Docker or Podman, or a Node runner [without containers](../installation/native.html), and prints the fingerprint to approve it by. To set up a runner in another datacenter by hand, follow [Another datacenter](another-datacenter.html).

---

## Database mode (deprecated)

The Node runner of 7.0 to 7.2, without `RTE_MODE`, runs all through 7.x and is removed in 8.0.0. It differs from the steps above in four ways:

* **It holds the database** : its `DB_*` settings, and `ENCRYPTION_SECRET` when it registers itself ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **The hand-over is an HTTP call** : the controller calls `POST <address>/rte/v1/jobs` with the token and the sealed secrets, and the runner claims the job by writing its name on it in the database (steps 3 and 4)
* **It writes the output itself** : in the database, in batches, with no spool (step 7). An abort reaches it through the job's abort flag, which it reads every 2 seconds, and a `/cancel` call
* **It reads the files from the controller's volume** : it needs the same disk as the controller, as with `RTE_FILES=local`

Its page has none of the [Settings tab](../runners/runner-page.html#the-settings-tab)'s fields: it reads its own variables. To move it to a socket mode, see [Modes](modes.html#database-deprecated).
