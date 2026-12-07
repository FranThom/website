---
layout: default
title: How it works
nav_order: 2
---

# How it works
{: .no_toc }

The parts of an installation, what happens at a launch, and where data is kept
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architecture

The controller is a Node.js server that serves the web application and a REST API, backed by a MySQL database. It reads forms from YAML files and runs nothing itself: it hands each job to a [runner](runners.html). A playbook goes to an [AnsibleForms runner](rte/runner/), which runs `ansible-playbook` in a container of its own for each job, from a [execution environment](runtime-environments.html)'s image, and a template or job goes to AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms architecture</title>
<desc id="afd-desc">The browser and an optional MCP client talk to the controller. The controller stores its data in MySQL and in the persistent folder, and connects to data sources, secret stores, git repositories, login providers, notification channels, syslog servers and an optional model provider. It hands each job to a runner: a playbook to one of one or more AnsibleForms runners over a WebSocket each, which run ansible-playbook in a container per job and send the output back, the container from the image of an execution environment, and a template or job to AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">forms, designer, jobs, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP client</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web app and REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Form engine, expressions</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, schedules</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP server (optional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Data sources</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">databases, REST APIs, files</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Secret stores</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git repositories</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">forms, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Login providers</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notification channels</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog servers</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">the log, the audit trail</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Model provider</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optional, chat assistant</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Persistent folder</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">config, forms, playbooks</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">jobs, users, credentials</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">AnsibleForms runner</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">one or more</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Job container</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">from an EE image</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">a container per job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">jobs, output</text>
<text class="afd-s" x="448" y="364">playbooks over a WebSocket</text>
</svg>
</div>

The components in the diagram each have a role of their own:

| Component | Role |
|---|---|
| **Browser** | The Vue web application: the forms, the [Designer](gui/designer-and-git.html), the job history and the settings |
| **Controller** | Evaluates the forms, records the jobs, runs the workflows and the schedules, hands each job to its runner and follows it, and serves the [REST API](api/) |
| **Runners** | Where jobs run, added under **Connections > Runners**: a form names one with `runner: <name>`, or uses the default runner of its type (see [Runners](runners.html)) |
| **AnsibleForms runner** | One or more [AnsibleForms runners](rte/runner/): each runs [ansible forms](forms/ansible.html) in a container per job, from a [execution environment](runtime-environments.html)'s image with its python libraries and collections, and sends the output and the final status back to the controller over one WebSocket, without database credentials (see [How a job runs](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runners for templates and jobs: [AWX forms](forms/awx.html) launch a job or workflow template, [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) and [Jenkins](forms/jenkins.html) forms launch one of their jobs, and the controller follows its output |
| **MySQL / MariaDB** | Holds the jobs and their output, the users, the credentials and the connections; only the controller reads and writes it |
| **Persistent folder** | Holds the roles, categories and constants no repository holds, the form files, the playbooks, the logs and the backups |
| **Data sources** | Fill the fields: [database queries](formfields/enum.html), [REST APIs](expressions/rest-apis.html), files and [other functions](expressions/remote.html) |
| **Secret stores** | Supply the user and password of a credential at use time, see [Secret stores](secret-stores/) |
| **Git repositories** | Keep the forms, the playbooks and the settings of the app under version control |
| **Login providers** | Sign the users in: [LDAP, Entra ID and OIDC](authentication/), next to the local users |
| **Notification channels** | Carry the [notifications](forms/notifications.html) and the approval requests: [mail, Slack, Microsoft Teams, Telegram or a webhook](notification-channels.html) |
| **Syslog servers** | Receive the log and the audit trail as they are written, see [Syslog](production/logs.html#syslog) |
| **MCP client, chat** | Optional, both off by default: the [MCP server](mcp/) and the [chat assistant](chat/), which needs a model provider |

By default one container runs the controller, with the web app and the background work, next to one AnsibleForms runner. For several app nodes behind a load balancer and a worker that runs the background work, see [Scaling](production/scaling.html), and for more runners [Several runners](rte/several.html).

### Built with

Each part is built on these components:

| Part | Technology |
|---|---|
| **Controller** | Node.js and Express |
| **Database** | MySQL or MariaDB |
| **Web interface** | Vue 3, with Bootstrap 5 and Font Awesome |
| **AnsibleForms runner** | Go, running each job with Docker, Podman or Kubernetes |

---

## What happens when you launch a form

A launch goes through the same steps whether it comes from the browser or from the [REST API](api/jobs.html):

1. **Load** : the controller sends only the forms the user's [roles](repositories/roles.html) allow, and evaluates server expressions
2. **Submit** : the browser turns the field values into extravars and posts them to `POST /api/v2/job`
3. **Check** : the controller reloads the form for the user's roles and, with [launch validation](launch-validation/) on, checks the values
4. **Record** : the job is stored with status `running`, and what AnsibleForms tells the playbook about the job (its id, the form, the user, the version) is added to the extravars as `__ansibleforms__`
5. **Approve** : a form with an [`approval`](forms/approval.html) point waits until an approver accepts the job
6. **Credentials** : for a playbook, the controller (never the runner) reads the form's credentials from the database or a [secret store](secret-stores/)
7. **Run** : the job goes to its runner, the one the form names with `runner:` or the default of its type. For a playbook, the controller sends the job to its AnsibleForms runner over the runner's WebSocket, with its credentials sealed for it, and the runner runs `ansible-playbook` in a new container (see [How a job runs](run/)), and AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins runs a template or a job. A [workflow](workflows/) runs its nodes, each as a job of its own on its own runner
8. **Follow** : the controller saves the output in the database as it arrives, sent by the runner over its socket for a playbook, or read from the other runners. The form page re-reads the job every two seconds, and the Jobs page follows it live as the controller announces each change
9. **End** : the job gets its final status, and its [`notifications`](forms/notifications.html) go out by mail and to its [notification channels](notification-channels.html) when the form asks for them

---

## Where things are stored

AnsibleForms keeps its state in two places: the MySQL database and the persistent folder. Back up both.

### In the database
{: .no_toc }

The database, `AnsibleForms`, is created at the first start (unless `ALLOW_SCHEMA_CREATION` is `0`) and holds:

* the jobs, their extravars and their output, the schedules and the stored jobs
* the local users, the groups and the API tokens
* the credentials, encrypted with `ENCRYPTION_SECRET`, and the secret store connections
* the runners, the notification channels (mail included), the syslog servers, and the LDAP, SSO, repository and chat assistant settings
* the audit log

### In the persistent folder
{: .no_toc }

It is `/app/dist/persistent` in the image and `server/persistent` from source; each path has its own [variable](customization/paths.html):

| Default path | Variable | Contents |
|---|---|---|
| Base configuration | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | The roles no repository holds (see [Roles](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | The categories no repository holds (see [Categories](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | The constants no repository holds (see [Constants](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | The form files, `.yaml` or `.yml`, in subfolders if you like |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | The playbooks of `ansible` forms, and their working directory |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | The clones of the git repositories |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | The copies the Designer makes before it saves |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | The database backups |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | The files uploaded through `file` fields |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` and `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | The certificate and key, when `HTTPS` is `1` |
| `.env` | | The environment variables saved from the settings pages (unless `ALLOW_ENV_EDIT` is `0`) |

The generated SSH key lives in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), outside the persistent folder by default.
