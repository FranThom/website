---
layout: default
title: The registries page
parent: Registries
nav_order: 1
---

# The registries page
{: .no_toc }

The list of registries, its columns, and the dialog that adds one
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The list

The page under **Connections > Registries** lists every registry with these columns:

| Column | Meaning |
|---|---|
| Enabled | Whether builds and jobs may use it, see [Turning a registry off](../registries.html#turning-a-registry-off) |
| Name | How a runtime environment refers to it, with `registry: { name: <name> }` |
| Address | Its host, with its port and path if any |
| Description | What it is for |

**Columns** adds **Used by**, off by default: how many runtime environments name it (see [Used by](registry-page.html#used-by)).
No column shows a user or a password: the login is its credential's, under **Connections > Credentials**.

---

## Adding a registry

**Add registry** opens a dialog in three steps, as a runner's does.

| Step | Fields |
|---|---|
| Registry | **Name** and **Description**. The name is required, and unique |
| Connection | **Address**, required: `registry.example.com`, `ghcr.io/myorg`. **TLS check**, on: turn it off for a self-signed certificate |
| Credentials | **Credential**, optional: a credential of type **Container registry**. Only those are offered; none for a public registry |

On the **Credentials** step, **Add credential** opens the dialog of a new credential of type **Container registry** (see
[The credentials page](../credentials/list.html)) and chooses it once saved, so a registry and its login can be added in one go.
That credential asks a user and its **Password or token**, and no address.

---

## The row menu

A row opens the registry's own page, and its menu offers:

| Action | What it does |
|---|---|
| Edit | Opens its page |
| Test connection | Signs in to the registry's v2 API with its credential's login, and says whether it worked |
| Enable or Disable | Turns it on or off at once, whichever applies |
| Delete | Deletes the registry, after a confirmation. Refused while a runtime environment names it; its credential stays |
