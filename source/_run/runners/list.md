---
layout: default
title: Adding a runner
parent: Runners
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
---

# Adding a runner
{: .no_toc }

Who may add a runner, the list, and approving one that asks to join
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Who may add one

A runner receives the credentials of every job it runs, so only the **admin** role manages the runners. An admin adds, changes, turns on or off and deletes runners, and approves or rejects a runner that asked to join. Users with settings access see them and can test them, but cannot change them. A runner declared in the [config seed](../seed/) is read only on its page: change it in the seed file instead.

---

## The list

The page under **Connections > Runners** lists every runner with these columns:

| Column | Meaning |
|---|---|
| Enabled | Whether it takes jobs. A runner turned off gets no job, even as the default of its type. |
| Name | How forms refer to it, with `runner: <name>`. |
| Type | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck or Jenkins. The default runner of its type has a **Default** pill after it. |
| Description | What it is for. |

**Columns** adds two more, off by default: **Mode**, an AnsibleForms runner's mode (Outbound, Inbound or Database (deprecated), see [Modes](../rte/modes.html)), and **Connection**, whether a controller node holds a socket to a runner in a socket mode: **Connected** or **Not connected**.

From 7.3.0 the runners waiting for approval are not in the list but in a notice above it, see [Approving a runner](#approving-a-runner). **Add runner** opens a dialog in steps: **Runner** (name and description), **Type** and **Credentials**. An AnsibleForms runner has two more after **Type**: **Mode** (Outbound, the default for a new one, Inbound or Database (deprecated)) and **Image**, the image its container runs, to start it from. In the **Type** step each product has a hint: AnsibleForms' reads *AnsibleForms' own runner, for playbooks and workflows*. A row opens the runner's own page, and its menu offers:

| Action | What it does |
|---|---|
| Edit | Opens its page |
| Test connection | Checks that it answers and accepts its credential, see [Test connection](runner-page.html#test-connection) |
| Enable, Disable | Turns it on or off, whichever it is not |
| Change credentials | Opens the Credentials tab of its page |
| Delete | Removes it |

---

## Default and Enabled

The default of each type is where the forms of that type run when they name no runner:

| Default for | Where these forms run when they name no runner |
|---|---|
| Playbook forms and Workflows | `ansible` forms and workflows, on an AnsibleForms runner |
| AWX, AAP and Ascender forms | `awx`, `aap` and `ascender` forms, on an AWX runner |
| Semaphore forms | `semaphore` forms |
| Rundeck forms | `rundeck` forms |
| Jenkins forms | `jenkins` forms |

The first runner of a type becomes its default, so a single runner per type needs no extra step. To make another runner the default, turn on the **Default** switch on its page (see [A runner's settings](runner-page.html)).

A runner turned off stays listed with its settings, but no job goes to it, its type's default included. A job for it fails with *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Turn it on or off with **Enable** or **Disable** in its row's menu, or with the **Enabled** switch on its page. A new runner is on, and the runners that existed before 7.3.0 are on after the upgrade. The [config seed](../seed/example.html) can turn one off with `enabled: false`.

---

## Asking to join

Since 7.3.0, an AnsibleForms runner in a socket mode (`outbound` or `inbound`) that the controller does not know yet asks to join. It calls in with its own `RTE_TOKEN` and its `RTE_NAME`: an outbound runner when it first dials the controller, an inbound one in its one registration call. Without a join token, the controller then:

1. Stores the runner's `RTE_TOKEN` in a new credential of type AnsibleForms named `<name>-rte` (with a number added when that name is taken), and for an inbound runner its address, `RTE_URL`
2. Adds a runner named after `RTE_NAME`, type AnsibleForms, in its mode, signing in with that credential, marked **Waiting for approval** and turned off. Its description says the host it asked from

An outbound runner stays connected while it waits, but gets no job. The controller does not dial an inbound one until it is approved. Both log that they wait for an admin to approve them under **Connections > Runners**, with the fingerprint of their token.

An inbound runner with an `https://` `RTE_URL` also sends its certificate when it asks to join, and the controller pins it: from then on the controller dials that runner only when it presents the same certificate, so a self-signed one works without a CA (see [Inbound](../rte/modes.html#inbound)).

At most 20 runners wait for approval at once: more are refused until some are approved or rejected. A request nobody handles within 24 hours is removed by the worker, with its credential.

A runner named after one the controller knows already, but with another token, is refused and does not ask to join. Give it that runner's token, or delete the runner so that it asks to join. A [join token](#join-tokens) helps only while that runner still waits for approval.

---

## Approving a runner

The runners waiting for approval leave the list of **Connections > Runners** for an orange notice above it, such as **2 Runners are waiting for approval**, with a line per runner: its name, host, IP address, mode, address and fingerprint. The header bell counts them, for the users who can see the runners (see [the bell](../jobs/#the-jobs-page)). A click on the notice opens the **Review approval** dialog for each runner in turn; a click on a name opens that one alone. Its page shows the same facts in a yellow box, **This runner asked to join**. Check that it is one you started before you approve it:

| Field | What it shows |
|---|---|
| Fingerprint | The first 8 hexadecimal digits of the SHA-256 of its `RTE_TOKEN`, as `abcd-ef12`. The runner logs it at its start, and the [installer](../installation/installer.html#a-runner) prints it at the end. It must be the same |
| Certificate fingerprint | In the dialog, for an inbound runner over HTTPS: the first 8 hexadecimal digits of the SHA-256 of the certificate the controller pins (its DER bytes), as `abcd-ef12`. The runner logs it at its start and the [installer](../installation/installer.html#a-runner) prints it at the end. It must be the same |
| Host | The host it runs on |
| IP address | The address it called the controller from |
| Mode | Outbound or Inbound |
| Uri | An inbound runner's address, where the controller dials it |
| Version | Its release |
| Asked on | When it asked to join |

**Approve** and **Reject**, in the dialog or in the box on its page, decide:

| Action | What happens |
|---|---|
| Approve | The runner is enabled and takes jobs from now on. It becomes the default of its type when there is none |
| Reject | The runner is removed with its credential, and its socket is closed. It may ask to join again; it then waits for approval again |

Only an admin approves or rejects a runner.

---

## Join tokens

A join token approves a runner at once, for unattended installs: a runner started with [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), or installed with the installer's `--join`, presents it once and is added enabled, without waiting. Join tokens have no page in the interface: an admin makes them through the [REST API](../api/), under `/api/v2/runner`:

| Call | What it does |
|---|---|
| `POST /api/v2/runner/jointoken` | Makes a join token. The body holds its `name`, and optionally `expiresInHours` (none: it never expires) and `maxUses` (none: any number of runners) |
| `GET /api/v2/runner/jointoken` | Lists the join tokens, newest first, with their uses and whether they are still usable; never the tokens themselves |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Revokes it: it adds no runner any more, and stays in the list |
| `DELETE /api/v2/runner/jointoken/<id>` | Deletes it |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

The answer holds the token, which starts with `afj_`, this once: only its SHA-256 is stored. A runner that presents it gets the same credential and runner as one that [asks to join](#asking-to-join), enabled, and its description names the join token. From then on the runner signs in with its own token, so the join token can expire or be revoked without affecting it. Revoking or deleting a join token leaves the runners it added.

A join token never gives an approved runner a new token. When an AnsibleForms runner of that name already exists:

| The runner | What happens |
|---|---|
| Waits for approval | It gets the new token in its credential, and still waits for an admin's approval |
| Is approved | Refused with `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. The join token is not used up |
| Comes from the [config seed](../seed/) | Refused: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

A runner installed again with a new token therefore signs in with the token of its credential, or an admin changes that token under **Connections > Credentials**, or deletes the runner so that it joins as new.

---

## Registration in database mode

A Node runner in database mode, deprecated since 7.3.0, registers itself by default, at its `RTE_URL` or else at its own address and port. The worker removes such a runner once it has written no heartbeat for 10 minutes. A runner added by hand, by the config seed or by a runner in a socket mode is never removed that way. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), which turns this registration on or off, is deprecated in 7.3.0 with database mode: a runner in a socket mode asks to join, or joins with a join token. To manage such runners yourself meanwhile, start the runner with `RTE_REGISTER=0` and add it here with type AnsibleForms, mode **Database (deprecated)**, and an AnsibleForms credential with its address and the same token. To move it to a socket mode, see [Modes](../rte/modes.html#database-deprecated).
