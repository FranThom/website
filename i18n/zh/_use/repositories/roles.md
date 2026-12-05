---
layout: default
title: 角色
parent: Git 仓库
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: b6a5c3fe7f0d92a2a145b917f721929c9c38f34c
---

# 角色
{: .no_toc }

将用户和组映射到角色，保存在 git 的 controller_roles: 下
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：角色决定谁可以登录、每个用户能看到和运行哪些表单，以及还能在应用中做什么。

---

## 仓库中的角色

角色是 `controller_roles:` 下的一个列表，从用途类型为 **角色** 的仓库中读取，最多一个仓库。

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

**角色** 用途类型位于仓库 **用途** 步骤的 **访问** 下（参见 [用途类型](config-as-code.html#the-usage-types)）。仓库中任何在顶层给出 `controller_roles:` 的 YAML 文件（名称和文件夹任意）都包含角色：一个文件可以包含全部角色，也可以分散在多个文件中，按文件的顺序提供。角色按名称确定，因此只在一个文件中给出一次。

每个角色单独检查：无效的角色被单独拒绝，在此期间提供它最后读取的版本，其他角色照常提供。引用了不存在的本地组或用户、运行器或密钥库的角色会原样提供，该名称会显示在仓库页面及其拉取输出中，因此拼写错误不会被忽视。`admin` 和 `default` 角色始终存在：拉取中不再给出的角色保留其最后的版本，否则 `admin` 包含 `local/admins`，`default` 只有应用的默认值。

没有用于角色的仓库时，角色来自基础配置：数据库中的副本，或 [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) 处的文件（参见 [基础配置从哪里读取](../customization/configuration.html#where-the-base-configuration-is-read-from)）。为某个仓库开启 **角色** 会把角色写入该仓库，等待其 **推送**（参见 [开启或关闭用途](config-as-code.html#turning-a-usage-on-or-off)）。

---

## 角色字段

`controller_roles:` 的每一项都有以下字段；除 `default` 角色外，角色至少引用一个组或一个用户。

| 字段 | 包含 |
|---|---|
| `name` | 角色的名称，在所有角色中唯一；表单在其 `roles` 中列出它 |
| `description` | 角色的用途，显示在角色列表中 |
| `groups` | 其成员获得该角色的组，每个都带前缀：`local/operators`、`ldap/Domain Admins` |
| `users` | 获得该角色的用户，每个都带前缀：`local/jane`、`ldap/jdoe`、`entraid/jane@example.com` |
| `options` | 角色的用户可以做什么，参见 [角色选项](#role-options) |
| `credentials` | 角色的用户可以使用的凭据，以匹配完整名称的正则表达式给出（从 7.0.0 起） |
| `secretStores` | 角色的用户可以内联读取的密钥库，按名称（从 7.0.0 起） |
| `runners` | 角色的作业可以运行在哪些运行器上，按名称（从 7.0.0 起） |

如果用户的所有角色都没有列出 `credentials`，该用户可以使用所有凭据。一旦其某个角色列出了凭据，用户就可以使用列出凭据的任一角色所允许的凭据，而 `admin` 角色从不受限；`__self__` 是 AnsibleForms 自己的数据库。需要角色不允许的凭据的启动会在作业创建之前被拒绝。`secretStores` 和 `runners` 以同样的方式在角色之间合并：`runners` 限制表单的 `runner`，表单未指定时限制默认运行器。

---

## 谁获得角色

角色按来源和名称引用其成员，用户获得引用其本人或其某个组的每个角色。

| 前缀 | 引用 | 映射 |
|---|---|---|
| `local/` | 本地用户或组 | [本地账户](../authentication/local.html#mapping-to-roles) |
| `ldap/` | LDAP 用户按用户名，组按 CN，均区分大小写 | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Microsoft Entra ID 用户按 UPN，组按对象 ID（推荐）或显示名称 | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | OIDC 用户按 `preferred_username`，组按提供商的 groups 声明给出的形式 | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/` 是 7.3 之前的 Entra ID 前缀，仍与 `entraid/` 作用相同，已弃用，将在 8.0 中移除；应用写入的是 `entraid/`。[JWT](../authentication/jwt.html) 持有者令牌按 OIDC 登录进行匹配。登录如何找到用户的组见 [从用户到角色](../authentication/#from-user-to-roles)，个人资料的 [账户](../profile/account.html) 和 [权限](../profile/permissions.html) 视图会向每个用户显示其获得的内容。

---

## admin 和 default 角色

每组角色都有一个 `admin` 和一个 `default` 角色，角色页面将两者都显示为 **必填**：缺少其中任何一个的保存都会被拒绝。`admin` 的成员是管理员：所有表单、设计器、设置和用户。其他名称的角色通过 [`admin` 选项](#role-options) 也能让其成员成为管理员，因此团队可以保留自己的命名（`platformAdmins`、`infra_admins`）。当角色完全无法读取时，`local/admins` 的成员仍会获得 `admin` 角色，以便登录并修复它们。

每个已登录的用户都拥有 `default` 角色，因此 `roles: [default]` 的表单对所有能够登录的人开放。不存在匿名访问：不登录就无法获得该角色。它不引用任何组和用户，因为它已经适用于所有人，它的 `options` 是所有人的默认值，详见 [角色选项](#role-options)。

在 7.0.0 之前，`default` 叫作 `public`，旧名称仍然有效：

- **在表单中**，`roles: [public]` 仍然匹配所有用户，因此仓库中的表单无需修改。
- **在基础配置中**，名为 `public` 的角色会在加载时被重命名为 `default`，之前会先备份。
- **在 ytt 模板中**，只在它生成的内容中重命名该角色，并给出警告；8.0 将拒绝其中的 `public`。

同时包含 `default` 和 `public` 角色的一组角色会被拒绝，因为它们是同一个角色。

---

## 在应用中编辑角色

角色也可以在 **设置 > 访问 > 角色** 下编辑，保存会把它们写回读取它们的地方。**添加角色** 会打开 **新建角色** 向导，从 7.8.0 起分为四步：

| 步骤 | 询问的内容 |
|---|---|
| **详情** | 名称（在所有角色中唯一）和描述。**下一步** 会等到名称与其他角色都不重复 |
| **权限** | 分为四组的 [角色选项](#role-options)，从所有人的默认值开始 |
| **用户** | 角色引用的用户，每个都用 **添加用户** 选择 |
| **组** | 角色引用的组，每个都用 **添加组** 选择 |

在最后一步点击 **保存** 会添加该角色并保存角色；如果保存被拒绝，向导保持打开，不添加任何内容。列表中的一行会打开该角色的页面，包含 **详情**（名称、描述和权限）、**用户**、**组** 和 **表单** 选项卡。当角色无法从页面保存时（例如来自 ytt 模板），**添加角色** 处于禁用状态。

拥有设置访问权限的用户可以修改角色，但只有管理员才能更改 `admin` 角色让谁成为管理员，而且任何保存都不能让正在保存的管理员失去管理员权限。有人持有 [设计器锁](../designer/lock.html) 时，保存会被拒绝。

有用于角色的仓库时，保存只写入它更改的角色，每个写入其自己的文件，保留注释和其他条目，更改等待仓库的 **推送**。仓库未克隆、其角色是 ytt 模板，或 git 中有应用拒绝的角色时，保存会被拒绝：请先在 git 中修复它。

---

## 角色选项

角色的 `options` 为其成员打开或关闭各项功能。角色页面将它们分为四组显示，每个选项都有一个 (i)，说明它提供什么，其文字与个人资料的 **权限** 视图中显示的相同：

| 选项 | 允许用户 | 默认值 |
|---|---|---|
| **设置** | | |
| `showSettings` | 查看和修改所有设置页面；服务器日志和备份有各自的选项 | 仅管理员 |
| `showAppearanceSettings` | 修改外观设置，但不能修改其他设置（从 7.3.0 起） | 关 |
| `showConnectionsSettings` | 管理连接设置（凭据、运行器等），但不能修改其他设置（从 7.3.0 起） | 关 |
| `showLogs` | 查看服务器日志 | 仅管理员 |
| `showAuditLog` | 查看审计日志，但不能查看其他设置（从 7.3.0 起） | 仅管理员 |
| `allowBackupOps` | 备份和恢复数据库 | 仅管理员 |
| **设计器** | | |
| `showDesigner` | 查看和使用设计器 | 仅管理员 |
| `allowFormDesign` | 在设计器中编辑表单、类别和常量。没有它则为只读（从 7.3.0 起） | 开 |
| `designAllForms` | 在设计器中查看和编辑所有表单。没有它则只有用户角色的表单（从 7.5.0 起） | 开 |
| `allowPlaybookDesign` | 在设计器中编辑 playbook：保存、创建、删除和推送。没有它则为只读 | 开 |
| `designAllPlaybooks` | 在设计器中查看和编辑所有 playbook。没有它则只有用户的表单使用的，以及尚无表单使用的（从 7.5.0 起） | 开 |
| `allowWorkflowDesign` | 在设计器中编辑工作流：保存、创建、删除和推送。没有它则为只读 | 开 |
| `designAllWorkflows` | 在设计器中查看和编辑所有工作流。没有它则只有用户的表单使用的，以及尚无表单使用的（从 7.5.0 起） | 开 |
| `allowInventoryDesign` | 在设计器中编辑清单：保存、创建、删除和推送。没有它则为只读 | 开 |
| `allowVarsFileDesign` | 在设计器中编辑变量文件：保存、创建、删除和推送。没有它则为只读 | 开 |
| `allowRteDesign` | 在设计器中编辑 [运行时环境](../rte/designer.html)。没有它则为只读（从 7.8.0 起） | 开 |
| `allowRteBuild` | 在 [构建器](../rte/builder.html) 上构建运行时环境（从 7.8.0 起） | 仅管理员 |
| `manageBuilders` | 添加、批准、拒绝和删除构建器（从 7.8.0 起） | 仅管理员 |
| **作业** | | |
| `showJobs` | 查看作业页面 | 开 |
| `showAllJobLogs` | 查看所有用户的作业，而不仅是自己的 | 仅管理员 |
| `manageAllJobs` | 中止、删除和重新运行所有用户的作业；删除和重新运行还需要下面的两个选项（从 7.3.0 起） | 仅管理员 |
| `showExtravars` | 查看表单和作业的 extravars | 开 |
| `showDebugButtons` | 查看表单上的调试按钮 | 开 |
| `showArtifacts` | 查看作业的工件：AWX 作业返回的内容，或 playbook 用 `set_stats` 收集的内容 | 开 |
| `allowVerboseMode` | 以详细模式运行作业 | 开 |
| `allowJobRelaunch` | 使用之前某次运行的表单数据重新运行作业 | 仅管理员 |
| `allowJobDeletion` | 删除作业：自己的作业，或在拥有 `manageAllJobs` 时删除所有用户的作业。没有它，作业历史将完整保留（从 7.3.0 起） | 开 |
| `allowScheduledJobs` | 在 **调度** 页面创建和管理周期性及一次性调度（参见下方警告） | 仅管理员 |
| `allowPlannedJobs` | 计划作业在设定的时间运行一次（**稍后运行**） | 开 |
| `allowStoredJobs` | 保存表单的数据，之后再加载 | 开 |
| `allowStoredJobsShare` | 与其他用户共享 [已保存的作业](../jobs/stored-jobs.html)，他们从表单中加载它；它仍归共享者所有（从 7.5.0 起） | 仅管理员 |
| `allowStoredJobsViewAll` | 查看并加载其他用户共享的已保存作业（从 7.5.0 起） | 仅管理员 |
| `allowFileUploads` | 通过表单的文件字段上传文件（从 7.3.0 起） | 开 |
| **访问和集成** | | |
| `admin` | 成为管理员，与 `admin` 角色的成员一样：所有表单、设计器、设置和用户（从 7.6.0 起） | 关；`admin` 始终开，`default` 始终关 |
| `allowLogin` | 登录 AnsibleForms | 开 |
| `allowChat` | 使用 [聊天助手](../chat/)（在其启用时） | 开 |
| `allowMcp` | 从 AI 代理使用 [MCP 服务器](../mcp/)（在其启用时） | 该角色的 `allowChat` |
| `allowApiTokens` | 为脚本创建 [API 令牌](../profile/api-token.html)，有效期最长为实例允许的上限（从 7.3.0 起） | 仅管理员 |
| `extendedTokenExpiration` | 还可以创建永不过期的 API 令牌；需要 `allowApiTokens` | 关 |

有些选项包含其他选项，角色页面会将被包含的选项显示为已打开并呈灰色：

- **`showSettings`** 同时提供 `showAppearanceSettings`、`showConnectionsSettings` 和 `showAuditLog`。
- **`manageAllJobs`** 同时提供 `showAllJobLogs`，因为要操作所有用户的作业就必须能看到它们。
- **设计相关选项** 只有在拥有 `showDesigner` 时才有意义，`extendedTokenExpiration` 只有在拥有 `allowApiTokens` 时才有意义。

在 7.2.0 及更早版本中，`showAllJobLogs` 还允许用户中止和删除其显示的作业；从 7.3.0 起，这需要 `manageAllJobs`。7.3.0 之前设置了 `extendedTokenExpiration` 但没有 `allowApiTokens` 的角色会获得 `allowApiTokens`，以便保留其令牌。

`designAllForms`、`designAllPlaybooks` 和 `designAllWorkflows` 对管理员始终开启；没有这些选项时设计器向用户显示什么，见 [受限的设计者](../designer/#limited-designers)。

`admin` 让角色的用户成为管理员，无论该角色叫什么：他们在登录时获得 `admin` 角色及其默认值。只有管理员可以为有成员的角色打开它，或向这样的角色添加成员；会让保存者失去管理员权限的角色保存会被拒绝。

**仅管理员** 表示对拥有 `admin` 角色的用户打开，对其他所有人关闭。当用户匹配多个角色时，选项按如下方式合并：

- **在用户的各个角色之间**，只有当所有设置了该选项的角色意见一致时，选项才为打开：显式的 `false` 优先。
- **`default` 角色** 补充用户其他角色都没有设置的选项，因此可以用它为所有人保存默认值。
- **任何地方都没有设置的选项** 采用表中的默认值。

`showExtraVars`（V 大写）可作为 `showExtravars` 的另一种写法；只要任一写法为 `false`，该选项就为关闭。

{: .warning }
> 请将 `allowScheduledJobs` 视为管理员级别的选项。调度不归创建它的用户所有：每个拥有该选项的用户都能看到并修改所有调度。调度还会以管理员权限运行任意表单，而不论创建者自身的访问权限如何。只将其授予您会像信任管理员一样信任的角色。

{: .warning }
> 在 `default` 角色上设置 `allowLogin: false`，会把其他角色没有设置 `allowLogin: true` 的所有用户都锁在外面，包括管理员。保存之前，请先在必须能够登录的角色上重新授予它。
