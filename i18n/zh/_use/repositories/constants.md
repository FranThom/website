---
layout: default
title: 常量
parent: Git 仓库
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# 常量
{: .no_toc }

所有表单都能复用的值，保存在 git 的 controller_constants: 下
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向设计者：常量保存许多表单共用的值，例如服务器的地址或数据中心列表，只写一次，即可在任何表单中引用。

---

## 仓库中的常量

常量是 `controller_constants:` 下的一个映射，从用途类型为 **常量** 的仓库中读取，最多一个仓库。

```yaml
# constants/constants.yaml
controller_constants:
  SERVERX: 172.16.0.1          # $(SERVERX)
  VCENTER:
    fqdn: vcenter.demo.local   # $(VCENTER.fqdn)
    ip: 172.16.0.2
  DATACENTERS:
    - Amsterdam
    - Brussels
```

**常量** 用途类型位于仓库 **用途** 步骤的 **设计器** 下（参见 [用途类型](config-as-code.html#the-usage-types)）。仓库中任何在顶层给出 `controller_constants:` 的 YAML 文件（名称和文件夹任意）都包含常量：一个文件可以包含全部常量，也可以分散在多个文件中，每个常量只给出一次。尚未包含任何常量的仓库会在 `constants/constants.yaml` 中获得最初的常量。

常量的值不受限制：文本、数字、布尔值、列表或映射，可以任意嵌套。它的键就是它的名称，在同一层级的键中唯一。

没有用于常量的仓库时，从 7.9.0 起，常量是本地文件夹 [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH) 中的文件，格式相同，在设计器中 **推送** 会把它们移入仓库（参见 [推送本地内容](designer.html#pushing-local-content)）。

---

## 表单如何使用常量

每个表单都拥有所有常量，像引用字段一样在 [占位符](../expressions/placeholders.html) 中引用：`$(SERVERX)`，或用 `$(VCENTER.fqdn)` 引用其中一部分。

```yaml
- name: server
  type: expression
  expression: "'$(SERVERX)'"
- name: datacenter
  type: enum
  expression: "$(DATACENTERS)"
- name: vcenter
  type: local_out
  expression: "'$(VCENTER.fqdn)'"
```

占位符深入常量的方式与深入表达式字段相同：`$(VCENTER)` 给出整个映射，`$(VCENTER.fqdn)` 给出其中一个值，`$(DATACENTERS[0])` 给出列表的第一项。表单 `varsFiles` 中的值也以同样方式引用，因此请让它们的名称与常量的名称区分开。

常量本身不是 extravar：playbook 获得的是表单的字段，而不是常量。要传递常量，请把它交给一个字段，如上面的 `local_out` 字段 `vcenter` 那样（参见 [本地表达式](../expressions/local.html)）。重新运行和已保存的作业从不保留常量，而是读取当时的常量。

---

## 在设计器中编辑常量

设计器的 **常量** 部分用于编辑常量，需要 `allowFormDesign` [角色选项](roles.html#role-options)；没有它则为只读。其文件浏览器列出给出 `controller_constants:` 的文件，**新建文件夹** 和 **新建文件** 用于添加文件，行上的红色 × 用于删除文件。打开的文件显示在三个选项卡中：

| 选项卡 | 显示的内容 |
|---|---|
| **可视化** | 以大纲显示常量：**添加常量**、**添加子键**，把键放到上方的键下，或从所属键中移出 |
| **YAML** | 文件的原样，保留其注释，顶层键只有 `controller_constants:` |
| **预览** | 每个常量及其可复制的引用 `$(NAME)`，以及使用它的表单 |

**保存** 会写入文件，有仓库时，更改会等待其 **推送**，与设计器的每次保存一样（参见 [设计器与推送](designer.html)）。在表单部分，工具栏上的 **插入常量** 会把常量的引用放到 YAML 的光标处。
