---
layout: default
title: 运行时环境
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: 354ee79a0dee885108798c20af3037bb81f6530c
---

# 运行时环境
{: .no_toc }

作业运行所在的镜像：python、ansible-core 和您的集合
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员和表单作者：作业的镜像包含什么、如何制作自己的镜像，以及镜像保存在哪里。

---

## 本节内容

每个页面介绍运行时环境的一部分，从其内容到在其中运行的作业：

| 页面 | 内容 |
|---|---|
| [其中包含什么](rte/images.html) | 三种已发布的镜像、构建您自己的镜像，以及运行器使用的协议约定 |
| [在设计器中](rte/designer.html) | 在设计器中定义运行时环境、保存在 git 中，以及构建它 |
| [构建器](rte/builder.html) | 构建、推送并签名设计器中运行时环境的构建器 |
| [镜像仓库](registries.html) | 镜像推送到和拉取自的容器镜像仓库 |
| [每个作业的镜像](rte/job-image.html) | 作业在哪个镜像中运行、运行器允许的镜像，以及私有镜像 |

---

## 工作原理

运行时环境只是作业运行所在镜像中的内容，从来不是运行它的运行器。

| 步骤 | 发生了什么 |
|---|---|
| 定义 | 由 AnsibleForms 发布（`rte-base`、`rte-core`、`rte-full`），由您构建，或在设计器中描述 |
| 构建 | [构建器](rte/builder.html) 构建设计器中的运行时环境，推送到 [镜像仓库](registries.html) 并签名 |
| 指定 | 表单用 `executionEnvironment` 指定一个，否则使用其运行器的 **默认镜像** 或 `RTE_IMAGE` |
| 拉取 | [Runner](rte/runner/) 为作业拉取镜像，并在该镜像的容器中运行作业，作业结束时删除容器 |

已弃用的 Node 运行器没有按作业的镜像：它自己的镜像就是它运行的每个作业的运行时环境。
