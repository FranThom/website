---
layout: default
title: 设置
parent: AnsibleForms 运行器
nav_order: 2
translated_from: 1f71aaef1981510568778c66c9006e574bb6919e
---

# 运行器的设置
{: .no_toc }

Runner 读取的每个环境变量及其默认值
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 控制器

这些设置说明 Runner 如何与控制器连接；只有 `RTE_TOKEN` 始终是必需的。

| 变量 | 它设置什么 |
|---|---|
| `RTE_MODE` | `outbound`（默认）：它主动连接控制器。`inbound`：控制器主动连接它 |
| `CONTROLLER_URL` | 控制器的地址，即用户打开它时使用的地址：它主动连接的地址（出站），或向其注册的地址（入站） |
| `CONTROLLER_TLS_VERIFY` | `1`（默认）检查控制器的证书。`0` 接受自签名证书，仅限在一个受信任的网络中使用 |
| `RTE_TOKEN` | 它自己的令牌，至少 16 个字符：它加入后，控制器会为它保存该令牌 |
| `RTE_JOIN_TOKEN` | 在第一次时立即批准它的 [加入令牌](../../runners/list.html#join-tokens)（`afj_...`）；否则由管理员批准它 |
| `RTE_NAME` | 它在控制器的运行器中的名称（默认 `rte-<hostname>-<port>`） |
| `RTE_URL` | 入站：它自己的地址，即控制器主动连接的地址 |

出站 Runner 需要 `CONTROLLER_URL`。设置了 `CONTROLLER_URL` 的入站 Runner 会请求加入，并且还需要 `RTE_URL`；没有 `CONTROLLER_URL` 时，它等待控制器主动连接它。

---

## 作业

这些设置说明其作业在哪里以及如何运行。

| 变量 | 它设置什么 |
|---|---|
| `RTE_MAX_JOBS` | 它同时运行多少个作业，默认为 `10`（`0` 表示不限制） |
| `RTE_FILES` | `transfer`（默认）：控制器发送每个作业的文件。`local`：这些文件挂载在 Runner 上 |
| `RTE_CACHE_MB` | 作业文件缓存在磁盘上最多占用的空间，单位 MB，默认为 `1024`（`0` 表示不缓存） |
| `RTE_DRAIN_SECONDS` | 默认为 `25`。因运行器页面会设置它而接受，但并不使用：作业的容器在重启期间继续运行 |
| `RTE_IMAGE` | 每个作业的容器运行的镜像，其中包含 python 和 ansible-core（默认 `ghcr.io/ansibleforms/ansibleforms-rte-core:7`） |
| `RTE_ENGINE` | `docker`、`podman` 或 `kubernetes`：由什么运行作业的容器（默认在 pod 中为 `kubernetes`，否则为 `docker`） |
| `RTE_ENGINE_SOCKET` | 引擎的套接字（默认 `DOCKER_HOST` 或 `CONTAINER_HOST`，否则 `/var/run/docker.sock` 或 `/run/podman/podman.sock`） |
| `RTE_IMAGES_ALLOWED` | 作业可以指定的镜像，以逗号分隔的模式，`*` 匹配任意文本（为空：控制器发送的任意镜像；参见 [每个作业的镜像](../job-image.html)） |
| `RTE_JOB_MOUNTS` | 每个作业的容器获得的目录或文件，以逗号分隔的 `source:container[:ro\|rw]`，除非为 `rw` 否则只读。源路径是 Runner 自己的路径：参见 [作业中的主机目录](docker.html#host-folders-in-the-jobs)，在 Kubernetes 上参见 [作业中的 Runner 卷](kubernetes.html#the-runners-volumes-in-the-jobs) |
| `PYTHONPATH` | 在 Runner 上设置后，它也会传给每个作业：用于通过 `RTE_JOB_MOUNTS` 挂载的 python 库 |

`RTE_MAX_JOBS`、`RTE_FILES`、`RTE_CACHE_MB` 和 `RTE_DRAIN_SECONDS` 也可以在运行器页面的设置选项卡上设置，与Node 运行器相同：那里的值优先于变量（参见 [设置选项卡](../../runners/runner-page.html#the-settings-tab)）。

---

## Kubernetes

这些设置仅在 `kubernetes` 引擎上读取。

| 变量 | 它设置什么 |
|---|---|
| `RTE_NAMESPACE` | 作业的 pod 所在的 namespace（默认：Runner 自己的 namespace） |
| `RTE_RUNNER_IMAGE` | Runner 自己的镜像，其二进制文件会复制到每个作业的 pod 中（默认：其版本的镜像） |
| `RTE_IMAGE_PULL_SECRETS` | 作业的 pod 的镜像拉取 secret，以逗号分隔 |
| `POD_NAME` | Runner 自己的 pod，`RTE_JOB_MOUNTS` 读取它的卷，通过 downward API 设置（默认：其主机名） |
| `RTE_JOB_NODE_SELECTOR` | 作业的 pod 的 `nodeSelector`，一个由字符串组成的 JSON 对象（参见 [放置作业的 pod](kubernetes.html#placing-the-jobs-pods)） |
| `RTE_JOB_TOLERATIONS` | 作业的 pod 的 `tolerations`，一个由对象组成的 JSON 数组 |
| `RTE_JOB_AFFINITY` | 作业的 pod 的 `affinity`，一个 JSON 对象；`RTE_JOB_MOUNTS` 的 ReadWriteOnce claim 仍会把它们固定到 Runner 所在的节点 |
| `RTE_JOB_PRIORITY_CLASS_NAME` | 作业的 pod 的优先级类（priority class） |
| `RTE_JOB_RESOURCES` | 作业容器及其 init 容器 `agent` 的 `resources`，一个包含 `requests` 和 `limits` 的 JSON 对象（默认：无，因此由 LimitRange 提供其默认值） |
| `RTE_JOB_ATTACH_RETRY_SECONDS` | 当 API 返回 5xx 时（例如在刚加入的节点上，参见 [刚加入的节点上的作业](kubernetes.html#a-job-on-a-node-just-added)），作业 pod 的 attach 被重试多长时间，以整秒计，从 0 到 3600，0 表示不重试（默认：120） |
| `RTE_JOB_ATTACH_BACKOFF_SECONDS` | 该 attach 两次尝试之间的最长等待时间，以整秒计，从 1 到 60（默认：2） |

---

## Runner 本身

这些设置它的目录、端口和日志。

| 变量 | 它设置什么 |
|---|---|
| `RTE_SPOOL_PATH` | 每个作业的行在控制器保存之前等待的位置（默认 `/app/dist/persistent/rte-spool`） |
| `RTE_CACHE_PATH` | 保存控制器发送的文件的位置（默认 `/app/dist/persistent/rte-files`） |
| `PORT` | 它的 `/live` 和 `/ready`，以及入站模式下控制器的套接字（默认 `8000`） |
| `LOG_LEVEL` | `debug`、`info`、`notice`（默认）、`warning` 或 `error` |

Runner 的 [.env.example](https://github.com/ansibleforms/runner/blob/main/.env.example) 列出了这些设置及示例值。
