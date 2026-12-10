---
layout: default
title: Kubernetes
parent: AnsibleForms 运行器
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Kubernetes 上的运行器
{: .no_toc }

在集群中运行 Runner，每个作业在自己的 pod 中
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 它如何运行

在 Kubernetes 上，每个作业都是 Runner 所在 namespace（或 `RTE_NAMESPACE` 指定的 namespace）中的一个 pod。Runner 通过 Kubernetes API 创建作业的 pod，把作业写入 pod 的 stdin，并从其日志中读取作业的行。一个 init 容器从 Runner 自己的镜像（`RTE_RUNNER_IMAGE`，默认为 Runner 自身版本的镜像）复制 Runner 的二进制文件，由作业的 `RTE_IMAGE` 容器运行它。在 pod 中，Runner 在没有 `RTE_ENGINE` 时选择 `kubernetes` 引擎。

从 Runner 7.10.0 起，暂停或恢复也通过 pod 的 stdin 传递，pod 会保持其打开；不需要新的权限。由更早版本的 Runner 启动的作业已关闭其 pod 的 stdin，因此升级后无法暂停：它继续运行，暂停会被记录到日志。

从 Runner 7.9.0 起，作业的 pod 符合 restricted Pod Security Standard：它们以 uid 和 gid 1000、非 root 身份运行，使用 `RuntimeDefault` seccomp 配置文件，禁止权限提升并丢弃所有能力。强制执行该标准的 namespace 会接受它们。

---

## 使用 Helm

AnsibleForms chart 默认运行 Runner，作为服务器 pod 的运行器，也在其 [运行器模式](../../installation/kubernetes.html#a-runner-on-kubernetes) 中运行。

| 值 | 作用 |
|---|---|
| `containers.rte.podPerJob.enabled` | `true`（默认）运行 Runner，每个作业在自己的 pod 中；`false` 运行 Node 运行器 |
| `containers.rte.podPerJob.image` | Runner 的镜像 `ghcr.io/ansibleforms/ansibleforms-rte-runner`，版本与应用相同 |
| `containers.rte.podPerJob.mounts` | Runner 的卷在每个作业 pod 中的路径：`path`、`mountPath`、`readWrite`（`RTE_JOB_MOUNTS`） |
| `containers.rte.podPerJob.nodeSelector`、`tolerations`、`affinity`、`priorityClassName` | 作业的 pod 在哪里运行，如 [放置作业的 pod](#placing-the-jobs-pods) 所述（`RTE_JOB_NODE_SELECTOR`、`RTE_JOB_TOLERATIONS`、`RTE_JOB_AFFINITY`、`RTE_JOB_PRIORITY_CLASS_NAME`） |
| `containers.rte.podPerJob.resources` | 作业容器及其 init 容器 `agent` 的 requests 和 limits（`RTE_JOB_RESOURCES`） |
| `containers.rte.podPerJob.attachRetrySeconds`、`attachBackoffSeconds` | 作业 pod 的 attach 被重试多长时间，以及两次尝试之间的最长等待时间，参见 [刚加入的节点上的作业](#a-job-on-a-node-just-added)（`RTE_JOB_ATTACH_RETRY_SECONDS`、`RTE_JOB_ATTACH_BACKOFF_SECONDS`） |
| `containers.rte.image` | 作业的 pod 运行的镜像，即 Runner 的 `RTE_IMAGE` |

完整安装，即应用及其 MySQL，会在服务器 pod 中、应用旁边运行 Runner，无需再做任何设置：

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

运行器模式只安装 Runner，它会主动连接安装在其他位置的应用并加入：

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

`mounts` 的每个条目都是 `RTE_JOB_MOUNTS` 的一个条目，如 [作业中的 Runner 卷](#the-runners-volumes-in-the-jobs) 所述：

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

除非 `containers.server.serviceAccountName` 指定了一个，chart 会添加 ServiceAccount `<release>-rte`，以及下文的 [Role](#the-role) 及其 RoleBinding。在服务器 pod 中，只有 Runner 的容器获得服务账号的令牌，应用从不获得。作业的pod 使用 release 的 `imagePullSecrets`。chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) 中有其余内容。

**它带来什么。** 每个作业都从一个干净的容器开始，从 7.9.0 起，表单可以指定其作业运行的镜像（`executionEnvironment`）。除非 `mounts` 列出了卷，否则作业的 pod 不挂载任何卷：其 playbook 只能看到作业带来的文件和其镜像中的内容。卷中的 SSH 密钥或变量文件通过 `mounts` 提供给它，或放在镜像或表单的凭据中。

**从 Node 运行器升级。** 7.8.0 及以前的 chart 运行 Node 运行器，每个作业都在其容器中、在应用的卷上运行。在其仓库之外从该卷读取文件的 playbook，需要把这些文件放进其仓库或镜像，或在 `mounts` 中列出。升级前设置 `containers.rte.podPerJob.enabled: false` 可保留 Node 运行器。

---

## Role

不使用 Helm 时，请自行应用 Role：Runner 的服务账号需要它来操作其作业所在 namespace 中的 pod。

| 资源 | 动词 | 用途 |
|---|---|---|
| `pods` | create, get, list, patch, delete | 创建作业的 pod、跟踪它、停止它（降低其截止时间）、删除它 |
| `pods/log` | get | 读取作业的行 |
| `pods/attach` | create, get | 把作业及其暂停和恢复写入 pod 的 stdin |
| `persistentvolumeclaims` | get | 为 `RTE_JOB_MOUNTS` 读取 claim 的访问模式（它自己的 pod 通过 `pods` get 读取） |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) 创建服务账号 `af-runner`、该 Role 及其绑定。请在 Runner 及其作业 pod 所在的 namespace 中应用它：

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Runner 的 pod

不使用 Helm 时，以 `serviceAccountName: af-runner` 运行 Runner 的 pod，其令牌放在 secret 中，其状态放在卷上。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: af-runner
spec:
  replicas: 1
  selector:
    matchLabels: { app: af-runner }
  template:
    metadata:
      labels: { app: af-runner }
    spec:
      serviceAccountName: af-runner
      securityContext: { fsGroup: 1000 }   # the Runner's user, uid 1000, writes the volume
      containers:
        - name: runner
          image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
          env:
            - { name: CONTROLLER_URL, value: https://forms.example.com }
            - { name: RTE_NAME, value: runner-1 }
            - name: RTE_TOKEN
              valueFrom: { secretKeyRef: { name: af-runner, key: token } }
          ports:
            - containerPort: 8000
          livenessProbe:
            httpGet: { path: /live, port: 8000 }
          readinessProbe:
            httpGet: { path: /ready, port: 8000 }
          volumeMounts:
            - { name: state, mountPath: /app/dist/persistent }
      volumes:
        - name: state
          persistentVolumeClaim: { claimName: af-runner }
```

claim `af-runner` 需由您创建。该卷保存 spool 和文件缓存，因此重启后的 Runner 能找到其作业的 pod 并从停止处继续读取。私有镜像使用 `RTE_IMAGE_PULL_SECRETS`，即作业的镜像拉取 secret 的名称，以逗号分隔。

---

## 作业中的 Runner 卷

从 7.9.0 起，`RTE_JOB_MOUNTS` 为每个作业的 pod 提供 Runner 自己的卷中的路径，就像在 [Docker](docker.html#host-folders-in-the-jobs) 上提供主机目录一样。它接受相同的 `runner:job[:ro|rw]` 条目，第一个路径位于 Runner 的 pod 的某个卷上。每个作业的 pod 在第二个路径挂载该卷，对于 Runner 挂载点之下的目录使用 subPath，除非为 `rw` 否则只读。还要把 Runner 自己的 pod 名称告诉它：

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner 在第一个作业时读取一次自己的 pod（`POD_NAME`，否则为其主机名）及其卷的 claim。卷可以是persistentVolumeClaim、secret 或 configMap，每个作业的 pod 得到什么取决于卷的类型：

| 卷 | 作业的 pod 得到什么 |
|---|---|
| 仅 `ReadWriteOnce` 的 claim | 该 claim，pod 通过必需的节点亲和性固定到 Runner 所在的节点 |
| `ReadWriteMany` 或 `ReadOnlyMany` 的 claim | 该 claim，可在任意节点上 |
| secret 或 configMap | 与 Runner 的 pod 相同的 secret 或 configMap |

Runner 的 `fsGroup` 会随卷一起传给作业的 pod，使其文件的读取方式与 Runner 相同。pod 只能挂载其自身 namespace 中的卷，因此使用 `RTE_JOB_MOUNTS` 时，作业的 pod 留在 Runner 的 namespace 中：`RTE_NAMESPACE` 指定了其他 namespace 的 Runner 不会启动。

`ReadWriteOncePod` claim、emptyDir、hostPath 或带有 subPathExpr 的挂载无法共享，作业会失败并说明原因。

---

## 放置作业的 pod

从 Runner 7.10.0 起，五个变量决定作业的 pod 放在哪里并设定其容器的大小，作用与 pod 自身的 `nodeSelector`、`tolerations`、 `affinity`、`priorityClassName` 和 `resources` 相同。优先级类是一个普通名称，其余变量以 JSON 形式保存其名称所指的 Kubernetes 字段，未设置时 pod 中不包含该字段：

| 变量 | pod 的字段 |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`，一个由字符串组成的 JSON 对象 |
| `RTE_JOB_TOLERATIONS` | `tolerations`，一个由对象组成的 JSON 数组 |
| `RTE_JOB_AFFINITY` | `affinity`，一个 JSON 对象 |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`，一个普通名称 |
| `RTE_JOB_RESOURCES` | 作业容器及其 init 容器 `agent` 的 `resources`，一个由 `requests` 和 `limits` 组成的 JSON 对象 |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

不是对应形状的 JSON 的值，或 `RTE_JOB_RESOURCES` 中不是合法数量的值（`2 GB`），会让 Runner 在启动时停止，并指出该变量。Kubernetes 拒绝的字段会使作业失败，并给出 API 的消息。`RTE_JOB_RESOURCES` 也会用于 init 容器 `agent`，这样其 ResourceQuota 要求 requests 或 limits 的 namespace 才会接受该 pod；没有它时，作业的容器不请求任何资源，由 namespace 的 LimitRange 为其提供默认值。

`RTE_JOB_MOUNTS` 的 ReadWriteOnce claim 仍会把作业的 pod 固定到 Runner 所在的节点：该节点会被加入 `RTE_JOB_AFFINITY` 的每个必需节点条件中。这时 Runner 所在的节点必须满足 nodeSelector 和亲和性，且其 taint 必须被容忍：否则作业的 pod 会一直处于 Pending，每个作业在 10 分钟后以 `it did not start in 10m0s` 失败，后接调度器给出的原因（`Unschedulable: 0/3 nodes are available: …`）。该亲和性中的 pod 亲和性和首选节点条件保持不变。

使用 Helm 时，相同的值位于 `containers.rte.podPerJob` 下，由 chart 写入这些变量。`nodeSelector` 的值是字符串：数字或布尔值要加引号，如 `zone: '01'`：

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
      priorityClassName: ansible-jobs
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

`containers.server` 仍然决定 Runner 自己的 pod 放在哪里，而 `containers.rte.resources` 设定的是 Runner 容器的大小，而不是作业容器的大小。

---

## 刚加入的节点上的作业

Runner 通过 API 的 attach 把作业写入其 pod 的 stdin，API 会把这个 attach 转给节点的 kubelet。在 kubelet 向 API 申请服务证书的集群上（EKS 即是如此），刚加入的节点（由 Karpenter 或集群自动扩缩器加入）在该证书获批之前就已是 Ready 并接收 pod：在此之前，API 对该 attach 返回 500，以往作业会以 `expected handshake response status code 101 but got 500` 失败。在 EKS 上，这些证书由控制平面自己批准，通常在节点请求后 30 秒到一分钟。

从 Runner 7.11.0 起，API 返回 5xx 的 attach 会被重试，总共最多 `RTE_JOB_ATTACH_RETRY_SECONDS`（默认 120）：两次尝试之间的等待从一秒开始并逐次翻倍，最长为 `RTE_JOB_ATTACH_BACKOFF_SECONDS`（默认 2），最后一次尝试在这段时间结束时进行。每次重试都会发送整个作业。Runner 在两次尝试之间读取 pod，若作业容器或其 pod 已结束则放弃，并说明其结束方式；中止会立即结束重试，作业以 `aborted` 结束。收到低于 500 的响应（404，pod 已不存在）或没有响应（Runner 与 API 之间的 TLS 或网络错误）时，attach 不会重试，作业会像以前一样以该错误失败。写入同一个 stdin 的暂停或恢复也会以同样的方式重试。

超过 `RTE_JOB_ATTACH_RETRY_SECONDS` 后，作业会以 API 的消息和所用的尝试次数失败，其 pod 会被删除。Runner 会在第一次重试时记录一条 notice，并在 attach 经多次尝试后打开时再记录一条，附上所用时间，可据此调整该设置。在证书批准较慢的环境中，请调大这两个值：

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

两者都是整数秒，`RTE_JOB_ATTACH_RETRY_SECONDS` 从 0 到 3600（0 表示不重试），`RTE_JOB_ATTACH_BACKOFF_SECONDS` 从 1 到 60：其他值会让 Runner 在启动时停止，并指出该变量；使用 Helm 时，chart 会拒绝该值。在 chart 中，它们是 `containers.rte.podPerJob.attachRetrySeconds` 和 `attachBackoffSeconds`；留空的值不会写入，使用 Runner 的默认值：

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
