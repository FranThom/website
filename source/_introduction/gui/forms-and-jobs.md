---
layout: default
title: Forms and jobs
parent: Interface tour
nav_order: 1
redirect_from:
  - /gui/login.html
  - /gui/the-dashboard.html
  - /gui/a-form.html
  - /gui/form-json-preview.html
  - /gui/running-job.html
  - /gui/job-output.html
  - /gui/job-logs.html
  - /gui/multi-step.html
  - /gui/schedules.html
---

# Forms and jobs
{: .no_toc }

Signing in, the dashboard, filling in a form and following its jobs
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Login

The user authentication page, with support for local, LDAP, Entra ID and OIDC authentication.

![Login](../assets/screenshots/login.jpg)

---

## The Dashboard

The main dashboard displays all available forms organized by category.

![Dashboard](../assets/screenshots/dashboard.jpg)

---

## A Form

An example of a form with external data sources and dynamic fields.

![Form Example](../assets/screenshots/form.jpg)

---

## Form JSON Preview

Preview the JSON payload and extra variables passed to Ansible before you run the job.

![Form JSON Preview](../assets/screenshots/form-json.jpg)

---

## Running Job

Real-time execution of an Ansible playbook with live output.

![Running Job](../assets/screenshots/run.jpg)

---

## Job Output

Complete output from an executed Ansible playbook.

![Job Output](../assets/screenshots/job-output.jpg)

---

## Job Logs

All jobs with their status and times, filtered by status from the left menu.

![Job Logs](../assets/screenshots/job-log.jpg)

---

## Multi Step

A multistep job, with the output of each step under the main job. Multistep forms are deprecated since 7: a [workflow](../workflows/) chains playbooks, templates and approvals instead.

![Multi Step Form](../assets/screenshots/multistep.jpg)

---

## Schedules

Schedule forms to run at specific times or intervals. The [cron examples](../faq.html#which-cron-expressions-can-i-use) list common expressions, and explain which time zone a schedule runs in.

![Schedules](../assets/screenshots/schedules.jpg)
