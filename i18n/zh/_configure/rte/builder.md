---
layout: default
title: RTE 构建器
parent: RTE
nav_order: 6
translated_from: 8ba44c9191e33cdb780e95897704e07be3173f8d
---

# RTE 构建器
{: .no_toc }

运行构建器，由它构建设计器的运行时环境
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 它是什么

RTE 构建器是一个独立的小产品 [ansibleforms/builder](https://github.com/ansibleforms/builder)，随 AnsibleForms 的每个版本以相同版本号发布。

它像运行器一样在 **设置 > 连接 > 构建器** 下添加，并以其名称和令牌主动连接控制器。
有人构建运行时环境时，控制器写出它的 Dockerfile，把构建交给一个在线的构建器，
并附上为该构建器密封的镜像仓库登录信息和签名密钥。构建器用 BuildKit 构建镜像、推送镜像，需要时为其签名，
并把构建日志作为一个作业流式发回 **作业** 页面。

它推送到运行时环境指定的镜像仓库，即 [连接 > 镜像仓库](../registries.html) 中的一个，使用该镜像仓库的地址和其凭据的
登录信息。镜像仓库的 **TLS 检查** 关闭时，它推送和签名时不检查镜像仓库的证书，适用于自签名证书。

构建器需要支持运行时环境的控制器，即 AnsibleForms 7.9.0 或更高版本。它从不读取控制器的数据库和仓库，也不运行任何 playbook。

---

## 安装

构建器主动连接控制器和它推送到的镜像仓库，无需任何东西访问它。可通过以下三种方式之一安装：

| 方式 | 说明位置 |
|---|---|
| 安装程序 | [构建器](../installation/installer.html#a-builder)：`--role builder`，在 Docker、Podman、Kubernetes 上或直接在服务器上，BuildKit 作为 root 服务 |
| Helm chart | [Kubernetes 上的构建器](../installation/kubernetes.html#a-builder-on-kubernetes)：chart 的构建器模式，`builder.enabled` |
| 手动 | 下文的 [Docker](#docker)、[Docker Compose](#docker-compose) 或 [Podman](#podman) |

安装程序和 chart 会给构建器一个自己的令牌，让它请求加入，或用加入令牌加入：参见
[加入控制器](#joining-the-controller)。

---

## 加入控制器

控制器以三种方式之一接纳构建器，与 [Runner](../runners/registration.html) 相同。

| 方式 | 做法 |
|---|---|
| 先添加 | 打开 **设置 > 连接 > 构建器** 并点击 **新建**：为它指定名称和一个 RTE 令牌凭据（列表下方的 **新建凭据** 可创建一个，令牌至少 16 个字符）。以该名称作为 `RTE_NAME`、凭据的令牌作为 `RTE_TOKEN` 启动构建器：它会立即连接 |
| 由管理员批准 | 以自己的名称和令牌启动的构建器会请求加入并等待。管理员在 **构建器** 下列表上方的提示中批准它，先核对显示的指纹与安装程序打印的指纹一致 |
| 使用加入令牌 | 用 `POST /api/v2/runner/jointoken` 创建的 [加入令牌](../runners/registration.html#join-tokens)（一个构建器用 `maxUses: 1`），作为 `RTE_JOIN_TOKEN` 提供：它在第一次时批准构建器。之后构建器用自己的 `RTE_TOKEN` 登录 |

批准后，构建器用自己的 `RTE_TOKEN` 登录，控制器将其保存在构建器的凭据中：请把该令牌与构建器放在一起保管。

---

## Docker

构建器运行自己的 rootless BuildKit，它需要两个安全选项来创建用户命名空间。

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

对于请求加入的构建器，给它一个至少 16 个字符的自己的令牌作为 `RTE_TOKEN`，并提供 `RTE_JOIN_TOKEN` 以便立即
获得批准。构建器的 [README](https://github.com/ansibleforms/builder#readme) 中有相同的命令。

---

## Docker Compose

与上面相同，但作为服务运行，其工作目录放在卷上，使 BuildKit 的缓存在重启后保留。

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

以 root 运行的 Podman 使用与 Docker 相同的命令运行构建器，只需用 `podman run` 代替 `docker run`。

rootless Podman 还需要两个选项：`--user 0` 和 `--privileged`。

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

rootless 容器本身已位于一个用户命名空间中，rootlesskit 无法在其中再次映射镜像的从属 ID。因此构建器
以容器的 root 运行，并直接启动它的 buildkitd。这个 root 就是主机用户自己的非特权 ID，`--privileged`
只在该用户的命名空间内授予能力：容器在主机上获得的权限不会超过运行它的用户已有的权限。
随后它的 buildkitd 在工作卷上使用 `overlayfs` 快照器；`BUILDKIT_SNAPSHOTTER` 可指定另一个（`native` 到处可用
但较慢，`fuse-overlayfs` 需要 `--device /dev/fuse`）。在 rootless Podman 下，[安装程序](../installation/installer.html#a-builder)
会自行写入这些选项。

---

## amd64 和 arm64

运行时环境的 `arch` 说明它为哪种架构构建：`all`（默认）为 amd64 和 arm64 构建一个镜像。
构建器以原生方式构建其主机自身的架构；另一种架构通过 QEMU 模拟，主机需要注册一次：

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

主机重启后请再次运行它，或让它随主机启动。当 pip 编译一个没有该架构 wheel 的包时，模拟构建会更慢，常常慢好几倍。
没有 QEMU 时，需要它的构建会停止并说明原因：请把运行时环境的 `arch` 设为主机自身的架构，或注册 QEMU。
在 Kubernetes 上，请在构建器运行的节点上注册它。[原生构建器](../installation/installer.html#a-native-builder)
完全不需要这些：它的 BuildKit 自带 QEMU 模拟器。

---

## Kubernetes

Helm chart 的构建器模式为每个 release 运行一个构建器：参见 [Kubernetes 上的构建器](../installation/kubernetes.html#a-builder-on-kubernetes)。

它的 pod 需要一个处于 **privileged** Pod Security 级别的 namespace，以使用用户命名空间。不允许这样做时，请将 BuildKit
作为独立服务运行（BuildKit 项目的 Helm chart 或清单），并用 `BUILDKIT_HOST=tcp://buildkitd:1234`（`builder.buildkitHost`）
让构建器指向它：这样构建器不需要任何特殊选项，它的 pod 按 **restricted** 级别的要求运行。

---

## 设置

每项设置都是构建器容器的一个环境变量；只有前三项是必需的。

| 变量 | 它设置什么 |
|---|---|
| `CONTROLLER_URL` | 控制器的地址，即用户打开它时使用的地址 |
| `RTE_NAME` | 它在 **构建器** 下的名称（默认 `builder-<hostname>-<port>`） |
| `RTE_TOKEN` | 其凭据的令牌，至少 16 个字符 |
| `RTE_JOIN_TOKEN` | 仅用于未通过 **新建** 添加的构建器：第一次时批准它的加入令牌 |
| `CONTROLLER_TLS_VERIFY` | `0` 接受控制器的自签名证书，仅限在一个受信任的网络中使用 |
| `BUILDKIT_HOST` | 用于构建的另一个 BuildKit；为空时使用它自己的 rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | 仅在 rootless Podman 下：其 buildkitd 的快照器（`overlayfs`）、`native` 或 `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | 它的 spool、构建的文件和 BuildKit 的缓存（`/home/node/work`） |
| `HTTPS_PROXY`、`NO_PROXY` | 它连接控制器时使用的代理 |
| `PORT` | 它的 `/live` 和 `/ready`（8000） |
| `LOG_LEVEL` | `debug`、`info`、`notice`（默认）、`warning` 或 `error` |

---

## 故障排除

构建器的日志会说明它为什么无法启动或加入；构建本身的错误在其作业的日志中。

| 您看到的情况 | 要检查的内容 |
|---|---|
| `buildkitd stopped`、`failed to setup UID/GID map` | 用这两个安全选项运行它，或设置 `BUILDKIT_HOST`。在 rootless Podman 下，添加 `--user 0 --privileged` |
| `violates PodSecurity`，没有 pod 启动 | 它的 namespace 不在 **privileged** 级别：为其添加标签，或设置 `builder.buildkitHost` |
| 连接被拒绝，返回 401 | 它的 `RTE_NAME` 或 `RTE_TOKEN` 不是构建器的名称和其凭据的令牌，或加入令牌已用完、过期或被撤销 |
| 连接被拒绝，返回 409 | 已有一个运行器（而不是构建器）使用了它的名称：请设置另一个 `RTE_NAME` |
| `waiting for an admin to approve it` | 在 **设置 > 连接 > 构建器** 中批准它 |
| 推送显示 `unauthorized` | 镜像仓库凭据的用户、密码或令牌：镜像仓库上的 **测试连接** 会检查它们 |
| 推送显示 `x509: certificate signed by unknown authority` | 镜像仓库使用自签名证书：关闭其 **TLS 检查** |
| `server gave HTTP response to HTTPS client` | 镜像仓库以纯 http 应答：镜像仓库只能通过 https 访问 |
| **构建** 显示 `The registry '<name>' is disabled` | 镜像仓库已关闭：在 **连接 > 镜像仓库** 下将其打开 |
| 签名失败，显示 `decrypt` | 签名密钥凭据的密码不是该密钥的密码；镜像已推送，但未签名 |
