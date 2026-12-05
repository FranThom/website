---
layout: default
title: Kubernetes
parent: アップグレード
nav_order: 4
translated_from: fa2d66055d3b9129c2c23753cd54bd4f646cb3ad
---

# Kubernetes
{: .no_toc }

Helm チャートで作成したインストールをアップグレードします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

チャートの各バージョンは 1 つの AnsibleForms リリースをデプロイします。アップグレードでは、既存の values を使って新しいチャートのバージョンをインストールします。永続ボリューム上のデータはそのまま残ります。何も変更しないアップグレードでは、Pod には手が加えられません。

---

## アップグレードの前に

問題が起きたときに元に戻せるよう、アップグレードの準備をします。

* **設定 → バックアップ** で **バックアップを取ります** 。新しいリリースは初回起動時にデータベースのスキーマをアップグレードします。
* 現在のバージョンと新しいバージョンの間のリリースについて **[変更履歴](../changelog) を読みます** 。
* **新しいメジャーバージョンに移行しますか?** 先に [v7 へのアップグレード](../upgrade-7.html) に従ってください。
* values の変更点について **チャートの [変更履歴](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) を読みます** 。
* **生成された認証情報を使っている場合** （ `secrets.generate` ）は、 `<release>-secrets` Secret をバックアップしてください。 `ENCRYPTION_SECRET` は復元できません。
* **7.2 から移行しますか?** サーバー Pod 内のランナーのモードが変わります。 [7.2 から 7.3 へ](#from-72-to-73) を参照してください。
* **7.8 から移行しますか?** ランナーは各ジョブを専用の Pod で実行します。 [7.8 から 7.9 へ](#from-78-to-79) を参照してください。

---

## 7.2 から 7.3 へ

チャート 7.3.0 では、アプリの隣にあるランナー（チャート 7.9.0 までは Node ランナー）を、7.3.0 で非推奨になり 8.0.0 で削除されるデータベースモードから移行します。アプリは `127.0.0.1` のランナーに接続して 1 本の WebSocket を開いたままにします（ `RTE_MODE=inbound` 、 [モード](../rte/modes.html) を参照）。

* `rte` コンテナーは `DB_HOST` 、 `DB_USER` 、 `DB_PASSWORD` 、 `ENCRYPTION_SECRET` 、 `RTE_URL` を受け取らなくなり、ジョブのファイルを共有ボリュームから取得します（ `RTE_FILES=local` ）
* チャートの設定シードは、トークンとアドレスを持つ AnsibleForms の認証情報と、それでサインインする `rte_mode: inbound` のランナーを宣言します。チャートのシードを使っていれば、何もする必要はありません
* `containers.rte.seedRunner: false` を指定している場合や独自の設定シード（ `CONFIG_SEED_PATH` ）を使っている場合、ランナーは自分自身を追加しなくなります。シードまたは **接続 → ランナー** で自分で宣言してください。 `http://127.0.0.1:<port>` とトークンを持つ AnsibleForms の認証情報と、それを指定する `rte_mode: inbound` の種類 AnsibleForms のランナーです。方法はアップグレード後に Helm が表示するノートに記載されています

7.3.0 以降、チャートは `runner.enabled` でランナーだけをインストールすることもできます（[Kubernetes 上のランナー](../installation/kubernetes.html#a-runner-on-kubernetes) を参照）。

---

## 7.8 から 7.9 へ

チャート 7.9.0 では、Node ランナーに代わって Go の [Runner](../rte/runner/) が各ジョブを専用の Pod で実行します（[RTE イメージを選ぶ](../installation/kubernetes.html#4-choose-the-rte-image) を参照）。

* 共有ボリュームから読むプレイブックのファイルは、そのリポジトリか `containers.rte.podPerJob.mounts` に置きます
* `containers.rte.podPerJob.enabled: false` にすると Node ランナーのまま、各ジョブはこれまでどおりそのコンテナーで動きます
* `keepOnUninstall` は `helm uninstall` でボリュームと鍵を残します。 [アンインストール](../installation/kubernetes.html#uninstalling) を参照

### ボリュームのロールやコレクションを使うプレイブック

Docker では、各ジョブはボリュームのロールとコレクションを `/etc/ansible/roles` と `/etc/ansible/collections` で受け取ります。Kubernetes のジョブの Pod は [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-rte-image) にあるものしかマウントせず、それらを使うプレイブックは失敗します。

values ファイルで、両方を読み取り専用で各ジョブの Pod にマウントします。

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # rte コンテナー内
          mountPath: /etc/ansible/roles                     # 各ジョブの Pod 内
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

パスは先にボリューム上に必要です。ないと Kubernetes が root 所有の空フォルダーを作り、`ansible.cfg` なら全ジョブが失敗します。

---

## 1. 新しいチャートのバージョンを探す

チャートリポジトリを更新し、利用できるチャートのバージョンを一覧表示します。

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. リリースをアップグレードする

インストール時と同じ `helm upgrade` コマンドを、自分の values ファイルと新しいチャートのバージョンを指定して実行します。

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version 7.0.0
```

OCI レジストリを使う場合は、チャートとして `oci://ghcr.io/ansibleforms/charts/ansibleforms` を指定します。

---

## 3. アップグレードを確認する

新しい Pod を待ってから、Web サーバーとデータベース接続の両方を確認するチャートのテストを実行します。

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

AnsibleForms では、 **ヘルプ → バージョン情報** で実行中のバージョンを確認でき、 **設定 → ステータス** でデータベース、スキーマ、AnsibleForms が依存するその他のシステムの状態を確認できます。

---

## ロールバック

Helm はリリースの履歴を保持しています。前のリビジョンに戻すには次のようにします。

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

アップグレード済みのデータベースで起動しない場合は、バックアップを復元します（チャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) を参照）。
