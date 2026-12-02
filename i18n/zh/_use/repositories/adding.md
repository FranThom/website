---
layout: default
title: 添加仓库
parent: Git 仓库
nav_order: 1
translated_from: 3a03b079c3df7627b654cae18a8b69b18705acbf
---

# 添加仓库
{: .no_toc }

仓库页面、仓库的每个字段，以及在配置种子中声明仓库
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 仓库页面

仓库在**设置 > 连接 > 仓库**下管理，需要 `showSettings` ，或者从 7.3.0 起需要
`showConnectionsSettings` [角色选项](../config/roles.html#role-options)。有些修改只有管理员才能进行，参见[下文](#who-may-change-a-repository)。

![仓库](../assets/screenshots/git.jpg)

列表显示**已启用**（自 7.9.0 起）、**名称**、**分支**、**Head**（检出的提交的短哈希）、**描述**、**拉取**和
**推送**。仓库的**详情**选项卡在其 head 上方显示同样的拉取和推送标记：

| 列 | 含义 |
|---|---|
| **拉取** | 最近一次克隆、拉取或重置：git 工作期间显示**运行中**，然后显示**成功**或**失败**；第一次之前显示短横线 |
| **推送** | 最近一次推送失败时显示**失败**；在这里（由设计器）保存的更改尚未推送到远程仓库时显示**待推送的更改**；没有待推送内容时显示**成功**；第一次推送之前显示短横线 |

推送列中的**成功**只表示没有等待推送的内容：远程仓库中可能仍有更新的提交，
需要通过拉取获取。每一行的菜单包含以下操作：

| 操作 | 作用 |
|---|---|
| **编辑** | 修改下面的字段 |
| **拉取** | 克隆仓库；如果工作树已经存在，则拉取它 |
| **推送** | 提交并推送工作树；仅适用于勾选了用途类型的仓库，并且只在有尚未推送的更改时才可用 |
| **重置** | 删除工作树并重新克隆，这会丢弃本地更改 |
| **更改凭据** | 打开仓库的**凭据**选项卡，以选择 git 使用的凭据 |
| **启用**或**禁用** | 立即开启或关闭，视当前状态而定（自 7.9.0 起），参见[停用仓库](#turning-a-repository-off) |
| **显示上次拉取的输出** | 显示最近一次克隆、拉取或重置的 git 输出，密码会被掩码 |
| **显示上次推送的输出** | 显示最近一次推送的 git 输出，密码会被掩码 |
| **删除** | 移除该记录及其在 `REPO_PATH` 下的工作树；仅限管理员 |

列表上方的**全部拉取**会一次拉取所有仓库，已关闭的除外。自 7.9.0 起每行有一个复选框：勾选的行会一起删除，
但保存着应用对象的仓库除外，其删除要在它自己的行上单独确认。

同一时间，一个仓库上只能运行一个 git 操作。第二个操作会被拒绝，并提示
`Repository '<name>' not found or already running, try again later` 。

---

## 添加仓库

点击**添加仓库**：向导会分四步询问各个字段（**仓库**、**凭据**、**用途**、**拉取
计划**），保存后 AnsibleForms 会立即在后台开始克隆。

![编辑仓库](../assets/screenshots/git-edit.jpg)

| 字段 | 必填 | 含义 |
|---|---|---|
| **名称** | 是 | `REPO_PATH` 下的文件夹名称；字母、数字、短横线、下划线和点 |
| **分支** | 是 | 要克隆、拉取和推送的分支，例如 `main` ；从 7.3.0 起为必填。只有配置种子中的仓库可以省略它，以克隆远程仓库的默认分支 |
| **文件夹** | 否 | 从 7.10.0 起，例如 `prod` 。从此文件夹往下读取所有内容。留空则读取整个仓库。参见[一个文件夹作为根目录](#one-folder-as-the-root) |
| **凭据** | 否 | [连接 > 凭据](../credentials.html)中的某个凭据，包含 git 使用的密码或令牌，用户名可选；**添加凭据**可创建一个 |
| **URI** | 是 | 远程仓库， `https://...` 或 SSH（ `git@git.example.com:team/forms.git` 、 `ssh://...` ） |
| **启用定时拉取** | 否 | 按计划拉取仓库 |
| **拉取计划** | 否 | 何时拉取，以 cron 表达式表示；启用定时拉取后才会显示 |
| **描述** | 是 | 自由文本描述 |
| **用途** | 否 | 用途类型，即仓库包含的内容：每种一个复选框，分布在六个标题下，参见 [git 中的配置](config-as-code.html#the-usage-types) |
| **应用启动时拉取** | 否 | 每次 AnsibleForms 启动时克隆或拉取该仓库 |
| **已启用** | 否 | 自 7.9.0 起，位于其页面**详情**的末尾，默认开启：参见[停用仓库](#turning-a-repository-off) |

重命名仓库会把其工作树移动到新的文件夹，并把其拉取计划一并移过去。7 之前的仓库如果仍然
有自己的用户，会在其**凭据**选项卡上注明：请选择一个凭据来替换它。

---

## 一个文件夹作为根目录

从 7.10.0 起，仓库可以把它的一个文件夹当作整个仓库来读取：即它的**文件夹**字段（种子中的 `path` ）。

这样，多个实例可以共享一个配置仓库和一个分支，各自读取自己的文件夹。例如一个 dev 实例和一个 prod 实例，
各有自己的运行器、凭据、SSO 提供商、标签和计划：

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

dev 实例的仓库使用文件夹 `dev` ，prod 实例的使用 `prod` 。发布就成了一个普通的拉取请求，把改动从 `dev/` 复制到 `prod/` ，
无需每个环境一个分支。设置文件夹后：

| 内容 | 工作方式 |
|---|---|
| **读取** | 表单、playbook、清单、工作流、角色、类别、常量以及每种用途类型的对象只从该文件夹读取；文件夹外的文件被忽略，因此两个文件夹可以有同名的对象 |
| **写入** | 应用写回的内容都进入该文件夹：设计器的保存、在应用中创建或编辑的对象，以及[设计器资源管理器](designer.html)显示的文件，都相对于该文件夹 |
| **推送** | 只暂存并提交该文件夹：应用从不提交仓库的其他文件夹 |
| **Git** | 克隆、拉取、重置和文件的历史仍作用于整个仓库，其工作树仍在 `REPO_PATH/<name>` 下 |
| **文件夹缺失** | 拉取一个没有该文件夹的分支会失败，并在拉取输出中说明；不读取任何内容，仓库所含的对象保持不变 |
| **更改它** | 像重置一样从新文件夹重新读取仓库：新文件夹提供的对象被接管，缺少的对象被解除链接并保留在应用中。仓库有尚未推送的更改时会被拒绝 |

文件夹相对于仓库： `dev` 或 `envs/prod` ，可用字母、数字、点、连字符和下划线，不能以 `/` 开头，不能含 `..` 、 `//` 或隐藏文件夹。
末尾的 `/` 会被去掉。与 **URI** 和**分支**一样，只有管理员可以更改它。

文件夹必须已存在于分支中：应用不会创建它，请先将它提交到 git。

---

## 停用仓库

自 7.9.0 起，已关闭的仓库保留其设置和工作树，但应用既不拉取它，也不读取它。

用其行菜单中的**禁用**可立即关闭，也可用其**详情**选项卡末尾的**已启用**开关关闭，由**保存**写入。关闭期间：

- 不会拉取它：不按其计划、不在启动时、不通过**全部拉取**，对它的**拉取**、**推送**或**重置**会被拒绝，
  并提示 `The repository '<name>' is disabled`；
- 不会从中读取任何内容：其表单、playbook、清单、工作流、角色、类别、常量、运行时环境以及其用途类型的对象都会被忽略，
  就像它不存在一样；
- 不会向其中保存任何内容：设计器或其所含对象的保存会被拒绝，并说明原因。

重新开启后，它会立即在后台拉取，从未克隆过则会克隆。添加时即为关闭的仓库，在开启之前不会被克隆。

---

## 谁可以修改仓库

仓库的内容会成为 AnsibleForms 加载和运行的内容，因此从 7.3.0 起，没有 `admin` 角色的用户不再能够：

- 添加或删除仓库；
- 修改其 **URI** 、**分支**或（从 7.10.0 起）**文件夹**；
- 勾选或取消勾选其任何用途类型。

他们仍然可以修改其描述、拉取计划和凭据，并对其进行拉取、推送或重置。被运行器、
连接或登录方式使用的凭据，他们无法选择；拒绝信息会指出该凭据，但不会透露其中的内容。

---

## 在配置种子中声明仓库

仓库也可以在[配置种子](../seed/)中声明，这样新实例会在首次启动时克隆它们。

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

字段与页面上的相同，包括 `credential` （种子或应用中的凭据）、 `rebase_on_start` （**应用启动时
拉取**）和 `cron` （拉取计划）；仍然可以用 `user` 和 `password` 代替凭据。
通过种子创建的仓库在界面中是只读的，如果启动时其工作树缺失，会被重新克隆；参见
[托管对象](../seed/managed-objects.html)。

从 7.10.0 起， `path` 就是**文件夹**。使用文件夹后，实例在仓库之外只保留种子。上例中的 prod 实例这样声明：

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

`enabled: false` 的仓库为关闭状态，仓库的 `controller_repositories:` 条目在其关闭时会写入它。
每种用途类型都是一个 `use_for_<type>` 标志，例如 `use_for_credentials` 。从 7.8.0 起， `use_for_config` 是 `use_for_roles` 、
`use_for_categories` 和 `use_for_constants` 的已弃用别名，仍会读取并给出警告，将在 8.0 中移除。
