---
layout: default
title: Troubleshooting
nav_order: 4
---

# Troubleshooting
{: .no_toc }

Error messages and symptoms, why they happen and how to fix them
{: .fs-6 .fw-300 }

---

Each problem below is titled with the message or symptom you see, followed by the cause and the fix. Messages are quoted exactly as AnsibleForms writes them; `<name>` stands for a value that differs per case. Most of them land in the server log, which you can read under [Server Log](gui/administration.html#server-log) or with `docker logs`.

**Database and startup**

* [Mysql not ready yet](#mysql-not-ready-yet)
* [Schema is not ready, skipping group and user initialization](#schema-is-not-ready-skipping-group-and-user-initialization)
* [Schema creation is disabled](#schema-creation-is-disabled)
* [Config seed failed, refusing to start](#config-seed-failed-refusing-to-start)
* [ENCRYPTION_SECRET is not set](#encryption_secret-is-not-set)

**Configuration and forms**

* [Could not load the forms](#could-not-load-the-forms)
* [The base config has a forms section](#the-base-config-has-a-forms-section)
* [A form is missing from the dashboard](#a-form-is-missing-from-the-dashboard)
* [Could not save the forms](#could-not-save-the-forms)
* [The editor is read-only](#the-editor-is-read-only)
* [Abuse attempt of eval function](#abuse-attempt-of-eval-function)
* [Destination is not in REST_ALLOWED_HOSTS](#destination-is-not-in-rest_allowed_hosts)

**Login**

* [Authentication failed: Invalid credentials](#authentication-failed-invalid-credentials)
* [LDAP check failed](#ldap-check-failed)
* [Azure AD or OIDC authentication failed](#azure-ad-or-oidc-authentication-failed)
* [Not authenticated, login is not enabled for this user](#not-authenticated-login-is-not-enabled-for-this-user)
* [Logged out after a restart or after a day](#logged-out-after-a-restart-or-after-a-day)
* [Empty forms and jobs after a single sign-on (HTTP 431)](#empty-forms-and-jobs-after-a-single-sign-on-http-431)

**Jobs**

* [Playbook failed with status](#playbook-failed-with-status)
* [Playbook was aborted by the main process](#playbook-was-aborted-by-the-main-process)
* [Failed to launch awx template](#failed-to-launch-awx-template)
* [A job shows the status abandoned](#a-job-shows-the-status-abandoned)
* [A runner does not connect](#a-runner-does-not-connect)
* [The form data is not valid](#the-form-data-is-not-valid)

**Git repositories and backups**

* [A repository clone or pull failed](#a-repository-clone-or-pull-failed)
* [The forms repository is not cloned yet](#the-forms-repository-is-not-cloned-yet)
* [A backup failed](#a-backup-failed)

The [FAQ](faq.html) covers two related problems in depth: a [lost admin password](faq.html#recovering-a-lost-admin-password) and [restricting REST helper destinations](faq.html#restricting-rest-helper-destinations-allowdeny-lists).

---

## Mysql not ready yet

AnsibleForms does not start, and the log repeats these lines every 5 seconds:

```
Waiting for mysql to start
[ansibleforms] Query error: Error: <reason> (in: <query>)
Mysql not ready yet
```

**Why this happens**

At startup, AnsibleForms waits until the database answers a query, and it keeps waiting for as long as it does not. The `<reason>` is the database driver's own message: a refused or timed-out connection points at the host or the port, an access-denied message at the user name or the password.

**How to fix it**

Check [`DB_HOST`](customization/server.html#env_DB_HOST), [`DB_PORT`](customization/server.html#env_DB_PORT), [`DB_USER`](customization/server.html#env_DB_USER) and [`DB_PASSWORD`](customization/server.html#env_DB_PASSWORD). From inside a container, `localhost` is the container itself, not the host that runs MySQL. Make sure that MySQL listens on a network address and that the user may connect from the AnsibleForms host. AnsibleForms carries on by itself as soon as the database answers; no restart is needed.

---

## Schema is not ready, skipping group and user initialization

The browser opens a database page instead of the login page, and the log shows:

```
Schema is not ready, skipping group and user initialization
Please create the schema via the /schema endpoint
```

**Why this happens**

The `AnsibleForms` schema is missing or incomplete. An *empty* database is provisioned automatically at startup, unless [`ALLOW_SCHEMA_CREATION`](customization/server.html#env_ALLOW_SCHEMA_CREATION) is `0`. If that fails, for example because the database user may not create a schema, the log says `Failed to create the schema automatically : <reason>`. A schema that exists but misses tables (`Table '<name>' is not present`) is never recreated automatically, because creating the schema drops every table first. The database page then says *It appears that you have an unuseable schema*.

**How to fix it**

On a fresh install, give the database user the right to create the `AnsibleForms` schema and restart, or press **Create** on the database page. On a partly present schema, restore a backup or remove the incomplete `AnsibleForms` schema so that AnsibleForms can create it again. The log lists which tables and patches failed.

---

## Schema creation is disabled

Creating the schema, from the database page or with `POST /api/v2/schema`, fails with:

```
Schema creation is disabled
```

**Why this happens**

[`ALLOW_SCHEMA_CREATION`](customization/server.html#env_ALLOW_SCHEMA_CREATION) is `0`, which turns off both the automatic creation at startup and the endpoint. On a database that already has users, the endpoint also refuses callers who are not logged in as an administrator, with `Schema creation requires an authenticated administrator`.

**How to fix it**

Create the schema with `ALLOW_SCHEMA_CREATION=1` once (it is the default), or restore it from a backup, and then set the variable back to `0`. On a provisioned database, log in as an administrator before you recreate the schema, and remember that it drops and recreates every table.

---

## Config seed failed, refusing to start

The container exits right after startup, and its output ends with:

```
Config seed failed, refusing to start: <reason>
```

**Why this happens**

The file in [`CONFIG_SEED_PATH`](customization/configuration.html#env_CONFIG_SEED_PATH) could not be applied: it is not valid YAML or breaks the seed schema, for example; `<reason>` says what went wrong. AnsibleForms refuses to start rather than run with half of its declared objects. The reason is also written to standard error, so `docker logs` and `kubectl logs` show it.

**How to fix it**

Correct what `<reason>` names and start again. See [Reloading and startup](seed/reloading.html) for how the seed is applied, and [Example](seed/example.html) for a valid file.

---

## ENCRYPTION_SECRET is not set

Every start logs this warning:

```
[SECURITY] ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key, which is public in the source code. Set ENCRYPTION_SECRET: the stored ones are re-encrypted with it on the next start.
```

Or the worker refuses to start with:

```
[SECURITY] The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET: set ENCRYPTION_SECRET_PREVIOUS to the key they were encrypted with, and they are re-encrypted with ENCRYPTION_SECRET on the next start. Nothing was changed.
```

**Why this happens**

Stored secrets are encrypted with [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET): since 7.3.0 they live in credentials (the passwords and tokens of LDAP directories, SSO providers, runners and secret stores, among others), next to the Slack and Teams webhook addresses. Without it, a key that is public in the source code is used. Since 7.3.0, a start with a new `ENCRYPTION_SECRET` re-encrypts every stored secret with it, in one transaction: from the default key when it is set for the first time, or from [`ENCRYPTION_SECRET_PREVIOUS`](customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) when it changes. When the stored secrets were encrypted with neither, nothing is changed and AnsibleForms does not start.

**How to fix it**

Set `ENCRYPTION_SECRET`, and keep it with your other secrets: backups never contain it. The next start logs `[SECURITY] Re-encrypted <n> stored secrets from the default key with ENCRYPTION_SECRET`. To change it later, set the new value in `ENCRYPTION_SECRET` and the old one in `ENCRYPTION_SECRET_PREVIOUS` for one start, then remove `ENCRYPTION_SECRET_PREVIOUS`. When the worker refuses to start, set `ENCRYPTION_SECRET_PREVIOUS` to the key the secrets were encrypted with, or set the old value back.

---

## Could not load the forms

The dashboard shows no forms and reports:

```
Could not load the forms.

Failed to get forms list

<reason>
```

**Why this happens**

The base configuration (the roles, categories and constants) could not be read or is not valid. The `<reason>` says which:

| Reason | Cause |
|--------|-------|
| `Error parsing the base config, it's not valid yaml. : <error>` | A YAML syntax error |
| `The base config has no content. It must be a yaml mapping holding at least 'categories' and 'roles'.` | An empty file, or one with only comments |
| `Duplicate role name(s) : <names>. Each role must appear once.` | The same role is defined twice |
| `There is no config.yaml nor could one be created from template.` | The base configuration file is missing and its folder is not writable |
| `There is no forms directory nor could there be one created from template.` | The forms folder is missing and cannot be created |
| Any other line | The configuration breaks the schema, for example a role without `groups` |

**How to fix it**

Correct the file giving the key in the repository with the **Roles**, **Categories** or **Constants** usage type, or the file named by [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) when no repository holds it. When files are missing, make [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) and [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) point at a writable, persistent location. See [Roles](repositories/roles.html), [Categories](repositories/categories.html) and [Constants](repositories/constants.html) for the structure.

---

## The base config has a forms section

After an upgrade from 6.x the dashboard is empty, and the warnings panel shows:

```
The base config has a 'forms' section. Since 7.0.0 forms are no longer read from the base config - move each form to its own file in the forms folder (FORMS_FOLDER_PATH).
```

**Why this happens**

Since 7.0.0, every form lives in its own file in the forms folder. Forms that are still listed in the base configuration are ignored.

**How to fix it**

Move each form to its own file in [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH). See [Upgrading to 7.x](upgrade-7.html).

---

## A form is missing from the dashboard

A form file exists, but a user does not see the form on the dashboard.

**Why this happens**

A user sees a form only when one of the form's `roles` is one of the user's roles; admins see every form. Every user has the `default` role, so a form with `roles: [default]` is visible to all. A user's roles come from the groups and users each [role](repositories/roles.html) lists. A form without `categories` appears under **Default**, so it is missing from the other categories, though still listed under **All Forms**. Finally, a form that fails validation is skipped. The dashboard then shows a **This config has Warnings or Errors** button, which opens messages such as:

```
Failed to validate form '<name>'.
Form '<name>' is defined twice: <file> is used, <file> is skipped (form names must be unique across forms repositories)
Form found with no name.
```

**How to fix it**

Open the warnings panel and correct what it lists. Check the user's roles under [Permissions](profile/permissions.html) in the profile, and the form's `roles` and `categories`. See [Roles](repositories/roles.html) and [Categories](repositories/categories.html). When two files define the same form name, the first one loaded wins.

---

## Could not save the forms

Saving in the designer fails with:

```
Could not save the forms.

Failed to save forms

<messages>
```

**Why this happens**

The designer validates every form against the schema before it writes anything. Each line of `<messages>` names the form and the field that break a rule. Options removed in 7.0.0 get a message of their own, for example `Field '<name>' : the table field was removed in 7.0.0, see https://ansibleforms.com/upgrade-7 - use a list field with a subform`.

**How to fix it**

Correct the fields that the messages name. For options that 7.0.0 removed, follow [Upgrading to 7.x](upgrade-7.html). To validate form files before they reach AnsibleForms, see [VS Code Validation for Form Files](faq.html#vs-code-validation-for-form-files) in the FAQ.

---

## The editor is read-only

The designer shows **Locked** with another user's name, and saving fails with:

```
The editor is read-only
```

**Why this happens**

Only one person at a time can edit the forms. The lock is taken when someone starts the designer, and it stays until they stop it, even when they closed the browser without stopping it. The API refuses a save from anyone else with `Designer is locked by <username>`.

**How to fix it**

Ask `<username>` to stop the designer. If that is not possible, use **Force Unlock** in the designer. Whoever holds the lock loses the changes they have not saved.

---

## Abuse attempt of eval function

An expression field shows an error, and the log has a line such as:

```
Error in expression: Error: Abuse attempt of eval function, using custom functions, try runLocal
```

**Why this happens**

Server-side expressions are checked before they run. They may only call `fn.` and `fnc.` functions; multiple statements, multiple lines, template literals, `process.env` and words such as `require` or `constructor` are refused. The message says which rule was broken. With [`EXPRESSION_SANITIZER`](customization/security.html#env_EXPRESSION_SANITIZER) set to `off`, every server expression fails with `Server expressions are disabled (EXPRESSION_SANITIZER=off), use runLocal`.

**How to fix it**

Rewrite the expression as a single `fn.` call or a plain operation, or run it in the browser with `runLocal: true`. See [Expressions](expressions/) and [Local expressions](expressions/local.html).

---

## Destination is not in REST_ALLOWED_HOSTS

A field that calls a REST API stays empty, and the log shows:

```
Error in expression: Error: [hostfilter] destination <host> (<addresses>) is not in REST_ALLOWED_HOSTS
```

**Why this happens**

[`REST_ALLOWED_HOSTS`](customization/security.html#env_REST_ALLOWED_HOSTS) is set, and the host of the URL is not in it. A host that matches [`REST_DENIED_HOSTS`](customization/security.html#env_REST_DENIED_HOSTS) is refused with `blocked by REST_DENIED_HOSTS entry "<entry>"`, and a host that does not resolve with `cannot resolve <host>`.

**How to fix it**

Add the host name, or a CIDR that covers its addresses, to `REST_ALLOWED_HOSTS`, or remove the entry that blocks it from `REST_DENIED_HOSTS`. See [Restricting REST helper destinations](faq.html#restricting-rest-helper-destinations-allowdeny-lists).

---

## Authentication failed: Invalid credentials

The login page refuses a user name and password with:

```
Authentication failed: Invalid credentials
```

**Why this happens**

The login page gives the same answer for every failure, so that it does not reveal whether a user exists. AnsibleForms tries the local users first and LDAP after: with several directories, a username is looked up in their order under **Access > LDAP**, unless it names a directory (`corp\jane`) or one of its sign-in domains (`jane@corp.example`). The real reason goes to the log. LDAP failures are logged as `Error connecting to ldap: <reason>`, with reasons such as `Wrong binding credentials` or `Unable to verify the certificate`; Active Directory codes are translated to `Wrong password`, `User not found`, `Account disabled`, `Account locked` or `Password expired`.

**How to fix it**

Read the reason in the log. For the full reason of every failed login, set [`LOG_LEVEL`](customization/logging.html#env_LOG_LEVEL) to `debug`, which logs `Ldap authentication failed: <reason>`. If the local admin password is lost, see [Recovering a lost admin password](faq.html#recovering-a-lost-admin-password).

---

## LDAP check failed

Testing an LDAP directory under **Access > LDAP** fails with one of these:

```
LDAP check failed: Error: Wrong binding credentials
LDAP check failed: Error: Bad server or port (connection failed)
LDAP check failed: Error: Unable to verify the certificate
LDAP check failed: Error: Certificate is not valid
```

**Why this happens**

The bind user or its password is wrong, the server or port cannot be reached, or, with TLS, the server's certificate cannot be verified against the CA bundle. Since 7.3.0 these are on the directory's ldap credential, under **Connections > Credentials**. A test user that does not exist still counts as a successful test, because the connection and the bind worked.

**How to fix it**

Open the credential the directory names (the default directory is `main`) under **Connections > Credentials**, and correct the bind DN and its password, the servers and the port (usually 389, or 636 for LDAPS). For TLS problems, paste the CA bundle that signed the LDAP server's certificate; skipping the certificate check is not for production. See [LDAP](authentication/ldap.html).

---

## Azure AD or OIDC authentication failed

A single sign-on login returns to the login page with:

```
Azure AD authentication failed: <reason>
OIDC authentication failed: <reason>
```

**Why this happens**

The identity provider sent the user back, but AnsibleForms could not complete the login. Common reasons are `azuread login is not enabled` or `oidc login is not enabled` (the provider is switched off), and `jwt expired`, because the hand-off from the provider is valid for 5 minutes only. An error during the callback from the provider is shown on the login page as well, and logged.

**How to fix it**

Enable the provider under **Access > SSO**, and register the callback URL in the identity provider exactly as AnsibleForms uses it: `https://<your host>/api/v2/auth/entraid/callback` for Entra ID (from 7.3.0; `azureadoauth2` still works), or `https://<your host>/api/v2/auth/oidc/callback` for OIDC. A callback URL with `/api/v1/`, from before 7 or before 6.1.5, must be updated: the login page then reloads without signing in and without an error. Retry the login after an expired hand-off.

---

## Not authenticated, login is not enabled for this user

A user with a valid password cannot log in, and gets:

```
Not authenticated, login is not enabled for this user.
```

**Why this happens**

One of the user's roles sets the role option `allowLogin` to `false`. The log says `Login is disabled for user '<username>' in the configuration (allowLogin option is set to false), please check your settings`.

**How to fix it**

Remove `allowLogin: false` from the role, or take the user out of that role. See [Roles](repositories/roles.html).

---

## Logged out after a restart or after a day

Every user is sent back to the login page after AnsibleForms restarts, or after a day of use.

**Why this happens**

When [`ACCESS_TOKEN_SECRET`](customization/security.html#env_ACCESS_TOKEN_SECRET) is not set, every start generates a new signing key, and logs `[SECURITY] JWT signing secret was auto-generated. All tokens will be invalidated on restart. Set the ACCESS_TOKEN_SECRET environment variable for persistent token signing.` Tokens from before the restart are then no longer accepted. Independently, a session ends when its refresh token expires (`Refresh token is expired`), after [`ACCESS_TOKEN_REFRESH_EXPIRATION`](customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION), 24 hours by default.

**How to fix it**

Set `ACCESS_TOKEN_SECRET` to a fixed, secret value. Raise `ACCESS_TOKEN_REFRESH_EXPIRATION` if a day is too short. For long-lived API access, use an [API token](profile/api-token.html).

---

## Empty forms and jobs after a single sign-on (HTTP 431)

A user signs in with Entra ID or OIDC without an error, but the forms and jobs pages stay empty. The browser's network tab shows the API calls answered with:

```
431 Request Header Fields Too Large
```

The server log shows nothing for these calls, and the same user may work fine with an LDAP or local account.

**Why this happens**

Before 7.1.0, the sign-in token carried every group of the user, and Entra ID groups were in it twice, by object id and by name. The browser sends that token in the `Authorization` header of every request, so a user in about a hundred groups or more ends up with a header of well over 16 KB. Node.js refuses request headers larger than 16 KB with a 431, before the request reaches AnsibleForms, which is why nothing is logged. A reverse proxy in front may refuse the request even earlier: Nginx allows 8 KB per header field by default (`large_client_header_buffers 4 8k`), and answer 400 instead.

**How to fix it**

Upgrade to 7.1.0 or later: the sign-in token no longer carries the groups, so its size no longer depends on how many groups a user is in, and the interface says so when a request is refused with 431 instead of showing empty pages. Until you can upgrade, either:

* set a **Group Filter** on the provider under **Access > SSO**, a regular expression that keeps only the groups your roles use, see [Entra ID](authentication/entra-id.html) or [OIDC](authentication/oidc.html); the user signs in again to get a smaller token
* or raise the limit of Node.js with the environment variable `NODE_OPTIONS=--max-http-header-size=65536`, and restart AnsibleForms

From 7.1.0, [`MAX_HTTP_HEADER_SIZE`](customization/server.html#env_MAX_HTTP_HEADER_SIZE) sets the same limit, 16384 bytes by default and read at start, for other large headers, such as big cookies set by a single sign-on gateway in front. Raise the header limits of the proxy as well, see [Request header size](production/reverse-proxy.html#request-header-size).

---

## Playbook failed with status

An Ansible job ends as failed, and the last line of its output is:

```
[ERROR]: Playbook failed with status (<code>)
```

**Why this happens**

`ansible-playbook` exited with a non-zero code. The lines above it hold Ansible's own error: the playbook could not be found, a host was unreachable, a task failed, or the inventory is wrong. The playbook is looked up in the repository with **use for playbooks** enabled, or in [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH); the log line `Running from directory: <path>` shows the folder that was used.

**How to fix it**

Read the job output above the last line. When the playbook is not found, check the form's `playbook` against the folder in `Running from directory`. See [Ansible forms](forms/ansible.html).

---

## Playbook was aborted by the main process

An Ansible job ends as failed with:

```
Playbook was aborted by the main process.  Likely some buffer or memory error occured.  Also check the maxBuffer option.
```

**Why this happens**

The `ansible-playbook` process was stopped (`SIGTERM`), and nobody aborted the job: on the [AnsibleForms runner](rte/runner/) its job's container was stopped, a pod evicted or a node drained for example, and on the [Node runner](rte/run.html) its own container was. Since 7.0.0 the size of the output no longer does this: past [`PROCESS_MAX_BUFFER`](customization/server.html#env_PROCESS_MAX_BUFFER) (50 MB per stream by default) the rest of the output is not stored, the job shows `[WARNING]: the stdout of this job passed PROCESS_MAX_BUFFER (<bytes> bytes): the rest is not stored, the playbook goes on`, and the playbook runs to its end. A job's container that ends without the job's end, killed for lack of memory for example, ends its job on the AnsibleForms runner with `[ERROR]: the job's container ended without the job's end (status <code>)` instead.

**How to fix it**

Check what stopped the job's container, or the Node runner's, in the logs of the container engine or the cluster, and check its memory while the playbook runs (`docker stats`, `kubectl top pod`). Lower the playbook's memory use when it is the cause (fewer `forks`, no needless facts gathering). When you only see the `PROCESS_MAX_BUFFER` warning and need the whole output, raise `PROCESS_MAX_BUFFER` in the runner's environment: it is read by the runner, which hands it to each job's container, not by the controller.

---

## Failed to launch awx template

An AWX job ends as failed, with output that starts with:

```
failed to launch awx template <name>
```

**Why this happens**

The next line gives the reason. `Request failed with status code 401` means the token or user name and password on the AWX runner's credential is refused. `could not find job template <name>` means neither a job template nor a workflow job template has that exact name, or the connection's user cannot see it. A certificate error, such as `unable to verify the first certificate`, means the AWX certificate is not trusted.

**How to fix it**

Use **Test connection** on the runner (**Connections > Runners**), which answers `Runner connection is OK` when it works. Since 7.3.0 the token or user and password, the address and the **CA bundle** are on the runner's credential, under **Connections > Credentials**: renew the token or password there, and for certificate errors paste the CA into its **CA bundle**. Check the template's name and permissions. Enter the address without `/api/v2`: AnsibleForms adds [`AWX_API_PREFIX`](customization/features.html#env_AWX_API_PREFIX) itself. See [AWX forms](forms/awx.html).

---

## A job shows the status abandoned

A job that was running is now marked `abandoned`, and the log of a controller node or the worker shows one of:

```
Abandoned <n> jobs this node followed before it restarted
Abandoned <n> jobs this worker followed before it restarted
Abandoned <n> jobs followed by a node that stopped answering
Job <id>: runner '<name>' came back without it: abandoned
Abandoned <n> jobs
```

A runner that restarted while a playbook ran ends its job with `[ERROR]: the runner restarted while the playbook ran` in the job's output. A Node runner in database mode, deprecated, logs its own:

```
Runner: abandoned <n> job(s) left running by a previous start
Runner: stopping with <n> job(s) still running: they end as abandoned
```

**Why this happens**

A job belongs to the runner or the node that runs or follows it: a playbook to its runner, any other job (an AWX job, the steps of a multistep form) to the controller node that started it. When a node restarts, it ends its own unfinished jobs. When it disappears, a replaced pod for example, the worker ends its jobs once it has not answered for two minutes. The [AnsibleForms runner](rte/runner/) runs each job in a container of its own, which goes on without it: restarted, it finds the container and reads on, and only a job whose container is gone ends as abandoned. The [Node runner](rte/run.html) runs its playbooks inside its own container, so they end with it. A runner in a socket mode that comes back without a job it was running, a new container without its spool for example, has that job end as abandoned. A stopping Node runner waits [`RTE_DRAIN_SECONDS`](customization/server.html#env_RTE_DRAIN_SECONDS) for its playbooks first. Each hour, jobs that have been running for more than a day are marked abandoned too.

Since 7.3.0 a job on AWX, AAP or Ascender carries on on its runner: right after a restart abandons it, a node follows it again, when it started within the last 24 hours, and it ends with what really happened there. The log then says `Following <n> abandoned job(s) again on their runner`.

**How to fix it**

Relaunch a playbook job. Restart or upgrade Node runners and controller nodes while no job is running, and give a stopping Node runner enough time (see [When a runner stops or dies](rte/several.html#when-a-runner-stops-or-dies)). Check whether the playbook really finished on the managed hosts before you relaunch, because it may have run partly.

---

## A runner does not connect

**Test connection** on an AnsibleForms runner (**Connections > Runners**) fails with:

```
the runner '<name>' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller
the runner '<name>' (inbound) is not connected: no controller node could dial it at <address>: check its RTE_URL, its token and the network from the controller to the runner
```

**Why this happens**

A runner in a socket mode talks to the controller over one WebSocket: outbound it dials the controller, inbound the controller dials it (see [Modes](rte/modes.html)). The logs of the controller and of the runner say why the socket is not open; the AnsibleForms runner and the Node runner print the same lines unless the table says otherwise:

| Message | Where | What it means |
|---|---|---|
| `Runner: refused a socket without the right token from <address>` | The runner (inbound) | The token of the runner's credential is not the runner's `RTE_TOKEN` |
| `Runner '<name>': cannot reach it at <address>: the runner refused the controller's token (HTTP 401): its RTE_TOKEN is not the token of its runner's credential` | The controller (inbound) | The same, seen from the controller |
| `Refused a runner socket from <address>: the token of runner '<name>' is not the one stored for its runner: check its RTE_TOKEN` | The controller (outbound; `Refused a runner registration` for an inbound runner that registers) | The runner signs in with another token than the one the controller keeps for its runner |
| `Runner '<name>': cannot reach the controller at <address>: the controller refused this runner's token (HTTP 401: <reason>): check RTE_TOKEN against its runner's token, or RTE_JOIN_TOKEN for a first join` | The runner (outbound), followed by `: dialing again in <time>` | The same, seen from the runner |
| `Runner '<name>': waiting for an admin to approve it in Connections > Runners (token <fingerprint>)` | The AnsibleForms runner (outbound) | It asked to join and waits for an approval; the Node runner says `under Connections > Runners (fingerprint <fingerprint>)` |
| `Runner '<name>': asked to join as inbound runner '<name>': the controller dials it once an admin approves it under Connections > Runners (fingerprint <fingerprint>)` | The runner (inbound, with `CONTROLLER_URL`) | The same, for an inbound runner |
| `runner '<name>' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed (and its credential), then restart this runner` | The controller, and the runner that is refused (`409`) | The config seed declares the runner without `rte_mode`, so in database mode, and the seed decides its mode. An inbound runner gets `rte_mode: inbound` and `(and its credential with the address the controller dials, RTE_URL)` |
| `Runner: set RTE_URL, its own address the controller dials ; refusing to start` | The AnsibleForms runner (inbound, with `CONTROLLER_URL`) | An inbound runner that registers itself needs the address the controller dials it on |
| `runner: RTE_MODE=inbound with CONTROLLER_URL registers with the controller, which then dials RTE_URL : set RTE_URL (http://this-host:8000) ; refusing to start` | The Node runner | The same, for the Node runner |
| `Runner '<name>': cannot reach it at <address>: <reason>` | The controller (inbound) | The controller cannot open the socket, for example because the runner's certificate is not the one pinned for its runner; each try shows at `debug` level as `Runner '<name>': dialing <address>: <reason>` |
| `[DEPRECATED] This runner runs in database mode (RTE_MODE is not set): it holds the database's credentials and reads and writes it itself. Set RTE_MODE=outbound (it dials the controller, CONTROLLER_URL) or RTE_MODE=inbound (the controller dials it, RTE_URL), and drop DB_* from its environment. Database mode is removed in 8.0.0.` | The Node runner | It runs in database mode, and does not open a socket at all |

**How to fix it**

* **A token refused** : give the runner the token of its runner's credential (**Connections > Credentials**), or the other way round
* **Waiting for approval** : approve it under **Connections > Runners**, after checking that the fingerprint shown there is the one in its log (see [Approving a runner](runners/list.html#approving-a-runner))
* **Managed by the config seed in database mode** : set `rte_mode` on the runner in the seed, with its credential (for inbound, its address), then restart the runner
* **Inbound without `RTE_URL`** : set `RTE_URL` to the address the controller reaches the runner on, or leave `CONTROLLER_URL` out and declare the runner in the seed or under **Connections > Runners**
* **A certificate that is not the one pinned** : an inbound runner over HTTPS sends its certificate when it registers, and the controller dials it only with that one. After a new certificate, the runner sends it again when it registers; when the credential's CA bundle was set by hand, the controller keeps it and logs `Runner '<name>': its ca_bundle was set by hand: the certificate its runner sent (fingerprint <fingerprint>) is not stored. Empty the ca_bundle to have the runner's certificate pinned again`
* **The [DEPRECATED] warning** : the Node runner runs in database mode; set `RTE_MODE` on it, remove `DB_*` from its environment, and set its runner to that mode (see [Modes](rte/modes.html)), or replace it with the [AnsibleForms runner](rte/runner/)

---

## The form data is not valid

With launch validation on `enforce`, a launch is refused with `422` and:

```
The form data is not valid
```

**Why this happens**

The server checked the field values against the form's rules and found missing or invalid fields; the response lists them under `details`. A launch without `rawFormData` is refused too. A form that cannot be checked yet, such as a wizard, is refused with `Form '<name>' cannot be launched with launch validation 'enforce' yet : <reason>`.

From 7.6.0 the form's message names the fields by their labels, those to fill in and those whose values are still loading: *The form data is not valid. Fill in: Owner. Still loading: Disks.*

**How to fix it**

Correct the fields the details name, or the form's rules if they are too strict. Run under `log` first: it logs `Launch validation would refuse form '<name>' ...` without refusing anything. See [What enforce does](launch-validation/log-and-enforce.html#what-enforce-does) and [Rolling it out](launch-validation/rolling-it-out.html).

---

## A repository clone or pull failed

A repository shows a failed status, and its output holds git's error, or the log shows `Background clone of '<name>' failed: <reason>`.

**Why this happens**

Git could not reach or authenticate to the remote. For SSH URLs (`git@host:path`), the remote must accept the public key of AnsibleForms; for HTTPS, the user name and token must be valid. A pull is also refused when the working tree has changes, with `Repository '<name>' has local changes that block the pull. Use 'Save (repository)' to push them first, or discard them.`

**How to fix it**

For SSH, copy the public key from the **Key** tab of **Connections > SSH** and add it as a deploy key, or to a user with access to the repository. AnsibleForms adds the remote host to the known hosts on a clone; for other hosts, use the **Known hosts** tab of the same page. For HTTPS, renew the token. See [Git Repositories](gui/designer-and-git.html#git-repositories) and [About Repositories](faq.html#about-repositories).

---

## The forms repository is not cloned yet

Saving forms in the designer fails with:

```
The forms repository '<name>' is not cloned yet ; clone it from the repositories settings first
```

**Why this happens**

A repository with **use for forms** enabled has no working tree yet, because the clone has not run or failed.

**How to fix it**

Clone the repository from the repositories settings. If the clone fails, see [A repository clone or pull failed](#a-repository-clone-or-pull-failed).

---

## A backup failed

A backup fails, and nothing is added to the list of backups. The reason is one of:

```
'mariadb-dump' was not found on this system. Install the mysql/mariadb client tools, or set MYSQLDUMP_COMMAND to a command that works here.
The database dump is empty, '<file>' was not written
The command timed out
```

**Why this happens**

The dump command, [`MYSQLDUMP_COMMAND`](customization/retention.html#env_MYSQLDUMP_COMMAND), is not installed, failed to connect, or produced an empty file. A large database can also take longer than [`BACKUP_COMMAND_TIMEOUT_SECONDS`](customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS), one hour by default. A failed backup leaves no folder behind; the log says `Backup failed, removing the incomplete folder '<folder>' : <reason>`.

**How to fix it**

Install the MySQL or MariaDB client tools, or set `MYSQLDUMP_COMMAND` (and `MYSQL_COMMAND` for restores) to a command that works on this host and against your server's version. Raise `BACKUP_COMMAND_TIMEOUT_SECONDS` for a large database. See [Backups](gui/administration.html#backups).
