---
layout: default
title: 多个运行器
parent: AnsibleForms 运行器
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# 多个运行器
{: .no_toc }

一个运行器运行多少个作业、更多运行器，以及运行器停止或宕机时
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 一个运行器上的多个作业

一个运行器最多可以并行运行 [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) 个 playbook，默认为10 个（`0` 表示不限制）。发给已满运行器的作业不会被认领。在套接字模式下，只要运行器最近一次健康报告显示没有空闲槽位，控制器就不会发送作业；已满或正在停止的运行器会以繁忙为由回复 `refused`；在数据库模式下，运行器回复 `503`。无论哪种情况，控制器都会在输出中写入一次 `Waiting for a free slot on runner <name>`，并每 10 秒重新提供一次作业，最长持续 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)（默认 60）。之后作业会失败，并显示 *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*。在等待期间被中止的作业会以 `aborted` 结束，永远不会到达运行器。

---

## 多个运行器

控制器不会自行在运行器之间分配作业：每个作业都发往一个运行器，即表单指定的运行器或默认运行器。更多的运行器容器有两种用处：

* **作为独立的运行器**：每个运行器都有自己的 `RTE_NAME` 和它在 **连接 > 运行器** 下的独立条目：它请求加入并由管理员批准，或者出示加入令牌（参见 [请求加入](../runners/list.html#asking-to-join)）。表单用 `runner: <name>` 选择其中一个，例如带有 VMware 集合的运行器，或位于另一个网络区域的运行器；其他表单在默认运行器上运行
* **作为同一地址后的副本**（仅限数据库模式）：多个具有相同 `RTE_URL` 和相同 `RTE_TOKEN` 的运行器容器，例如 Kubernetes Service 后面的 pod，共用一个运行器，由该地址在它们之间分配调用。已满的副本回复 `503`，下一次尝试可能会落到另一个副本上。控制器通过数据库跟踪作业，因此由哪个副本应答其状态调用都无关紧要

在套接字模式下（参见 [模式](modes.html)），**连接 > 运行器** 下的一个条目持有到一个运行器的一个套接字：第二个使用相同 `RTE_NAME` 登录的运行器会从第一个运行器那里接管该套接字。请为每个运行器指定独立的名称，并让表单用 `runner:` 在它们之间选择。

数据库模式的每个运行器每 10 秒在数据库中写入一次心跳，自行注册的运行器每 30 秒检查一次其运行器行。对于套接字模式的运行器，持有其套接字的控制器节点会在套接字打开期间每 20 秒为其写入一次心跳。 **状态** 页面列出每个运行器及其版本。对于数据库模式的运行器自行注册的条目，一旦该运行器有 10 分钟没有写入心跳，worker 就会将其删除；当默认运行器是这样一个条目且其运行器已停止时，下一个执行检查的运行器会成为默认运行器。来自配置种子的运行器、手动添加的运行器或通过套接字加入的运行器永远不会以这种方式被删除。

---

## 运行器停止或宕机时

**运行器停止时。** 收到 `SIGTERM`（`docker stop`、滚动更新、缩容）时，运行器停止接收作业：`/ready` 返回 `503`，新作业会以繁忙为由被拒绝（数据库模式下为 `503`），因此控制器会等待，或者在数据库模式下由该地址将其发往另一个副本。正在运行的 playbook 有 [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS)（默认 25）的时间来完成，然后运行器退出。 **运行器宕机时。** 被杀死的 Node 运行器（内存不足、节点丢失、停止超时到期）会带走其 playbook：不会有任何机制将它们移到另一个运行器，也不会重新运行它们。它们的作业会以 `abandoned` 结束：由运行器自己结束，或由控制器在运行器以相同 ID 回来时结束（重启后的容器会保留该 ID，即 `rte-<hostname>-<port>`），或由 worker 在运行器的心跳已过去一定时间后结束：数据库模式下为两分钟，套接字模式下为 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)（默认 60）。保留了[检查点](../jobs/pausing.html#resuming-after-a-runner-restart)的 playbook 则会被暂停。重新启动之前，请先在受管主机上检查该 playbook 做了什么。

用 Go 编写的 [Runner](runner/) 在各自的容器中运行作业，这些容器没有它也会继续运行：重启后，它会找到它们，并从中断的地方继续读取。被杀死的作业容器同样会以 `abandoned` 结束其作业。

**运行器停机期间。** 在套接字模式下，发给它的新作业会等待其套接字，最长为 `RTE_QUEUE_MINUTES` 再加一分钟，然后失败并显示 *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*。在数据库模式下，除非另一个副本在其地址上应答，否则它会立即失败，并显示 *the runner at ... is unreachable*。
