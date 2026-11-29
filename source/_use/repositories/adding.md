---
layout: default
title: Adding a repository
parent: Git repositories
nav_order: 1
---

# Adding a repository
{: .no_toc }

The Repositories page, every field of a repository, and declaring one in the config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The Repositories page

Repositories are managed under **Settings > Connections > Repositories**, which needs the `showSettings` or, from 7.3.0,
the `showConnectionsSettings` [role option](../config/roles.html#role-options). Some changes are an admin's only, see [below](#who-may-change-a-repository).

![Repositories](../assets/screenshots/git.jpg)

The list shows **Enabled** (from 7.9.0), the **Name**, **Branch**, **Head** (the short commit hash checked out), **Description**,
**Pull** and **Push**. A repository's **Details** tab shows the same Pull and Push badges above its head:

| Column | What it says |
|---|---|
| **Pull** | The last clone, pull or reset: **Running** while git works, then **Succeeded** or **Failed**; a dash before the first one |
| **Push** | **Failed** when the last push failed; **Pending changes** when changes saved here, by the designer, are not pushed to the remote yet; **Succeeded** when nothing waits; a dash before the first push |

**Succeeded** in the Push column means only that nothing waits to be pushed: the remote may still hold newer commits that a
pull brings in. The menu of each row holds these actions:

| Action | What it does |
|---|---|
| **Edit** | Change the fields below |
| **Pull** | Clone the repository, or pull it when the working tree already exists |
| **Push** | Commit and push the working tree; only on repositories with a usage type ticked, and enabled only while there are changes not pushed yet |
| **Reset** | Delete the working tree and clone it again, which discards local changes |
| **Change credentials** | Open the repository's **Credentials** tab, to pick the credential git uses |
| **Enable** or **Disable** | Turn it on or off at once, whichever applies (from 7.9.0), see [Turning a repository off](#turning-a-repository-off) |
| **Show last pull output** | Show git's output of the last clone, pull or reset, with the password masked |
| **Show last push output** | Show git's output of the last push, with the password masked |
| **Delete** | Remove the record and its working tree under `REPO_PATH`; an admin's only |

**Pull all**, above the list, pulls every repository at once, those turned off left out. From 7.9.0 each row has a checkbox: the
rows ticked are deleted together, except a repository that holds objects of the app, whose delete asks its own question from its row.

Only one git operation runs on a repository at a time. A second one is refused with
`Repository '<name>' not found or already running, try again later`.

---

## Adding a repository

Click **Add repository**: a wizard asks for the fields in four steps (**Repository**, **Credentials**, **Usage**, **Pull
schedule**), and AnsibleForms starts the clone in the background as soon as you save.

![Edit Repository](../assets/screenshots/git-edit.jpg)

| Field | Required | Meaning |
|---|---|---|
| **Name** | yes | The folder name under `REPO_PATH`; letters, digits, dash, underscore and dot |
| **Branch** | yes | The branch to clone, pull and push, for example `main`; required from 7.3.0. Only a repository of the config seed may leave it out, to clone the remote's default branch |
| **Credential** | no | A credential of [Connections > Credentials](../credentials.html) with the password or token git uses, its user optional; **Add credential** creates one |
| **Uri** | yes | The remote, `https://...` or SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Enable scheduled pull** | no | Pull the repository on a schedule |
| **Pull schedule** | no | When to pull, as a cron expression; shown once the scheduled pull is enabled |
| **Description** | yes | A free text description |
| **Usage** | no | The usage types, what the repository holds: a checkbox each, under six headings, see [Configuration in git](config-as-code.html#the-usage-types) |
| **Pull on app start** | no | Clone the repository, or pull it, every time AnsibleForms starts |
| **Enabled** | no | From 7.9.0, at the end of its page's **Details**, on by default: see [Turning a repository off](#turning-a-repository-off) |

Renaming a repository moves its working tree to the new folder and moves its pull schedule with it. A repository from
before 7 that still has its own user says so on its **Credentials** tab: pick a credential to replace it.

---

## Turning a repository off

From 7.9.0 a repository turned off keeps its settings and its working tree, but the app neither pulls it nor reads it.

Turn it off with **Disable** in its row menu, at once, or with the **Enabled** switch at the end of its **Details** tab, written by
**Save**. While it is off:

- it is not pulled: not on its schedule, not at start, not by **Pull all**, and a **Pull**, **Push** or **Reset** of it is refused,
  saying `The repository '<name>' is disabled`;
- nothing is read from it: its forms, playbooks, inventories, workflows, roles, categories, constants, runtime environments and the
  objects of its usage types are left out, as if it were not there;
- nothing is saved into it: a save of the Designer or of an object it holds is refused, saying so.

Turned on again, it is pulled at once in the background, or cloned when it never was. A repository added turned off is not cloned
until it is turned on.

---

## Who may change a repository

A repository's content becomes what AnsibleForms loads and runs, so from 7.3.0 a user without the `admin` role can no longer:

- add or delete a repository;
- change its **Uri** or its **Branch**;
- tick or untick any of its usage types.

They can still change its description, pull schedule and credential, and pull, push or reset it. A credential that a runner,
a connection or a sign-in uses cannot be picked by them; the refusal names it, and says nothing of what it holds.

---

## Declaring repositories in the config seed

Repositories can also be declared in the [config seed](../seed/), so a new instance clones them at its first start.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

The fields are those of the page: `credential` (a credential of the seed or of the app), `rebase_on_start` (**Pull on app
start**) and `cron` (the pull schedule) included; `user` and `password` are still accepted in place of a credential. A
seeded repository is read-only in the interface, and is cloned again at start when its working tree is missing; see
[Managed objects](../seed/managed-objects.html).

A repository with `enabled: false` is turned off, and a repository's `controller_repositories:` entry writes it when it is off.
Each usage type is a `use_for_<type>` flag, such as `use_for_credentials`. Since 7.8.0 `use_for_config` is a deprecated alias of
`use_for_roles`, `use_for_categories` and `use_for_constants`, still read with a warning and removed in 8.0.
