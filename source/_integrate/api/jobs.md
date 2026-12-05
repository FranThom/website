---
layout: default
title: Jobs
parent: REST API
nav_order: 2
---

# Jobs
{: .no_toc }

Launch a form, follow the job, abort, relaunch or approve it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A job is one run of a form. Launch it with the form's name and values, then follow it by its ID.

---

## Launch a form

Send the form name and its values to `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

The request takes these properties:

| Property | Meaning |
|---|---|
| `formName` | The name of the form to launch. Required. |
| `extravars` | The extra variables for the job. `payload` is accepted as another name for it. |
| `rawFormData` | The values of the form's fields, as the browser holds them. [Launch validation](../launch-validation/) checks these, and builds the extravars from them. |
| `credentials` | Credentials to pass to the job, by name. |
| `files` | The uploads of the form's file fields (see [File uploads](../launch-validation/file-uploads.html)). |

The response holds the new job's ID:

```json
{ "id": 42 }
```

To run the job in verbose mode, add `"__verbose__": true` to the extravars. It needs the `allowVerboseMode` role option, or the launch answers `403`.

---

## Upload a file

A form with a file field needs the file uploaded first. Send it as the multipart part `file` to `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

The answer describes the stored upload:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Pass it unchanged in the launch's `files`, under the name of the file field: `"files": { "firmware": { ... } }`. The server checks it against its own disk (see [File uploads](../launch-validation/file-uploads.html)).

---

## Follow the job

Read the job by its ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

The job holds its `status`, its `extravars` (also as `payload`, the same object), its `subjobs` and its `output`. The output is HTML with the colors of the job page; add `?text=true` for plain text, which suits a script or a log:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

Its `status` is `running` while it runs, `approve` while it waits for an approval, and `paused` while it is [paused](#pause-and-resume).

A job ends with one of these:

| Status | Meaning |
|---|---|
| `success` | The job finished without errors |
| `failed` | The job failed |
| `warning` | A multistep job finished, but a step that has `continue` set failed on the way |
| `aborted` | The job was aborted |
| `rejected` | The approval was refused, so what waited for it did not run |
| `abandoned` | The process that followed the job stopped (a restart, a container replaced) and the job was given up |

A job running on a runner when it was abandoned may still end with its real outcome, if that runner finishes it after all.

From 7.10.0 the job also holds its pause, which the job page reads:

| Field | Meaning |
|---|---|
| `pause_requested` | `1` while a pause is asked and not reached yet, else `0` |
| `paused_by` | The user who asked the pause, until the job resumes |
| `paused_at` | When the job reached its pause, `null` once it resumed |
| `paused_seconds` | The seconds of its earlier pauses, which its duration leaves out |
| `ran_before_pause` | The seconds it ran up to its pause, `null` while `paused_at` is |
| `resume_refused` | Only on a `paused` job: why it cannot go on (only an abort is left), or `null` when it can |

A record of the job list holds `paused_at`, `paused_seconds` and `ran_before_pause` too.

---

## Find jobs

`GET /api/v2/job` lists the newest jobs first, as `{ "count": ..., "records": [ ... ] }`. These query parameters narrow it:

| Parameter | Meaning |
|---|---|
| `records` | How many jobs, at most. The default is [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (1000), and 5000 the most unless `JOBS_LIST_SIZE` is higher. |
| `user`, `user_type` | Only the jobs of this user. `user_type` is `local` when left out (`ldap`, `azuread`, `oidc` for the others). |
| `runner` | Only the jobs that ran on this runner |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

A user sees their own jobs and the jobs that wait for an approval one of their roles may give. An admin, or a role with the `showAllJobLogs` or `manageAllJobs` option, sees every job. A record holds the job's summary (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); read the job itself for its extravars and output.

`GET /api/v2/job/approvals` answers with a number: how many jobs wait for an approval the user may give.

---

## More about a job

These endpoints read more of one job:

| Call | What it returns |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | The field values the job was launched with, as the form held them. The same permissions as a relaunch apply: your own job (or every job for an admin or a role with `manageAllJobs`), a form that allows relaunch, and the `allowJobRelaunch` role option. |
| `GET /api/v2/job/{id}/events` | A playbook job's structured events (from 7.3.0, for a playbook on an AnsibleForms runner of 7.3.0 or later): each play, task, host result and the recap, with their `order`, `type`, `play`, `task`, `host`, `duration` and `time` |
| `GET /api/v2/job/{id}/events/{order}` | One of those events with its whole `result`, as the **Task result** dialog shows it; `400` when `order` is not a whole number, `404` when the job has no such event |
| `GET /api/v2/job/{id}/node/{nodeId}` | One node of a workflow job: `{ "node", "job", "extravars", "artifacts" }`, where `job` is the ID of the node's own job, or `null` when the node did not run. |
| `GET /api/v2/job/{id}/relaunch-options` | From 7.7.0, what a relaunch can be besides the full one: `{ "failedHosts", "fromFailedNode" }` (see below); `403` for a user who may not relaunch the job |

---

## Other actions

These endpoints act on an existing job:

| Call | Action |
|---|---|
| `POST /api/v2/job/{id}/abort` | Abort a running or paused job |
| `POST /api/v2/job/{id}/pause` | Pause a running playbook or workflow job after its current step (see [Pause and resume](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Resume a paused job, or take back a pause not reached yet |
| `POST /api/v2/job/{id}/relaunch` | Relaunch a job, as it ran or with changes (see [Relaunching](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Approve a job that waits for approval; your own job answers `403`, unless its approval sets `allowSelf: true` or you are an admin |
| `POST /api/v2/job/{id}/reject` | Reject a job that waits for approval |
| `GET /api/v2/job/{id}/download` | Download the job's output |
| `DELETE /api/v2/job/{id}` | Delete a job |

Abort, approve, reject and delete answer with a message, and a relaunch also with the ID of the new job:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Add `?verbose=true` to a relaunch to run the new job in verbose mode, with the `allowVerboseMode` role option. A job that is in the wrong state for the action, for example an abort of a job that already ended, answers `409`.

### Relaunch part of a job

From 7.7.0 the body of a relaunch can ask for part of the job only, with one of two flags, never both:

| Body | The new job |
|---|---|
| `{ "failedHostsOnly": true }` | Runs on the hosts the job failed on only, as **On failed hosts** does (see [Relaunch on the failed hosts](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Relaunches a failed workflow job from its failed node (see [Relaunch from the failed node](../workflows/running.html#relaunch-from-the-failed-node)) |

Either flag goes with or without `values`. A re-run on the failed hosts also answers with the hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

A job without failed hosts to re-run, or one that cannot be relaunched from its failed node, answers `400` with the reason. Both flags together answer `400` too.

To know beforehand which flag a job accepts, `GET /api/v2/job/{id}/relaunch-options` answers as the job page reads it:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` is `null` when the job offers no re-run on its failed hosts, also when it failed on every host, and `fromFailedNode` is `true` for a failed workflow job that can run again from its failed node. `GET /api/v2/job/{id}` holds the same answer as `relaunchOptions` for a job that has ended, `null` for a user who may not relaunch it.

### Pause and resume

From 7.10.0 two calls without a body hold a job between two steps and let it go on (see [Pausing jobs](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

A pause answers once it is asked: the job finishes its task (a playbook) or its running nodes (a workflow), then its `status` reads `paused`. A resume sent before then takes the pause back, and its answer says so with `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Both take the same rights as an abort: the job's owner, an admin, or a role with `manageAllJobs`, not `showAllJobLogs` alone.

They refuse with these answers:

| Answer | When |
|---|---|
| `403` | The job is another user's, and you are no admin and have no `manageAllJobs` |
| `404` | No job has this ID |
| `409` on a pause | The job cannot pause, is not running, or a pause or an abort is asked already |
| `409` on a resume | The job is not paused, or cannot go on: the message says why, and only an abort is left |

Only a playbook on an AnsibleForms runner and a workflow job of its own can pause. A job of AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins, a multistep and a workflow nested in another answer `409`: abort them instead.
