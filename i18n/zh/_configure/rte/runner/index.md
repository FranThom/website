---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# 用 Go 编写的 RTE Runner
{: .no_toc }

用 Go 编写的 Runner，每个作业在自己的容器中运行
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：RTE Runner 是什么、它与 Node RTE 有何不同，以及在哪里运行它。

| 页面 | 内容 |
|---|---|
| [Docker 和 Podman](docker.html) | 在容器主机上运行它，使用其镜像或静态二进制文件 |
| [Kubernetes](kubernetes.html) | 在集群中运行它，每个作业在自己的 pod 中，以及它所需的 Role |
| [设置](settings.html) | 它读取的每个环境变量及其默认值 |

---

## 它是什么

RTE Runner 是一个独立的产品 [ansibleforms/runner](https://github.com/ansibleforms/runner)：用 Go 移植的 RTE。

它像 RTE 一样加入控制器，并运行控制器交给它的 playbook 和工作流。与 Node RTE 不同，它不在自己的容器中运行任何
playbook：每个作业都在 Docker、Podman 或 Kubernetes 上一个全新的专属容器中运行，作业结束后即被删除。

它只支持套接字模式：`outbound` 和 `inbound`（参见 [模式](../modes.html)）。已弃用的数据库模式在 8.0 之前仍保留在
Node RTE 上。仍处于数据库模式的 RTE 需先迁移到套接字模式，如 [数据库（已弃用）](../modes.html#database-deprecated) 所示。

---

## 它如何工作

控制器把每个作业交给它的某个 Runner，并附上为其密封的 playbook 文件和作业凭据。

1. **作业的容器**：Runner 为作业启动一个 [`RTE_IMAGE`](settings.html) 的容器，并把作业写入其
   stdin：作业的文件、extra vars 和密钥
2. **运行**：在该容器中，Runner 自己的二进制文件用镜像中的 ansible-core 运行 playbook，带上其清单、
   凭据、limit 和 extra vars
3. **输出**：作业的输出、事件和结束状态以编号的行返回，Runner 将其作为容器日志读取，
   屏蔽其中的密钥后发送给控制器
4. **结束**：作业结束后删除容器。中止作业会停止容器

Runner 与它的作业之间不在网络或磁盘上共享任何内容。重启后的 Runner 会找到其作业的容器，从停止处
继续读取，控制器尚未保存的内容会在重新连接后再次发送。

---

## 暂停和恢复

从 Runner 7.10.0 起，playbook 作业可以在 Docker、Podman 和 Kubernetes 上暂停和恢复，与 Node RTE 相同。

暂停会让 playbook 完成正在运行的任务，并在下一个任务之前将其挂起，进程保持存活，直到恢复后继续。
Runner 在重启后保留其暂停状态，容器因重启而丢失的 playbook 会从其第一个未完成的任务处恢复。

暂停并非对每个作业都有效：

- 在 Kubernetes 上，Runner 升级到 7.10.0 之前启动的作业无法暂停
- 无法送达作业的暂停会由 Runner 记录到日志，作业继续运行

---

## 模式和引擎

两项设置决定一个 Runner：它如何与控制器连接，以及由什么运行其作业的容器。

| `RTE_MODE` | 它如何加入 |
|---|---|
| `outbound`（默认） | 它主动连接控制器并保持一个套接字打开：Runner 一侧无需开放端口 |
| `inbound` | 控制器主动连接它：适用于控制器能访问、但反过来不能访问的 Runner |

| `RTE_ENGINE` | Runner 需要什么 |
|---|---|
| `docker` | 挂载 Docker 套接字（位于其他位置时用 `RTE_ENGINE_SOCKET` 或 `DOCKER_HOST`） |
| `podman` | 挂载 Podman 套接字（位于其他位置时用 `RTE_ENGINE_SOCKET` 或 `CONTAINER_HOST`） |
| `kubernetes` | 一个 pod，其服务账号拥有所需的 [Role](kubernetes.html#the-role) |

未设置 `RTE_ENGINE` 时，它在 pod 中运行则选择 `kubernetes`，否则选择 `docker`。

Runner 像 RTE 一样加入：它请求加入并等待管理员批准，或由 [加入令牌](../../runners/registration.html#join-tokens)
立即批准（参见 [注册](../../runners/registration.html)）。

---

## 作业的镜像

作业在 `RTE_IMAGE` 指定的镜像中运行，默认为 `ghcr.io/ansibleforms/ansibleforms-rte-core:7`，除非其表单指定了另一个镜像。

镜像提供 python 和 ansible-core，以及 playbook 使用的集合和库。Runner 本身两者都不带：它只是
一个小巧的二进制文件，没有 Node.js 或 Python。其他 [RTE 镜像](../images.html)，或您自己的带有 python 和
ansible-core 的镜像也可以使用：按 [构建您自己的 RTE](../images.html#build-your-own-rte) 所示构建。

---

## 每个作业一个镜像

从 7.9.0 起，作业可以在另一个镜像中运行，控制器随作业一起发送该镜像，Runner 在启动作业之前拉取它。

所用镜像是其表单用 `executionEnvironment` 指定的镜像，否则是运行器在 [其页面](../../runners/runner-page.html#an-rtes-settings)
上的 **默认镜像**，再否则是 `RTE_IMAGE`。控制器只提供允许的镜像：表单可以指定 `rte-full`、`rte-core`
或设计器中有成功构建的运行时环境（参见 [其运行时环境](../../forms/ansible.html#its-runtime-environment)）。

Runner 的两项设置选择并限制其作业运行所用的镜像：

| 变量 | 作用 |
|---|---|
| `RTE_IMAGE` | 未指定镜像的作业所用的镜像（运行器页面上的 **默认镜像** 优先于它） |
| `RTE_IMAGES_ALLOWED` | 作业可以指定的镜像模式，以逗号分隔，`*` 匹配任意文本（`ghcr.io/myteam/*`）；为空：任意镜像 |

Runner 信任控制器交给它运行的 playbook，因此默认接受控制器发送的任何镜像。`RTE_IMAGES_ALLOWED`
在 Runner 一侧增加一项检查，适用于共享的或较不受信任的控制器：模式匹配整个镜像名称（包括斜杠），
没有任何模式匹配其镜像的作业会被 Runner 拒绝，并给出该镜像的名称。

私有镜像使用其 [镜像仓库](../../registries.html) 的登录信息拉取，该信息随作业密封发送，只用于这一次拉取，
从不交给作业。在 Kubernetes 上，作业的 pod 改为使用 `RTE_IMAGE_PULL_SECRETS` 指定的 secret 拉取镜像。

---

## 与 Node RTE 并列

对控制器而言，两者都是 RTE 类型的运行器，一个控制器可以同时拥有这两种运行器。

| | Node RTE | RTE Runner |
|---|---|---|
| 编写语言 | Node.js，即以 `AF_ROLE=rte` 运行的 AnsibleForms 服务器 | Go，一个静态二进制文件 |
| 模式 | `outbound`、`inbound` 和 `database`（已弃用） | `outbound` 和 `inbound` |
| playbook 在哪里运行 | 在 RTE 自己的容器中，作为子进程 | 每个作业在一个全新的 `RTE_IMAGE` 容器中 |
| 它需要什么 | 在自己的镜像中有 python 和 ansible | Docker 或 Podman 套接字，或 Kubernetes 上的 Role |
| 暂停和恢复 | 是 | 是，从 7.10.0 起，在 Docker、Podman 和 Kubernetes 上 |
| 镜像 | `ansibleforms-rte-base`、`-core` 或 `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## 版本发布

Runner 的版本跟随 AnsibleForms：从 7.8.0 起，应用的每个版本都有一个相同版本号的 Runner。

每个版本都会在 ansibleforms/runner 的 [releases](https://github.com/ansibleforms/runner/releases) 上发布适用于 amd64 和 arm64 的
镜像 `ghcr.io/ansibleforms/ansibleforms-rte-runner`，以及适用于 amd64 和 arm64 的 Linux 静态二进制文件及其 `SHA256SUMS`。
其变更记录在它的 [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md) 中。

Runner 可与任何使用相同套接字约定的控制器配合使用，无论其版本如何。
