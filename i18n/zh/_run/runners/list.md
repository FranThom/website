---
layout: default
title: 添加运行器
parent: 运行器
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# 添加运行器
{: .no_toc }

谁可以添加运行器、运行器列表，以及批准请求加入的运行器
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 谁可以添加

运行器会收到其运行的每个作业的凭据，因此只有 **admin** 角色才能管理运行器。管理员可以添加、修改、打开或关闭以及删除运行器，并批准或拒绝请求加入的运行器。拥有设置访问权限的用户可以查看和测试它们，但不能修改。在 [配置种子](../seed/) 中声明的运行器在其页面上为只读：请改为在种子文件中修改。

---

## 列表

**连接 > 运行器** 下的页面列出所有运行器，包含以下各列：

| 列 | 含义 |
|---|---|
| 已启用 | 是否接收作业。关闭的运行器不会接收任何作业，即使它是该类型的默认运行器。 |
| 名称 | 表单用 `runner: <name>` 引用它的名称。 |
| 类型 | AnsibleForms、AWX、Ansible Automation Platform、Ascender、Semaphore UI、Rundeck 或 Jenkins。该类型的默认运行器会在类型后显示一个 **默认** 标记。 |
| 描述 | 它的用途。 |

**列** 可以再添加两列，默认关闭：**模式**，即 AnsibleForms 运行器的模式（出站、入站或数据库（已弃用），参见 [模式](../rte/modes.html)）；以及 **连接**，即是否有控制器节点持有到套接字模式运行器的套接字：**已连接** 或 **未连接**。

从 7.3.0 起，等待批准的运行器不在列表中，而是显示在列表上方的提示中，参见 [批准运行器](#approving-a-runner)。 **添加运行器** 会打开一个分步对话框：**运行器**（名称和描述）、**类型** 和 **凭据**。AnsibleForms 运行器在 **类型** 之后还有两步：**模式**（出站，新运行器的默认值；入站；或数据库（已弃用））和 **镜像**，即其容器运行的镜像，用于启动它。在 **类型**步骤中，每个产品都有一条提示：AnsibleForms 的提示为 *AnsibleForms 自带的运行器，用于 playbook 和工作流*。点击某一行会打开运行器自己的页面，其菜单提供：

| 操作 | 作用 |
|---|---|
| 编辑 | 打开其页面 |
| 测试连接 | 检查它是否应答并接受其凭据，参见 [测试连接](runner-page.html#test-connection) |
| 启用、禁用 | 打开或关闭它，视其当前状态而定 |
| 更改凭据 | 打开其页面的凭据选项卡 |
| 删除 | 删除它 |

---

## 默认与已启用

每种类型的默认运行器是该类型的表单在未指定运行器时的运行位置：

| 默认用于 | 这些表单在未指定运行器时的运行位置 |
|---|---|
| Playbook 表单和工作流 | `ansible` 表单和工作流，在 AnsibleForms 运行器上 |
| AWX、AAP 和 Ascender 表单 | `awx`、`aap` 和 `ascender` 表单，在 AWX 运行器上 |
| Semaphore 表单 | `semaphore` 表单 |
| Rundeck 表单 | `rundeck` 表单 |
| Jenkins 表单 | `jenkins` 表单 |

某种类型的第一个运行器会成为其默认运行器，因此每种类型只有一个运行器时无需额外操作。要让另一个运行器成为默认运行器，请打开其页面上的 **默认** 开关（参见 [运行器的设置](runner-page.html)）。

关闭的运行器仍会连同其设置保留在列表中，但不会有任何作业发往它，即使它是该类型的默认运行器。发给它的作业会失败，并显示 *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*。可以通过其行菜单中的 **启用** 或 **禁用**，或其页面上的 **已启用** 开关来打开或关闭它。新运行器默认为打开，7.3.0 之前已存在的运行器在升级后也为打开。[配置种子](../seed/example.html) 可以用 `enabled: false` 关闭运行器。

---

## 请求加入

从 7.3.0 起，控制器尚不认识的套接字模式（`outbound` 或 `inbound`）AnsibleForms 运行器会请求加入。它使用自己的 `RTE_TOKEN` 和 `RTE_NAME` 发起联系：出站运行器在首次连接控制器时，入站运行器在它那一次注册调用中。没有加入令牌时，控制器随后会：

1. 将运行器的 `RTE_TOKEN` 保存到一个名为 `<name>-rte` 的新 AnsibleForms 类型凭据中（名称已被占用时会加上数字），对于入站运行器还会保存其地址 `RTE_URL`
2. 添加一个以 `RTE_NAME` 命名、类型为 AnsibleForms、模式与该运行器相同、使用该凭据登录的运行器，标记为 **等待批准** 并处于关闭状态。其描述中注明了它发起请求的主机

出站运行器在等待期间保持连接，但不接收作业。在获得批准之前，控制器不会连接入站运行器。两者都会在日志中记录它们正在等待管理员在 **连接 > 运行器** 下批准，并附上其令牌的指纹。

`RTE_URL` 为 `https://` 的入站运行器在请求加入时还会发送其证书，控制器会将其固定：此后，只有当该运行器出示同一证书时，控制器才会连接它，因此自签名证书无需 CA 也能使用（参见 [入站](../rte/modes.html#inbound)）。

同一时间最多有 20 个运行器等待批准：超出的会被拒绝，直到有一些被批准或拒绝。24 小时内无人处理的请求会被 worker 连同其凭据一起删除。

以控制器已知的运行器名称命名、但使用另一个令牌的运行器会被拒绝，并且不会请求加入。请将该运行器的令牌提供给它，或删除该运行器，让它请求加入。只有在该运行器仍在等待批准时，[加入令牌](#join-tokens) 才有帮助。

---

## 批准运行器

等待批准的运行器不在 **连接 > 运行器** 的列表中，而是显示在列表上方的一条橙色提示中，例如 **2 个运行器等待批准**，每个运行器一行：其名称、主机、IP 地址、模式、地址和指纹。页眉的铃铛会为能看到运行器的用户统计它们的数量（参见 [铃铛](../jobs/#the-jobs-page)）。点击该提示会依次为每个运行器打开 **审核审批** 对话框；点击某个名称则只打开该运行器。其页面在一个黄色框 **此运行器请求加入** 中显示相同的信息。批准之前，请确认它是您启动的：

| 字段 | 显示的内容 |
|---|---|
| 指纹 | 其 `RTE_TOKEN` 的 SHA-256 的前 8 个十六进制数字，形如 `abcd-ef12`。运行器在启动时记录它，[安装程序](../installation/installer.html#a-runner) 在结束时打印它。两者必须一致 |
| 证书指纹 | 在对话框中，对于通过 HTTPS 的入站运行器：控制器所固定证书（其 DER 字节）的 SHA-256 的前 8 个十六进制数字，形如 `abcd-ef12`。运行器在启动时记录它，[安装程序](../installation/installer.html#a-runner) 在结束时打印它。两者必须一致 |
| 主机 | 它运行所在的主机 |
| IP 地址 | 它调用控制器时的来源地址 |
| 模式 | 出站或入站 |
| URI | 入站运行器的地址，即控制器连接它的地址 |
| 版本 | 它的版本 |
| 请求时间 | 它请求加入的时间 |

在对话框中或其页面的黄色框中，用 **批准** 和 **拒绝** 作出决定：

| 操作 | 结果 |
|---|---|
| 批准 | 运行器被启用，从此开始接收作业。如果其类型还没有默认运行器，它会成为默认运行器 |
| 拒绝 | 运行器连同其凭据被删除，其套接字被关闭。它可以再次请求加入；届时它会再次等待批准 |

只有管理员可以批准或拒绝运行器。

---

## 加入令牌

加入令牌可以立即批准运行器，用于无人值守安装：以 [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) 启动的运行器，或使用安装程序的 `--join` 安装的运行器，会出示一次该令牌，并以启用状态添加，无需等待。加入令牌在界面中没有页面：管理员通过 [REST API](../api/) 在 `/api/v2/runner` 下生成它们：

| 调用 | 作用 |
|---|---|
| `POST /api/v2/runner/jointoken` | 生成加入令牌。请求体包含其 `name`，以及可选的 `expiresInHours`（不设置：永不过期）和 `maxUses`（不设置：不限运行器数量） |
| `GET /api/v2/runner/jointoken` | 列出加入令牌，最新的在前，包括其使用次数以及是否仍可使用；从不列出令牌本身 |
| `POST /api/v2/runner/jointoken/<id>/revoke` | 撤销它：它不再添加任何运行器，但仍保留在列表中 |
| `DELETE /api/v2/runner/jointoken/<id>` | 删除它 |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

应答中包含以 `afj_` 开头的令牌，仅此一次：只保存其 SHA-256。出示它的运行器会获得与 [请求加入](#asking-to-join) 的运行器相同的凭据和条目，并处于启用状态，其描述中注明了该加入令牌。此后运行器使用它自己的令牌登录，因此加入令牌过期或被撤销都不会影响它。撤销或删除加入令牌会保留它所添加的运行器。

加入令牌永远不会为已批准的运行器提供新令牌。当已存在同名的 AnsibleForms 运行器时：

| 该运行器 | 结果 |
|---|---|
| 正在等待批准 | 其凭据中会写入新令牌，但仍需等待管理员批准 |
| 已批准 | 以 `409` 拒绝：*runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*。加入令牌不会被消耗 |
| 来自 [配置种子](../seed/) | 拒绝：*runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

因此，使用新令牌重新安装的运行器应使用其凭据中的令牌登录；或者由管理员在 **连接 > 凭据** 下修改该令牌；或者删除该运行器，让它作为新的运行器加入。

---

## 数据库模式下的注册

数据库模式（自 7.3.0 起已弃用）的 Node 运行器默认会自行注册，使用其 `RTE_URL`，否则使用其自身的地址和端口。一旦这样的运行器有 10 分钟没有写入心跳，worker 就会删除它。手动添加的运行器、由配置种子添加的运行器或由套接字模式运行器添加的运行器永远不会以这种方式被删除。用于打开或关闭这种注册的 [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) 在 7.3.0 中随数据库模式一起弃用：套接字模式的运行器会请求加入，或使用加入令牌加入。在此期间，如果要自己管理这类运行器，请以 `RTE_REGISTER=0` 启动运行器，并在这里以类型 AnsibleForms、模式 **数据库（已弃用）** 添加它，同时提供一个包含其地址和相同令牌的 AnsibleForms 凭据。要将其迁移到套接字模式，参见 [模式](../rte/modes.html#database-deprecated)。
