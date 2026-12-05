---
layout: default
title: 工作原理
nav_order: 2
translated_from: afe682d33f3cbbc1748917c8a035793e1b6e74fe
---

# 工作原理
{: .no_toc }

安装由哪些部分组成、启动时发生了什么，以及数据保存在哪里
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 架构

控制器是一个 Node.js 服务器，提供 Web 应用和 REST API，后端为 MySQL 数据库。它从 YAML 文件读取表单，自身不运行任何东西：它把每个作业交给一个 [运行器](runners.html)。playbook 会交给一个 [AnsibleForms 运行器](rte/runner/)，它为每个作业在各自的容器中，从某个[运行时环境](runtime-environments.html)的镜像运行 `ansible-playbook`；模板或作业则交给 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins：

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms 架构</title>
<desc id="afd-desc">浏览器和可选的 MCP 客户端与控制器通信。控制器把数据存储在 MySQL 和持久化文件夹中，并连接数据源、密钥库、git 仓库、登录提供方、通知通道、syslog 服务器以及可选的模型提供方。它把每个作业交给一个运行器：playbook 交给一个或多个 AnsibleForms 运行器之一，每个运行器各通过一条 WebSocket 连接，运行器在每个作业一个的容器中运行 ansible-playbook 并把输出发回，容器来自某个运行时环境的镜像；模板或作业则交给 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins。</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">浏览器</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">表单、设计器、作业、聊天</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP 客户端</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">可选</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">控制器</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web 应用和 REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">表单引擎、表达式</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">工作流、调度</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP 服务器（可选）</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">数据源</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">数据库、REST API、文件</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">密钥库</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git 仓库</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">表单、playbook、配置</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">登录提供方</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">通知通道</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">邮件、Slack、Teams、webhook</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog 服务器</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">日志、审计记录</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">模型提供方</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">可选，聊天助手</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">持久化文件夹</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">配置、表单、playbook</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">作业、用户、凭据</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">运行器</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">AnsibleForms 运行器</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">一个或多个</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">作业容器</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">来自 RTE 镜像</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">每个作业一个容器</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">作业、输出</text>
<text class="afd-s" x="448" y="364">通过 WebSocket 发送 playbook</text>
</svg>
</div>

图中的每个组件都有各自的作用：

| 组件 | 作用 |
|---|---|
| **浏览器** | Vue Web 应用：表单、[设计器](gui/designer-and-git.html)、作业历史和设置 |
| **控制器** | 对表单求值、记录作业、运行工作流和调度、把每个作业交给其运行器并跟踪它，并提供 [REST API](api/) |
| **运行器** | 作业运行的地方，在 **连接 > 运行器** 下添加：表单用 `runner: <name>` 指定一个，或使用其类型的默认运行器（参见 [运行器](runners.html)） |
| **AnsibleForms 运行器** | 一个或多个 [AnsibleForms 运行器](rte/runner/)：每个运行器在每个作业一个的容器中运行 [ansible 表单](forms/ansible.html)，容器使用某个[运行时环境](runtime-environments.html)的镜像及其 python 库和 collection，并通过一条 WebSocket 把输出和最终状态发回控制器，不持有数据库凭据（参见[作业如何运行](run/)） |
| **AWX / AAP / Ascender、Semaphore、Rundeck、Jenkins** | 用于模板和作业的运行器：[AWX 表单](forms/awx.html) 启动作业模板或工作流模板，[Semaphore](forms/semaphore.html)、[Rundeck](forms/rundeck.html) 和 [Jenkins](forms/jenkins.html) 表单启动它们的某个作业，控制器跟踪其输出 |
| **MySQL / MariaDB** | 保存作业及其输出、用户、凭据和连接；只有控制器读写它 |
| **持久化文件夹** | 保存没有仓库保存的角色、类别和常量、表单文件、playbook、日志和备份 |
| **数据源** | 填充字段：[数据库查询](formfields/enum.html)、[REST API](expressions/rest-apis.html)、文件和 [其他函数](expressions/remote.html) |
| **密钥库** | 在使用时提供凭据的用户名和密码，参见 [密钥库](secret-stores/) |
| **Git 仓库** | 对表单、playbook 和应用的设置进行版本控制 |
| **登录提供方** | 让用户登录：[LDAP、Entra ID 和 OIDC](authentication/)，以及本地用户 |
| **通知通道** | 传递 [通知](forms/notifications.html) 和审批请求：[邮件、Slack、Microsoft Teams、Telegram 或 webhook](notification-channels.html) |
| **Syslog 服务器** | 在日志和审计记录写入时接收它们，参见 [Syslog](production/logs.html#syslog) |
| **MCP 客户端、聊天** | 可选，默认都关闭：[MCP 服务器](mcp/) 和 [聊天助手](chat/)，后者需要模型提供方 |

默认情况下，一个容器运行控制器，连同 Web 应用和后台任务，旁边是一个 AnsibleForms 运行器。如需在负载均衡器后面运行多个应用节点并由一个 worker 运行后台任务，请参见[扩展](production/scaling.html)；如需更多运行器，请参见[多个运行器](rte/several.html)。

### 构建技术

每个部分都基于以下组件构建：

| 部分 | 技术 |
|---|---|
| **控制器** | Node.js 和 Express |
| **数据库** | MySQL 或 MariaDB |
| **Web 界面** | Vue 3，搭配 Bootstrap 5 和 Font Awesome |
| **AnsibleForms 运行器** | Go，用 Docker、Podman 或 Kubernetes 运行每个作业 |

---

## 启动表单时发生了什么

无论来自浏览器还是来自 [REST API](api/jobs.html)，一次启动都会经过相同的步骤：

1. **加载**：控制器只发送用户的 [角色](repositories/roles.html) 所允许的表单，并对服务器端表达式求值
2. **提交**：浏览器把字段值转换为 extravars，并发送到 `POST /api/v2/job`
3. **检查**：控制器按用户的角色重新加载表单，在开启 [运行验证](launch-validation/) 时检查这些值
4. **记录**：作业以 `running` 状态存储，AnsibleForms 告诉 playbook 的作业信息（其 ID、表单、用户、版本）以 `__ansibleforms__` 添加到 extravars 中
5. **审批**：带有 [`approval`](forms/approval.html) 点的表单会等待审批人接受该作业
6. **凭据**：对于 playbook，由控制器（而不是运行器）从数据库或 [密钥库](secret-stores/) 读取表单的凭据
7. **运行**：作业交给其运行器，即表单用 `runner:` 指定的运行器或其类型的默认运行器。对于 playbook，控制器通过运行器的 WebSocket 把作业发送给其 AnsibleForms 运行器，凭据以只有该运行器能打开的方式密封，由运行器在一个新容器中运行 `ansible-playbook`（参见[作业如何运行](run/)）；模板或作业则由 AWX、AAP、Ascender、Semaphore、Rundeck 或 Jenkins 运行。[工作流](workflows/) 会运行其节点，每个节点都作为一个独立的作业在其自己的运行器上运行
8. **跟踪**：控制器在输出到达时把它保存到数据库中，对于 playbook 由运行器通过其 socket 发送，对于其他运行器则从它们那里读取。表单页面每两秒重新读取一次作业，作业页面则在控制器通知每次变化时实时跟踪
9. **结束**：作业获得最终状态，如果表单有要求，其 [`notifications`](forms/notifications.html) 会通过邮件以及 [通知通道](notification-channels.html) 发出

---

## 数据存储在哪里

AnsibleForms 把其状态保存在两个地方：MySQL 数据库和持久化文件夹。请同时备份两者。

### 在数据库中
{: .no_toc }

数据库 `AnsibleForms` 在首次启动时创建（除非 `ALLOW_SCHEMA_CREATION` 为 `0`），其中保存：

* 作业、其 extravars 和输出、调度以及保存的作业
* 本地用户、组和 API 令牌
* 用 `ENCRYPTION_SECRET` 加密的凭据，以及密钥库连接
* 运行器、通知通道（包括邮件）、syslog 服务器，以及 LDAP、SSO、仓库和聊天助手的设置
* 审计日志

### 在持久化文件夹中
{: .no_toc }

它在镜像中为 `/app/dist/persistent`，从源码运行时为 `server/persistent`；每个路径都有自己的 [变量](customization/paths.html)：

| 默认路径 | 变量 | 内容 |
|---|---|---|
| 基础配置 | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | 没有仓库保存的角色（参见 [角色](repositories/roles.html)） |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | 没有仓库保存的类别（参见 [类别](repositories/categories.html)） |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | 没有仓库保存的常量（参见 [常量](repositories/constants.html)） |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | 表单文件，`.yaml` 或 `.yml`，可以放在子文件夹中 |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | `ansible` 表单的 playbook 及其工作目录 |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | git 仓库的克隆 |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | 设计器在保存前创建的副本 |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | 数据库备份 |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | 通过 `file` 字段上传的文件 |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` 和 `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | `HTTPS` 为 `1` 时使用的证书和密钥 |
| `.env` | | 从设置页面保存的环境变量（除非 `ALLOW_ENV_EDIT` 为 `0`） |

生成的 SSH 密钥位于 [`HOME_PATH`](customization/paths.html#env_HOME_PATH) 中，默认在持久化文件夹之外。
