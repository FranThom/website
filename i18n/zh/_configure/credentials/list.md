---
layout: default
title: 凭据页面
parent: 凭据
nav_order: 2
translated_from: c7be3bfc9dad765b862bc8a5be8e5e1cb7b168a1
---

# 凭据页面
{: .no_toc }

凭据列表，以及添加凭据的对话框
{: .fs-6 .fw-300 }

**连接 > 凭据** 下的页面列出所有凭据，包括其 **已启用**、**名称**、**类型**、**描述** 和 **使用者**，即引用它的记录、表单和工作流的数量（参见 [正在使用的凭据](../credentials.html#credentials-in-use)）。

**添加凭据** 会打开一个分步对话框：

| 步骤 | 字段 |
|---|---|
| 凭据 | 名称和描述，均为必填。 |
| 类型 | 20 种类型之一，见下文。 |
| 存储 | 用户和密码的保存位置：**数据库**（在 AnsibleForms 数据库中加密）或 **密钥库**。在 **密钥库** 下，**指向键** 读取存储中已有的密钥，**写入键** 在 **保存** 时将 **登录** 步骤中输入的用户和密码写入存储。然后选择存储并填写 **引用**；其示例随存储而定：HashiCorp Vault 路径或 CyberArk 账户。不适用于 CyberArk 和 HashiCorp Vault，密钥库用它们登录。 |
| 登录 | 该类型用什么登录以及登录到哪里，见下文。 |

**类型** 步骤按名称列出各种类型：AAP、AnsibleForms、API、Ascender、AWX、容器镜像仓库、CyberArk、数据库、Git、HashiCorp Vault、Jenkins、LDAP、Microsoft Entra ID、Open ID、Rundeck、Semaphore、签名密钥、SMTP、SSH，以及用户名和密码（参见 [凭据类型](types.html)）。

**登录** 步骤包含该类型的所有字段，包括地址；没有单独的连接步骤。从 7.6.0 起，某些类型会先询问如何登录，然后只显示该选择所需的字段（参见 [凭据如何登录](types.html#how-a-credential-signs-in)）：

| 类型 | 登录步骤的字段 |
|---|---|
| 除 CyberArk 外的所有类型 | 密码，或代替密码的内容：LDAP 的 **密码**（其绑定密码）、Entra ID 和 Open ID 的 **客户端密钥**、HashiCorp Vault 和 AnsibleForms 的 **Token**、Semaphore、Rundeck 和 Jenkins 的 **API 令牌**，以及 AWX、AAP、Ascender 和 Git 的 **令牌** 或 **密码**。SSH 私钥、SMTP 中继和 Entra ID 证书没有密码 |
| 除 HashiCorp Vault、AnsibleForms、Semaphore 和 Rundeck 外的所有类型 | 用户：CyberArk 的 AppID、LDAP 的绑定 DN、Entra ID 和 Open ID 的客户端 ID。选择 **令牌**（AWX、AAP、Ascender、Git）或 **无需登录**（SMTP）时没有用户 |
| SSH、数据库 | **主机** 和 **端口**；数据库还包括其 **引擎** 和 **数据库** |
| SSH | 从 7.6.0 起 **登录方式**：**密码**，或 **私钥**，带 **私钥** 及其可选的 **密码短语** |
| AWX、AAP、Ascender、Git | 从 7.6.0 起 **登录方式**：**令牌**（无用户）或 **密码**（用户及其密码） |
| 用户名和密码、API | 从 7.6.0 起，密码之后的 **添加主机和端口** 开关会显示可选的 **主机** 和 **端口** |
| SMTP | **邮件服务器**（必填）、**邮件端口** 和 **使用 TLS**；从 7.6.0 起 **登录方式**：**无需登录**（中继）或 **登录**（用户及其密码） |
| LDAP | 目录的 **服务器**（必填）、其 **端口** 和 **启用 TLS**；启用 TLS 时还有 **忽略证书**、**CA 证书包** 和 **客户端证书** |
| Microsoft Entra ID | **租户 ID**（必填）和 **重定向 URI**；从 7.6.0 起还有 **登录方式**：**密钥**（**客户端密钥**）或 **证书**（**证书** 及其私钥，仅用于邮件） |
| Open ID | **颁发者**（必填）和 **重定向 URI** |
| HashiCorp Vault、CyberArk、AnsibleForms、AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins | **服务器**，即其登录的地址，必填，另有 **跳过证书验证** 和 **CA 证书包** |
| CyberArk | **客户端证书** 和 **客户端密钥** |

选择**指向键**时，不会询问用户和密码：由存储提供。**登录**步骤只保留该类型的地址字段（SSH、数据库、邮件和目录服务器、服务器地址，以及从 7.6.0 起用户名和密码与 API 的可选主机和端口），而 Git 登录完全没有**登录**步骤：在**存储**步骤中保存。

使用 **写入键**（从 7.6.0 起）时，**登录** 步骤会询问用户和密码，只提供带密码的登录方式（参见 [凭据如何登录](types.html#how-a-credential-signs-in)），**保存** 会将其写入存储中的 **引用**；AnsibleForms 只保留存储和引用。只提供允许写入的存储，**添加机密存储** 会创建一个已开启写入的存储。已有密钥的键只有在勾选 **覆盖已存在的密钥** 时才会被替换，参见 [写入凭据](../secret-stores/#writing-credentials)。

点击某一行会打开该凭据自己的页面。其菜单提供 **编辑**、**测试连接**（仅限数据库凭据）、**启用**或 **禁用**（从 7.9.0 起，立即生效，参见[停用凭据](../credentials.html#turning-a-credential-off)）和 **删除**。密码在凭据页面的 **登录** 选项卡中修改。
