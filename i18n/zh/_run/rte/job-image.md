---
layout: default
title: 每个作业的镜像
parent: 运行时环境
nav_order: 5
translated_from: c0c9b445c66d1b042fefb07ae98a0ff416bb8716
---

# 每个作业的镜像
{: .no_toc }

作业在哪个镜像中运行、运行器允许的镜像，以及私有镜像
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：从 7.9.0 起，[Runner](runner/) 在某个运行时环境的镜像中运行每个作业，镜像按作业选择。

---

## 作业的镜像

作业在 `RTE_IMAGE` 指定的镜像中运行，默认为 `ghcr.io/ansibleforms/ansibleforms-rte-core:7`，除非其表单指定了另一个镜像。镜像提供 python 和 ansible-core，以及 playbook 使用的集合和库。运行器本身两者都不带：它只是一个小巧的二进制文件，没有 Node.js 或 Python。其他 [已发布的镜像](images.html)，或您自己的带有 python 和ansible-core 的镜像也可以使用：按 [构建您自己的 RTE](images.html#build-your-own-rte) 所示构建，或在 [设计器](designer.html) 中构建。

---

## 哪个镜像

从 7.9.0 起，作业可以在另一个镜像中运行，控制器随作业一起发送该镜像，运行器在启动作业之前拉取它。所用镜像是其表单用 `executionEnvironment` 指定的镜像，否则是运行器在 [其页面](../runners/runner-page.html#the-settings-tab) 上的 **默认镜像**，再否则是 `RTE_IMAGE`。控制器只提供允许的镜像：表单可以指定 `rte-full`、`rte-core` 或设计器中有成功构建的运行时环境（参见 [其运行时环境](../forms/ansible.html#its-runtime-environment)）。

Node 运行器在它自己的镜像中运行每个作业，因此指定了镜像的作业在那里会失败，并说明原因。

---

## 允许的镜像

运行器的两项设置选择并限制其作业运行所用的镜像：

| 变量 | 作用 |
|---|---|
| `RTE_IMAGE` | 未指定镜像的作业所用的镜像（运行器页面上的 **默认镜像** 优先于它） |
| `RTE_IMAGES_ALLOWED` | 作业可以指定的镜像模式，以逗号分隔，`*` 匹配任意文本（`ghcr.io/myteam/*`）；为空：任意镜像 |

运行器信任控制器交给它运行的 playbook，因此默认接受控制器发送的任何镜像。`RTE_IMAGES_ALLOWED` 在运行器一侧增加一项检查，适用于共享的或较不受信任的控制器：模式匹配整个镜像名称（包括斜杠），没有任何模式匹配其镜像的作业会被运行器拒绝，并给出该镜像的名称。

---

## 私有镜像

私有镜像使用其 [镜像仓库](../registries.html) 的登录信息拉取，该信息随作业密封发送。该登录信息只用于这一次拉取，从不交给作业。在 Kubernetes 上，作业的 pod 改为使用 `RTE_IMAGE_PULL_SECRETS` 指定的 secret 拉取镜像（参见 [Kubernetes](runner/kubernetes.html)）。
