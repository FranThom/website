---
layout: default
title: ランナーの種類
parent: ランナー
nav_order: 1
translated_from: 409524a9a00e8a60fc9d439b2ced32c792c1f722
---

# ランナーの種類
{: .no_toc }

ランナーになれる製品、そのアドレスとログイン
{: .fs-6 .fw-300 }

**種類** のステップには製品ごとに一つの選択肢があり、それぞれにヒントがあります。AnsibleForms のヒントは *AnsibleForms 独自のランナー。プレイブックとワークフロー用* です。AAP と Ascender は、フレーバー（ `aap` または `ascender` ）を持つ種類 `awx` のランナーとして保存されます。構成シードもこの形式を使います。

| 種類 | Uri の例 | プロジェクト | 認証 |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | ランナーの `RTE_TOKEN` |
| AAP | `https://aap.example.com/api/controller/v2` | | API トークン、またはユーザーとパスワード |
| Ascender | `https://ascender.example.com/api/v2` | | API トークン、またはユーザーとパスワード |
| AWX | `https://awx.example.com/api/v2` | | API トークン、またはユーザーとパスワード |
| Jenkins | `https://jenkins.example.com` | ジョブがあるフォルダー（任意） | ユーザーとその API トークン |
| Rundeck | `https://rundeck.example.com` | プロジェクト名 | ユーザーの API トークン |
| Semaphore | `https://semaphore.example.com` | プロジェクト ID。 `/project/<id>` の数字 | ユーザーの API トークン |

AWX、AAP、Ascender のアドレスには API パスを含めます。 `/api/v2` 、AAP 2.5 以降では `/api/controller/v2` です。種類 `rte` として保存される AnsibleForms ランナーは AnsibleForms 独自のもので、ジョブごとに専用のコンテナーで実行する Go で書かれた [ランナー](../rte/runner/) か、 `AF_ROLE=rte` で起動した AnsibleForms のイメージである非推奨の [Node ランナー](../rte/run.html) です。
