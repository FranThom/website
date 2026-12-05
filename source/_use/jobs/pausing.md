---
layout: default
title: Pausing jobs
parent: Jobs
nav_order: 3.5
---

# Pausing jobs
{: .no_toc }

Hold a running job between two steps, and let it go on later
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

From 7.10.0 a playbook or workflow job can be paused and resumed, and a playbook survives a restart of its runner.

---

## What a pause does

A pause never stops a job half way: what runs now finishes, and the job holds before its next step.

| Job | Pauses | While it is paused |
|---|---|---|
| A playbook on an AnsibleForms runner | Before its next task | Its process waits, alive, and keeps a slot of its runner |
| A workflow | Once its running nodes ended, before its next node | Nothing runs; any controller node resumes it |

A workflow pauses as a whole: a node that runs a playbook finishes it, and a node is never paused on its own.

Other jobs cannot pause and keep **Abort** only:

* the jobs of AWX, AAP and Ascender, and those of Semaphore, Rundeck and Jenkins;
* a multistep job (deprecated).

The output says `Paused by` and `Resumed by` a user, and the duration leaves out the time the job was paused.

---

## Who may pause a job

Pausing and resuming take the same rights as an abort, without a role option of their own:

| User | May pause and resume |
|---|---|
| The job's owner | Their own jobs |
| Admin (`admin` role), or role option `manageAllJobs` | Every job |

`showAllJobLogs` shows the jobs of other users, but does not let you pause them.

---

## Pause and resume

A job that can pause shows an orange button on its page, between **Running** and **Abort**, and on its form while it runs:

* **Pause after the current task**, for a playbook;
* **Pause after the current step**, for a workflow.

Once asked, the button says **Pause requested** until the job reached its pause. The job then has status `paused`, its time stands still, and its page opens at the end of its output, with **Resume** in orange and its end box named **Pause Time**.

The title line of the job's page has **Pause job** and **Resume job** too. Through the API, they are `POST /api/v2/job/{id}/pause` and `POST /api/v2/job/{id}/resume`; a resume sent before the pause was reached takes it back.

---

## The Paused list

The **Jobs** menu lists them under **Present**, as **Paused** (`/jobs/paused`), its count in orange while any job waits. Ticked jobs are resumed together with **Resume**, or aborted together with **Abort**, which asks first. The row menu (⋮) of a paused job offers **Resume** and **Abort** too, and a click on its row opens its page, where it stopped.

---

## The pause time limit

A job left paused too long is aborted: a paused playbook holds a slot of its runner, its memory and its connections.

| Setting | Default | What it sets |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | The hours a job may stay paused; `0` never aborts one |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | When the check runs |

The [system task](system-tasks.html) **Abort expired paused jobs** checks the paused jobs every 5 minutes and aborts those paused longer than the limit, which their output says. The limit is set under **Settings > System > General**, on the **Jobs** tab.

---

## Resuming after a runner restart

A playbook keeps checkpoints as it runs, so that a restart of its runner does not end it as abandoned. After each task the runner records each host's facts, the results registered, the `set_fact` and `include_vars` values and the first unfinished task, stored encrypted in the database, never shown, and removed when the job ends.

When its runner restarted without it, the playbook is paused instead of abandoned, and its output says where it stopped. **Resume** starts it again at its first unfinished task, with its facts and variables, without its failed hosts.

A playbook resumes well when:

* every task has a `name` without Jinja, used by no other task of the playbook;
* it uses `import_tasks` and `import_role`, no `include_tasks`, `include_role`, `add_host` or `group_by`;
* its tasks are idempotent: the task running when the runner stopped runs again, on every host;
* its plays run with the `linear` strategy, without `serial` or `vars_prompt`.

A resume is refused where nothing can be restored, such as inside a block with `rescue` or `always`, or while a notified handler has not run yet. The job's page then hides **Resume**, its output says why, and only **Abort** is left.

---

## Which runners can pause

Pausing a playbook needs a runner of 7.10.0 or later, and its checkpoints a runner in a socket mode:

| Runner | Pause and resume | Resume after a restart |
|---|---|---|
| [Node runner](../rte/run.html), `outbound` or `inbound` mode | Yes | Yes |
| Node runner, deprecated `database` mode | Yes | No: the job ends as abandoned |
| [Runner](../rte/runner/#pause-and-resume), in Go | Yes, on Docker, Podman and Kubernetes | Yes |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | No | No |

On Kubernetes, a job the Runner started before its upgrade to 7.10.0 cannot be paused: it logs the pause and the job runs on. A playbook started before 7.10.0 kept no checkpoints and cannot resume after a restart.
