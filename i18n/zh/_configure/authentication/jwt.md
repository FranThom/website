---
layout: default
title: JWT 身份验证
parent: 身份验证
nav_order: 5
translated_from: dce8c56fddda2973c6e3fc170e2c4b519a03ad45
---

# JWT 身份验证
{: .no_toc }

让 API 接受来自 OpenID Connect 提供商的用户令牌
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 适用场景

从 7.10.0 起，通过 OpenID Connect 提供商让用户登录的集成可以以每个用户的身份调用 API。

[MCP 服务器](../mcp/setup.html)、门户或流水线通常已经持有其用户的访问令牌：一个由
提供商签名的 JWT。有了 **JWT 身份验证** 提供商，集成可以原样发送该令牌，放在
`Authorization: Bearer <token>` 标头中，每次启动、计划或作业读取都属于该用户本人：以其
名义审计，并受其角色限制。无需共享的服务账户，也无需为每个用户创建
[API 令牌](../profile/api-token.html)。

JWT 身份验证提供商不会在登录页面上让任何人登录：它没有按钮、没有重定向，也没有客户端密钥。
若要通过同一提供商在浏览器中登录，请另外添加一个 [OIDC](oidc.html) 提供商。

---

## 如何检查令牌

每个 API 请求先尝试 AnsibleForms 自己的令牌，然后再尝试 JWT 身份验证提供商：

1. AnsibleForms 的令牌（会话令牌或 [API 令牌](../profile/api-token.html)）照旧检查。已过期
   或已吊销的令牌会被拒绝，并且绝不会再交给提供商尝试。
2. 只尝试用非对称算法签名的令牌：RS256、RS384、RS512、PS256、PS384、PS512、ES256、ES384 或
   ES512。用共享密钥（HS256）签名或没有签名（`none`）的令牌会被拒绝。
3. 令牌的 `iss` 声明选出 **颁发者 URL** 与之相同的已启用提供商；末尾的 `/` 没有影响。
4. 签名密钥来自提供商的发现文档 `<issuer>/.well-known/openid-configuration`，通过其
   `jwks_uri` 获取。密钥会被缓存，当令牌指定了缓存中没有的密钥时（密钥轮换）会重新读取。
5. 验证签名、颁发者、受众（`aud` 必须包含提供商的 **受众**）和过期时间，
   并对时钟差异容许 30 秒的误差。

没有任何提供商接受的令牌会得到 `401 Unauthorized` 响应，与不带令牌的请求相同。服务器以 debug 级别记录
原因，附带提供商的名称，但绝不记录令牌。

---

## 添加提供商

在 **访问 > SSO** 下添加提供商，并在向导的 **类型** 一步中选择 **JWT 身份验证**：

| 步骤 | 字段 | 含义 |
|---|---|---|
| 详情 | 名称、描述 | 提供商的唯一名称，以及可选的描述 |
| 类型 | 提供商 | **JWT 身份验证**；创建时设定，之后不可更改 |
| 凭据 | 颁发者 URL | 必填。令牌的 `iss` 声明，例如 `https://keycloak.example.com/realms/example` |
| 凭据 | 受众 | 必填。令牌的 `aud` 声明必须包含的值；多个值用逗号分隔 |
| 凭据 | 用户名声明 | 标识用户的声明，例如 `email` 或 `preferred_username`。留空：`email` |
| 凭据 | 组声明 | 列出用户所属组的声明，例如 `groups` 或 `realm_access.roles`。留空：没有组 |
| 组 | 组筛选 | 正则表达式；只保留与之匹配的组。留空则保留所有组 |

带点的声明名会读取对象声明的内部：`realm_access.roles` 是 `realm_access` 声明中的 `roles` 列表。
颁发者 URL 必须使用 HTTPS；只有 `localhost` 才接受普通 HTTP。它不得包含用户、密码、查询或
片段，其发现文档中的 `jwks_uri` 也遵循同样的规则。

可以同时启用多个 JWT 身份验证提供商，每个颁发者一个，或者同一颁发者配多个不同的
受众：令牌由第一个使其有效的提供商接受。提供商的 **已启用** 开关用于开启或关闭对其令牌的
接受。保存提供商后，它在该服务器上立即生效；集群中的其他服务器会在一分钟内读取它。

---

## 用户

令牌的用户按 [OIDC](oidc.html) 登录的方式解析，因此适用相同的角色和封禁：

- 用户的类型为 `oidc`，用户名是 **用户名声明** 的值：不含该声明的令牌会被拒绝。
- **组声明** 中每个通过 **组筛选** 的值都会成为一个组 `oidc/<value>`。
- config.yaml 中的 [角色](../config/roles.html) 与 OIDC 登录时一样，匹配这些组和 `oidc/<username>`。
- 如果用户的角色将 `allowLogin` 设为 `false`，或者管理员在 **访问 > 用户** 中封禁了该用户，则会被拒绝。
- 用户在首次请求后出现在 **访问 > 用户** 中，带有其令牌中的组和角色。

令牌用户的角色最多每 30 秒重新解析一次，因此角色变更或封禁会在这段时间内作用到
集成上。此类请求的每条审计记录都会写明用户，并在详细信息中包含 `via: jwt` 和提供商的
名称。与 API 令牌一样，提供商的令牌会跳过 [免责声明](../disclaimer.html)，并且不能
创建 AnsibleForms API 令牌。

---

## Keycloak 示例

此示例接受 `https://keycloak.example.com` 上的 realm `example` 为客户端
`ansibleforms-api` 颁发的令牌：

1. 在 Keycloak 中，向集成所用客户端的客户端作用域添加一个 **Audience** 映射器，将 **Included Client
   Audience** 设为 `ansibleforms-api`，并打开 **Add to access token**。
2. 添加一个 **Group Membership** 映射器，将 **Token Claim Name** 设为 `groups`，关闭 **Full group path**，并打开 **Add to access
   token**。
3. 在 AnsibleForms 中添加一个 JWT 身份验证提供商，颁发者为 `https://keycloak.example.com/realms/example`，
   受众为 `ansibleforms-api`，用户名声明为 `preferred_username`，组声明为 `groups`。

之后，集成使用用户的访问令牌调用 API：

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" https://af.example.com/api/v2/job
```

角色以 `oidc/af-operators` 的形式授予 Keycloak 组 `af-operators`。当用户名声明为 `preferred_username` 时，
用户通过 API 和通过 OIDC 登录得到的用户名相同，在 **访问 > 用户** 中也是同一条记录。
