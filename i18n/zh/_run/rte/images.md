---
layout: default
title: 其中包含什么
parent: 运行时环境
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# 运行时环境包含什么
{: .no_toc }

三种已发布的镜像、您自己的镜像，以及运行器使用的协议约定
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 运行时环境包含什么

运行时环境是作业运行所在的镜像：python、ansible-core，以及 playbook 所用的集合和库。已发布的三个镜像分层构建，每一层都基于前一层，标签与控制器相同（参见 [镜像标签](../installation/#image-tags)）：

| 镜像 | 包含的内容 | 用途 |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js 和 控制器（[Node 运行器](run.html)）、git、ssh 和 sshpass。没有 python，也没有 ansible，因此它本身无法运行 playbook | 用您自己的 python 和 ansible 版本构建镜像 |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | base 层，加上 python 3.14、ansible-core 和一些常用库（`jmespath`、`netaddr`、`requests`、`paramiko`）。没有集合 | 构建只包含您的 playbook 所用集合和库的更小的镜像 |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | core 层，加上基于同一 ansible-core 的 `ansible` 包，以及 AnsibleForms 6.5 镜像中原有的内容：NetApp、AWS 和 community 集合、`pandas`、`pyvmomi`、`boto3`、mariadb 客户端、ytt 和一些操作系统工具 | 直接运行即可：来自 6.5 的 playbook 能找到它们原来使用的内容 |

[Runner](runner/) 在其中某个镜像的容器中运行每个作业，未另行设置时为 `rte-core`；Node 运行器本身则运行在其中一个镜像里。每一层都以用户 `node`（uid 1000）运行，playbook 也以该用户运行。

从 7.6.0 起，每一层都以同一标签同时发布 `linux/amd64` 和 `linux/arm64` 版本。您基于某一层构建的镜像，其架构取决于构建它的机器：对于 arm64 主机，请在 arm64 机器上构建，或使用 `docker buildx build --platform linux/arm64` 构建。

---

## 构建您自己的 RTE

基于 `ansibleforms-rte-core` 构建，并添加您的 playbook 所用的集合和 python 库，如下面这个 NetApp 的 Dockerfile：

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

python 环境和集合文件夹归 `node` 所有，因此这些安装不需要 root。安装操作系统软件包的层需要为此切换到 `USER root`，并在最后切换回 `USER node`。要使用您自己的 python 和 ansible，请基于 `ansibleforms-rte-base` 构建，它两者都不包含。

请让镜像与控制器的版本保持一致：`:7` 跟随控制器的 `:7`。集合和角色也可以挂载而不是打包进镜像，挂载到 `/etc/ansible/collections` 和 `/etc/ansible/roles`。这样每次修改都无需重新构建，但运行的内容取决于该卷；python 库则始终要放进镜像。将所有内容打包进镜像可以复现且启动快，因此是生产环境的做法。

设计器也可以定义并为您构建这样的镜像：请参阅 [在设计器中](designer.html)。

---

## 协议约定

控制器和 AnsibleForms 运行器必须共享的是它们的协议约定，即双方都会报告的一个编号。只要双方使用相同的协议约定，旧版本的运行器就能继续与较新的控制器配合工作；当某个版本修改了它时，其发行说明会指出这些运行器必须更新。每种模式都有自己的协议约定：

| 模式 | 协议约定 | 不匹配时 |
|---|---|---|
| 出站、入站 | 3，7.3.0 新增 | 控制器以代码 `4409` 关闭该运行器的套接字，并记录 *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*。出站运行器会记录 *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*。以其他协议约定发送的作业会被拒绝 |
| 数据库（已弃用） | 2，自 7.0.0 起 | 运行器拒绝控制器的作业 |

运行器上的 **测试连接** 会说明它使用哪个协议约定以及控制器需要哪一个（参见 [测试连接](../runners/runner-page.html#test-connection)），**状态** 页面的 **运行器** 行也会执行相同的检查。
