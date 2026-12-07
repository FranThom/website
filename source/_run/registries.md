---
layout: default
title: Registries
parent: Execution environments
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
---

# Registries
{: .no_toc }

Where the execution environments' images are pushed to and pulled from
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: name the container registries the Designer's execution environments are pushed to and pulled from, from 7.9.0.

---

## How it works

From 7.9.0 a **registry** is a connection of its own, added under **Connections > Registries**, right below **Repositories**. It has these fields:

| Field | What it is |
|---|---|
| Name | The name an execution environment's `registry` gives to be pushed to it, such as `ghcr` |
| Description | What it is for, optional |
| Address | The registry's host, with its port and path if any: `ghcr.io/myorg`, `registry.example.com:5000` |
| TLS check | On by default: the registry's certificate is checked. Off for a registry with a self-signed certificate |
| Credential | Optional: a credential of [Connections > Credentials](credentials.html), of type **Container registry**. None for a public registry |
| Enabled | On by default. Turned off, nothing is built to it nor pulled from it, see [Turning a registry off](#turning-a-registry-off) |

A registry is always reached over https. An address typed with `https://` is kept without it, and any other scheme, `http://` included, is refused. With **TLS check** off, a [builder](rte/builder.html) pushes the image and signs it without checking the registry's certificate, and **Test connection** does not check it either.

A **Container registry** credential is a login only: a user and its password or token, without an address. The registry holds the address, so one login can serve several registries of the same service. A registry holds no secret of its own.

A [execution environment](rte/designer.html) names its registry by its name, with the image's path in it and its tag:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

A build pushes the image to the registry's address with its credential's login, and sends its TLS check to the builder. A job of a form that names that execution environment (`executionEnvironment`) pulls the image from the same registry, with the same login.

---

## The list

The page under **Connections > Registries** lists every registry with these columns:

| Column | Meaning |
|---|---|
| Enabled | Whether builds and jobs may use it, see [Turning a registry off](#turning-a-registry-off) |
| Name | How an execution environment refers to it, with `registry: { name: <name> }` |
| Address | Its host, with its port and path if any |
| Description | What it is for |

**Columns** adds **Used by**, off by default: how many execution environments name it (see [Used by](#used-by)). No column shows a user or a password: the login is its credential's, under **Connections > Credentials**.

---

## Adding a registry

**Add registry** opens a dialog in three steps, as a runner's does.

| Step | Fields |
|---|---|
| Registry | **Name** and **Description**. The name is required, and unique |
| Connection | **Address**, required: `registry.example.com`, `ghcr.io/myorg`. **TLS check**, on: turn it off for a self-signed certificate |
| Credentials | **Credential**, optional: a credential of type **Container registry**. Only those are offered; none for a public registry |

On the **Credentials** step, **Add credential** opens the dialog of a new credential of type **Container registry** (see [The credentials page](credentials/list.html)) and chooses it once saved, so a registry and its login can be added in one go. That credential asks a user and its **Password or token**, and no address.

---

## The row menu

A row opens the registry's own page, and its menu offers:

| Action | What it does |
|---|---|
| Edit | Opens its page |
| Test connection | Signs in to the registry's v2 API with its credential's login, and says whether it worked |
| Enable or Disable | Turns it on or off at once, whichever applies |
| Delete | Deletes the registry, after a confirmation. Refused while an execution environment names it; its credential stays |

---

## A registry's page

A registry's page shows the steps of its dialog as tabs, plus the execution environments that name it:

| Tab | What it holds |
|---|---|
| Details | The **Name**, the one an execution environment's `registry` gives, the **Description**, the **Address** and **TLS check**, then **Enabled** |
| Credentials | The **Credential** it signs in with, a credential of Connections > Credentials of type **Container registry**, or none for a public registry |
| Used by | The execution environments pushed to it, with the count on the tab, see [Used by](#used-by) |

Each tab has its own address, such as `/settings/registries/<id>/used-by`, so a link or a bookmark opens it. The search of the title line narrows every tab at once. A registry kept in a [git repository](repositories/config-as-code.html) shows that repository at the top of its **Details** tab.

**Enabled** and **TLS check** are fields as the others: they mark the page as changed and are written by **Save**. On the **Credentials** tab, **Add credential** makes a new credential of type **Container registry** and chooses it. A password or token is never shown again once saved: change it on the credential.

---

## Used by

The **Used by** tab lists the execution environments of the Designer whose `registry` names this registry. A row opens that execution environment in the Designer. When there is none, the tab says **No execution environment is pushed to this registry**. While it lists one, the registry cannot be deleted.

---

## Test connection and Delete

The buttons top right act on the registry as it is saved. **Test connection** sends a request to the registry's v2 API, `https://<host>/v2/`, with its credential's user and password or token. A registry that asks for a token is asked one with that login first. Without a credential, a registry that answers its API is enough. The message says **&lt;name&gt; connection ok**, or why it failed: `the registry refused the login`, or `the registry needs a login: choose its credential`. With **TLS check** off, the certificate is not checked.

**Delete** asks first, then deletes the registry and goes back to the list. It is refused while an execution environment names it, naming each one. Its credential stays under **Connections > Credentials**. Next to them, **Save** saves the Details and Credentials tabs.

---

## Turning a registry off

A registry turned off is kept as it is, but nothing uses it until it is turned on again. Turn it off with **Disable** in its row menu, at once, or with the **Enabled** switch at the end of its **Details** tab, written by **Save**. While it is off, a build of an execution environment that names it, a job whose image is pulled from it and its **Test connection** are refused, each saying `The registry '<name>' is disabled`. Another registry is never taken in its place.

---

## Credentials in use

A credential a registry signs in with is in use, as one a database connects with. It cannot be deleted or renamed while a registry names it, and the **Used by** tab of its page lists the registries (see [Credentials in use](credentials.html#credentials-in-use)). Deleting a registry leaves its credential as it is.

A registry itself cannot be deleted while an execution environment names it: the refusal names each one. Name another registry there first.

---

## Who manages registries

The registries follow the role options of the other connections. The list, a registry's page and its API need the `showSettings` or the `showConnectionsSettings` role option. A **Container registry** credential is an admin's to change and to name, as a runner's (see [Who may change a credential](credentials.html#who-may-change-a-credential)): only an admin can make a registry sign in with one, or change the address of a registry that names one, since its login would then go to that address. Another user may save a registry again with the credential it already names.

A registry declared in the [config seed](seed/) is read only on its page: change it in the seed file instead.

---

## The config seed

A seed declares its registries in a `registries:` section, applied after the credentials they name. Each item has a `name` and a `url`, and optionally a `description`, a `credential` of type registry, `tls_verify` (on unless said) and `enabled` (`false` turns it off). The credential can come from the `credentials` section of the same seed or be one made in the app:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

See the full [example](seed/example.html) and [Managed objects](seed/managed-objects.html) for how the seed owns what it declares.

---

## In a git repository

A repository with the **Registries** usage (`use_for_registries`) holds the registries, as the other connections it may hold. Each entry of a `controller_registries:` list, in any YAML file of that repository, is an item of the seed's `registries:` section. An entry whose credential is not there yet waits, and is read again when the credentials are next pulled. An entry still named by an execution environment cannot be removed. See [Configuration in git](repositories/config-as-code.html#registries).

---

## The REST API

Scripts manage the registries through the [REST API](api/), under `/api/v2/registry`, with the same role options as the page.

| Call | What it does |
|---|---|
| `GET /api/v2/registry` | Lists the registries, each with how many execution environments name it (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Gets the registry of that name |
| `GET /api/v2/registry/<id>` | Gets one registry, with the execution environments that name it (`used_by`) |
| `POST /api/v2/registry` | Adds a registry: its `name` and `url`, and optionally `description`, `credential`, `tls_verify` and `enabled` |
| `PUT /api/v2/registry/<id>` | Changes a registry |
| `DELETE /api/v2/registry/<id>` | Deletes a registry, refused while an execution environment names it; its credential stays |
| `POST /api/v2/registry/<id>/check` | Tests it: signs in to its v2 API with its credential's login |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

An address that is not valid, or a `credential` that does not exist or is not of type registry, is refused with `400`.
