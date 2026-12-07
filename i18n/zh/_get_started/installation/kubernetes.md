---
layout: default
title: Kubernetes
parent: 安装
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

使用 Helm chart 安装 AnsibleForms 及其 MySQL 数据库
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Helm chart 会部署 AnsibleForms、MySQL 以及运行其 playbook 的运行器（参见 [values 参考](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)）。 [安装程序](installer.html) 也能根据几个问题安装该 chart，并能升级不是由它安装的 release。同一个 chart 还可以单独安装一个运行器或构建器，供运行在别处的 AnsibleForms 使用（参见 [Kubernetes 上的运行器](#a-runner-on-kubernetes) 和 [Kubernetes 上的构建器](#a-builder-on-kubernetes)）。

---

## 前提条件

开始之前，您需要：

* **Kubernetes 集群**：并已配置 `kubectl` 可以访问它
* **Helm 3**：用于安装和升级 chart
* **存储**：用于动态供给的 StorageClass，或预先创建的 PersistentVolume
* **Ingress 控制器**：仅在您希望通过 ingress 暴露 AnsibleForms 时需要

---

## 1. 获取 chart 的 values

从 chart 仓库或 OCI registry 把 chart 的默认 values 导出到您自己的文件中：

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Chart 仓库</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">OCI registry</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

无需添加仓库：chart 从 GitHub Container Registry 拉取。

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. 配置存储

AnsibleForms 和 MySQL 都把数据存储在持久卷上。请分别设置它们的 StorageClass 和大小：

```yaml
storages:
  server:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
  mysql:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
```

`className` 为空时使用集群的默认 StorageClass。访问模式默认为 `ReadWriteMany`，许多存储类并不提供该模式；单副本时使用 `ReadWriteOnce` 即可。关于预先创建的 PersistentVolume，参见 chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms)。

---

## 3. 设置凭据

AnsibleForms 需要一个管理员账户、一个数据库密码和一个 `ENCRYPTION_SECRET`，后者是加密 AnsibleForms 中所存凭据的密钥。以后要更换该密钥时，在一次启动中把 [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) 设为旧密钥：所有已存储的密钥随后都会用新密钥重新加密。可以通过以下三种方式之一提供它们：

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">在 values 文件中</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">由 chart 生成</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">已有的 Secret</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

在 `my_values.yaml` 中设置它们。chart 会把它们存储在名为 `<release>-secrets` 的 Secret 中：

```yaml
applications:
  server:
    env:
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: a-strong-password
      ENCRYPTION_SECRET: a-random-string-of-32-characters
  mysql:
    password: a-strong-database-password
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="generate" markdown="1" hidden>

让 chart 在首次安装时生成您没有提供的值。之后每次升级都会保留相同的值：

```bash
--set secrets.generate=true
```

这在 Argo CD 或 Flux 中不起作用，因为它们渲染 chart 时无法访问集群。生成的 Secret 在 `helm uninstall` 后仍会保留；请备份它，因为 `ENCRYPTION_SECRET` 无法找回。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

让 chart 指向您自己管理的 Secret，例如通过 External Secrets、Sealed Secrets 或 SOPS 管理。这样 chart 就不会创建任何 Secret：

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

该 Secret 必须包含 `DB_USER`、`DB_PASSWORD`、`ENCRYPTION_SECRET`、`ADMIN_USERNAME` 和 `ADMIN_PASSWORD`。

</div>
</div>

---

## 4. 选择 RTE 镜像

AnsibleForms 7 自身不运行任何 playbook：由运行器来运行（参见[作业如何运行](../run/)）。chart 把一个运行器作为 server pod 中的第二个容器（`containers.rte`）运行，并将它注册为默认运行器 `rte`，因此 playbook 表单无需任何设置即可工作。从 7.3.0 起，应用通过 `127.0.0.1` 连接它并保持一条 WebSocket 连接（`RTE_MODE=inbound`，参见 [模式](../rte/modes.html)）：运行器不获取数据库设置，也不获取加密密钥。chart 的配置种子声明一个包含该令牌和地址、类型为 AnsibleForms 的凭据，以及使用该凭据登录的运行器（inbound 模式）。该运行器是用 Go 编写的 [AnsibleForms 运行器](../rte/runner/)，它在 release 的 namespace 中用某个运行时环境的镜像 `containers.rte.image` 为每个作业单独运行一个 pod，作业结束后即删除。应用通过 socket 发送作业的文件，因此每个作业都从一个干净的容器开始，无需共享卷。chart 会添加 Runner 所需的 ServiceAccount、Role 和 RoleBinding（参见 [Kubernetes 上的运行器](../rte/runner/kubernetes.html#with-helm)），且只有运行器的容器获得它们的令牌，应用永远不会获得。

默认镜像 `ghcr.io/ansibleforms/ansibleforms-rte-full` 包含 ansible 及其 collection，以及 6.5 镜像中已有的 Python 库。需要更多或更少的内容时，请基于三层 RTE 镜像之一（`ansibleforms-rte-base`、`-rte-core` 或 `-rte-full`，参见 [RTE 镜像](../rte/images.html)）构建您自己的镜像，并让 chart 指向它：

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # 作业的 pod 运行的镜像
    podPerJob:
      enabled: true                             # false：Node 运行器，每个作业在它的容器中运行
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**作业中的卷。** 除非 `containers.rte.podPerJob.mounts` 列出了卷，否则作业的 pod 不挂载任何卷：它的 playbook 只能看到作业带来的文件（playbook、它的仓库、它的清单）以及其镜像中的内容。每个条目把运行器容器中的一个路径提供给每个作业的 pod，除非设置 `readWrite`，否则为只读：

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # 在运行器的容器中
          mountPath: /home/node/.ssh         # 在每个作业的 pod 中
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

该路径位于运行器容器的某个卷上：应用的卷（位于 `/app/dist/persistent` 和 `/home/node/.ssh`），或通过 `containers.rte.extraVolumeMounts` 挂载的 `extraVolumes` 中的 Secret 或 ConfigMap。仅为 `ReadWriteOnce` 的 claim 会把每个作业的 pod 固定在运行器 pod 所在的节点上；`ReadWriteMany` 则允许它们在任何节点上运行。

**放置作业。** 从 Runner 7.10.0 起，`containers.rte.podPerJob` 接受用于作业 pod 的 `nodeSelector`、`tolerations`、`affinity`、 `priorityClassName` 和 `resources`，就像 `containers.server` 为服务器 pod 接受它们一样，其中 `resources` 设定应用容器的大小（运行器容器的是 `containers.rte.resources`）。作业的 `resources` 用于作业的两个容器：作业容器及其 init 容器 `agent`；没有它时，它们不请求任何资源，由 namespace 的 LimitRange 为其提供默认值。`nodeSelector` 的值是字符串：数字或布尔值要加引号，如 `zone: '01'`：

```yaml
containers:
  rte:
    podPerJob:
      nodeSelector:
        workload: jobs
      tolerations:
        - key: workload
          operator: Equal
          value: jobs
          effect: NoSchedule
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

`mounts` 中的 `ReadWriteOnce` claim 仍会把作业固定在运行器所在的节点上，该节点也必须满足这些设置（参见 [放置作业的 pod](../rte/runner/kubernetes.html#placing-the-jobs-pods)）。

**Node 运行器。** `containers.rte.podPerJob.enabled: false` 完全像以前一样，直接从 `containers.rte.image` 运行 [Node 运行器](../rte/run.html)：每个作业都在它自己的容器中、在应用的卷上运行，chart 不渲染 ServiceAccount、Role 或 RoleBinding。

**从 Node 运行器升级。** 7.8.0 及之前的 chart 运行的是 Node 运行器。现在作业在各自的 pod 中运行，而不再在运行器的容器中、在应用的卷上运行。如果 playbook 读取该卷上其仓库之外的文件，例如 `/home/node/.ssh` 中的 SSH 密钥或 `/app/dist/persistent` 下的 vars 文件，就需要把它们放进其仓库或镜像中、作为表单的凭据提供，或在 `mounts` 中列出。要保留 Node 运行器，请在升级前设置 `containers.rte.podPerJob.enabled: false`。

应用与运行器之间的令牌，以及签署会话的密钥，会在首次安装时生成到 `<release>-keys` Secret 中，并在每次升级时保留。如果使用您自己的配置种子，请把该凭据和运行器加进去：Helm 在安装后打印的说明会告诉您如何操作（参见 chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms)）。

---

## 5. 安装 chart

使用您的 values 把 chart 安装到单独的 namespace 中：

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

使用 OCI registry 时，chart 请写为 `oci://ghcr.io/ansibleforms/charts/ansibleforms`。在任何无人值守运行的场景中，请用 `--version` 固定 chart 版本，以免新版本被自动安装。

---

## 6. 检查安装

chart 包含一个测试，会同时检查 Web 服务器和数据库连接：

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

当 AnsibleForms 有响应且其数据库接受连接时，测试以 `OK` 结束。

---

## 7. 打开 AnsibleForms

如何访问 AnsibleForms 取决于 server 的暴露方式：

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">端口转发</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

使用默认的 `ClusterIP` service 且没有 ingress 时，集群外部无法访问任何内容。转发一个本地端口来查看：

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

然后打开 `http://127.0.0.1:8080/`。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

设置 `services.server.type: LoadBalancer`（可选择在 `services.server.loadbalancer.ip` 中指定固定地址），然后等待 service 获得地址：

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

启用 ingress，并设置路由到您的 ingress 控制器的主机名：

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) 介绍了 ingress 后面的 TLS，包括 server 上启用 HTTPS 时所需的后端设置。

</div>
</div>

---

## 8. 登录

以管理员用户登录，默认为 `admin`。从 Secret 中读取密码：

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

使用 `secrets.existingSecret` 时，请改为从您自己的 Secret 中读取。

---

## Kubernetes 上的运行器

设置 `runner.enabled` 后，chart 只安装一个运行器：一个为安装在别处（另一个 namespace、另一个集群或虚拟机上）的 AnsibleForms 服务的运行器。它主动连接应用并保持一条 WebSocket 连接（`RTE_MODE=outbound`，参见 [模式](../rte/modes.html)），因此不需要数据库、加密密钥或入站端口。它不渲染应用、MySQL、Service 和 Ingress：

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| 值 | 作用 |
|---|---|
| `runner.enabled` | 只安装运行器：没有应用、MySQL、Service 和 Ingress |
| `runner.appUrl` | 用户打开应用时的地址，如有 `BASE_URL` 也要包含。必填 |
| `runner.name` | 它加入时使用的运行器名称（`RTE_NAME`）。为空时使用 release 名称 |
| `runner.joinToken` | 通过应用的 API 生成的 [加入令牌](../runners/list.html#join-tokens)，首次启动时读取，用于立即批准运行器 |
| `runner.appTlsVerify` | `false` 表示接受应用的自签名证书（`APP_TLS_VERIFY=0`），仅限在可信网络内使用 |
| `containers.rte.podPerJob.enabled` | `true`（默认）运行 [AnsibleForms 运行器](../rte/runner/)，每个作业一个 pod；`false` 运行 Node 运行器 |

没有加入令牌时，运行器会请求加入，并等待管理员在 **连接 > 运行器** 下批准。获批后，它使用自己的 `RTE_TOKEN` 登录，该令牌保存在 `<release>-keys` Secret 中：请让该 Secret 与 release 一起保留。当您选择运行器角色和 Kubernetes 时，[安装程序](installer.html#kubernetes) 也会安装这种 runner 模式。

**每个作业一个 Pod。** 默认情况下，该 Pod 与 server pod 一样运行 AnsibleForms 运行器（`containers.rte.podPerJob.image`）：每个作业从 `containers.rte.image` 在自己的 Pod 中运行，Runner 自己的 Pod 只保留其队列和作业文件的缓存。除非 `containers.rte.podPerJob.mounts` 列出了卷，否则作业不挂载任何卷，并且由 `containers.rte.podPerJob` 而不是 `containers.server` 放置（参见 [放置作业的 pod](../rte/runner/kubernetes.html#placing-the-jobs-pods)）。`containers.rte.podPerJob.enabled: false` 则改为运行 Node 运行器，每个作业在它的 Pod 中运行。从 Node 运行器迁移过来时，其 playbook 的文件需要与 [server pod 的运行器](#4-choose-the-rte-image) 同样的处理。关于 Role 及其余内容，参见 [Kubernetes 上的运行器](../rte/runner/kubernetes.html#with-helm)。

---

## Kubernetes 上的构建器

设置 `builder.enabled` 后，chart 只安装 [RTE 构建器](../rte/builder.html)，它为安装在别处的 AnsibleForms（7.9.0 起）构建其定义的 RTE 镜像，并推送到各自的镜像仓库。它像运行器一样主动连接应用并保持一条 WebSocket 连接，因此不需要数据库、加密密钥或入站端口，只需要能出站访问应用和镜像仓库。它的 pod 需要一个处于 **privileged** Pod Security 级别的 namespace（参见下文 [Pod Security](#pod-security)）：

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| 值 | 作用 |
|---|---|
| `builder.enabled` | 只安装构建器：没有应用、MySQL、运行器、Service 和 Ingress |
| `builder.appUrl` | 用户打开应用时的地址，如有 `BASE_URL` 也要包含（`CONTROLLER_URL`）。必填 |
| `builder.name` | 它加入时使用的构建器名称（`RTE_NAME`）。为空时使用 release 名称 |
| `builder.joinToken` | 通过应用的 API 生成的 [加入令牌](../runners/list.html#join-tokens)，首次启动时读取，用于立即批准构建器 |
| `builder.appTlsVerify` | `false` 表示接受应用的自签名证书（`CONTROLLER_TLS_VERIFY=0`），仅限在可信网络内使用 |
| `builder.token`、`builder.existingTokenSecret` | 它自己的令牌，至少 16 个字符，或保存该令牌的 Secret。为空时生成一次并保存在 `<release>-keys` 中 |
| `builder.buildkitHost` | 用于构建的另一个 BuildKit（`BUILDKIT_HOST`）。为空时使用它自己的 rootless buildkitd |
| `builder.image` | 构建器的镜像 `ghcr.io/ansibleforms/ansibleforms-rte-builder`：请让它与应用的版本保持一致 |
| `builder.resources` | 它的 CPU 和内存：请求 500m 和 1Gi，最多 4 个 CPU 和 8Gi，因为构建在它内部运行 |
| `builder.storage` | 用于其队列、构建文件和 buildkitd 缓存的卷：50Gi、默认存储类、`ReadWriteOnce` |
| `builder.env` | 它的环境变量，例如 `HTTPS_PROXY`、`NO_PROXY`、`NODE_EXTRA_CA_CERTS` 或 `LOG_LEVEL` |

它渲染一个单副本的 Deployment `<release>-builder`、它的卷以及 `<release>-keys` Secret。在 `helm template`、Argo CD 或 Flux 下，请设置 `builder.token` 或 `builder.existingTokenSecret`：在那里 chart 无法读回生成的令牌。 `runner.enabled` 和 `builder.enabled` 不能同时设置：请把运行器和构建器作为两个 release 安装。 [values 参考](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) 列出了其余选项。

没有加入令牌时，构建器会请求加入，并等待管理员在 **连接 > 构建器** 下批准。获批后，它使用自己的 `RTE_TOKEN` 登录：请让 `<release>-keys` Secret 与 release 一起保留。当您选择构建器角色和 Kubernetes 时， [安装程序](installer.html#kubernetes) 也会安装这种 builder 模式。

要检查它，`kubectl logs deploy/<release>-builder` 会显示 `dialing the controller at ...`，应用接纳它之后 pod 会变为 Ready。 `helm test` 检查 `builder.appUrl` 上的应用能否从构建器的 namespace 访问。

### Pod Security

构建器使用它自己的 rootless buildkitd 进行构建，buildkitd 会创建用户命名空间。它的 pod 以 uid 1000 运行，从不以 root 运行，也从不是特权的，但使用以下设置：

| 设置 | 原因 |
|---|---|
| `seccompProfile: Unconfined` | 默认配置文件会拒绝 buildkitd 创建的用户命名空间 |
| `appArmorProfile: Unconfined` | 在启用 AppArmor 的节点上，运行时的 AppArmor 配置文件会拒绝它的挂载。需要 Kubernetes 1.30 或更高版本 |
| `allowPrivilegeEscalation: true` | 只有设置它，newuidmap 和 newgidmap 才能获得其文件权能 |
| `capabilities: drop ALL, add SETUID SETGID` | 正是那些文件权能所需的两个权能，没有其他 |

它们违反 **baseline** 和 **restricted** Pod Security Standards，因此只有 **privileged** 级别的 namespace 才会接纳该 pod；在其他地方，它的 ReplicaSet 会报告 `violates PodSecurity`，且没有 pod 启动。Ubuntu 23.10 或更高版本的节点还会通过 AppArmor 限制非特权用户命名空间：请在运行构建器的节点上设置 `kernel.apparmor_restrict_unprivileged_userns=0`。当 `builder.buildkitHost` 指向一个它能访问的 BuildKit 时，构建器不启动 buildkitd，它的 pod 可以按 **restricted** 的要求运行。

---

## 卸载

`helm uninstall` 会删除 release，但保留其数据，以便再次安装的同一个 release 能找到它们：

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

它会保留 chart 创建的每个 PersistentVolumeClaim、`<release>-keys` Secret，以及由 chart 生成时（`secrets.generate`）的 `<release>-secrets` Secret。把同一个 release 再次安装到同一个 namespace 中时，会原样取回它们：同一个数据库、同一个加密密钥，对于运行器或构建器，还有应用批准它时使用的同一个 `RTE_TOKEN`。这就是默认开启的 `keepOnUninstall`；在安装前把它设为 `false`，`helm uninstall` 就会把它们与其余内容一起删除。

确定数据可以删除后，按以下方式删除保留下来的内容：

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

删除 namespace 也会删除其中的所有内容。StorageClass 回收策略为 `Retain` 的卷，在其 claim 删除后仍作为 PersistentVolume 保留：如有需要，请用 `kubectl delete pv` 删除它。

---

## 后续步骤

chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) 介绍了其余的配置：

* **您自己的数据库**：设置 `mysql.enabled: false`，并让 AnsibleForms 指向已有的 MySQL 服务器
* **来自 ConfigMap 的表单**：通过 ConfigMap 提供基础配置和表单文件
* **ingress 后面的 HTTPS**、资源、节点调度和私有 registry
* **应用旁边的运行器**：其令牌、您自己的运行时环境，或完全不使用

要迁移到更新的版本，请参见 [在 Kubernetes 上升级](../upgrading/kubernetes.html)。
