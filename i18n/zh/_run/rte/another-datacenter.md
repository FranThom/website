---
layout: default
title: 另一个数据中心
parent: AnsibleForms 运行器
nav_order: 6
translated_from: d5b9dd3a9ee230f5206fa2cec9a3b4f8e266471e
---

# 位于另一个数据中心的运行器
{: .no_toc }

操作手册：从第二个数据中心的一台裸主机到它的第一个作业
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

面向管理员：当第二个数据中心的受管主机应由该数据中心内的运行器访问，而不是由第一个数据中心访问时。

{: .note }
> **简便的方法。** [安装程序](../installation/installer.html#a-runner) 只需在运行器主机上运行一条命令，就能完成下面的所有步骤：
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> 加上 `--join afj_...` 即可立即获得批准。本操作手册借助 Docker 或 Podman 手动完成同样的工作，便于您了解每个部分，并根据您的数据中心进行调整。

---

## 最终结果

控制器、其 worker 和数据库保持原位，位于数据中心 1。数据中心 2 新增一台主机，以出站模式运行[AnsibleForms 运行器](runner/)（`RTE_MODE=outbound`，参见 [模式](modes.html#outbound)）：它通过HTTPS 连接控制器并保持一个打开的 WebSocket，作为独立的运行器加入，并将指定它的表单的每个作业放在一个全新的专用容器中，针对数据中心 2 的受管主机运行。

| 位置 | 在那里运行的内容 | 与谁通信 |
|---|---|---|
| 数据中心 1 | 控制器节点、worker、数据库（与现在相同） | 没有新的通信：它在通常的 HTTPS 地址上接收运行器的套接字 |
| 数据中心 2，运行器主机 | Docker 或 Podman，以及运行器容器 | 通过 HTTPS 访问位于 `CONTROLLER_URL` 的控制器，以及本机上引擎的套接字 |
| 数据中心 2，作业的容器 | 每个作业一个，由 [运行时环境](../runtime-environments.html) 的镜像创建，作业结束时删除 | 数据中心 2 的受管主机 |

运行器不持有数据库凭据，也没有 `ENCRYPTION_SECRET`，只有它自己的令牌。没有任何东西连接它，因此它不需要开放端口、DNS 名称或证书。控制器随每个作业发送密封的 playbook、清单和作业的凭据（`RTE_FILES=transfer`，默认值），因此主机不需要它们的副本，也不需要共享磁盘。

除非另有说明，下面的每条命令都在运行器主机上以具有 `sudo` 权限的用户运行。整个过程大约需要 20 分钟。

---

## 0. 开始之前

收集以下信息：

| 内容 | 来源 |
|---|---|
| 控制器的地址 | `CONTROLLER_URL`：用户在浏览器中打开的地址，例如 `https://forms.example.com`，如有基础路径也要包括 |
| 控制器的证书 | 由公共 CA 签发、由私有 CA 签发（您需要其证书，见第 5 步）或自签名 |
| 代理 | 此数据中心访问数据中心 1 所用的 `HTTPS_PROXY`（如果有） |
| 运行器的名称 | 它在 **连接 > 运行器** 下的名称，表单用 `runner:` 引用它，例如 `rte-dc2`：字母、数字和 `_ . : @ -` |
| 加入令牌 | 可选：[加入令牌](../runners/list.html#join-tokens)（`afj_...`）可以立即批准运行器。没有它时，由管理员批准（第 8 步） |
| ssh 登录 | **连接 > 凭据** 下的一个 SSH 凭据，带有 playbook 登录所用的密钥（第 3 步） |
| 镜像 | 这台主机从哪里获取镜像：`ghcr.io`、您自己的镜像仓库，或带过来的文件（第 4 步） |

请使用 7.9.0 或更高版本的控制器：从该版本起，由它为每个作业选择镜像（参见 [每个作业的镜像](job-image.html)）。要为这一个运行器生成加入令牌，管理员需调用一次 API（参见 [加入令牌](../runners/list.html#join-tokens)）：

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. 准备主机

运行器通过引擎的套接字为每个作业启动一个容器，因此主机只需要容器引擎，不需要其他任何东西。

| 需求 | 原因 |
|---|---|
| **x86_64**（amd64）或 **aarch64**（arm64）上的 Linux | 运行器的镜像和 RTE 镜像都同时发布这两种版本 |
| 2 个 CPU 和 4 GB 内存，或更多 | 最多可同时运行 [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) 个作业（10 个），每个都是一个带有其分支进程的容器：请按此确定规格 |
| 20 GB 可用磁盘 | `-rte-full` 镜像约 3.3 GB，更新期间还要再加一个新镜像，另外还有控制器发来的作业文件和作业的容器 |
| Docker，或启用了套接字的 Podman | 运行器通过它启动作业的容器 |
| 由 NTP 同步的时间 | 作业的时间会与控制器的时间进行比较 |

主机上不需要 Python 和 ansible：它们在运行时环境的镜像中，而运行器是一个 Go 二进制文件。

**Docker**，在 Ubuntu 或 Debian 上（其他发行版：[docs.docker.com/engine/install](https://docs.docker.com/engine/install/)）：

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**，在 RHEL、Rocky 或 Alma Linux 上，并启用运行器与之通信的套接字：

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

使用 Podman 时，请在下面的每条命令中将 `docker` 换成 `sudo podman`，将 `docker compose` 换成 `sudo podman-compose`：运行器通过 `/run/podman/podman.sock` 使用 root 的 Podman，因此使用的是 root 的 Podman 所持有的镜像。第 6 步说明了其他变化。

---

## 2. 网络和防火墙

运行器及其作业自己打开每一个连接。外部没有任何东西会访问这台主机：

| 从 | 到 | 端口 | 原因 |
|---|---|---|---|
| 运行器的容器 | 控制器，位于 `CONTROLLER_URL`（如设置了 `HTTPS_PROXY` 则经过它） | 控制器的端口，大多数代理之后为 `443` | 作业、作业文件及其输出所经过的套接字 |
| 作业的容器，经由主机 | 数据中心 2 的受管主机 | ssh（`22`）、WinRM、它们的 API | playbook 从这里运行 |
| 主机上的 Docker 或 Podman | `ghcr.io`，或您自己的镜像仓库 | `443` | 用于拉取镜像，除非镜像来自文件（第 4 步） |

不要为运行器开放任何入站端口。其 `PORT`（`8000`）只提供 `/live` 和 `/ready`，供本机上的探针使用。拉取镜像由引擎自己完成，而不是运行器：拉取所用的代理应在 Docker 或 Podman 上设置，而不是在运行器的设置中。

运行器以 WebSocket 方式连接加上 `/api/v2/rte/socket` 的 `CONTROLLER_URL`。控制器前面的反向代理必须为该路径转发协议升级（参见 [运行器 WebSocket](../production/reverse-proxy.html#runner-websockets)）。在这里检查控制器是否应答：

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. 文件夹

所有内容都放在 `/opt/af-rte` 下。运行器以用户 `node`（uid 1000）运行，因此其数据归该 uid 所有：

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| 文件夹 | 在运行器中 | 保存的内容 |
|---|---|---|
| `data/` | `/app/dist/persistent` | spool（`rte-spool`：每个作业的输出和结束状态，直到控制器保存它们）、控制器发来的作业文件（`rte-files`）、私有 CA |
| `data/ssh/` | 每个作业中的 `/home/node/.ssh` | playbook 的 `known_hosts`，以及它们使用的密钥文件（如果有） |
| `data/ansible/` | 每个作业中的 `/etc/ansible/roles` 和 `/etc/ansible/collections` | 您自己的角色和集合，以挂载而非打包进镜像的方式提供 |

请将 `data/` 保留在主机上：重启后的运行器仍会发送控制器尚未保存的内容，并保留其作业文件缓存。作业通过 [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs) 获得 `ssh` 和 `ansible` 文件夹，它在第 5 步中设置。

**ssh 密钥。** 作业的容器启动时是空的，因此密钥随作业一起到达：在表单的 `ansibleCredentials` 中指定一个用 **私钥** 登录的SSH 凭据，它只会到达该作业的 playbook（参见[SSH 凭据的私钥](../credentials/types.html#an-ssh-credentials-private-key)）。将其公钥部分提供给受管主机，并在这里保存它们的主机密钥，使 ssh 信任它们：

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

像 Node 运行器那样以文件形式保存的密钥也放在 `data/ssh/` 中，每个作业都会在 `~/.ssh` 中找到它：

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

然后将所有内容交给 uid 1000，并使密钥只有其所有者可读：

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. 镜像

主机需要两个镜像：运行器自己的镜像，以及其作业运行所在的运行时环境。

| 镜像 | 它是什么 |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | 运行器：Alpine 上的一个 Go 二进制文件，不含 python 和 ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | 运行时环境：python、ansible-core 以及 playbook 使用的集合（参见 [其中包含什么](images.html)） |

在每个作业之前，只有当主机缺少作业的镜像时，运行器才会让引擎拉取它：主机上已有的镜像会按原样使用。作业的镜像是其表单指定的镜像，否则是其运行器页面上的 **默认镜像**，再否则是运行器的 `RTE_IMAGE`（第 5 步）。

### 选项 A：官方镜像
{: .no_toc }

两者都位于 GitHub Container Registry 上，公开可用，无需登录。请使用与数据中心 1 相同的运行时环境。`:7` 跟随最新的 7 版本，与控制器的 `:7` 一致：

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

无法访问互联网的主机可以从能访问的主机获取这两个镜像，打包在一个文件中：

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

同样加载数据中心 2 的表单指定的每个镜像：表单的 `rte-core` 是 `ghcr.io/ansibleforms/ansibleforms-rte-core:7`，如果主机缺少作业的镜像而引擎又无法拉取，作业就会失败。或者用 `docker tag` 和 `docker push` 将镜像推送一次到您自己的镜像仓库，并在后续步骤中使用这些名称。

### 选项 B：您自己的运行时环境
{: .no_toc }

当数据中心 2 的 playbook 需要官方镜像中没有的集合或 python 库时（例如用于此数据中心vCenter 的 VMware 相关内容），请构建一个运行时环境，并将其推送到这台主机能访问的镜像仓库。有两种方式：

| 方式 | 做法 | 作业如何获得它 |
|---|---|---|
| 在设计器中 | 在 **运行时环境** 下描述它；[构建器](builder.html) 构建它并推送到 [镜像仓库](../registries.html) | 表单用 `executionEnvironment` 指定它，或由运行器页面的 **默认镜像** 指定。运行器使用随作业密封发送的镜像仓库登录信息拉取它 |
| Dockerfile | 如下所示基于 `ansibleforms-rte-core:7` 构建，并推送到您自己的镜像仓库 | 将其名称设为 `RTE_IMAGE`（第 5 步），用于此运行器上所有表单未指定镜像的作业 |

一个包含此数据中心的集合和 python 库的 Dockerfile：

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

运行器拉取 `RTE_IMAGE` 时不使用自己的登录信息：对于私有镜像仓库，请在这台主机上执行一次 `docker login` 和 `docker pull`，每次重新构建后再执行一次。离线时，像选项 A 一样使用 `docker save` 和 `docker load`。其余内容参见 [在设计器中](designer.html) 和[私有镜像](job-image.html#private-images)。

---

## 5. 设置

为它生成一个新的 [`RTE_TOKEN`](runner/settings.html#the-controller)，至少 16 个字符。它就是这个运行器的密码：控制器将其保存在该运行器的 AnsibleForms 凭据中，并用它密封每个作业的密钥。

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| 变量 | 含义 |
|---|---|
| `RTE_MODE` | `outbound`，默认值：运行器主动连接控制器 |
| `CONTROLLER_URL` | 控制器的地址，`http://` 或 `https://`，如有基础路径也要包括 |
| `RTE_NAME` | 其运行器的名称。未设置时：`rte-<hostname>-<port>`，它会随容器变化 |
| `RTE_TOKEN` | 它自己的令牌，至少 16 个字符。请妥善保存：此后运行器都用它登录 |
| `RTE_JOIN_TOKEN` | 可选：加入令牌，仅在其运行器尚不存在或正在等待批准时使用 |
| `RTE_IMAGE` | 表单和运行器页面都未指定镜像时作业使用的镜像。未设置时：`ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | 作业可以指定的镜像的模式，以逗号分隔。为空时：控制器发送的任何镜像 |
| `RTE_JOB_MOUNTS` | 每个作业都获得的文件夹，格式为 `runner path:job path`，除非带 `:rw`，否则为只读。运行器会找到其自身路径背后的主机文件夹 |

当网络需要时，添加以下变量：

| 变量 | 何时需要 |
|---|---|
| `HTTPS_PROXY`、`NO_PROXY` | 运行器通过代理访问控制器：`HTTPS_PROXY=http://proxy.dc2.example.com:3128`。列在 `NO_PROXY` 中的主机（以逗号分隔，域名写作 `.example.com`）会直接连接 |
| `NODE_EXTRA_CA_CERTS` | 控制器的证书来自私有 CA：将 CA 的证书放到 `/opt/af-rte/data/certificates/ca.pem`，并设置 `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` 接受控制器的任何证书，包括自签名证书。仅限在一个受信任的网络内部使用：优先使用 `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | 默认为 `notice`，排查问题时用 `debug`，想要更少输出时用 `warning` 或 `error` |

运行器读取的所有设置都在 [设置](runner/settings.html) 中。`RTE_MAX_JOBS`、`RTE_CACHE_MB` 和 `RTE_FILES` 也可以稍后在其运行器页面上设置，其 **默认镜像** 也是如此：那里的值优先于变量（参见[设置选项卡](../runners/runner-page.html#the-settings-tab)）。

---

## 6. 启动

compose 文件将整个定义与设置放在一起。运行器获得 Docker 的套接字，以及打开它所需的组：

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

重启后 Docker 会再次启动它（`unless-stopped`），镜像会用 `ansibleforms-rte-runner health` 检查自身。该套接字赋予运行器在这台主机上的 Docker 权限：请像对待控制器的容器一样谨慎对待运行器的容器。

使用 Podman 时，使用同一个文件并做以下修改（参见 [Podman](runner/docker.html#podman)）：

- 在 `runner.env` 中设置 `RTE_ENGINE=podman`
- 用 `/run/podman/podman.sock:/run/podman/podman.sock` 代替 Docker 的套接字
- `DOCKER_GID` 取自 `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`：Podman 没有守护进程在重启后启动它
- SELinux 处于强制模式时：在 `./data` 上加 `:Z`，并为套接字设置 `security_opt: [label=disable]`

不使用 compose 时，用一条命令运行同样的容器：

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. 在主机上检查

容器的状态、日志和就绪状态可以说明运行器是否已连上控制器：

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

日志显示运行器启动、连接控制器并建立连接，每行都以时间开头：

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

没有加入令牌时，还会多一行说明它正在等待，并附上其令牌的指纹。请记下该指纹：`warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`。

在套接字打开之前，`/ready` 返回 `503` 和 `not connected to the controller`。健康检查只能说明进程在监听。

---

## 8. 批准

没有加入令牌时，运行器会请求加入：**连接 > 运行器** 会在列表上方显示一条橙色提示，**1 个运行器等待批准**。打开它，核对 **指纹** 与运行器日志中的指纹一致，并且 **模式** 显示为出站，然后点击 **批准**（参见 [批准运行器](../runners/list.html#approving-a-runner)）。24 小时内无人处理的请求会被删除，运行器下次连接控制器时会再次请求。

使用加入令牌时，运行器会立即获得批准，其描述中会注明该加入令牌。无论哪种方式，控制器都会将运行器的令牌保存在一个新的 AnsibleForms 凭据 `rte-dc2-rte` 中，此后运行器都使用自己的 `RTE_TOKEN` 登录：`RTE_JOIN_TOKEN` 不再使用，您可以将其从 `runner.env` 中删除。

---

## 9. 在 AnsibleForms 中检查

运行器在 **连接 > 运行器** 下的条目会显示它是否已连接，以及其作业在哪些镜像中运行：

1. **连接 > 运行器** 列出运行器 `rte-dc2`，类型为 AnsibleForms。打开 **列 > 连接**，即可在列表中看到 **已连接**
2. 打开它。其 **设置** 选项卡显示 **模式** 为出站，**连接** 标记为 **已连接**；悬停时会显示持有该套接字的控制器节点、运行器的版本以及其正在运行的作业数量
3. 在同一选项卡上，**默认镜像** 保持为 **自身镜像 (RTE_IMAGE)**，或为此运行器的作业指定另一个镜像
4. 点击 **测试连接**：显示 **运行器连接正常**。它不调用任何东西：它读取哪个控制器节点持有运行器的套接字（`runner_leases`），并检查运行器连接时使用的协议约定
5. 为它添加描述，例如 *Datacenter 2*
6. 将 **默认** 保留在数据中心 1 的运行器上，除非所有没有 `runner:` 的 playbook 表单都应该在数据中心 2 运行

**状态** 页面会在其他运行器旁边列出新的运行器及其版本。

---

## 10. 第一个作业

用一个不做任何更改的 playbook 验证整个链路。像在数据中心 1 中一样，将 `ping-dc2.yaml` 添加到控制器的 playbook 中：

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

然后在设计器中添加一个表单，指定新的运行器以及第 3 步的 SSH 凭据：

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

启动它。输出以 `ok: [Running on runner rte-dc2 (outbound)]` 开头，每台主机都显示 `pong`，作业以成功结束；其页面显示它运行所用的 **镜像**。运行期间，在主机上执行 `docker ps --filter label=ansibleforms.job` 会列出该作业的容器，作业结束后运行器会删除该容器。

控制器随作业发送 playbook 文件夹和清单，运行器按哈希保存它们，因此未改变的文件夹永远不会发送两次。大于 [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB)（默认512）的文件夹不会被发送：作业会失败并说明原因。

---

## 11. 将表单发给它

表单在其指定的运行器上运行，因此请在数据中心 2 的每个表单中添加同样的一行，如有需要，再加上其运行时环境：

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: a runtime environment of the Designer (step 4, option B)
```

默认运行器和其他运行器类型参见 [运行器](../runners.html)。

---

## 出现故障时

运行器将 `notice` 及以上级别的内容写入 `docker logs`，包括失败的连接及其原因，只要问题持续，每 5 分钟会重复一次。要查看更多内容，请在 `runner.env` 中设置 `LOG_LEVEL=debug`，然后再次运行 `docker compose up -d`。

| 您看到的内容 | 位置 | 处理方法 |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `runner.env` 中缺少 `RTE_TOKEN` 或其太短 |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | 在 `runner.env` 中设置 `CONTROLLER_URL` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` 必须以 `https://`（或 `http://`）开头 |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | `RTE_JOB_MOUNTS` 的每一项都是 `runner path:job path`，可选地加上 `:ro` 或 `:rw` |
| `cannot reach the controller at wss://...: the name ... does not resolve`、`nothing listens at ...`、`the network did not get through ...` | `docker logs` | 检查第 2 步的网络：从这台主机 `curl` 控制器，检查其 DNS 名称和代理（`HTTPS_PROXY`、`NO_PROXY`） |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | 用 `NODE_EXTRA_CA_CERTS` 指定私有 CA（第 5 步） |
| `no runner socket at this address (HTTP 404 ...)`，或 `the socket was not let through (HTTP 400 ...)` | `docker logs` | 反向代理没有转发 `/api/v2/rte/socket` 上的 WebSocket，或者 `CONTROLLER_URL` 缺少控制器的基础路径 |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | 在 `HTTPS_PROXY` 中提供它们：`http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | 已存在使用另一个令牌的运行器 `rte-dc2`：请将该令牌（其凭据的密码）提供给运行器，或删除该运行器，让它请求加入。或者加入令牌未知、已吊销、已过期或已用完：生成新的加入令牌，或删除 `RTE_JOIN_TOKEN` 并批准该运行器（第 8 步） |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | 运行器 `rte-dc2` 已存在且已获批准，加入令牌无法为它提供新令牌：请使用其凭据中的令牌，或请管理员修改它 |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | 出现在拒绝之后。修复原因后，执行 `docker restart af-runner-dc2`，而不必等待 |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | 批准它（第 8 步）。它已连接，但在此之前不接收作业 |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | 控制器和运行器运行的版本使用不同的 [协议约定](images.html#the-contract)：将运行器更新到控制器的版本（参见“更新”） |
| **未连接**，或 **测试连接** 显示 *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | 控制器 | 没有任何控制器节点持有其套接字：运行器已停止，或无法访问控制器。请查看其 `docker logs` |
| 作业等待后失败，显示 *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | 作业的输出 | 作业等待期间运行器没有连接 |
| `[ERROR]: the job's container could not start: ... permission denied` | 作业的输出 | 运行器无法打开引擎的套接字：将套接字的组赋予它（`DOCKER_GID`，第 6 步） |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | 作业的输出 | 引擎无法访问镜像仓库：在主机上加载镜像（第 4 步）、设置引擎的代理，或登录镜像仓库 |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | 作业的输出 | 为该镜像在 `RTE_IMAGES_ALLOWED` 中添加一个模式，或指定一个允许的镜像 |
| `[ERROR]: Failed to get ansible credentials` | 作业的输出 | 表单的 `ansibleCredentials` 指定的凭据不存在，或用户无权使用 |
| 受管主机显示 `UNREACHABLE` | 作业的输出 | 从这台主机检查 ssh：主机上凭据的密钥、`data/ssh` 中的 `known_hosts`（第 3 步），以及通往主机的防火墙 |

在控制器一侧，被拒绝的运行器会在控制器日志中显示为 `Refused a runner socket from <address>: <why>`。

---

## 更新

当控制器升级到新版本时，也要在这台主机上跟进。在此期间，使用相同协议约定的运行器会继续工作；当某个版本修改了协议约定时，其发行说明会指出这一点（参见 [协议约定](images.html#the-contract)）。在 `compose.yml` 和 `RTE_IMAGE` 中使用 `:7` 时：

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

在此期间，正在运行的作业会在其容器中继续运行：具有相同主机名的新运行器容器会找到它并重新跟踪它（`job <n>'s container is still there: following it again`）。离线时，在 `docker compose up -d` 之前先 `docker load` 新镜像（第 4 步）。每个版本也要重新构建您自己的运行时环境：在设计器中点击 **重新构建**，或再次执行 `docker build` 和 `docker push`。

---

## 回退

停止运行器，并删除其作业留下的容器（如果有）：

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

套接字关闭后，运行器会立即显示 **未连接**：不再有任何控制器节点持有其套接字（`runner_leases`）。没有关闭套接字就消失的主机，会在控制器节点在套接字上收不到任何消息后约一分钟内显示 **未连接**。运行器会保留：通过套接字加入的运行器永远不会被自动删除。请在 **连接 > 运行器** 下删除它，并在 **连接 > 凭据** 下删除其凭据 `rte-dc2-rte`。请先从引用它的表单中删除 `runner:` 行：在此之前，这些表单的作业会等待该运行器，最长为`RTE_QUEUE_MINUTES`，然后失败。

---

## 扩充数据中心 2 的容量

在数据中心 2 的更多主机上重复第 1 到第 9 步，每台主机都使用自己的 `RTE_NAME` 和 `RTE_TOKEN`，例如 `rte-dc2-b`：每个都作为独立的运行器加入，并在自己的引擎上最多运行 [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) 个作业。表单用`runner:` 选择其中一个。两个使用相同 `RTE_NAME` 的运行器不会分担工作：第二个会从第一个那里接管套接字（参见[多个运行器](several.html#several-runners)）。

---

## 仍在使用 Node 运行器

在 AnsibleForms 运行器出现之前，本操作手册设置的是 Node 运行器：即用 `rte.env` 启动的 `ansibleforms-rte-full:7` 镜像本身，其 playbook 在该容器内运行。它在整个 7.x 中都可用，并将在 8.0 中移除：[Node 运行器](run.html) 对其有说明。

要迁移这样的主机，请等到它上面没有 playbook 运行，在 `/opt/af-rte` 中用 `docker compose down` 停止它，然后在同一文件夹中按照第 4到第 7 步操作，并使用其 `rte.env` 中的 `RTE_NAME` 和 `RTE_TOKEN`：运行器会保留其条目，无需重新批准。仍处于数据库模式的 Node 运行器要先迁移到出站模式，如 [数据库（已弃用）](modes.html#database-deprecated) 所示。
