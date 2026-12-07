---
layout: default
title: Concepts
nav_order: 4
---

# Concepts
{: .no_toc }

The terms used across this documentation, each linked to its page
{: .fs-6 .fw-300 }

---

## Glossary

The terms used across this documentation:

| Term | Meaning |
|---|---|
| **[Form](forms/)** | A YAML definition that collects input and runs a playbook, a template or a workflow |
| **[Form field](formfields/)** | One input of a form, such as `text`, `enum` or `checkbox`; its value becomes an extravar |
| **[Category](repositories/categories.html)** | A group in the tree of forms shown on the Forms page, kept under `controller_categories:` |
| **[Role](repositories/roles.html)** | A set of users and groups; a form lists the roles that may see and run it, `default` for everyone |
| **[Expression](expressions/)** | JavaScript that computes a field value, in the browser (`runLocal: true`) or on the server |
| **[Extravars](formfields/)** | The variables sent to the playbook or template, built from the field values |
| **[Credential](expressions/credentials.html)** | A stored login, encrypted with `ENCRYPTION_SECRET`: a user and password (and host, port, database), or since 7.3.0 the address and secrets of an LDAP directory, an SSO provider, a runner or a HashiCorp Vault |
| **[Secret store](secret-stores/)** | A connection to HashiCorp Vault or CyberArk that supplies a credential's user and password |
| **[Job](gui/forms-and-jobs.html)** | One run of a form, with its status, extravars and output, kept in the job history |
| **[Runner](runners.html)** | Where a job runs, added under **Connections > Runners**: an AnsibleForms runner (type `rte`) for playbooks, `awx` (AWX, or the flavour `aap` or `ascender`), `semaphore`, `rundeck` or `jenkins` for templates and jobs. A form picks one with `runner:`, or runs on the default runner of its type |
| **[AnsibleForms runner](rte/runner/)** | AnsibleForms' own runner, of type `rte` (**AnsibleForms** in the app): the Runner, a Go program that runs each job in a container or pod of its own |
| **[Node runner](rte/run.html)** | The first AnsibleForms runner, the server started with `AF_ROLE=rte`, which runs every playbook inside its own container; deprecated, removed in 8.0 |
| **[Execution environment](runtime-environments.html)** | EE for short: the image a job runs in, with python, ansible-core and the collections (`ansibleforms-rte-full` or one of your own) |
| **[Approval point](forms/approval.html)** | A pause in a job until a user with an approval role approves or rejects it |
| **[Workflow](workflows/)** | A graph of playbooks, approvals and other workflows linked on success, on failure or always, in AWX's syntax |
| **[Multistep form](forms/multistep.html)** | Deprecated since 7: a form that runs several playbooks or templates in sequence; a workflow replaces it |
| **[Notification channel](notification-channels.html)** | A mail server, a Slack or Teams webhook, a Telegram chat or a webhook that notifications and approval requests go to |
| **[Designer](designer/)** | The browser editor for forms, playbooks, inventories and workflows, which one person uses at a time |
| **[Subform](forms/subform.html)** | A reusable set of fields that describes the rows of a `list` field or the object of a `yaml` field |
| **[Constant](repositories/constants.html)** | A value every form can name in a placeholder, `$(NAME)`, kept under `controller_constants:` |
| **[Config as code](repositories/config-as-code.html)** | The settings, the roles, the categories and the constants kept in a git repository, read and written both ways |
| **[Config seed](seed/)** | A YAML file (`CONFIG_SEED_PATH`) that declares the admin objects, such as runners and credentials |
| **[Persistent folder](customization/paths.html)** | The folder that holds the files AnsibleForms must keep across restarts and upgrades |
