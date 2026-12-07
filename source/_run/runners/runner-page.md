---
layout: default
title: "A runner's settings"
parent: Runners
nav_order: 3
---

# A runner's settings
{: .no_toc }

Its tabs, the settings of an AnsibleForms runner, and Test connection
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabs

A runner's page shows the steps of its dialog as tabs, plus what runs on it:

| Tab | What it holds |
|---|---|
| Details | The name and description, the **Default** switch and the **Enabled** switch, the same for every type of runner |
| Type | The product, as in the dialog. For an AnsibleForms runner also its **Mode**: **Database (deprecated)**, **Inbound** or **Outbound**, the `RTE_MODE` it runs with (see [Modes](../rte/modes.html)) |
| Settings | An AnsibleForms runner's only: its **Mode** in words and, in a socket mode, its **Connection**, its settings (see [The Settings tab](#the-settings-tab)), its **Default image** and its **Image** |
| Credentials | The **Credential** it signs in with, a credential of Connections > Credentials of the runner's type, which holds its token or login and its server's address. An AnsibleForms runner's holds its `RTE_TOKEN`, and its address unless it is outbound. **Project** for Semaphore, Rundeck and Jenkins |
| Forms | The forms that run on it, and how: **Names it** or **As the default runner**. A row opens the form |
| Jobs | The latest 100 jobs that ran on it, with their status, start, end and duration. A row opens the job |

Each tab has its own address, such as `/settings/runners/<id>/rte` for Settings, so a link or a bookmark opens it. A runner without that tab opens on Details.

The two switches of the Details tab are fields as the others, written by **Save**. **Default** makes the runner the default of its type; it is turned off by making another runner the default. **Enabled** turns the runner on or off: turned off, no job goes to it, its type's default included (see [Default and Enabled](list.html#default-and-enabled)).

A runner that asked to join opens with a yellow box, **This runner asked to join**, with its fingerprint and what it said of itself, and **Approve** and **Reject** (see [Approving a runner](list.html#approving-a-runner)). A runner of the [config seed](../seed/) says so at the top of its page, and is read only.

---

## The Settings tab

The Settings tab manages an AnsibleForms runner from the controller, without editing its environment where it runs. **Connection.** A runner in a socket mode shows a badge: **Connected** or **Not connected**. On hover, **Connected** shows the controller node that holds its socket, the runner's release, and how many of its jobs run. **Not connected** means no controller node holds a socket to it: check that the runner runs, its address or `CONTROLLER_URL`, and its token.

**Settings.** A runner in outbound or inbound mode has four settings, each empty by default:

| Setting | The same as | What it does |
|---|---|---|
| Max concurrent jobs | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | How many playbooks it runs at once, `10` by default; `0` sets no limit |
| Job files cache | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | How much of the job files the controller sent it keeps, in MB, `1024` by default; `0` keeps none |
| Drain time on stop | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | How long a stopping runner waits for its running playbooks, `25` seconds by default |
| Job files | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfer**: the controller sends a job's files with the job. **Local**: it runs from its own mounted folders |

**Which value wins.** A value on the page wins over the same variable set on the runner. A field left empty uses the runner's own variable, else the default. Under each field the page says which: **Overrides RTE_MAX_JOBS set on the runner (3)**, or **Empty: the runner uses its own RTE_MAX_JOBS, 3**; the placeholder shows the value an empty field stands for.

**How they reach the runner.** The settings are stored with the runner in the controller's database. The controller sends them over the runner's socket when it connects and whenever they are saved, and the runner applies them at once: a smaller cache is trimmed, a new limit counts from the next job. The runner keeps them in memory only and writes no file: after a restart it gets them again as it connects, before its first job.

A Node runner in database mode (deprecated) has no socket: it reads these settings from its own variables, and the tab says so.

**Default image.** From 7.9.0 a [Runner](../rte/runner/) that is connected, which runs each job in a container of its own, has a **Default image** on this tab: the image its jobs run in when their form names none. It offers `rte-full`, `rte-core` and the Designer's execution environments with a successful build. Left at **Its own image (RTE_IMAGE)**, the jobs run in the Runner's `RTE_IMAGE`. A form names its own with `executionEnvironment` (see [Its execution environment](../forms/ansible.html#its-execution-environment)). A Node runner runs every job in its own image, so its tab has no such field.

---

## Test connection

The buttons top right act on the runner as it is saved. Next to **Save** are **Test connection** and **Delete**, and on the Credentials tab **Add credential**, which makes a credential of the runner's type and chooses it. A token or password is never shown again once saved: change it on the credential.

**Test connection** checks that the runner answers and accepts its token or login, and says so in a message: **Runner connection is OK**, or why it failed. It runs no job. For an AnsibleForms runner it also checks the contract the runner speaks (see [The contract](../rte/images.html#the-contract)):

| Mode | What the test reads | When it fails |
|---|---|---|
| Outbound or Inbound | Who holds its socket, as every controller node records it, and what the runner said when it connected. It calls nothing | No controller node holds a socket to it: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, or for an inbound one, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Or the runner speaks another contract than 3 |
| Database (deprecated) | The runner's `/rte/v1/health`, called with its token | The runner does not answer at its address, refuses the token, or speaks another contract than 2 |

The **Connection** badge of the Settings tab shows the same socket state without a test.
