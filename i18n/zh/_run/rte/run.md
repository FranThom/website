---
layout: default
title: Node 运行器
parent: AnsibleForms 运行器
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# Node 运行器
{: .no_toc }

用 Node.js 编写的运行器：已弃用，将随数据库模式在 8.0 中移除
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：Node 运行器在整个 7.x 中都可以运行，但新的运行器应使用用 Go 编写的 [Runner](runner/)，每个作业一个容器。

---

## 它是什么

Node 运行器是以 `AF_ROLE=rte` 启动的 控制器，搭配 python 和 ansible，没有 Web 界面。它是 AnsibleForms 7 的第一个运行器，也是唯一支持已弃用的数据库模式的运行器。它的镜像就是运行时环境本身： [已发布的镜像](images.html) 之一，即 `ansibleforms-rte-base`、`-core` 或 `-full`，或基于它们构建的镜像，每个 playbook 都作为子进程在其容器内运行。它已弃用，并将与数据库模式一起在 8.0 中移除。

---

## 它如何运行作业

Node 运行器是您自己运行的容器，可以位于控制器旁边，也可以位于另一个网络中：AnsibleForms 从不创建它。下面依次介绍它与控制器共享什么，以及从表单启动到 playbook 进程结束的整个过程中，其内部发生了什么：

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Node 运行器如何运行 playbook</title>
<desc id="afr-desc">在由运维人员管理的容器主机或 Kubernetes 集群中，控制器容器与一个或多个 Node 运行器容器之间各保持一个 WebSocket，由控制器（入站）或由运行器（出站）打开。只有控制器与数据库通信。1：浏览器在控制器上启动表单。2：控制器将作业保存到数据库，选择运行器，并为其密封作业的密钥。3：控制器通过套接字发送作业。4：运行器认领作业，并从其缓存或从控制器获取作业的文件。5：运行器以子进程方式启动 ansible-playbook，每个作业一个，最多 RTE_MAX_JOBS 个。6：playbook 访问受管主机。7：运行器将输出、事件和结束状态写入其 spool，并通过套接字发送；控制器将它们保存到数据库并确认收到。8：浏览器通过控制器跟踪作业。只有在 RTE_FILES=local 时，控制器的卷才会挂载到运行器中。</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">容器主机或 Kubernetes 集群</text>
<text class="afr-s" x="181" y="61">由您运行；出站运行器可以位于另一个网络</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">浏览器</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">表单、作业页面</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">控制器</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">Web 应用、API、worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">运行器</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">密封密钥</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">运行器中枢</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">保存后确认</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Node 运行器</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">作业文件</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">按哈希缓存</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">最多 RTE_MAX_JOBS 个</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">保留至确认</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">一个</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">受管主机</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">应用的卷</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbook、清单</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">仅 RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">仅供控制器使用</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

无论哪一方打开连接，图中每个运行器都只有一个套接字：控制器主动连接入站运行器，出站运行器主动连接控制器（参见 [模式](modes.html)）。连接打开后，相同的消息在两个方向上传递，并且只有控制器读写数据库。

**里面有什么。** 一个容器，只包含运行 playbook 所需的内容：

* **服务器**：与控制器相同的 Node.js 服务器，在 `tini` 下以 `AF_ROLE=rte`（在镜像中设置）启动
* **省略的部分**：Web 界面、登录、调度器、worker 以及所有数据库模块，此角色不会加载它们
* **监听的内容**：其 `PORT`（`8000`）：用于探针的 `/live` 和 `/ready`、用于 Prometheus 的 `/metrics`，入站模式下还有控制器连接的套接字 `/rte/v1/socket`。出站运行器不接受来自控制器的连接
* **Python 和 ansible**：由您选择的镜像层提供（参见 [RTE 镜像](images.html#the-rte-images)）
* **用户**：服务器和每个 playbook 都以 `node`（uid 1000）运行，从不以 root 运行

**与控制器共享什么。** 它的令牌；使用 `RTE_FILES=local` 时还有控制器的文件。使用默认的 `RTE_FILES=transfer` 时，playbook 和清单随每个作业一起传送，运行器不需要共享磁盘：

| 与控制器共享 | 运行器用它做什么 |
|---|---|
| `RTE_TOKEN` | 在连接控制器时出示它（出站），或在控制器连接它时检查它（入站）。控制器在运行器的 AnsibleForms 凭据中保存相同的值，作业的密钥也用它密封 |
| 持久化卷 `/app/dist/persistent`，仅在 `RTE_FILES=local` 时 | playbook 文件夹（[`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)），或 worker 克隆到 [`REPO_PATH`](../customization/paths.html#env_REPO_PATH) 下的 playbook 仓库、清单（[`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) 和清单仓库）以及上传文件。运行器会将作业的 extravars 文件写入 playbook 文件夹，因此请以读写方式挂载 |
| ssh 文件夹 `/home/node/.ssh` | playbook 的 ssh 连接所用的私钥和 `known_hosts`：挂载控制器的（在其设置页面上管理），或为运行器提供它自己的 |

运行器不克隆任何内容：仓库通过作业的文件到达它，或位于它与控制器共享的卷上。集合、角色和 `ansible.cfg` 来自镜像，或者来自您挂载到 `/etc/ansible/collections`、`/etc/ansible/roles` 和 `/etc/ansible/ansible.cfg` 的文件夹（Docker Compose 项目就是这样做的），或者来自 playbook 旁边的 `ansible.cfg`。

**作业的生命周期。** 下面的编号与图中的编号对应，适用于从浏览器或 API 启动的 playbook 表单：

1. **启动**：控制器检查表单及其值，构建 extravars，并以状态 `running` 保存作业。带有 [审批](../forms/approval.html) 的表单会在这里停住，直到审批人接受，在此之前不会到达任何运行器
2. **选择运行器**：控制器使用表单以 `runner: <name>` 指定的运行器，否则使用默认的 AnsibleForms 运行器，并将其名称保存在作业上。它从数据库或 [密钥库](../secret-stores/) 解析作业的凭据、ansible 登录信息和vault 密码，并用 AES-256-GCM 以从该运行器令牌和作业 ID 派生的密钥将其密封
3. **交接**：持有该运行器套接字的控制器节点将作业发给它：extravars、表单的选项、密封的密钥以及作业文件的哈希。任何控制器节点都可以启动作业；持有套接字的节点会在两秒内发送。运行器已满或未连接时，作业会等待，最长为 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **认领**：运行器回复 `claimed`；当它已满、正在停止、无法打开密钥，或作业带有与其自身不同的 [协议约定](images.html#the-contract) 时，回复 `refused`。使用 `RTE_FILES=transfer` 时，它按哈希从缓存中获取 playbook 和清单，向控制器请求它没有的哈希，并将它们解压到作业专属的文件夹中
5. **开始**：在 playbook 文件夹（加上表单的 `playbookSubPath`，该路径必须存在）中写入两个文件：包含表单值和凭据的 `extravars_<id>.json`，以及一个包含 ansible 登录信息的隐藏文件。然后它以自己的子进程启动 `ansible-playbook`，不经过 shell，位于独立的进程组中，使用 `-e @` 指向这些文件，每个清单一个 `-i`，并带上表单的 tags、limit、check、diff 和详细级别。vault 密码通过 stdin 传入，从不写入文件或命令行，进程以 `node` 身份在经过过滤的环境中运行（见下文）
6. **运行**：playbook 从运行器的容器连接受管主机，通过 ssh 使用 `/home/node/.ssh` 中的密钥和 `known_hosts`，密码登录时使用 `sshpass`，或者通过其模块调用的 API。需要能访问这些主机的是运行器，而不是控制器
7. **输出与结束**：运行器每半秒或每 64 KB 将 stdout 和 stderr 打包一次，掩码凭据，并为每批编号。它在发送之前会把每一项写入其磁盘上作业的 spool：输出、事件、 `.joblogs/job_log_<id>.log` 中的作业日志（每 2 秒）、开始以及带有最终状态（`success`、`failed` 或 `aborted`）的结束。控制器每一项只保存一次并确认收到，结束状态保存后，运行器会丢弃该 spool。某个流超过 [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) 字节（默认 50 MB）后，它不再发送更多内容，playbook 继续运行。然后控制器发送表单的 [通知](../forms/notifications.html)
8. **跟踪**：浏览器从不与运行器通信：表单页面每 2 秒通过控制器重新读取作业，作业页面则在控制器保存每一项时实时跟踪

**套接字断开。** playbook 继续运行。运行器重新连接（出站），或某个控制器节点再次连接它（入站），并重新发送控制器尚未确认的内容：控制器会跳过已经保存的内容，因此不会丢失任何一行，也不会重复保存。前提是套接字在 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)（默认 60）内恢复：控制器只在套接字打开时写入运行器的心跳，一旦该心跳超过这个时间，worker 就会将该运行器正在运行的作业作为已放弃作业结束，即使其 playbook 仍在运行，而保留了[检查点](../jobs/pausing.html#resuming-after-a-runner-restart)的作业则会被暂停。请将 spool（[`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)）放在卷上，这样重启后的运行器仍能发送它保留的内容。其运行器重启时正在运行的 playbook 无法继续：当运行器回来时没有它，控制器会将其作业作为已放弃作业结束。

**中止。** 中止会设置作业的中止标志，持有该运行器套接字的控制器节点会在两秒内发送 `cancel`。运行器向 playbook 的进程组发送 `SIGTERM`，因此 `ansible-playbook` 及其启动的每个分支进程会一起停止，作业以 `aborted` 结束。早于作业到达的取消请求会保留一分钟，作业随后以中止状态开始。

**清理。** 进程一旦退出，无论结果如何，运行器都会删除两个 extravars 文件（设置了 `keepExtravars` 的表单会保留可见的那个，但从不保留隐藏的那个）、`/tmp` 中的工件文件、作业日志文件以及作业专属的文件文件夹。结束状态只保存一次：第二个写入者（例如控制器让运行器已经结束的作业失败）不会改变任何内容。

**每个作业一个进程，而不是每个作业一个容器。** AWX 和 AAP 会为每个作业从执行环境镜像启动一个新的 pod 或容器。Node 运行器不启动任何东西：它的容器已经在运行，每个作业都是其中的一个子进程。作业启动时无需拉取镜像或调度 pod，AnsibleForms 也不需要您的容器引擎或集群的任何权限。相应地，在同一个 Node 运行器上运行的 playbook 共享其 CPU、内存、`/tmp`、主目录和 python：请为容器分配足够的资源，以运行 `RTE_MAX_JOBS` 个 playbook 及其分支进程。要改变 playbook 可以使用的内容，请修改镜像，而不是作业。

---

## 设置

运行器需要什么取决于它的模式（参见 [模式](modes.html)）。每个运行器都会读取以下变量：

| 变量 | 含义 |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | 从 7.3.0 起：`outbound`（它主动连接控制器）、`inbound`（控制器主动连接它）或 `database`（已弃用，在整个 7.x 中为默认值） |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | 控制器与运行器之间的令牌，至少 16 个字符；没有它，运行器会拒绝启动 |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | 它同时运行多少个 playbook，默认为 `10`（`0` 表示不限制）。发给已满运行器的作业会等待，直到某个 playbook 结束 |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | 停止时，它等待正在运行的 playbook 的时长，默认为 `25`；届时仍在运行的会作为已放弃作业结束 |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | 由控制器节点和 worker 读取，而不是运行器：作业等待已满或正在停止的运行器的时长，默认为 `60` |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)、`PROCESS_MAX_BUFFER` | playbook 文件夹和输出上限：由运行器读取，因此请在其环境中设置 |
| `LISTEN_HOST` | 从 7.3.0 起：其监听器绑定的地址，默认为所有接口；当外部没有任何东西连接它时（出站运行器）设为 `127.0.0.1` |

套接字模式（`outbound` 或 `inbound`）的运行器还会读取以下变量，并且不读取任何 `DB_*` 和 `ENCRYPTION_SECRET`：

| 变量 | 含义 |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | 用户打开控制器时使用的地址，例如 `https://forms.example.com`。出站：它连接的地址。入站：它那一次注册调用的地址 |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1`（默认）：控制器的证书必须有效。`0` 接受任何证书，仅限在一个受信任的网络内部使用 |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | 其运行器的名称，表单用 `runner:` 引用它。未设置时：使用其节点 ID `rte-<hostname>-<port>`，它会随容器变化：在生产环境中请设置它 |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | 可选，仅首次使用：通过 API 生成的加入令牌，可以立即批准其运行器，而无需等待管理员（参见 [加入令牌](../runners/list.html#join-tokens)） |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | 入站，请求加入时：控制器连接的地址，例如 `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer`（默认）：控制器随作业发送 playbook 和清单。`local`：它从自己挂载的文件夹运行 |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | 每个作业的输出、事件和结束状态在控制器保存之前的暂存位置，默认为 `<persistent>/rte-spool`：请放在卷上 |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | 使用 `transfer` 时：保存控制器发来的文件夹的位置，默认为 `<persistent>/rte-files` |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | 使用 `transfer` 时：这些文件夹可以占用的空间，默认为 `1024`；最久未使用的先被清除，`0` 表示不保留 |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | 由控制器读取，而不是运行器：使用 `transfer` 时它发送的最大文件夹，默认为 `512` |

`CONTROLLER_URL` 和 `CONTROLLER_TLS_VERIFY` 是 7.8.0 新增的：更早版本的运行器读取的是 `APP_URL` 和 `APP_TLS_VERIFY`。旧名称自 7.8.0 起已弃用，并将在 8.0 中移除。未设置新名称时，运行器仍会读取旧名称，并在启动时给出警告；两者都设置时，以新名称为准。

对于套接字模式的运行器，`RTE_MAX_JOBS`、`RTE_DRAIN_SECONDS`、`RTE_FILES` 和 `RTE_CACHE_MB` 也可以在其运行器页面的设置选项卡下设置：那里的值优先于变量，变量只用于填充留空的字段（参见 [设置选项卡](../runners/runner-page.html#the-settings-tab)）。超出范围的值会被调整到其上限或下限，运行器会在启动时说明这一点。

数据库模式（已弃用）的运行器则读取数据库设置，并自行注册：

| 变量 | 含义 |
|---|---|
| `DB_HOST`、`DB_PORT`、`DB_USER`、`DB_PASSWORD` | 控制器自己的值：运行器从数据库读取其作业，并将输出写入数据库 |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | 控制器调用运行器的地址，例如 `http://rte:8000`。运行器以其主机名（`rte`）命名，因此表单可以使用 `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | 在 7.3.0 中随数据库模式一起弃用：套接字模式的运行器改用加入令牌加入。`1`（默认）：运行器在启动时将自己添加到 **连接 > 运行器** 下，第一个会成为默认运行器。`0`：请自己在那里添加，或在 [配置种子](../seed/) 中添加 |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | 控制器自己的值，仅在自行注册时需要（运行器的令牌以加密形式保存）；使用 `RTE_REGISTER=0` 时不要设置 |

在数据库模式下，没有 `RTE_URL` 时，运行器会以名称 `rte-<hostname>-<port>` 注册其 IP 地址和端口，它们会在容器重新创建时改变：在生产环境中请设置 `RTE_URL`。对于它自行注册的运行器，worker 会在其最后一次心跳 10 分钟后将其删除。

---

## 启动

运行器运行 playbook，因此它需要 ssh 文件夹（包含 playbook 所用的私钥和 `known_hosts`），以及一个持久化文件夹，用于存放其 spool 和控制器发来的文件。选择模式：

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">出站</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">入站</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">数据库（已弃用）</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

在任何能访问控制器的主机上启动运行器，使用它自己的令牌及它在列表中的名称：

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

它会连接控制器并请求加入：**连接 > 运行器** 会显示运行器 `rte-dmz` 正在等待批准，其日志会显示其令牌的指纹。核对审核界面中显示的是同一个指纹，然后 **批准** 它（参见 [批准运行器](../runners/list.html#approving-a-runner)）：从此它开始接收作业，并使用自己的 `RTE_TOKEN` 登录。如需无人值守启动，请添加 `-e RTE_JOIN_TOKEN=<a join token, afj_...>`，它会立即批准该运行器。不需要有任何东西访问这台主机：不要发布任何端口。其 `PORT` 上只有用于探针的 `/live`、`/ready` 和 `/metrics` 在监听。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

在控制器能访问到的地方启动运行器。这个运行器运行在控制器旁边，并从其文件夹运行 playbook（`RTE_FILES=local`）：

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

然后为控制器提供其运行器：在 [配置种子](../seed/) 中添加一个 AnsibleForms 凭据，以及一个使用该凭据登录的入站运行器：

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

也可以手动添加这两项：在 **连接 > 凭据** 下添加类型为 AnsibleForms 的凭据，在 **连接 > 运行器** 下添加类型为 AnsibleForms、模式为 **入站** 并使用该凭据的运行器。如果想让运行器自己请求加入，请使用 `CONTROLLER_URL` 和 `RTE_URL` 启动它，并在 **连接 > 运行器** 下批准它（参见 [入站](modes.html#inbound)）。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

自 7.3.0 起已弃用，并将在 8.0.0 中移除。运行器从自己的磁盘运行 playbook，因此还要在其上挂载控制器的持久化卷（playbook、仓库、上传文件）和 ssh 文件夹。一个 Docker 示例，控制器在同一网络中可通过 `ansibleforms` 访问：

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

请让入站运行器远离公共网络：任何持有令牌的调用方都能得到其套接字的应答。`docker stop` 在杀死容器之前只等待 10 秒，因此请为运行器设置更长的停止超时（`--stop-timeout`，或 compose 中的 `stop_grace_period`），或者降低 `RTE_DRAIN_SECONDS`。Kubernetes 默认等待 30 秒。

[安装程序](../installation/installer.html) 可以在单独的服务器上设置运行器：使用 Docker 或 Podman 的 [Runner](runner/)，或 [不使用容器](../installation/native.html) 的 Node 运行器，并打印用于批准它的指纹。要手动在另一个数据中心设置运行器，请按照 [另一个数据中心](another-datacenter.html) 操作。

---

## 数据库模式（已弃用）

7.0 到 7.2 的 Node 运行器（没有 `RTE_MODE`）在整个 7.x 中都可以运行，并将在 8.0.0 中移除。它与上述步骤有四点不同：

* **它持有数据库**：其 `DB_*` 设置，以及在自行注册时的 `ENCRYPTION_SECRET` （[`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER)）
* **交接是一次 HTTP 调用**：控制器携带令牌和密封的密钥调用 `POST <address>/rte/v1/jobs`，运行器通过在数据库中把自己的名称写到作业上来认领该作业（第 3 和第 4 步）
* **它自己写入输出**：分批写入数据库，没有 spool（第 7 步）。中止通过作业的中止标志到达它，它每 2 秒读取一次该标志，另外还有 `/cancel` 调用
* **它从控制器的卷读取文件**：它需要与控制器相同的磁盘，与 `RTE_FILES=local` 相同

其页面上没有任何 [设置选项卡](../runners/runner-page.html#the-settings-tab) 的字段：它读取自己的变量。要将其迁移到套接字模式，参见 [模式](modes.html#database-deprecated)。
