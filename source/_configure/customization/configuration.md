---
layout: default
title: Configuration
parent: Environment Variables
nav_order: 5
---

# Configuration
{: .no_toc }

The config seed, where the configuration is kept, git and ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Change these to decide where the configuration comes from: a config seed, the database, git or ytt templates.

---

## Example

Apply a mounted config seed, check it every five minutes, and keep the base configuration in the database. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ENABLE_CONFIG_IN_DATABASE=1
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

An invalid seed stops the server from starting. See [Config seed](../seed/) for the file format.

---

## Where the base configuration is read from

The roles no repository holds come from the base configuration, the file at [`CONFIG_PATH`](paths.html#env_CONFIG_PATH) or its copy in the database, decided in this order:

1. [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE), when it is set, in the environment or on the **Configuration** tab of the settings page: `1` reads the database, `0` reads the file.
2. Otherwise, the configuration source stored in the database (`file` or `database`), which instances set up before 6.3.0 chose on the settings page.
3. Otherwise, the file at [`CONFIG_PATH`](paths.html#env_CONFIG_PATH).

Since 7.8.0 a key that a repository holds is laid over this base: the repository with the **Roles**, **Categories** or **Constants** usage type gives that key from its file giving `controller_roles:`, `controller_categories:` or `controller_constants:`, else from the combined file of before at its root (deprecated). From 7.9.0 the categories and the constants no repository holds are files of [`CATEGORIES_PATH`](./#env_CATEGORIES_PATH) and [`CONSTANTS_PATH`](./#env_CONSTANTS_PATH), where the base's move at the start. See [Configuration in git](../repositories/config-as-code.html#roles-categories-and-constants), [Roles](../repositories/roles.html), [Categories](../repositories/categories.html) and [Constants](../repositories/constants.html).

An explicitly set `ENABLE_CONFIG_IN_DATABASE` always wins, even `0` over a stored `database`. It is read each time the configuration loads, so a change applies without a restart. The **Status** page shows the source in use on its **Information** tab.

The copy in the database is the `config_yaml` column of the `settings` table, named `forms_yaml` before 7.6.0: the upgrade renames it and keeps its content. `GET /api/v2/settings/config` returns it as `config_yaml`, and also as `forms_yaml`, deprecated.

---

## Variables

Every variable of this group, with its type, default and description:

{% include env_vars_table.html group="configuration" %}
