---
layout: default
title: Categories
parent: Git repositories
nav_order: 7
redirect_from:
  - /config/categories.html
---

# Categories
{: .no_toc }

Group the forms on the Forms page, kept under controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins and designers: the categories make the tree of the Forms page's menu, each with its icon, and a form names the ones it belongs to.

---

## The categories in a repository

The categories are a list under `controller_categories:`, read from the repository with the **Categories** usage type, one repository at most.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # required, exactly so
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategories
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

The **Categories** usage type is under **Designer** in a repository's **Usage** step (see [The usage types](config-as-code.html#the-usage-types)). Any YAML file of the repository, of any name and in any folder, that gives `controller_categories:` at its top level holds categories: one file may hold them all, or they may be spread over several, each category given once. A repository that holds none yet gets its first ones in `categories/categories.yaml`.

Without a repository for them, the categories are files of the local folder [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) from 7.9.0, in the same format, and a **Push** in the Designer moves them into a repository (see [Pushing local content](designer.html#pushing-local-content)).

---

## Category fields

Each entry of `controller_categories:`, and of a category's `items`, has these fields:

| Field | What it holds |
|---|---|
| `name` | The category's name, 2 to 50 characters without a `/`, unique among the categories of the same level. Required |
| `icon` | A free [Font Awesome 6](https://fontawesome.com/search?ic=free) icon, by its name: `bars`, `database`, `server`. Required |
| `items` | The subcategories, each a category with the same fields (from 3.1.0) |

The `Default` category is required, at the top level and exactly as `name: Default` with `icon: bars`: it may not be renamed, given another icon, moved or given `items`, or every save fails. It holds the forms that name no category.

---

## How forms use them

A form lists its categories in its `categories`, each by its path: a subcategory is its parent's name, a `/`, then its own.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

A form appears under each category it names, and always under **All Forms**. A form without `categories` appears under **Default**. Moving or renaming a category changes its path and the paths of its subcategories: the forms that still name the old path no longer appear under it, and the Designer warns, naming those paths.

---

## Editing them in the Designer

The Designer's **Categories** section edits the categories, with the `allowFormDesign` [role option](roles.html#role-options); without it they are read-only. Its file explorer lists the files that give `controller_categories:`, where **New folder** and **New file** add one and the red × on a row deletes one. The file open shows in three tabs:

| Tab | What it shows |
|---|---|
| **Visual** | The categories as a table: **Add category**, **Add subcategory**, move up or down, nest under the category above or move out of its parent |
| **YAML** | The file as it is, its comments kept, its top key `controller_categories:` only |
| **Preview** | The Forms page's menu, built from them |

**Save** writes the file, and with a repository the change waits for its **Push**, as every Designer save does (see [Designer and push](designer.html)). More on the sections, their toolbars and their explorers is in [The designer](../designer/).
