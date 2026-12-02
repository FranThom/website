---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# Go で書かれた RTE Runner
{: .no_toc }

各ジョブを専用のコンテナーで実行する、Go で書かれた Runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。RTE Runner とは何か、Node RTE とどう違うか、どこで実行するかを説明します。

| ページ | 内容 |
|---|---|
| [Docker と Podman](docker.html) | コンテナーホスト上で、イメージまたは静的バイナリとして実行します |
| [Kubernetes](kubernetes.html) | クラスター内で各ジョブを専用の Pod で実行します。必要な Role も説明します |
| [設定](settings.html) | 読み込むすべての環境変数とその既定値 |

---

## Runner とは

RTE Runner は独立した製品 [ansibleforms/runner](https://github.com/ansibleforms/runner) で、RTE を Go に移植したものです。

RTE と同じようにコントローラーに参加し、コントローラーが渡すプレイブックとワークフローを実行します。Node RTE とは異なり、自分のコンテナーでは
プレイブックを実行しません。各ジョブは Docker、Podman、Kubernetes 上の新しい専用コンテナーで動き、ジョブが終わるとそのコンテナーは削除されます。

対応するのはソケットモード `outbound` と `inbound` だけです（ [モード](../modes.html) を参照）。非推奨のデータベースモードは 8.0 まで
Node RTE に残ります。データベースモードのままの RTE は、 [データベース（非推奨）](../modes.html#database-deprecated) のとおり、先にソケットモードに移行します。

---

## 仕組み

コントローラーは各ジョブを自分の Runner のいずれかに渡します。プレイブックのファイルとジョブの認証情報は、その Runner 向けに封印されます。

1. **ジョブのコンテナー** ：Runner はジョブのために [`RTE_IMAGE`](settings.html) のコンテナーを起動し、その標準入力にジョブ
   （ファイル、extra vars、シークレット）を書き込みます
2. **実行** ：そのコンテナーの中で Runner 自身のバイナリが、イメージの ansible-core でプレイブックを実行します。インベントリ、
   認証情報、limit、extra vars も渡します
3. **出力** ：ジョブの出力、イベント、終了は番号付きの行として返ります。Runner はそれをコンテナーのログとして読み、シークレットを
   マスクしてコントローラーに送ります
4. **終了** ：ジョブが終わるとコンテナーは削除されます。中止するとコンテナーが停止します

Runner とジョブの間では、ネットワーク上でもディスク上でも何も共有しません。再起動した Runner はジョブのコンテナーを見つけて中断した所から
読み続け、コントローラーがまだ保存していないものは再接続後に再び送られます。

---

## 一時停止と再開

Runner 7.10.0 から、Node RTE と同じく、Docker、Podman、Kubernetes でプレイブックのジョブを一時停止して再開できます。

一時停止すると、プレイブックは実行中のタスクを終えてから、プロセスを生かしたまま次のタスクの前で止まり、再開すると続行します。
Runner は再起動をまたいで一時停止を保持し、再起動でコンテナーを失ったプレイブックは、最初の未完了のタスクから再開します。

一時停止がすべてのジョブに届くわけではありません。

- Kubernetes では、Runner を 7.10.0 にアップグレードする前に開始したジョブは一時停止できません
- ジョブに届かない一時停止は Runner がログに記録し、ジョブはそのまま実行を続けます

---

## モードとエンジン

Runner の形を決める設定は二つです。コントローラーとの接続方法と、ジョブのコンテナーを動かすものです。

| `RTE_MODE` | 参加の方法 |
|---|---|
| `outbound` （既定） | コントローラーに接続し、ソケットを一本開いたままにします。Runner の側で開くポートはありません |
| `inbound` | コントローラーが接続してきます。コントローラーから到達できても、その逆はできない Runner 向けです |

| `RTE_ENGINE` | Runner に必要なもの |
|---|---|
| `docker` | マウントした Docker ソケット（別の場所にある場合は `RTE_ENGINE_SOCKET` または `DOCKER_HOST` ） |
| `podman` | マウントした Podman ソケット（別の場所にある場合は `RTE_ENGINE_SOCKET` または `CONTAINER_HOST` ） |
| `kubernetes` | サービスアカウントに必要な [Role](kubernetes.html#the-role) を持つ Pod |

`RTE_ENGINE` がない場合、Pod の中で動いていれば `kubernetes` を、それ以外では `docker` を選びます。

Runner は RTE と同じように参加します。参加を申請して管理者の承認を待つか、 [参加トークン](../../runners/registration.html#join-tokens)
ですぐに承認されます（ [登録](../../runners/registration.html) を参照）。

---

## ジョブのイメージ

ジョブは、フォームが別のイメージを指定しない限り、 `RTE_IMAGE` が指定するイメージ（既定は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` ）で動きます。

イメージは python と ansible-core、そしてプレイブックが使うコレクションとライブラリを備えています。Runner 自身はどちらも持たず、
Node.js も Python もない小さなバイナリ一つです。ほかの [RTE イメージ](../images.html) や、python と ansible-core を含む独自のイメージも
使えます。 [独自の RTE のビルド](../images.html#build-your-own-rte) のとおりにビルドしてください。

---

## ジョブごとのイメージ

7.9.0 から、ジョブは別のイメージで動けます。コントローラーがそれをジョブとともに送り、Runner はジョブの開始前にプルします。

イメージは、フォームが `executionEnvironment` で指定するもの、なければ [ランナーのページ](../../runners/runner-page.html#an-rtes-settings) の
**既定のイメージ** 、それもなければ `RTE_IMAGE` です。コントローラーは許可されたイメージだけを提供します。フォームは `rte-full` 、
`rte-core` 、またはビルドに成功したデザイナーのランタイム環境を指定します（ [ランタイム環境](../../forms/ansible.html#its-runtime-environment) を参照）。

Runner の二つの設定で、ジョブが動くイメージを選び、制限します。

| 変数 | 動作 |
|---|---|
| `RTE_IMAGE` | イメージを指定しないジョブのイメージ（ランナーのページの **既定のイメージ** がこれより優先されます） |
| `RTE_IMAGES_ALLOWED` | ジョブが指定できるイメージのパターン。カンマ区切りで、 `*` は任意の文字列（ `ghcr.io/myteam/*` ）。空：すべて |

Runner は実行するプレイブックについてコントローラーを信頼するので、既定ではコントローラーが送るどのイメージも受け入れます。 `RTE_IMAGES_ALLOWED` は、
共有の、または信頼度の低いコントローラーのために Runner の側で確認を加えます。パターンはスラッシュを含めてイメージ全体に一致し、
どのパターンにも一致しないイメージのジョブを、Runner はそのイメージ名を示して拒否します。

プライベートイメージは、その [レジストリ](../../registries.html) のログイン情報でプルします。ログイン情報はジョブとともに封印されて送られ、
その一回のプルだけに使われ、ジョブには渡されません。Kubernetes では、ジョブの Pod は代わりに `RTE_IMAGE_PULL_SECRETS` が指定するシークレットでプルします。

---

## Node RTE との比較

コントローラーから見るとどちらも種類が RTE のランナーで、一つのコントローラーが両方を持つこともできます。

| | Node RTE | RTE Runner |
|---|---|---|
| 言語 | Node.js。 `AF_ROLE=rte` の AnsibleForms サーバー | Go。静的バイナリ一つ |
| モード | `outbound` 、 `inbound` 、 `database` （非推奨） | `outbound` と `inbound` |
| プレイブックの実行場所 | RTE 自身のコンテナー内で、子プロセスとして | ジョブごとの新しい `RTE_IMAGE` のコンテナー内 |
| 必要なもの | 自身のイメージ内の python と ansible | Docker または Podman のソケット、または Kubernetes の Role |
| 一時停止と再開 | あり | あり。7.10.0 から、Docker、Podman、Kubernetes で |
| イメージ | `ansibleforms-rte-base` 、 `-core` または `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## リリース

Runner のバージョンは AnsibleForms のバージョンに従います。7.8.0 以降、アプリの各リリースに同じバージョンの Runner があります。

各リリースは、amd64 と arm64 用のイメージ `ghcr.io/ansibleforms/ansibleforms-rte-runner` と、amd64 と arm64 用の Linux 静的バイナリを
その `SHA256SUMS` とともに、ansibleforms/runner の [リリース](https://github.com/ansibleforms/runner/releases) に公開します。
変更点は [変更履歴](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md) にあります。

Runner は、リリースにかかわらず、同じソケット契約のどのコントローラーとも動作します。
