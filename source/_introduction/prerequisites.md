---
layout: default
title: Prerequisites
nav_order: 5
---

# Prerequisites
{: .no_toc }

What you need before you install AnsibleForms
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Runtime

AnsibleForms runs as a container, as systemd services on the server itself or, for those who build it themselves, as a Node.js application:

| Installation | You need |
|---|---|
| [Installer](installation/installer.html) | Linux on amd64 or arm64, `curl` or `wget` and `sha256sum`, and the needs of the engine it installs on (below) |
| [Native](installation/native.html) | Root, systemd and a supported Linux (Ubuntu, Debian, RHEL and its rebuilds, SUSE); the installer installs the rest |
| [Docker](installation/docker.html) | Docker or Podman, and a MySQL server of your own |
| [Docker Compose](installation/docker-compose.html) | Docker Compose or podman-compose; the project starts MySQL too |
| [Kubernetes](installation/kubernetes.html) | A cluster, Helm 3 and a StorageClass (or pre-created PersistentVolumes) |
| [From source](installation/from-source.html) | Node.js 26 (24 at least) with npm, Git, and Ansible for the Node runner process that runs the playbooks |

The app image, `ghcr.io/ansibleforms/ansibleforms`, holds Node.js and the tools the server calls (git, ssh, the mariadb client and ytt), but no Python and no Ansible. Playbooks run on a runner, the [AnsibleForms runner](rte/runner/) (`ghcr.io/ansibleforms/ansibleforms-rte-runner`), which starts a container for each job from a [execution environment](runtime-environments.html)'s image: `ghcr.io/ansibleforms/ansibleforms-rte-full`, or an image you build on `ansibleforms-rte-core`. It needs the Docker or Podman socket, or the Kubernetes API, to start them; the native install and an install from source run the deprecated [Node runner](rte/run.html) instead, which runs the playbooks itself. Forms that only launch templates on AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins need no AnsibleForms runner.

---

## Database

AnsibleForms stores its jobs, users, credentials and connections in MySQL 8 or later, or in MariaDB. At the first start it creates the `AnsibleForms` schema itself. Give it a database user of its own, with rights on that schema only, not root:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

That is all it needs: it creates and patches the schema, makes its backups and, with several workers, ends the session of a dead one. The **Status** page and the log warn when the user has rights on every database. The app nodes and the workers connect with this user. A runner in a socket mode (outbound or inbound, see [Modes](rte/modes.html)) holds no database credentials: only the [Node runner](rte/run.html) in database mode, deprecated since 7.3.0, connects too. To create the schema yourself, set [`ALLOW_SCHEMA_CREATION`](customization/server.html#env_ALLOW_SCHEMA_CREATION) to `0`. The Docker Compose project and the Helm chart (which uses `mysql:8.4`) start a database for you.

---

## Sizing

There are no measured requirements: the load depends mostly on how many jobs run at the same time and how much output they write. The Helm chart's default resources are a reasonable starting point for a small team:

| Component | Requests | Limits | Volume |
|---|---|---|---|
| AnsibleForms | 1 CPU, 1 GiB memory | 4 CPU, 4 GiB memory | 10 GiB |
| MySQL | 0.5 CPU, 512 MiB memory | 2 CPU, 2 GiB memory | 10 GiB |

The app container runs no playbook. Each playbook is an `ansible-playbook` process, with its forks, in a job container the AnsibleForms runner starts: size the container host, or the cluster's nodes, for the jobs a runner runs at once, at most [`RTE_MAX_JOBS`](customization/server.html#env_RTE_MAX_JOBS) (`10` by default), and run more runners to run more. The Node runner runs them inside its own container instead, which you size for them. Jobs that run on AWX, AAP, Ascender or the other template runners cost AnsibleForms little.

Job output is kept in the database for ever by default. Set [`JOB_RETENTION_DAYS`](customization/retention.html#env_JOB_RETENTION_DAYS) on a busy instance to keep the database from growing without limit.

---

## Network

The app and each runner listen on a port of their own, and open outbound connections to the systems that your forms and settings use.

### Inbound
{: .no_toc }

The server listens on port `8000` ([`PORT`](customization/server.html#env_PORT)), over HTTP or, with [`HTTPS`](customization/server.html#env_HTTPS) set to `1`, over HTTPS. The Docker Compose project publishes it on port 443, and the Helm chart exposes it through a service or an ingress. A runner listens on its own `PORT` too, for its health checks and, inbound, the app's socket: keep it off the public network. An outbound runner needs no inbound port for the app: it dials the app on the app's port.

### Outbound
{: .no_toc }

Open the connections from AnsibleForms to the systems you use:

| Destination | Used for |
|---|---|
| MySQL / MariaDB | The AnsibleForms database (`DB_HOST`, `DB_PORT`, default `3306`) |
| The runners | Dialing an inbound runner at its address over one WebSocket, or calling a Node runner in database mode at its [`RTE_URL`](customization/server.html#env_RTE_URL), which then connects to MySQL itself; an outbound runner dials the app instead (see [Modes](rte/modes.html)) |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Launching and following templates and jobs on [runners](runners.html), over their HTTP(S) API |
| The managed hosts | Playbooks connect to them from their job's container, for example over SSH or WinRM |
| LDAP, Entra ID, OIDC | Logging in with directory or single sign-on accounts |
| Git servers | Cloning and pulling repositories, over HTTPS or SSH |
| REST APIs and databases | The data sources of expressions and queries in your forms |
| HashiCorp Vault, CyberArk | Reading credentials from a [secret store](secret-stores/) |
| Mail servers, Slack, Teams, Telegram, webhooks | Job notifications and approval requests, through the [notification channels](notification-channels.html) |
| Model provider | The [chat assistant](chat/), only when it is switched on |

To limit which hosts the REST functions of expressions may call, see [`REST_ALLOWED_HOSTS`](customization/security.html#env_REST_ALLOWED_HOSTS) and [`REST_DENIED_HOSTS`](customization/security.html#env_REST_DENIED_HOSTS).

---

## Browser

The web application is built for current browsers: Chrome or Edge 111, Firefox 114, Safari 16.4 or newer. Older browsers are not supported.

---

## Scaling

By default one AnsibleForms container runs the controller's web interface and the background work together, next to one [AnsibleForms runner](rte/runner/). To serve more users, run several controller nodes behind a load balancer (`AF_ROLE=controller`, `app` before 7.8.0) next to a worker (`AF_ROLE=worker`), which runs the schedules, the backups and the other background work; only one worker works at a time, and a second one waits to take over. They share the database, the persistent folder, `ACCESS_TOKEN_SECRET` and `ENCRYPTION_SECRET`. See [Scaling](production/scaling.html). Run more runners to run more playbooks at once: see [Several runners](rte/several.html).
