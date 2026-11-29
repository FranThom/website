---
layout: default
title: 镜像仓库
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# 镜像仓库
{: .no_toc }

运行时环境推送到的容器镜像仓库
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：自 7.9.0 起，为设计器的运行时环境推送到和拉取自的容器镜像仓库命名。

---

## 本节内容

| 页面 | 内容 |
|---|---|
| [镜像仓库页面](registries/list.html) | 镜像仓库列表、其各列，以及添加镜像仓库的对话框 |
| [单个镜像仓库的页面](registries/registry-page.html) | 镜像仓库的各个选项卡、引用它的运行时环境、测试连接和删除 |

---

## 工作原理

从 7.9.0 起，**镜像仓库** 是一个独立的连接，在 **连接 > 镜像仓库** 下添加，紧接在 **仓库** 下方。
它包含以下字段：

| 字段 | 含义 |
|---|---|
| 名称 | 运行时环境的 `registry` 为推送到它而指定的名称，例如 `ghcr` |
| 描述 | 它的用途，可选 |
| 地址 | 镜像仓库的主机，如有则带端口和路径：`ghcr.io/myorg`、`registry.example.com:5000` |
| TLS 检查 | 默认开启：检查镜像仓库的证书。对使用自签名证书的镜像仓库则关闭 |
| 凭据 | 可选：[连接 > 凭据](credentials.html) 中类型为 **容器镜像仓库** 的凭据。公共镜像仓库无需凭据 |
| 已启用 | 默认开启。关闭后，不会构建到它，也不会从它拉取，参见 [停用镜像仓库](#turning-a-registry-off) |

镜像仓库始终通过 https 访问。带 `https://` 输入的地址会去掉它后保存，其他任何协议（包括 `http://`）都会被拒绝。
**TLS 检查** 关闭时，[构建器](rte/builder.html) 推送镜像并签名时不检查镜像仓库的证书，**测试连接** 也不检查。

**容器镜像仓库** 凭据只是一个登录信息：用户及其密码或令牌，不含地址。地址由镜像仓库保存，因此一个登录信息可以用于
同一服务的多个镜像仓库。镜像仓库本身不保存密钥。

[运行时环境](rte/images.html#build-it-in-the-designer) 通过名称指定其镜像仓库，并给出镜像在其中的路径和标签：

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

构建会使用其凭据的登录信息把镜像推送到镜像仓库的地址，并把其 TLS 检查设置发送给构建器。引用该运行时环境（`executionEnvironment`）
的表单的作业，会使用同一登录信息从同一镜像仓库拉取镜像。

---

## 停用镜像仓库

已关闭的镜像仓库会原样保留，但在再次开启之前，不会有任何内容使用它。

用其行菜单中的 **禁用** 可立即关闭，也可用其 **详情** 选项卡末尾的 **已启用** 开关关闭，由 **保存** 写入。关闭期间，引用它的运行时环境的构建、
从它拉取镜像的作业以及其 **测试连接** 都会被拒绝，并提示 `The registry '<name>' is disabled`。不会改用其他镜像仓库。

---

## 正在使用的凭据

镜像仓库用于登录的凭据处于使用中，就像数据库用于连接的凭据一样。

只要有镜像仓库引用它，就不能删除或重命名，其页面的 **使用者** 选项卡会列出这些镜像仓库（参见
[正在使用的凭据](credentials.html#credentials-in-use)）。删除镜像仓库时，其凭据保持不变。

只要有运行时环境引用镜像仓库，镜像仓库本身就不能删除：拒绝信息会列出每一个运行时环境。请先在那里指定另一个镜像仓库。

---

## 谁可以管理镜像仓库

镜像仓库遵循其他连接的角色选项。

列表、镜像仓库的页面及其 API 需要 `showSettings` 或 `showConnectionsSettings` 角色选项。与运行器的凭据一样，**容器镜像仓库**
凭据只能由管理员修改和引用（参见 [谁可以修改凭据](credentials.html#who-may-change-a-credential)）：只有管理员才能让镜像仓库使用它登录，
或修改引用它的镜像仓库的地址，因为其登录信息随后会发送到该地址。其他用户仍可以使用它已引用的凭据再次保存镜像仓库。

在 [配置种子](seed/) 中声明的镜像仓库在其页面上为只读：请改为在种子文件中修改。

---

## 配置种子

种子在 `registries:` 部分中声明其镜像仓库，在它们所引用的凭据之后应用。

每一项有一个 `name` 和一个 `url`，以及可选的 `description`、类型为 registry 的 `credential`、`tls_verify`（未指定时开启）
和 `enabled`（`false` 表示关闭）。凭据可以来自同一种子的 `credentials` 部分，也可以是在应用中创建的凭据：

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name a runtime environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

完整内容参见 [示例](seed/example.html)，种子如何管理其声明的对象参见 [托管对象](seed/managed-objects.html)。

---

## 在 git 仓库中

具有 **镜像仓库** 用途（`use_for_registries`）的仓库保存镜像仓库，与它可以保存的其他连接一样。

该仓库任意 YAML 文件中 `controller_registries:` 列表的每个条目，都是种子 `registries:` 部分中的一项。其凭据尚不存在的条目会等待，
并在下次拉取凭据时重新读取。仍被运行时环境引用的条目不能删除。参见 [git 中的配置](repositories/config-as-code.html#registries)。

---

## REST API

脚本通过 [REST API](api/) 在 `/api/v2/registry` 下管理镜像仓库，所需角色选项与页面相同。

| 调用 | 作用 |
|---|---|
| `GET /api/v2/registry` | 列出镜像仓库，每个都带有引用它的运行时环境数量（`used_by_count`） |
| `GET /api/v2/registry?name=<name>` | 获取该名称的镜像仓库 |
| `GET /api/v2/registry/<id>` | 获取一个镜像仓库，以及引用它的运行时环境（`used_by`） |
| `POST /api/v2/registry` | 添加镜像仓库：其 `name` 和 `url`，以及可选的 `description`、`credential`、`tls_verify` 和 `enabled` |
| `PUT /api/v2/registry/<id>` | 修改镜像仓库 |
| `DELETE /api/v2/registry/<id>` | 删除镜像仓库，有运行时环境引用它时会被拒绝；其凭据保留 |
| `POST /api/v2/registry/<id>/check` | 测试它：使用其凭据的登录信息登录其 v2 API |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

无效的地址，或不存在、类型不是 registry 的 `credential`，会以 `400` 被拒绝。
