---
layout: default
title: Another datacenter
parent: AnsibleForms runner
nav_order: 6
---

# A runner in another datacenter
{: .no_toc }

A runbook: from a bare host in a second datacenter to its first job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

For administrators: when the managed hosts of a second datacenter should be reached from a runner there, not from the first one.

{: .note }
> **The easy path.** The [installer](../installation/installer.html#a-runner) does every step below on the runner host in one command:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Add `--join afj_...` to have it approved at once. This runbook does the same by hand with Docker or Podman, so that you can see each part of it and adapt it to your datacenter.

---

## What you end with

The controller, its worker and its database stay where they are, in datacenter 1. Datacenter 2 gets a host that runs the [AnsibleForms runner](runner/) in outbound mode (`RTE_MODE=outbound`, see [Modes](modes.html#outbound)): it dials the controller over HTTPS, keeps one WebSocket open, joins as a runner of its own, and runs each job of the forms that name it in a fresh container of its own, against the managed hosts of datacenter 2.

| Where | What runs there | Talks to |
|---|---|---|
| Datacenter 1 | The controller nodes, the worker, the database (as today) | Nothing new: it takes the runner's socket on its usual HTTPS address |
| Datacenter 2, the runner host | Docker or Podman, and the runner's container | The controller at `CONTROLLER_URL` over HTTPS, and the engine's socket on this host |
| Datacenter 2, a job's container | One per job, from the image of a [execution environment](../runtime-environments.html), removed at its end | The managed hosts of datacenter 2 |

The runner holds no database credentials and no `ENCRYPTION_SECRET`, only a token of its own. Nothing connects to it, so it needs no open port, no DNS name and no certificate. The controller sends the playbooks, the inventories and the job's credentials, sealed, with each job (`RTE_FILES=transfer`, the default), so the host needs no copy of them and no shared disk.

Every command below runs on the runner host as a user with `sudo`, unless it says otherwise. It takes about 20 minutes.

---

## 0. Before you start

Collect these:

| What | Where it comes from |
|---|---|
| The controller's address | `CONTROLLER_URL`: the address people open in a browser, such as `https://forms.example.com`, with its base path if it has one |
| The controller's certificate | Signed by a public CA, a private CA (you need its certificate, step 5), or self-signed |
| A proxy | The `HTTPS_PROXY` this datacenter uses to reach datacenter 1, if any |
| The runner's name | Its name under **Connections > Runners**, which forms name with `runner:`, such as `rte-dc2`: letters, digits and `_ . : @ -` |
| A join token | Optional: a [join token](../runners/list.html#join-tokens) (`afj_...`) approves the runner at once. Without one, an admin approves it (step 8) |
| The ssh login | An SSH credential under **Connections > Credentials** with the key the playbooks log in with (step 3) |
| The images | Where this host gets them from: `ghcr.io`, a registry of your own, or files carried over (step 4) |

Use a controller on 7.9.0 or later: from that release it chooses the image of each job (see [An image per job](job-image.html)). To make a join token for this one runner, an admin calls the API once (see [Join tokens](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Prepare the host

The runner starts a container for each job through the engine's socket, so the host needs a container engine and nothing else.

| Need | Why |
|---|---|
| Linux on **x86_64** (amd64) or **aarch64** (arm64) | The runner's image and the EE images are published for both |
| 2 CPU and 4 GB of memory, or more | Up to [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs (10) run at once, each a container with its forks: size it for them |
| 20 GB of free disk | The `-rte-full` image is about 3.3 GB, plus a new one during updates, the job files the controller sends and the jobs' containers |
| Docker, or Podman with its socket | The runner starts the jobs' containers through it |
| The time set by NTP | The jobs' times are compared with the controller's |

Python and ansible are not needed on the host: they are in the image of the execution environment, and the runner is one Go binary.

**Docker**, on Ubuntu or Debian (other distributions: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, on RHEL, Rocky or Alma Linux, with the socket the runner talks to:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

With Podman, write `sudo podman` for `docker` and `sudo podman-compose` for `docker compose` in every command below: the runner uses root's Podman through `/run/podman/podman.sock`, and so the images root's Podman holds. Step 6 shows what else changes.

---

## 2. Network and firewall

The runner and its jobs open every connection themselves. Nothing reaches the host from outside:

| From | To | Port | Why |
|---|---|---|---|
| The runner's container | The controller, at `CONTROLLER_URL` (through `HTTPS_PROXY` if set) | The controller's port, `443` behind most proxies | The socket the jobs, their files and their output go over |
| The jobs' containers, through the host | The managed hosts of datacenter 2 | ssh (`22`), WinRM, their APIs | The playbooks run from here |
| Docker or Podman on the host | `ghcr.io`, or your own registry | `443` | To pull the images, unless they come from a file (step 4) |

Open no incoming port for the runner. Its `PORT` (`8000`) serves only `/live` and `/ready`, for the probes on this host. The pulls are the engine's own, not the runner's: a proxy for them is set on Docker or Podman, not in the runner's settings.

The runner dials `CONTROLLER_URL` with `/api/v2/rte/socket` added, as a WebSocket. A reverse proxy in front of the controller must pass the upgrade on for that path (see [Runner WebSockets](../production/reverse-proxy.html#runner-websockets)). Check from here that the controller answers:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Folders

Everything lives under `/opt/af-rte`. The runner runs as the user `node` (uid 1000), so its data belongs to that uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Folder | In the runner | Holds |
|---|---|---|
| `data/` | `/app/dist/persistent` | The spool (`rte-spool`: each job's output and end until the controller stored them), the job files the controller sent (`rte-files`), a private CA |
| `data/ssh/` | `/home/node/.ssh` in every job | The playbooks' `known_hosts`, and a key file if they use one |
| `data/ansible/` | `/etc/ansible/roles` and `/etc/ansible/collections` in every job | Roles and collections of your own, mounted instead of built into the image |

Keep `data/` on the host: a restarted runner still sends what the controller had not stored, and keeps its cache of job files. The jobs get the `ssh` and `ansible` folders through [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), set in step 5.

**ssh key.** A job's container starts empty, so the key comes with the job: an SSH credential that logs in with a **Private key**, named in the form's `ansibleCredentials`, reaches the playbook of that job only (see [An SSH credential's private key](../credentials/types.html#an-ssh-credentials-private-key)). Give its public half to the managed hosts, and keep their host keys here, so that ssh trusts them:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

A key kept as a file, as a Node runner had it, goes in `data/ssh/` too, and every job finds it in `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Then give everything to uid 1000, with a key readable by its owner only:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. The images

The host needs two images: the runner's own, and the execution environment its jobs run in.

| Image | What it is |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | The runner: one Go binary on Alpine, without python or ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | An execution environment: python, ansible-core and the collections the playbooks use (see [What's in one](images.html)) |

Before each job the runner has the engine pull the job's image, only when the host lacks it: an image already on the host is used as it is. A job's image is the one its form names, else its runner page's **Default image**, else the runner's `RTE_IMAGE` (step 5).

### Option A: the published images
{: .no_toc }

Both are on the GitHub Container Registry, public, no login needed. Take the same execution environment as datacenter 1. `:7` follows the latest 7 release, as the controller's `:7` does:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

A host without internet access gets both from one that has them, in one file:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Load every image the forms of datacenter 2 name as well: a form's `rte-core` is `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, and a job whose image the host lacks fails when the engine cannot pull it. Or push the images once to a registry of your own with `docker tag` and `docker push`, and use those names in the next steps.

### Option B: your own execution environment
{: .no_toc }

When the playbooks of datacenter 2 need collections or python libraries the published images lack (the VMware ones for this datacenter's vCenter, for example), build an execution environment and push it to a registry this host reaches. There are two ways:

| Way | How | How a job gets it |
|---|---|---|
| In the Designer | Describe it under **Execution environments**; a [builder](builder.html) builds it and pushes it to a [registry](../registries.html) | A form names it with `executionEnvironment`, or the runner page's **Default image** does. The runner pulls it with the registry's login, sent sealed with the job |
| A Dockerfile | Build on `ansibleforms-rte-core:7`, as below, and push it to your own registry | Its name as `RTE_IMAGE` (step 5), for every job of this runner whose form names no image |

A Dockerfile with the collections and python libraries of this datacenter:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

The runner pulls `RTE_IMAGE` without a login of its own: from a private registry, `docker login` and `docker pull` it on this host once, and again after each rebuild. Offline, `docker save` and `docker load` it as in option A. See [In the Designer](designer.html) and [Private images](job-image.html#private-images) for the rest.

---

## 5. Settings

A new [`RTE_TOKEN`](runner/settings.html#the-controller) of its own, at least 16 characters. It is this runner's password: the controller keeps it in the runner's AnsibleForms credential, and seals each job's secrets with it.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| Variable | Meaning |
|---|---|
| `RTE_MODE` | `outbound`, the default: the runner dials the controller |
| `CONTROLLER_URL` | The controller's address, `http://` or `https://`, with its base path if any |
| `RTE_NAME` | Its runner's name. Not set: `rte-<hostname>-<port>`, which changes with the container |
| `RTE_TOKEN` | Its own token, at least 16 characters. Keep it: the runner signs in with it from now on |
| `RTE_JOIN_TOKEN` | Optional: a join token, used only while its runner does not exist yet or waits for approval |
| `RTE_IMAGE` | The image of a job whose form and runner page name none. Not set: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Patterns of the images a job may name, separated by commas. Empty: any image the controller sends |
| `RTE_JOB_MOUNTS` | Folders every job gets, `runner path:job path`, read-only unless `:rw`. The runner finds the host folder behind its own path |

Add these when the network needs them:

| Variable | When |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | The runner reaches the controller through a proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. A host listed in `NO_PROXY` (comma separated, `.example.com` for a domain) is dialed directly |
| `NODE_EXTRA_CA_CERTS` | The controller's certificate comes from a private CA: put the CA's certificate in `/opt/af-rte/data/certificates/ca.pem` and set `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` accepts any certificate of the controller, a self-signed one included. Only inside one trusted network: prefer `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` by default, `debug` while you look for a problem, `warning` or `error` for less |

Every setting the runner reads is on [Settings](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` and `RTE_FILES` can also be set later on its runner page, as can its **Default image**: a value there wins over the variable (see [The Settings tab](../runners/runner-page.html#the-settings-tab)).

---

## 6. Start it

A compose file keeps the whole definition next to the settings. The runner gets Docker's socket, and its group to open it:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

Docker starts it again after a reboot (`unless-stopped`), and the image checks itself with `ansibleforms-rte-runner health`. The socket gives the runner Docker's rights on this host: treat the runner's container with the same care as the controller's.

With Podman, the same file with these changes (see [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` in `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` instead of Docker's socket
- `DOCKER_GID` from `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: Podman has no daemon to start it after a reboot
- With SELinux enforcing: `:Z` on `./data`, and `security_opt: [label=disable]` for the socket

Without compose, the same container in one command:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Check it on the host

The container's state, its log and its readiness tell whether the runner reached the controller:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

The log shows the runner start, dial the controller and connect, each line after its time:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Without a join token, one more line says it waits, with the fingerprint of its token. Note that fingerprint: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` answers `503` with `not connected to the controller` until the socket is open. The healthcheck only tells that the process listens.

---

## 8. Approve it

Without a join token, the runner asked to join: **Connections > Runners** shows an orange notice above the list, **1 Runner is waiting for approval**. Open it, check that the **Fingerprint** is the one of the runner's log and that **Mode** says Outbound, then **Approve** (see [Approving a runner](../runners/list.html#approving-a-runner)). A request nobody handles within 24 hours is removed, and the runner asks again when it next dials the controller.

With a join token, the runner is approved at once and its description names the join token. Either way the controller keeps the runner's token in a new AnsibleForms credential, `rte-dc2-rte`, and the runner signs in with its own `RTE_TOKEN` from then on: `RTE_JOIN_TOKEN` is no longer used, and you can remove it from `runner.env`.

---

## 9. Check it in AnsibleForms

The runner's entry under **Connections > Runners** shows whether it is connected and which images its jobs run in:

1. **Connections > Runners** lists the runner `rte-dc2`, type AnsibleForms. Turn on **Columns > Connection** to see **Connected** in the list
2. Open it. Its **Settings** tab shows **Mode** Outbound and the **Connection** badge **Connected**; on hover it names the controller node that holds the socket, the runner's release and how many of its jobs run
3. On the same tab, **Default image** stays **Its own image (RTE_IMAGE)**, or names another image for the jobs of this runner
4. Click **Test connection**: it says **Runner connection is OK**. It calls nothing: it reads which controller node holds the runner's socket (`runner_leases`) and checks the contract the runner spoke when it connected
5. Give it a description, such as *Datacenter 2*
6. Leave **Default** on the runner of datacenter 1, unless every playbook form without a `runner:` should run in datacenter 2

The **Status** page lists the new runner with its version, next to the others.

---

## 10. A first job

Prove the whole path with a playbook that changes nothing. Add `ping-dc2.yaml` to the controller's playbooks, as in datacenter 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Then add a form in the designer that names the new runner, and the SSH credential of step 3:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

Launch it. The output starts with `ok: [Running on runner rte-dc2 (outbound)]`, shows `pong` for every host, and the job ends in success; its page shows the **Image** it ran in. While it runs, `docker ps --filter label=ansibleforms.job` on the host lists the container of the job, and the runner removes that container once the job has ended.

The controller sends the playbooks folder and the inventory with the job, and the runner keeps them by their hash, so an unchanged folder is never sent twice. A folder bigger than [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 by default) is not sent: the job fails and says so.

---

## 11. Send the forms to it

A form runs on the runner it names, so add the same line to every form for datacenter 2, and its execution environment if it needs one:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

See [Runners](../runners.html) for the default runner and the other runner types.

---

## When something fails

The runner writes to `docker logs` from `notice` up, a failed dial included, with its cause, said again every 5 minutes while it lasts. To see more, set `LOG_LEVEL=debug` in `runner.env` and run `docker compose up -d` again.

| What you see | Where | What to do |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` is missing or too short in `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Set `CONTROLLER_URL` in `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` starts with `https://` (or `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Each entry of `RTE_JOB_MOUNTS` is `runner path:job path`, with an optional `:ro` or `:rw` |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | The network of step 2: `curl` the controller from this host, its DNS name, the proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Name the private CA with `NODE_EXTRA_CA_CERTS` (step 5) |
| `no runner socket at this address (HTTP 404 ...)`, or `the socket was not let through (HTTP 400 ...)` | `docker logs` | A reverse proxy does not pass the WebSocket on `/api/v2/rte/socket`, or `CONTROLLER_URL` lacks the controller's base path |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Give them in `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | A runner `rte-dc2` exists with another token: give the runner that token (the password of its credential), or delete the runner so that it asks to join. Or the join token is unknown, revoked, expired or used up: make a new one, or remove `RTE_JOIN_TOKEN` and approve the runner (step 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | The runner `rte-dc2` exists and is approved, and a join token cannot give it a new token: use the token of its credential, or have an admin change it |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Follows a refusal. Fix its cause, then `docker restart af-runner-dc2` instead of waiting |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Approve it (step 8). It is connected, but takes no job until then |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | The controller and the runner run releases of another [contract](images.html#the-contract): update the runner to the controller's release (see Update it) |
| **Not connected**, or **Test connection** says *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | The controller | No controller node holds its socket: the runner is stopped, or cannot reach the controller. Read its `docker logs` |
| A job waits, then fails with *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | The job's output | The runner was not connected while the job waited |
| `[ERROR]: the job's container could not start: ... permission denied` | The job's output | The runner cannot open the engine's socket: give it the socket's group (`DOCKER_GID`, step 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | The job's output | The engine cannot reach the registry: load the image on the host (step 4), set the engine's proxy, or log in to the registry |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | The job's output | Add a pattern for that image to `RTE_IMAGES_ALLOWED`, or name an image it allows |
| `[ERROR]: Failed to get ansible credentials` | The job's output | The form's `ansibleCredentials` names a credential that does not exist, or that the user may not use |
| `UNREACHABLE` for the managed hosts | The job's output | ssh from this host: the credential's key on the hosts, `known_hosts` in `data/ssh` (step 3), the firewall towards the hosts |

On the controller side, a refused runner shows in the controller's log as `Refused a runner socket from <address>: <why>`.

---

## Update it

When the controller moves to a new release, follow it on this host too. A runner of the same contract keeps working meanwhile; when a release changes the contract, its release notes say so (see [The contract](images.html#the-contract)). With `:7` in `compose.yml` and `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

A running job goes on in its container meanwhile: the new runner container, with the same host name, finds it and follows it again (`job <n>'s container is still there: following it again`). Offline, `docker load` the new images (step 4) before `docker compose up -d`. Rebuild an execution environment of your own on each release too: **Rebuild them** in the Designer, or `docker build` and `docker push` again.

---

## Roll back

Stop the runner, and remove the containers its jobs left, if any:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

The socket closes, and the runner shows **Not connected** at once: no controller node holds its socket any more (`runner_leases`). A host that goes away without closing it shows **Not connected** within about a minute, once the controller node hears nothing on the socket. The runner stays: a runner that joined over a socket is never removed by itself. Delete it under **Connections > Runners**, and its credential `rte-dc2-rte` under **Connections > Credentials**. Remove the `runner:` line from the forms that named it first: until then their jobs wait for the runner, up to `RTE_QUEUE_MINUTES`, and fail.

---

## More capacity in datacenter 2

Repeat steps 1 to 9 on more hosts of datacenter 2, each with its own `RTE_NAME` and `RTE_TOKEN`, such as `rte-dc2-b`: each joins as a runner of its own and runs up to [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) jobs on its own engine. A form picks one with `runner:`. Two runners with the same `RTE_NAME` do not share the work: the second one takes the socket over from the first (see [Several runners](several.html#several-runners)).

---

## Still on the Node runner

Before the AnsibleForms runner, this runbook set up a Node runner: the image `ansibleforms-rte-full:7` itself, started with `rte.env`, its playbooks run inside that container. It works all through 7.x and is removed in 8.0: [The Node runner](run.html) describes it.

To move such a host over, wait until no playbook runs on it, stop it with `docker compose down` in `/opt/af-rte`, then follow steps 4 to 7 in the same folder, with the `RTE_NAME` and `RTE_TOKEN` of its `rte.env`: the runner keeps its entry and needs no new approval. A Node runner still in database mode moves to outbound first, as [Database (deprecated)](modes.html#database-deprecated) shows.
