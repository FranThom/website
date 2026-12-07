---
layout: default
title: Roles
parent: Git repositories
nav_order: 6
redirect_from:
  - /config/roles.html
---

# Roles
{: .no_toc }

Map users and groups to roles, kept under controller_roles: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins: the roles say who may sign in, which forms each user sees and runs, and what else they may do in the app.

---

## The roles in a repository

The roles are a list under `controller_roles:`, read from the repository with the **Roles** usage type, one repository at most.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

The **Roles** usage type is under **Access** in a repository's **Usage** step (see [The usage types](config-as-code.html#the-usage-types)). Any YAML file of the repository, of any name and in any folder, that gives `controller_roles:` at its top level holds roles: one file may hold them all, or they may be spread over several, served in the order of their files. A role is found by its name, so it is given once, in one file.

Each role is checked on its own: one that is not valid is refused alone, its last version read served meanwhile, and the others are served. A role that names a local group or user, a runner or a secret store that is not there is served as it is, and the name is said on the repository's page and in its pull output, so a typo does not go unnoticed. The `admin` and the `default` role are always there: one that a pull no longer gives keeps its last version, else `admin` holds `local/admins` and `default` nothing more than the app's defaults.

Without a repository for them, the roles are those of the base configuration: its copy in the database, or the file at [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (see [Where the base configuration is read from](../customization/configuration.html#where-the-base-configuration-is-read-from)). Turning on **Roles** for a repository writes them to it, waiting for its **Push** (see [Turning a usage on or off](config-as-code.html#turning-a-usage-on-or-off)).

---

## Role fields

Each entry of `controller_roles:` has these fields; a role names at least one group or one user, the `default` role aside.

| Field | What it holds |
|---|---|
| `name` | The role's name, unique among the roles; a form lists it in its `roles` |
| `description` | What the role is for, shown in the roles list |
| `groups` | The groups whose members get the role, each with its prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | The users who get the role, each with its prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | What the role's users may do, see [Role options](#role-options) |
| `credentials` | The credentials the role's users may use, as regular expressions matching the whole name (from 7.0.0) |
| `secretStores` | The secret stores the role's users may read inline, by name (from 7.0.0) |
| `runners` | The runners the role's jobs may run on, by name (from 7.0.0) |

A user none of whose roles lists `credentials` may use every credential. Once one of their roles lists them, they may use what any of the roles that list them allows, and the `admin` role is never limited; `__self__` is AnsibleForms' own database. A launch that needs a credential the roles do not allow is refused before the job is created. `secretStores` and `runners` combine across roles the same way: `runners` limits the form's `runner`, or the default runner when it names none.

---

## Who gets a role

A role names its members by their source and their name, and a user gets every role that names them or one of their groups.

| Prefix | Names | Mapping |
|---|---|---|
| `local/` | A local user or group | [Local accounts](../authentication/local.html#mapping-to-roles) |
| `ldap/` | An LDAP user by its username, a group by its CN, both case sensitive | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | A Microsoft Entra ID user by its UPN, a group by its object id (preferred) or display name | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | An OIDC user by its `preferred_username`, a group as the provider's groups claim gives it | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, the Entra ID prefix of before 7.3, still works the same as `entraid/`, deprecated and removed in 8.0; the app writes `entraid/`. A [JWT](../authentication/jwt.html) bearer token is matched as an OIDC sign-in. How a sign-in finds a user's groups is described in [From user to roles](../authentication/#from-user-to-roles), and the profile's [Account](../profile/account.html) and [Permissions](../profile/permissions.html) views show each user what they got.

---

## The admin and default roles

Every set of roles has an `admin` and a `default` role, and the roles page shows both as **Required**: a save without either is refused. The members of `admin` are admins: every form, the designer, the settings and the users. A role of another name makes its members admins too with the [`admin` option](#role-options), so a team keeps its own naming (`platformAdmins`, `infra_admins`). When the roles cannot be read at all, the members of `local/admins` still get the `admin` role, so they can sign in and fix them.

Every signed-in user has the `default` role, so a form with `roles: [default]` is open to everyone who can sign in. There is no anonymous access: nobody gets this role without signing in. It names no groups and no users, since it already applies to everyone, and its `options` are everyone's defaults, as described under [Role options](#role-options).

`default` was called `public` before 7.0.0, and the old name keeps working:

- **In a form**, `roles: [public]` still matches every user, so forms in your repositories need no change.
- **In the base configuration**, a role called `public` is renamed `default` when it loads, a backup taken first.
- **In a ytt template**, the role is renamed in what it produces only, with a warning; 8.0 refuses `public` there.

A set of roles with both a `default` and a `public` role is refused, because they are the same role.

---

## Editing the roles in the app

The roles are also edited under **Settings > Access > Roles**, and a save writes them back where they are read from. **Add role** opens the **New role** wizard, in four steps since 7.8.0:

| Step | What it asks |
|---|---|
| **Details** | The name, unique among the roles, and the description. **Next** waits for a name no other role has |
| **Permissions** | The [role options](#role-options), in their four groups, starting from everyone's defaults |
| **Users** | The users the role names, each picked with **Add user** |
| **Groups** | The groups the role names, each picked with **Add group** |

**Save**, on the last step, adds the role and saves the roles; when the save is refused, the wizard stays open and nothing is added. A row of the list opens the role's page, with its **Details** (name, description and permissions), **Users**, **Groups** and **Forms** tabs. **Add role** is disabled while the roles cannot be saved from the page, for example when they come from a ytt template.

A user with settings access changes the roles, but only an admin changes who the `admin` role makes an admin, and no save may take admin away from the admin saving it. A save is refused while someone holds the [designer lock](../designer/lock.html).

With a repository for the roles, a save writes only the roles it changed, each into its own file, the comments and the other entries kept, and the change waits for the repository's **Push**. It is refused while the repository is not cloned, while its roles are a ytt template, or while git holds a role the app refuses: fix it in git first.

---

## Role options

The `options` of a role switch features on or off for its members. The role's page shows them in four groups, each option with an (i) that says what it gives, the same text the **Permissions** view of the profile shows:

| Option | Allows the user to | Default |
|---|---|---|
| **Settings** | | |
| `showSettings` | See and change every settings page; the server log and backups have their own options | Admins only |
| `showAppearanceSettings` | Change the appearance settings, without the other settings (from 7.3.0) | Off |
| `showConnectionsSettings` | Manage the connections settings (credentials, runners and more), without the other settings (from 7.3.0) | Off |
| `showLogs` | See the server log | Admins only |
| `showAuditLog` | See the audit log, without the other settings (from 7.3.0) | Admins only |
| `allowBackupOps` | Back up and restore the database | Admins only |
| **Designer** | | |
| `showDesigner` | See and use the designer | Admins only |
| `allowFormDesign` | Edit the forms, the categories and the constants in the designer. Without it, read-only (from 7.3.0) | On |
| `designAllForms` | Show and edit every form in the designer. Without it, only the forms of the user's roles (from 7.5.0) | On |
| `allowPlaybookDesign` | Edit the playbooks in the designer: save, create, remove and push them. Without it, read-only | On |
| `designAllPlaybooks` | Show and edit every playbook in the designer. Without it, only the ones the user's forms use or no form uses yet (from 7.5.0) | On |
| `allowWorkflowDesign` | Edit the workflows in the designer: save, create, remove and push them. Without it, read-only | On |
| `designAllWorkflows` | Show and edit every workflow in the designer. Without it, only the ones the user's forms use or no form uses yet (from 7.5.0) | On |
| `allowInventoryDesign` | Edit the inventories in the designer: save, create, remove and push them. Without it, read-only | On |
| `allowVarsFileDesign` | Edit the vars files in the designer: save, create, remove and push them. Without it, read-only | On |
| `allowRteDesign` | Edit the [execution environments](../rte/designer.html) in the designer. Without it, read-only (from 7.8.0) | On |
| `allowRteBuild` | Build the execution environments on a [builder](../rte/builder.html) (from 7.8.0) | Admins only |
| `manageBuilders` | Add, approve, reject and remove the builders (from 7.8.0) | Admins only |
| **Jobs** | | |
| `showJobs` | See the jobs page | On |
| `showAllJobLogs` | See the jobs of every user, not only their own | Admins only |
| `manageAllJobs` | Abort, delete and relaunch the jobs of every user; deleting and relaunching also need the two options below (from 7.3.0) | Admins only |
| `showExtravars` | See the extravars of a form and of a job | On |
| `showDebugButtons` | See the debug buttons on a form | On |
| `showArtifacts` | See a job's artifacts: what an AWX job returns, or what a playbook gathered with `set_stats` | On |
| `allowVerboseMode` | Run jobs in verbose mode | On |
| `allowJobRelaunch` | Relaunch a job with the form data of an earlier run | Admins only |
| `allowJobDeletion` | Delete jobs: their own, or every user's with `manageAllJobs`. Without it, the job history stays whole (from 7.3.0) | On |
| `allowScheduledJobs` | Create and manage recurring and one-time schedules, on the **Schedules** page (see the warning below) | Admins only |
| `allowPlannedJobs` | Plan a job to run once at a set time (**Run later**) | On |
| `allowStoredJobs` | Store the data of a form and load it again later | On |
| `allowStoredJobsShare` | Share a [stored job](../jobs/stored-jobs.html) with other users, who load it from the form; it stays theirs (from 7.5.0) | Admins only |
| `allowStoredJobsViewAll` | See and load the stored jobs other users shared (from 7.5.0) | Admins only |
| `allowFileUploads` | Upload files through a form's file fields (from 7.3.0) | On |
| **Access and integrations** | | |
| `admin` | Be an admin, as the members of the `admin` role: every form, the designer, the settings and the users (from 7.6.0) | Off; always on for `admin`, never for `default` |
| `allowLogin` | Sign in to AnsibleForms | On |
| `allowChat` | Use the [chat assistant](../chat/), when it is enabled | On |
| `allowMcp` | Use the [MCP server](../mcp/) from an AI agent, when it is enabled | The role's `allowChat` |
| `allowApiTokens` | Make [API tokens](../profile/api-token.html) for scripts, up to the longest lifetime the instance allows (from 7.3.0) | Admins only |
| `extendedTokenExpiration` | Also make API tokens that never expire; it needs `allowApiTokens` | Off |

Some options include others, and the role's page shows the included ones on and greyed out:

- **`showSettings`** gives `showAppearanceSettings`, `showConnectionsSettings` and `showAuditLog` too.
- **`manageAllJobs`** gives `showAllJobLogs` too, as acting on every user's jobs means seeing them.
- **The design options** only matter with `showDesigner`, and `extendedTokenExpiration` only with `allowApiTokens`.

Up to 7.2.0, `showAllJobLogs` also let a user abort and delete the jobs it showed; from 7.3.0 that takes `manageAllJobs`. A role from before 7.3.0 with `extendedTokenExpiration` and without `allowApiTokens` gets `allowApiTokens`, so it keeps its tokens.

`designAllForms`, `designAllPlaybooks` and `designAllWorkflows` are always on for admins, and what the designer shows a user without them is described in [Limited designers](../designer/#limited-designers).

`admin` makes a role's users admins whatever the role is called: they get the `admin` role at sign-in, with its defaults. Only an admin turns it on for a role that has members, or adds members to such a role, and a save of the roles that would take admin away from the admin saving them is refused.

**Admins only** means on for users who hold the `admin` role, and off for everyone else. When a user matches several roles, the options are combined as follows:

- **Between the user's roles**, an option is on only when every role that sets it agrees: an explicit `false` wins.
- **The `default` role** fills in the options that none of the user's other roles set, so it can hold defaults for everyone.
- **Options set nowhere** take the default from the table.

`showExtraVars`, with a capital V, is accepted as another spelling of `showExtravars`; when either spelling is `false`, the option is off.

{: .warning }
> Treat `allowScheduledJobs` as an admin-level option. Schedules are not owned by the user who created them: every user with the option sees and can change all schedules. A schedule also runs with admin rights, for any form, whatever the creator's own access. Grant it only to roles you would trust as admins.

{: .warning }
> `allowLogin: false` on the `default` role locks out every user whose other roles do not set `allowLogin: true`, including the admins. Grant it back on the roles that must sign in before you save.
