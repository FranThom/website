---
layout: default
title: Pulling changes
parent: Git repositories
nav_order: 3
---

# Pulling changes
{: .no_toc }

Scheduled, manual and API pulls, and local changes
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pulling changes

A repository is pulled on its schedule, at start, from the page, or through the API; there is no webhook endpoint. From 7.9.0 a repository turned off is pulled by none of them (see [Turning a repository off](adding.html#turning-a-repository-off)).

| Trigger | How |
|---|---|
| Schedule | **Enable scheduled pull** and a **Pull schedule**, for example `0 * * * *` for every hour |
| Start | **Pull on app start** clones the repository, or pulls it when it is already cloned |
| Settings page | **Pull** in the row menu, or **Pull all** above the list (beside it, from 7.7.0, **Push all** pushes every repository with changes not pushed yet) |
| Designer | **Load (repository)**, the Reload button of the Forms, Categories and Constants, which pulls the forms repositories and reloads the designer; taking the designer lock pulls every forms repository first too |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` or `showConnectionsSettings`) or `POST /api/v2/forms-repos/pull/<name>` (see below) |

### Pull from a pipeline or a webhook

AnsibleForms has no dedicated webhook receiver, but a CI job or a git server webhook can call the pull endpoint.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Create the token as described in [API tokens](../profile/api-token.html), for a user whose role has `showSettings` or `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` needs `showDesigner` and `allowFormDesign` instead, with the designer switched on ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` returns the `head`, `status` and `output`, so a pipeline can check which commit the instance runs after a pull.

### Local changes

A pull never overwrites work that is not pushed yet, so a scheduled pull checks the working tree before it runs.

A scheduled pull is skipped while the working tree has uncommitted changes or unpushed commits, and while a designer holds the designer lock. A manual pull of a working tree with conflicting changes fails with:

```
Repository '<name>' has local changes that block the pull. Use 'Save (repository)' to push them first, or discard them.
```

Push the changes, or discard them with **Reset** in the row menu, which deletes the working tree and clones it again.
