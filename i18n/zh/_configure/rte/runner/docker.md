---
layout: default
title: Docker 和 Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# Docker 和 Podman 上的 RTE Runner
{: .no_toc }

在容器主机上运行 Runner，其作业在它旁边的容器中运行
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 开始之前

Runner 通过引擎的 API 为每个作业启动一个容器，因此它只需要引擎的套接字，不需要主机的其他任何东西。

1. 为它选一个至少 16 个字符的令牌作为 `RTE_TOKEN`：它加入后，控制器会为它保存该令牌。
2. 可选：准备一个 [加入令牌](../../runners/registration.html#join-tokens)（`afj_...`）作为 `RTE_JOIN_TOKEN`：它在第一次时
   立即批准 Runner。没有加入令牌时，由管理员在 **连接 > 运行器** 下批准它（参见
   [批准 RTE](../../runners/registration.html#approving-an-rte)）。
3. 用 `RTE_NAME` 为它命名：没有名称时，它叫作 `rte-<hostname>-<port>`，会随容器而变化。

每个作业的容器运行 `RTE_IMAGE` 指定的镜像，默认为 `ghcr.io/ansibleforms/ansibleforms-rte-core:7`：主机没有该镜像时
会拉取它。

---

## Docker

挂载 Docker 套接字，并把套接字的组赋予 Runner 的用户（uid 1000），使其可以打开该套接字。

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

`/app/dist/persistent` 上的卷保存它的 spool 和文件缓存：请保留它，这样重启后的 Runner 能从停止处继续读取。
无需任何东西访问出站 Runner：不要发布任何端口。

---

## Docker Compose

与上面相同，但作为服务运行，其状态放在命名卷上。

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

设置 `RTE_ENGINE=podman`，并把 Podman 套接字挂载到 Runner 查找它的位置 `/run/podman/podman.sock`。

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Runner 以 uid 1000 运行，因此该用户必须能够打开套接字。rootless Podman 的套接字位于
`$XDG_RUNTIME_DIR/podman/podman.sock`：请改为挂载它。挂载到其他位置的套接字用 `RTE_ENGINE_SOCKET` 指定。

---

## 入站

入站 Runner 在其 `PORT` 上监听，控制器在那里主动连接它。

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

设置了 `CONTROLLER_URL` 时，它会请求加入，`RTE_URL` 是控制器主动连接的地址。没有 `CONTROLLER_URL` 时，它不发起任何调用：
请在 **连接 > 运行器** 下添加它的运行器，类型为 RTE，模式为 **入站**，如 [入站](../modes.html#inbound) 所示。

---

## 作业中的主机目录

从 7.9.0 起，与 AWX 的“Paths to expose to isolated jobs”类似，`RTE_JOB_MOUNTS` 为每个作业的容器提供主机的目录或文件。

它是以逗号分隔的 `host:container[:ro|rw]` 列表，两个路径都是绝对路径，除非为 `rw` 否则只读，用于保存在主机上的
`ansible.cfg`、角色、集合或 python 包。某个条目有误的 Runner 不会启动，并会指出是哪一个：

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

第一个路径是 Runner 自己的路径。在同一引擎的容器中，它会在第一个作业时找到自己的挂载，并把该路径所在挂载背后的
主机目录交给作业：上例中即 `af-runner` 卷的目录。直接在主机上运行时（如 [二进制文件](#the-binary)），
Runner 的路径就是主机的路径。

在 Runner 上设置了 `PYTHONPATH` 时，它也会传给每个作业，用于以这种方式挂载的 python 包。在 Kubernetes 上，同一设置
改为挂载 Runner 的 pod 的卷（参见 [作业中的 Runner 卷](kubernetes.html#the-runners-volumes-in-the-jobs)）。

---

## 二进制文件

[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) 的每个版本都有适用于 amd64 和 arm64 的 Linux 静态二进制文件。

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

它从环境中读取相同的 [设置](settings.html)，并且仍在容器中运行每个作业，因此主机需要 Docker 或 Podman，
二进制文件的用户需要能访问套接字。它会把自己复制到每个作业的容器中。其 spool 和文件缓存默认位于
`/app/dist/persistent` 下的目录：在主机上，请把 `RTE_SPOOL_PATH` 和 `RTE_CACHE_PATH` 指向您自己的目录。

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` 打印其版本，`ansibleforms-rte-runner health` 检查正在运行的 Runner 是否在其 `PORT` 上监听。
