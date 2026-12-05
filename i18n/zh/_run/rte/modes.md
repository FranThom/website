---
layout: default
title: 模式
parent: AnsibleForms 运行器
nav_order: 1
translated_from: 12955b73e5cb5b84186bf7e0f8723c44d19fb898
---

# 运行器如何与控制器通信
{: .no_toc }

出站、入站或数据库模式：谁连接谁，以及连接上传递什么
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：从 7.3.0 起，运行器通过一个 WebSocket 与控制器通信，不持有任何数据库凭据。请根据两者之间的网络选择合适的模式：谁可以向谁发起连接，以及连接经过哪些代理和防火墙。

---

## 三种模式

运行器上的 [`RTE_MODE`](../customization/server.html#env_RTE_MODE) 说明它如何访问控制器；它在 **连接 > 运行器** 下的条目具有相同的 **模式**：

| 模式 | 谁打开连接 | 运行器持有什么 | 适用场景 |
|---|---|---|---|
| `outbound` | 运行器在 [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) 主动连接控制器，并保持一个打开的 WebSocket | 它的 `RTE_TOKEN`，没有数据库凭据 | DMZ、NAT，或不允许任何入站连接的区域：外部的任何连接都到达不了运行器 |
| `inbound` | 控制器按其凭据的地址主动连接运行器，并保持一个打开的 WebSocket | 它的 `RTE_TOKEN`，没有数据库凭据 | 由中心一侧发起所有连接的网络、compose 项目、pod |
| `database`（已弃用） | 控制器通过 HTTP 调用运行器的 API，运行器自己读写控制器的数据库 | 数据库凭据（`DB_*`）和 `ENCRYPTION_SECRET` | 7.0 到 7.2 的行为，将在 8.0.0 中移除 |

没有 `RTE_MODE` 的运行器在整个 7.x 中都以数据库模式运行，并在启动时记录一条 `[DEPRECATED] This runner runs in database mode` 警告。7.3.0 之前添加的运行器的模式为 **数据库（已弃用）**；迁移时，请将其设为该运行器实际运行的模式。

---

## 出站

由运行器打开连接，因此它可以在完全不接受入站连接的网络中工作：

* **套接字**：运行器连接加上 `/api/v2/rte/socket` 的 `CONTROLLER_URL`，使用 `wss://`（`http://` 地址则使用 `ws://`），并携带其 `RTE_TOKEN` 及其运行器名称 [`RTE_NAME`](../customization/server.html#env_RTE_NAME)。套接字断开时会重新连接
* **第一次**：它请求加入，其运行器会在 **连接 > 运行器** 下等待管理员批准，此时已连接但不接收作业（参见 [请求加入](../runners/list.html#asking-to-join)）。加入令牌 [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) 可以立即批准它。此后它使用自己的令牌登录
* **网络**：只需从运行器所在区域到控制器的控制器端口的连接，当 `HTTPS_PROXY` 指定时经过代理。控制器前面的反向代理必须允许该路径上的 WebSocket 通过（参见 [运行器 WebSocket](../production/reverse-proxy.html#runner-websockets)）
* **证书**：会校验控制器的证书。用 `NODE_EXTRA_CA_CERTS` 指定私有 CA，或者仅在一个受信任的网络内部，用 [`CONTROLLER_TLS_VERIFY=0`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) 关闭校验
* **运行器**：它不需要地址，因此其 AnsibleForms 凭据只保存令牌
* **就绪**：在与控制器的套接字打开之前，`/ready` 返回 `503`

当负载均衡器之后有多个控制器节点时，由运行器连接到的节点持有其套接字。任何节点都可以启动作业：持有套接字的节点会将作业发给运行器；如果作业是在另一个节点上启动的，会在两秒内发送。

---

## 入站

运行器在其 `PORT` 上监听，控制器按其凭据的地址加上 `/rte/v1/socket` 并携带运行器的令牌来连接它。当有多个控制器节点时，同一时间由一个节点持有每个入站运行器的套接字；该节点停止时，另一个节点会接管并重新连接。控制器在连接运行器之前需要它在 **连接 > 运行器** 下的条目：类型为 AnsibleForms，模式为 **入站**，以及一个包含运行器地址及其 `RTE_TOKEN` 的 AnsibleForms 凭据。有以下两种方式：

| 方式 | 需要设置的内容 |
|---|---|
| 运行器请求加入 | `CONTROLLER_URL` 和 [`RTE_URL`](../customization/server.html#env_RTE_URL)（控制器连接的地址）。运行器发起一次调用 `POST /api/v2/rte/register`，然后等待管理员批准：批准后控制器就会连接它（参见 [请求加入](../runners/list.html#asking-to-join)）。使用 `RTE_JOIN_TOKEN` 时会立即批准。设置了 `CONTROLLER_URL` 但没有 `RTE_URL` 的入站运行器会拒绝启动 |
| 您自己添加运行器 | 不设置 `CONTROLLER_URL`：在 **连接 > 运行器** 下或在 [配置种子](../seed/) 中添加运行器，如 [Node 运行器](run.html#start-it) 所述 |

Docker Compose 项目、Helm chart 和安装程序的控制器都以这种方式运行自己的运行器：入站模式，由种子声明。

**通过 HTTPS。** 当 [`HTTPS=1`](../customization/server.html#env_HTTPS) 时，运行器通过 TLS 提供其套接字，使用 [`HTTPS_KEY`](../customization/server.html#env_HTTPS_KEY) 和 [`HTTPS_CERT`](../customization/server.html#env_HTTPS_CERT) 的密钥和证书（默认为其 `certificates` 文件夹中的 `key.pem` 和 `cert.pem`）。`RTE_URL` 为 `https://` 的运行器在请求加入时会发送该证书，控制器会将其固定：只有当运行器出示同一证书时，控制器才会连接它，因此自签名证书无需 CA 也能使用。运行器在启动时记录证书的指纹（其 DER 字节的 SHA-256 的前 8 个十六进制数字，形如 `abcd-ef12`），批准对话框显示控制器收到的指纹：批准之前请核对两者是否一致。 [安装程序](../installation/installer.html#a-runner) 以这种方式设置其入站运行器，并使用其自身地址的证书。

---

## 数据库（已弃用）

7.0 到 7.2 的运行器：控制器通过 HTTP 调用其 API，运行器在数据库中认领作业、将输出写入数据库，并通过 [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) 保持自己的运行器行为最新。[数据库模式](run.html#database-mode-deprecated) 说明了其步骤有何不同。它在 7.x 中仍然可用，每次启动时都会发出警告，并将在 8.0.0 中移除。要将这样的运行器迁移到套接字模式，请保留它在 **连接 > 运行器** 下的条目和令牌：

1. 对于 [配置种子](../seed/) 中的运行器：先在种子中为它设置 `rte_mode: outbound` 或 `rte_mode: inbound`（入站：在其凭据的 `url` 中填写控制器连接的地址）。运行器无法自行更改由种子管理的条目
2. 在运行器上，设置 `RTE_MODE=outbound` 和 `CONTROLLER_URL`，或设置 `RTE_MODE=inbound`（并设置 `CONTROLLER_URL` 和 `RTE_URL` 以进行那一次注册调用），并将 [`RTE_NAME`](../customization/server.html#env_RTE_NAME) 设为其运行器在 **连接 > 运行器** 下的名称。保留其 `RTE_TOKEN`
3. 从其环境中删除 `DB_*` 和 `ENCRYPTION_SECRET`，以及只有数据库模式才读取的 `RTE_REGISTER`，然后重启它

当升级后的运行器使用其条目的名称和令牌登录时，控制器会立即将该条目迁移到运行器的模式，无需批准，并记录 *Runner '&lt;name&gt;' moved from database mode to outbound: its runner signed in with the runner's own token*。该条目不再是运行器注册的行，因此当旧容器不再应答时，worker 永远不会删除它。仍处于数据库模式的配置种子运行器则会被拒绝，并显示 *runner '&lt;name&gt;' is managed by the config seed in database mode: set rte_mode: outbound for it in the seed ..., then restart this runner*。不要为此使用加入令牌：已经批准的运行器会拒绝加入令牌。没有 `CONTROLLER_URL` 的入站运行器不会发起调用：请改为在 **连接 > 运行器** 下将其 **模式** 设为 **入站**，控制器就会连接它。[安装程序](../installation/installer.html#a-72-runner) 以这种方式升级 7.2 的 Runner。

---

## 套接字上传递什么

在两种套接字模式下，控制器都会把每个作业连同运行器过去从数据库中读取的所有内容发给运行器，并将返回的内容，即输出、事件、作业日志和结束状态，恰好保存一次。控制器还会发送结束通知。 **spool。** 每一批输出、每一批事件、日志、开始和结束都会被编号，并在发送之前写入作业的 spool 文件（[`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)），一直保留到控制器表示已保存为止。重新连接（到同一个控制器节点或另一个节点）后，运行器会重新发送未被确认的内容，控制器会跳过已经保存的内容：不会丢失任何内容，也不会重复保存。请将 spool 放在卷上，这样重启后的运行器仍能发送尚未送达的内容。运行器重启时正在运行的 playbook 无法继续：其作业会作为已放弃作业结束。

**容量。** 运行器最多同时运行 [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) 个 playbook，或其 [运行器页面](../runners/runner-page.html#the-settings-tab) 上设置的值，并每 20 秒告诉控制器正在运行多少个。发给已满运行器的作业会等待，详见 [多个运行器](several.html#several-jobs-on-one-runner)。

**作业的文件。** [`RTE_FILES`](../customization/server.html#env_RTE_FILES)，或其运行器页面上的 **作业文件** 设置，说明运行器从哪里获取 playbook 和清单：

| `RTE_FILES` | 文件的来源 |
|---|---|
| `transfer`（默认） | 控制器随作业发送 playbook 文件夹和清单，每个都打包并以其内容的哈希命名。运行器将它们以打包形式保存在 [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) 下，保留最近使用的，最多 [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB)（默认 1024 MB），并且只请求它没有的哈希：未改变的文件夹永远不会发送两次。运行器不需要共享磁盘，也不需要访问仓库 |
| `local` | 运行器从自己的文件夹运行，与数据库模式的运行器一样：在其上挂载 playbook（[`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)）和仓库（[`REPO_PATH`](../customization/paths.html#env_REPO_PATH)） |

使用 `transfer` 时，每个作业都在自己的私有文件夹中解压文件，作业结束时删除：任何作业都看不到其他作业写入的内容，运行器的磁盘上也不会留下解压后的清单或 extravars 文件。多个运行器可以共用一个 `RTE_CACHE_PATH`；每个运行器都把自己的作业放在自己的文件夹中，已停止的运行器（在作业中途被杀死，或以另一个主机名重新创建）的文件夹会在 10 分钟后被其他运行器删除。大于 [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB)（默认 512，由控制器读取，无需重启即可生效）的文件夹不会被发送：作业会失败，并提示改为在运行器上挂载该文件夹。ssh 文件夹永远不会被发送：运行器在 `/home/node/.ssh` 中保存自己的私钥和 `known_hosts`。

**主机和任务。** 从 7.3.0 起，任何模式的运行器都会在文本输出之外记录 playbook 的结构化事件：每个 play、任务和主机结果，以及汇总，由其 `af_events` 回调插件写入。作业页面在 **主机和任务** 下显示它们（参见 [跟踪作业](../jobs/following.html#hosts-and-tasks)）。

---

## 网络

按模式列出需要在控制器、运行器和受管主机之间开放的连接：

| 模式 | 从 | 到 | 端口 |
|---|---|---|---|
| 出站 | 运行器 | 控制器，位于 `CONTROLLER_URL` | 控制器的端口（大多数代理之后为 `443`） |
| 入站 | 控制器节点 | 运行器，位于其凭据的地址 | 运行器的 `PORT`（`8000`） |
| 数据库（已弃用） | 运行器，以及控制器节点和 worker | 数据库，以及运行器 | `3306`，以及运行器的 `PORT` |
| 所有模式 | 运行器 | 受管主机 | ssh（`22`）、WinRM、它们的 API |

在套接字模式下，运行器从不连接数据库。其 API 只应答套接字和探针：`/live`、`/ready`、`/metrics`。
