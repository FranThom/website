---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# Kubernetes 上的 RTE Runner
{: .no_toc }

在集群中运行 Runner，每个作业在自己的 pod 中
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 它如何运行

在 Kubernetes 上，每个作业都是 Runner 所在 namespace（或 `RTE_NAMESPACE` 指定的 namespace）中的一个 pod。

Runner 通过 Kubernetes API 创建作业的 pod，把作业写入 pod 的 stdin，并从其日志中读取作业的行。
一个 init 容器从 Runner 自己的镜像（`RTE_RUNNER_IMAGE`，默认为 Runner 自身版本的镜像）复制 Runner 的二进制文件，
由作业的 `RTE_IMAGE` 容器运行它。在 pod 中，Runner 在没有 `RTE_ENGINE` 时选择 `kubernetes` 引擎。

从 Runner 7.10.0 起，暂停或恢复也通过 pod 的 stdin 传递，pod 会保持其打开；不需要新的权限。
由更早版本的 Runner 启动的作业已关闭其 pod 的 stdin，因此升级后无法暂停：它继续运行，暂停会被记录到日志。

从 Runner 7.9.0 起，作业的 pod 符合 restricted Pod Security Standard：它们以 uid 和 gid 1000、非 root 身份运行，使用
`RuntimeDefault` seccomp 配置文件，禁止权限提升并丢弃所有能力。强制执行该标准的 namespace 会接受它们。

---

## 使用 Helm

AnsibleForms chart 默认运行 Runner，作为服务器 pod 的 RTE，也在其 [运行器模式](../../installation/kubernetes.html#a-runner-on-kubernetes) 中运行。

| 值 | 作用 |
|---|---|
| `containers.rte.podPerJob.enabled` | `true`（默认）运行 RTE Runner，每个作业在自己的 pod 中；`false` 运行 Node RTE |
| `containers.rte.podPerJob.image` | Runner 的镜像 `ghcr.io/ansibleforms/ansibleforms-rte-runner`，版本与应用相同 |
| `containers.rte.podPerJob.mounts` | Runner 的卷在每个作业 pod 中的路径：`path`、`mountPath`、`readWrite`（`RTE_JOB_MOUNTS`） |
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

除非 `containers.server.serviceAccountName` 指定了一个，chart 会添加 ServiceAccount `<release>-rte`，以及下文的
[Role](#the-role) 及其 RoleBinding。在服务器 pod 中，只有 Runner 的容器获得服务账号的令牌，应用从不获得。作业的
pod 使用 release 的 `imagePullSecrets`。chart 的 [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) 中有其余内容。

**它带来什么。** 每个作业都从一个干净的容器开始，从 7.9.0 起，表单可以指定其作业运行的镜像
（`executionEnvironment`）。除非 `mounts` 列出了卷，否则作业的 pod 不挂载任何卷：其 playbook 只能看到作业带来的文件和
其镜像中的内容。卷中的 SSH 密钥或变量文件通过 `mounts` 提供给它，或放在镜像或表单的凭据中。

**从 Node RTE 升级。** 7.8.0 及以前的 chart 运行 Node RTE，每个作业都在其容器中、在应用的卷上运行。在其仓库之外
从该卷读取文件的 playbook，需要把这些文件放进其仓库或镜像，或在 `mounts` 中列出。升级前设置
`containers.rte.podPerJob.enabled: false` 可保留 Node RTE。

---

## Role

不使用 Helm 时，请自行应用 Role：Runner 的服务账号需要它来操作其作业所在 namespace 中的 pod。

| 资源 | 动词 | 用途 |
|---|---|---|
| `pods` | create, get, list, patch, delete | 创建作业的 pod、跟踪它、停止它（降低其截止时间）、删除它 |
| `pods/log` | get | 读取作业的行 |
| `pods/attach` | create, get | 把作业及其暂停和恢复写入 pod 的 stdin |
| `persistentvolumeclaims` | get | 为 `RTE_JOB_MOUNTS` 读取 claim 的访问模式（它自己的 pod 通过 `pods` get 读取） |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) 创建服务账号
`af-runner`、该 Role 及其绑定。请在 Runner 及其作业 pod 所在的 namespace 中应用它：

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

claim `af-runner` 需由您创建。该卷保存 spool 和文件缓存，因此重启后的 Runner 能找到其作业的 pod 并从停止处继续读取。
私有镜像使用 `RTE_IMAGE_PULL_SECRETS`，即作业的镜像拉取 secret 的名称，以逗号分隔。

---

## 作业中的 Runner 卷

从 7.9.0 起，`RTE_JOB_MOUNTS` 为每个作业的 pod 提供 Runner 自己的卷中的路径，就像在 [Docker](docker.html#host-folders-in-the-jobs) 上提供主机目录一样。

它接受相同的 `runner:job[:ro|rw]` 条目，第一个路径位于 Runner 的 pod 的某个卷上。每个作业的 pod 在第二个路径
挂载该卷，对于 Runner 挂载点之下的目录使用 subPath，除非为 `rw` 否则只读。还要把 Runner 自己的 pod 名称告诉它：

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner 在第一个作业时读取一次自己的 pod（`POD_NAME`，否则为其主机名）及其卷的 claim。卷可以是
persistentVolumeClaim、secret 或 configMap，每个作业的 pod 得到什么取决于卷的类型：

| 卷 | 作业的 pod 得到什么 |
|---|---|
| 仅 `ReadWriteOnce` 的 claim | 该 claim，pod 通过必需的节点亲和性固定到 Runner 所在的节点 |
| `ReadWriteMany` 或 `ReadOnlyMany` 的 claim | 该 claim，可在任意节点上 |
| secret 或 configMap | 与 Runner 的 pod 相同的 secret 或 configMap |

Runner 的 `fsGroup` 会随卷一起传给作业的 pod，使其文件的读取方式与 Runner 相同。pod 只能挂载其自身 namespace 中的卷，
因此使用 `RTE_JOB_MOUNTS` 时，作业的 pod 留在 Runner 的 namespace 中：`RTE_NAMESPACE` 指定了其他 namespace 的 Runner 不会启动。

`ReadWriteOncePod` claim、emptyDir、hostPath 或带有 subPathExpr 的挂载无法共享，作业会失败并说明原因。
