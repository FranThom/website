---
layout: default
title: AnsibleForms 运行器
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# AnsibleForms 运行器
{: .no_toc }

AnsibleForms 自带的运行器，用 Go 编写：每个作业在自己的容器中
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：AnsibleForms 自带的运行器是什么、它在哪里运行，以及它可以接触哪些内容。

| 页面 | 内容 |
|---|---|
| [模式](../modes.html) | 出站、入站或数据库模式：谁打开连接、spool、作业的文件 |
| [设置](settings.html) | 它读取的每个环境变量及其默认值 |
| [Docker 和 Podman](docker.html) | 在容器主机上运行它，使用其镜像或静态二进制文件 |
| [Kubernetes](kubernetes.html) | 在集群中运行它，每个作业在自己的 pod 中，以及它所需的 Role |
| [多个运行器](../several.html) | 容量、多个运行器，以及运行器停止或宕机时会发生什么 |
| [另一个数据中心](../another-datacenter.html) | 操作手册：在第二个数据中心添加运行器，从一台裸主机到运行第一个作业 |
| [Node 运行器](../run.html) | 第一个运行器，用 Node.js 编写：已弃用，并将在 8.0 中移除 |

---

## 它是什么

AnsibleForms 不在控制器容器中运行任何 playbook：`ansible` 表单或工作流的作业会交给类型为 AnsibleForms 的 [运行器](../../runners.html)。这个运行器就是 Runner，一个独立的产品 [ansibleforms/runner](https://github.com/ansibleforms/runner)，用 Go 编写。它加入控制器，并运行控制器交给它的 playbook 和工作流，每个作业都在 Docker、Podman 或 Kubernetes 上一个全新的专属容器中运行，作业结束后即被删除。该容器运行某个 [运行时环境](../../runtime-environments.html) 的镜像。

它通过一个 WebSocket 与控制器通信，不持有任何数据库凭据（[`RTE_MODE`](settings.html#the-controller) 为 `outbound` 或 `inbound`，参见 [模式](../modes.html)）。已弃用的数据库模式在 8.0 之前仍保留在 [Node 运行器](../run.html) 上：仍处于数据库模式的运行器需先迁移到套接字模式，如 [数据库（已弃用）](../modes.html#database-deprecated) 所示。

---

## 谁来启动它

运行器是一个长期运行的容器或服务，由您自己运行，可以位于控制器旁边，也可以位于另一个网络中。

| AnsibleForms 的运行方式 | 谁启动运行器 |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | `docker-compose.yml` 中的 `rte` 服务，与 `app` 和 `mysqldb` 并列。其配置种子将它声明为默认运行器 `rte`，入站模式，地址为 `http://rte:8000` |
| [Helm chart](../../installation/kubernetes.html) | Kubernetes，位于控制器的 pod 中（`containers.rte`）。控制器在 `127.0.0.1` 上以入站模式连接它，chart 的种子将它声明为默认运行器（参见 [Kubernetes](kubernetes.html#with-helm)） |
| [安装程序](../../installation/installer.html) | 如上所述的 Docker Compose 或 Helm chart，或服务器上一个独立的运行器，它会请求加入并等待管理员批准 |
| `docker run` 或 `podman run` | 您自己，如 [Docker 和 Podman](docker.html) 所示，在任何能访问控制器或控制器能访问的主机上运行 |

容器引擎由您负责：主机上的 Docker 或 Podman，或您的 Kubernetes 集群，由您安装并保持更新。控制器从不与它通信：只有运行器会通过引擎的套接字或 Kubernetes API 与它通信，以启动其作业的容器。

---

## 它如何工作

控制器把每个作业交给它的某个运行器，并附上为其密封的 playbook 文件和作业凭据。

1. **作业的容器**：运行器为作业启动一个使用作业镜像的容器（参见 [每个作业的镜像](#an-image-per-job)），并把作业写入其 stdin：作业的文件、extra vars 和密钥
2. **运行**：在该容器中，运行器自己的二进制文件用镜像中的 ansible-core 运行 playbook，带上其清单、凭据、limit 和 extra vars
3. **输出**：作业的输出、事件和结束状态以编号的行返回，运行器将其作为容器日志读取，屏蔽其中的密钥后发送给控制器
4. **结束**：作业结束后删除容器。中止作业会停止容器

运行器与它的作业之间不在网络或磁盘上共享任何内容。重启后的运行器会找到其作业的容器，从停止处继续读取，控制器尚未保存的内容会在重新连接后再次发送。

---

## 暂停和恢复

从 Runner 7.10.0 起，playbook 作业可以在 Docker、Podman 和 Kubernetes 上暂停和恢复，与 Node 运行器相同。暂停会让 playbook 完成正在运行的任务，并在下一个任务之前将其挂起，进程保持存活，直到恢复后继续。运行器在重启后保留其暂停状态，容器因重启而丢失的 playbook 会从其第一个未完成的任务处恢复。

暂停并非对每个作业都有效：

- 在 Kubernetes 上，运行器升级到 7.10.0 之前启动的作业无法暂停
- 无法送达作业的暂停会由运行器记录到日志，作业继续运行

谁可以暂停作业，以及暂停对工作流有什么影响，参见 [暂停作业](../../jobs/pausing.html)。

---

## 模式和引擎

两项设置决定一个运行器：它如何与控制器连接，以及由什么运行其作业的容器。

| `RTE_MODE` | 它如何加入 |
|---|---|
| `outbound`（默认） | 它主动连接控制器并保持一个套接字打开：运行器一侧无需开放端口 |
| `inbound` | 控制器主动连接它：适用于控制器能访问、但反过来不能访问的运行器 |

| `RTE_ENGINE` | 运行器需要什么 |
|---|---|
| `docker` | 挂载 Docker 套接字（位于其他位置时用 `RTE_ENGINE_SOCKET` 或 `DOCKER_HOST`） |
| `podman` | 挂载 Podman 套接字（位于其他位置时用 `RTE_ENGINE_SOCKET` 或 `CONTAINER_HOST`） |
| `kubernetes` | 一个 pod，其服务账号拥有所需的 [Role](kubernetes.html#the-role) |

未设置 `RTE_ENGINE` 时，它在 pod 中运行则选择 `kubernetes`，否则选择 `docker`。

运行器请求加入并等待管理员批准，或由 [加入令牌](../../runners/list.html#join-tokens) 立即批准（参见 [请求加入](../../runners/list.html#asking-to-join)）。

---

## 每个作业的镜像

作业在某个运行时环境的镜像中运行，即 `RTE_IMAGE`，除非其表单或运行器页面指定了另一个镜像。镜像提供 python、ansible-core 和集合；运行器本身只是一个小巧的二进制文件，没有 Node.js 或 Python。 [每个作业的镜像](../job-image.html) 介绍如何选择镜像、`RTE_IMAGES_ALLOWED` 如何限制运行器接受的镜像，以及如何拉取私有镜像。

---

## 安全边界

运行器运行的是表单作者编写的代码，因此它被设计为持有尽可能少的东西：

* **只有它的令牌**：运行器不持有数据库凭据，也没有 `ENCRYPTION_SECRET`。除了控制器通过套接字使用其令牌发起的调用外，它不接受任何调用，没有用户、没有登录，也没有网页。通过套接字，它只能运行控制器发给它的作业、报告这些作业并请求它们的文件：它不能创建作业、读取其他作业或分发凭据
* **密封的密钥**：运行器从不读取凭据表或密钥库。它获得的是自己运行的作业的密钥，并且仅为其令牌和该作业 ID 密封，因此发给另一个运行器或另一个作业的数据包无法打开，被改动过一个字节的数据也会被拒绝
* **经过校验的连接**：出站时，运行器校验控制器的证书。通过 HTTPS 入站时，控制器在运行器加入时固定其证书，之后只有在运行器出示该证书时才会连接它（参见 [模式](../modes.html#inbound)）。通过纯 HTTP 的入站运行器应位于私有网络中，例如 Docker Compose 项目的网络
* **不使用来自用户的模板**：{% raw %}包含 `{{`、`{%` 或 `{#` 的表单值会以 unsafe 字符串的形式到达 playbook，{% endraw %} ansible 从不对其进行模板渲染，除非表单设置了 `allowJinjaInExtravars`，并且命令行从不经过 shell 运行
* **不是 root**：运行器及其作业以 uid 1000 运行，因此 playbook 能做的就是该用户在其容器中能做的事，仅此而已

请像对待控制器一样谨慎对待它的容器、它持有的引擎套接字、它的镜像和环境。

---

## 与 Node 运行器并列

对控制器而言，两者都是 AnsibleForms 类型的运行器，一个控制器可以同时拥有这两种运行器。

| | Node 运行器 | Runner |
|---|---|---|
| 编写语言 | Node.js，即以 `AF_ROLE=rte` 运行的 控制器 | Go，一个静态二进制文件 |
| 模式 | `outbound`、`inbound` 和 `database`（已弃用） | `outbound` 和 `inbound` |
| playbook 在哪里运行 | 在运行器自己的容器中，作为子进程 | 每个作业在一个全新的容器中，使用作业的镜像 |
| 它需要什么 | 在自己的镜像中有 python 和 ansible | Docker 或 Podman 套接字，或 Kubernetes 上的 Role |
| 暂停和恢复 | 是 | 是，从 7.10.0 起，在 Docker、Podman 和 Kubernetes 上 |
| 镜像 | `ansibleforms-rte-base`、`-core` 或 `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

Node 运行器已弃用，并将与数据库模式一起在 8.0 中移除：在此之前，[Node 运行器](../run.html) 页面介绍它。

---

## 版本发布

运行器的版本跟随 AnsibleForms：从 7.8.0 起，应用的每个版本都有一个相同版本号的运行器。每个版本都会在 ansibleforms/runner 的 [releases](https://github.com/ansibleforms/runner/releases) 上发布适用于 amd64 和 arm64 的镜像 `ghcr.io/ansibleforms/ansibleforms-rte-runner`，以及适用于 amd64 和 arm64 的 Linux 静态二进制文件及其 `SHA256SUMS`。其变更记录在它的 [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md) 中。

运行器可与任何使用相同套接字约定的控制器配合使用，无论其版本如何。
