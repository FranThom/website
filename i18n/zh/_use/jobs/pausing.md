---
layout: default
title: 暂停作业
parent: 作业
nav_order: 3.5
translated_from: f1b19f0af666a9d41469e7b55f74a2df8e9451ca
---

# 暂停作业
{: .no_toc }

在两个步骤之间暂停正在运行的作业，稍后再让它继续
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

从 7.10.0 起，Playbook 作业和工作流作业可以暂停和恢复，Playbook 还能在其运行器重启后继续。

---

## 暂停的作用

暂停从不在中途停止作业：正在运行的部分会完成，作业在下一步之前等待。

| 作业 | 暂停的时机 | 暂停期间 |
|---|---|---|
| AnsibleForms 运行器上的 Playbook | 在下一个任务之前 | 其进程保持存活并等待，继续占用运行器的一个名额 |
| 工作流 | 正在运行的节点结束后、下一个节点之前 | 不运行任何内容；任何控制器节点都可以恢复它 |

工作流整体暂停：运行 Playbook 的节点会把它运行完，节点从不单独暂停。

其他作业无法暂停，只提供**中止**：

* AWX、AAP 和 Ascender 的作业，以及 Semaphore、Rundeck 和 Jenkins 的作业；
* multistep 作业（已弃用）。

输出会以 `Paused by` 和 `Resumed by` 注明用户，作业的时长不计入暂停的时间。

---

## 谁可以暂停作业

暂停和恢复需要与中止相同的权限，没有专门的角色选项：

| 用户 | 可以暂停和恢复 |
|---|---|
| 作业的所有者 | 自己的作业 |
| 管理员（ `admin` 角色），或 `manageAllJobs` 角色选项 | 所有作业 |

`showAllJobLogs` 可以查看其他用户的作业，但不能暂停它们。

---

## 暂停和恢复

可以暂停的作业会在其页面的**运行中**和**中止**之间，以及运行中的表单上，显示一个橙色按钮：

* Playbook 为**在当前任务后暂停**；
* 工作流为**在当前步骤后暂停**。

请求后，按钮会显示**已请求暂停**，直到作业到达暂停点。随后作业的状态变为 `paused` ，时间停止，其页面在输出末尾打开，
**恢复**显示为橙色，结束框名为**暂停时间**。

作业页面的标题行也提供**暂停作业**和**恢复作业**。通过 API 则是
`POST /api/v2/job/{id}/pause` 和 `POST /api/v2/job/{id}/resume` ；在到达暂停点之前发送的恢复会撤回该暂停。

---

## 已暂停列表

**作业**菜单在**现在**下以**已暂停**（ `/jobs/paused` ）列出已暂停的作业，只要有作业在等待，数量就显示为橙色。

勾选的作业可以用**恢复**一起恢复，或用**中止**在确认后一起中止。已暂停作业的行菜单（⋮）也提供**恢复**和**中止**，
点击其行会打开其页面，停在它暂停的位置。

---

## 暂停时间上限

暂停过久的作业会被中止：暂停中的 Playbook 会继续占用运行器的名额、内存和连接。

| 设置 | 默认值 | 设置内容 |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | 作业可保持暂停的小时数； `0` 表示从不中止 |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | 检查的运行时间 |

[系统任务](system-tasks.html)**中止过期的暂停作业**每 5 分钟检查一次已暂停的作业，中止超过上限的作业，并在其输出中说明。
上限在**设置 > 系统 > 常规**的**作业**选项卡中设置。

---

## 运行器重启后的恢复

Playbook 在运行时会保存检查点，因此运行器重启不会让它以已放弃结束。

每个任务之后，运行器会记录每台主机的 facts、已注册的结果、 `set_fact` 和 `include_vars` 的值，以及第一个未完成的任务。
它们加密保存在数据库中，从不显示，并在作业结束时删除。

当运行器重启后不再持有该 Playbook 时，作业会被暂停而不是放弃，其输出会说明它停在哪里。
**恢复**会从第一个未完成的任务重新运行 Playbook，恢复其 facts 和变量，并排除失败的主机。

满足以下条件时，Playbook 可以顺利恢复：

* 每个任务都有不含 Jinja 的 `name` ，且与 Playbook 中其他任务不重复；
* 使用 `import_tasks` 和 `import_role` ，不使用 `include_tasks` 、 `include_role` 、 `add_host` 或 `group_by` ；
* 任务是幂等的：运行器停止时正在运行的任务会在每台主机上再次运行；
* 其 play 使用 `linear` 策略运行，没有 `serial` 或 `vars_prompt` 。

在无法恢复任何内容的位置，例如在带有 `rescue` 或 `always` 的块中，或在已通知的处理程序尚未运行时，恢复会被拒绝。
此时页面会隐藏**恢复**，输出说明原因，只剩下**中止**。

---

## 哪些运行器可以暂停

暂停 Playbook 需要 7.10.0 或更高版本的运行器，其检查点则需要处于套接字模式的运行器：

| 运行器 | 暂停和恢复 | 重启后恢复 |
|---|---|---|
| Node RTE， `outbound` 或 `inbound` 模式 | 是 | 是 |
| Node RTE，已弃用的 `database` 模式 | 是 | 否：作业以已放弃结束 |
| [Go 版 RTE Runner](../rte/runner/#pause-and-resume) | 是，在 Docker、Podman 和 Kubernetes 上 | 是 |
| AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins | 否 | 否 |

在 Kubernetes 上，Go Runner 在升级到 7.10.0 之前启动的作业无法暂停：Runner 会在日志中记录该暂停，作业继续运行。
7.10.0 之前启动的 Playbook 没有检查点，重启后无法恢复。
