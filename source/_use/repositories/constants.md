---
layout: default
title: Constants
parent: Git repositories
nav_order: 8
redirect_from:
  - /config/constants.html
---

# Constants
{: .no_toc }

Values every form can reuse, kept under controller_constants: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For designers: the constants hold the values many forms share, a server's address or a list of datacenters, written once and named in any form.

---

## The constants in a repository

The constants are one map under `controller_constants:`, read from the repository with the **Constants** usage type, one repository at most.

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

The **Constants** usage type is under **Designer** in a repository's **Usage** step (see [The usage types](config-as-code.html#the-usage-types)). Any YAML file of the repository, of any name and in any folder, that gives `controller_constants:` at its top level holds constants: one file may hold them all, or they may be spread over several, each constant given once. A repository that holds none yet gets its first ones in `constants/constants.yaml`.

A constant's value is free: a text, a number, a boolean, a list or a map, nested as deep as you like. Its key is its name, unique among the keys of the same level.

Without a repository for them, the constants are files of the local folder [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH) from 7.9.0, in the same format, and a **Push** in the Designer moves them into a repository (see [Pushing local content](designer.html#pushing-local-content)).

---

## How forms use them

Every form has every constant, named as a field is named, in a [placeholder](../expressions/placeholders.html): `$(SERVERX)`, or a part of one with `$(VCENTER.fqdn)`.

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

A placeholder reaches into a constant as it reaches into an expression field: `$(VCENTER)` gives the whole map, `$(VCENTER.fqdn)` one of its values, `$(DATACENTERS[0])` the first of a list. A value of the form's `varsFiles` is named the same way, so keep their names apart from the constants'.

A constant is not an extravar by itself: the playbook gets the form's fields, not its constants. To pass one, give it to a field, as the `local_out` field `vcenter` above does (see [Local expressions](../expressions/local.html)). A relaunch and a stored job never keep a constant, and read the one of the moment.

---

## Editing them in the Designer

The Designer's **Constants** section edits the constants, with the `allowFormDesign` [role option](roles.html#role-options); without it they are read-only. Its file explorer lists the files that give `controller_constants:`, where **New folder** and **New file** add one and the red × on a row deletes one. The file open shows in three tabs:

| Tab | What it shows |
|---|---|
| **Visual** | The constants as an outline: **Add constant**, **Add subkey**, a key put under the key above or taken out from under its key |
| **YAML** | The file as it is, its comments kept, its top key `controller_constants:` only |
| **Preview** | Each constant with its reference, `$(NAME)`, to copy, and the forms that use it |

**Save** writes the file, and with a repository the change waits for its **Push**, as every Designer save does (see [Designer and push](designer.html)). In the Forms section, **Insert constant** on the toolbar puts a constant's reference at the cursor of the YAML.
