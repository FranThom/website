---
layout: default
title: イメージの中身
parent: ランタイム環境
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# ランタイム環境の中身
{: .no_toc }

公開されている三つのイメージ、独自のイメージ、ランナーが話す契約
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## RTE イメージ

ランタイム環境とは、ジョブが実行されるイメージです。python、ansible-core、そしてプレイブックが使うコレクションとライブラリを備えます。三つがレイヤーで公開されており、それぞれが前のものの上に構築され、タグはコントローラーと同じです（ [イメージのタグ](../installation/#image-tags) を参照）。

| イメージ | 中身 | 用途 |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js と コントローラー（ [Node ランナー](run.html) ）、git、ssh、sshpass。python も ansible もないので、単体ではプレイブックを実行しません | 独自の python と ansible のバージョンでイメージをビルドする場合 |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | base に、python 3.14、ansible-core、いくつかの一般的なライブラリ（ `jmespath` 、 `netaddr` 、 `requests` 、 `paramiko` ）を加えたもの。コレクションはありません | プレイブックが使うコレクションとライブラリだけを含む、より小さなイメージをビルドする場合 |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | core に、同じ ansible-core 上の `ansible` パッケージと、AnsibleForms 6.5 のイメージにあったもの（NetApp、AWS、community のコレクション、 `pandas` 、 `pyvmomi` 、 `boto3` 、mariadb クライアント、ytt、いくつかの OS ツール）を加えたもの | そのまま実行します。6.5 のプレイブックは使っていたものを見つけられます |

[ランナー](runner/) は各ジョブをそのいずれかのコンテナーで実行し（設定しない限り `rte-core` ）、Node ランナーはそのいずれかの中で自身が動作します。すべてのレイヤーはユーザー `node` （uid 1000）で動作し、プレイブックもそのユーザーで実行されます。

7.6.0 からは、すべてのレイヤーが同じタグで `linux/amd64` と `linux/arm64` 向けに公開されます。自分でビルドするイメージは、ビルドするマシンのアーキテクチャ向けになります。arm64 のホスト向けには、arm64 のマシンでビルドするか、 `docker buildx build --platform linux/arm64` を使います。

---

## 独自の RTE のビルド

`ansibleforms-rte-core` の上に構築し、プレイブックが使うコレクションと python ライブラリを追加します。NetApp 用の Dockerfile の例です。

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

python の環境とコレクションのフォルダーは `node` の所有なので、これらのインストールに root は不要です。OS のパッケージをインストールするレイヤーでは、そのために `USER root` に切り替え、最後に `USER node` に戻します。独自の python と ansible を使うには、どちらも含まない `ansibleforms-rte-base` の上に構築します。

イメージはコントローラーのリリースに合わせてください。 `:7` はコントローラーの `:7` に追従します。コレクションとロールは、組み込む代わりに `/etc/ansible/collections` と `/etc/ansible/roles` にマウントすることもできます。その場合は変更のたびにリビルドする必要はありませんが、実行されるものはそのボリュームに依存します。python ライブラリは常にイメージに含めます。すべてを組み込むと再現性があり起動も速いので、本番環境ではこの方法を使ってください。

デザイナーでも、このようなイメージを定義してビルドできます。 [デザイナーで](designer.html) を参照してください。

---

## 契約

コントローラーと AnsibleForms ランナーが共有しなければならないのは契約で、両者が報告する番号です。古いリリースのランナーも、両者が同じ契約で通信する限り、新しいコントローラーと引き続き動作します。リリースで契約が変わる場合は、そのリリースノートにランナーの更新が必要であると記載されます。各モードにはそれぞれの契約があります。

| モード | 契約 | 一致しない場合 |
|---|---|---|
| アウトバウンド、インバウンド | 3。7.3.0 で追加 | コントローラーはコード `4409` でランナーのソケットを閉じ、 *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused* とログに記録します。アウトバウンドのランナーは *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds* とログに記録します。別の契約で送られたジョブは拒否されます |
| データベース（非推奨） | 2。7.0.0 から | ランナーはコントローラーのジョブを拒否します |

ランナーの **接続テスト** は、ランナーがどの契約で通信し、コントローラーがどの契約を必要としているかを示します（ [接続テスト](../runners/runner-page.html#test-connection) を参照）。 **ステータス** ページの **ランナー** の行でも同じ確認が行われます。
