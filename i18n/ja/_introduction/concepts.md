---
layout: default
title: 概念
nav_order: 4
translated_from: c26a34732c013100ca19a6f009ead19630bce9c8
---

# 概念
{: .no_toc }

このドキュメント全体で使う用語と、それぞれの説明ページへのリンク
{: .fs-6 .fw-300 }

---

## 用語集

このドキュメント全体で使う用語です。

| 用語 | 意味 |
|---|---|
| **[フォーム](forms/)** | 入力を集め、プレイブック、テンプレート、またはワークフローを実行する YAML の定義 |
| **[フォームフィールド](formfields/)** | `text` 、 `enum` 、 `checkbox` など、フォームの 1 つの入力。その値は extravar になります |
| **[カテゴリ](repositories/categories.html)** | 「フォーム」ページに表示されるフォームのツリーのグループ。 `controller_categories:` の下に置きます |
| **[ロール](repositories/roles.html)** | ユーザーとグループの集まり。フォームには、そのフォームを表示・実行できるロールを列挙します。全員を対象にするには `default` です |
| **[式](expressions/)** | フィールドの値を計算する JavaScript。ブラウザー（ `runLocal: true` ）またはサーバーで実行されます |
| **[Extravars](formfields/)** | フィールドの値から組み立てられ、プレイブックやテンプレートに送られる変数 |
| **[認証情報](expressions/credentials.html)** | `ENCRYPTION_SECRET` で暗号化して保存されたログイン情報。ユーザーとパスワード（およびホスト、ポート、データベース）、または 7.3.0 以降は LDAP ディレクトリ、SSO プロバイダー、ランナー、HashiCorp Vault のアドレスとシークレット |
| **[シークレットストア](secret-stores/)** | 認証情報のユーザーとパスワードを提供する、HashiCorp Vault または CyberArk への接続 |
| **[ジョブ](gui/forms-and-jobs.html)** | フォームの 1 回の実行。ステータス、extravars、出力を持ち、ジョブ履歴に残ります |
| **[ランナー](runners.html)** | ジョブの実行場所。 **接続 > ランナー** で追加します。プレイブックには AnsibleForms ランナー（種類 `rte` ）、テンプレートやジョブには `awx` （AWX、または派生の `aap` や `ascender` ）、 `semaphore` 、 `rundeck` 、 `jenkins` を使います。フォームは `runner:` で 1 つを選ぶか、その種類の既定のランナーで実行されます |
| **[AnsibleForms ランナー](rte/runner/)** | AnsibleForms 独自のランナーで、種類は `rte` （アプリでは **AnsibleForms** ）。各ジョブを専用のコンテナーまたは Pod で実行する Go のプログラム、Runner です |
| **[Node ランナー](rte/run.html)** | 最初の AnsibleForms ランナー。 `AF_ROLE=rte` で起動したサーバーで、すべてのプレイブックを自身のコンテナー内で実行します。非推奨で、8.0 で削除されます |
| **[ランタイム環境](runtime-environments.html)** | 略して RTE。ジョブが実行されるイメージで、python、ansible-core、コレクションを備えます（ `ansibleforms-rte-full` または独自のもの） |
| **[承認ポイント](forms/approval.html)** | 承認ロールを持つユーザーが承認または拒否するまで、ジョブを一時停止する箇所 |
| **[ワークフロー](workflows/)** | 成功時、失敗時、または常にでつながれたプレイブック、承認、その他のワークフローのグラフ。AWX の構文で記述します |
| **[マルチステップフォーム](forms/multistep.html)** | 7 以降は非推奨。複数のプレイブックやテンプレートを順に実行するフォームで、ワークフローが置き換えます |
| **[通知チャネル](notification-channels.html)** | 通知や承認依頼の送り先となるメールサーバー、Slack や Teams の Webhook、Telegram のチャット、または Webhook |
| **[デザイナー](designer/)** | フォーム、プレイブック、インベントリ、ワークフローを編集するブラウザー上のエディター。一度に 1 人が使います |
| **[サブフォーム](forms/subform.html)** | `list` フィールドの行や `yaml` フィールドのオブジェクトを記述する、再利用可能なフィールドの集まり |
| **[定数](repositories/constants.html)** | すべてのフォームがプレースホルダー `$(NAME)` で参照できる値。 `controller_constants:` の下に置きます |
| **[コードとしての設定](repositories/config-as-code.html)** | git リポジトリに置かれ、双方向に読み書きされる設定、ロール、カテゴリ、定数 |
| **[設定シード](seed/)** | ランナーや認証情報などの管理オブジェクトを宣言する YAML ファイル（ `CONFIG_SEED_PATH` ） |
| **[永続フォルダー](customization/paths.html)** | 再起動やアップグレードをまたいで AnsibleForms が保持しなければならないファイルを置くフォルダー |
