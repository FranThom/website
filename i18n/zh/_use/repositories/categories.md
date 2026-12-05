---
layout: default
title: 类别
parent: Git 仓库
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# 类别
{: .no_toc }

在表单页面上对表单分组，保存在 controller_categories: 下
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员和设计者：类别构成表单页面菜单的树，每个类别带有图标，表单指定它所属的类别。

---

## 仓库中的类别

类别是 `controller_categories:` 下的一个列表，从用途类型为 **类别** 的仓库中读取，最多一个仓库。

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # 必填，必须完全如此
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # 子类别
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

**类别** 用途类型位于仓库 **用途** 步骤的 **设计器** 下（参见 [用途类型](config-as-code.html#the-usage-types)）。仓库中任何在顶层给出 `controller_categories:` 的 YAML 文件（名称和文件夹任意）都包含类别：一个文件可以包含全部类别，也可以分散在多个文件中，每个类别只给出一次。尚未包含任何类别的仓库会在 `categories/categories.yaml` 中获得最初的类别。

没有用于类别的仓库时，从 7.9.0 起，类别是本地文件夹 [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) 中的文件，格式相同，在设计器中 **推送** 会把它们移入仓库（参见 [推送本地内容](designer.html#pushing-local-content)）。

---

## 类别字段

`controller_categories:` 的每一项，以及类别的 `items` 的每一项，都有以下字段：

| 字段 | 包含 |
|---|---|
| `name` | 类别的名称，2 到 50 个字符，不含 `/`，在同一层级的类别中唯一。必填 |
| `icon` | 一个免费的 [Font Awesome 6](https://fontawesome.com/search?ic=free) 图标，按名称：`bars`、`database`、`server`。必填 |
| `items` | 子类别，每个都是具有相同字段的类别（从 3.1.0 起） |

`Default` 类别是必需的，位于顶层，并且必须完全是 `name: Default` 和 `icon: bars`：不能重命名、更换图标、移动或添加 `items`，否则每次保存都会失败。它包含未指定任何类别的表单。

---

## 表单如何使用类别

表单在其 `categories` 中列出它的类别，每个按其路径：子类别的路径是父类别的名称、一个 `/`，再加上它自己的名称。

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

表单显示在它指定的每个类别下，并始终显示在 **所有表单** 下。没有 `categories` 的表单显示在 **Default** 下。移动或重命名类别会更改它及其子类别的路径：仍指定旧路径的表单不再显示在其下，设计器会给出警告，并列出这些路径。

---

## 在设计器中编辑类别

设计器的 **类别** 部分用于编辑类别，需要 `allowFormDesign` [角色选项](roles.html#role-options)；没有它则为只读。其文件浏览器列出给出 `controller_categories:` 的文件，**新建文件夹** 和 **新建文件** 用于添加文件，行上的红色 × 用于删除文件。打开的文件显示在三个选项卡中：

| 选项卡 | 显示的内容 |
|---|---|
| **可视化** | 以表格显示类别：**添加类别**、**添加子类别**、上移或下移、嵌套到上方类别下或移出其父类别 |
| **YAML** | 文件的原样，保留其注释，顶层键只有 `controller_categories:` |
| **预览** | 由类别构建的表单页面菜单 |

**保存** 会写入文件，有仓库时，更改会等待其 **推送**，与设计器的每次保存一样（参见 [设计器与推送](designer.html)）。关于各部分、其工具栏和文件浏览器的更多内容，见 [设计器](../designer/)。
