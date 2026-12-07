---
layout: default
title: デザイナーで
parent: 実行環境
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# デザイナーの実行環境
{: .no_toc }

デザイナーで実行環境を定義し、git に保存してビルドします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

フォーム作成者と管理者向けです。7.9.0 から、プレイブックが必要とするイメージを記述し、ビルダーにビルドさせます。

---

## デザイナーでビルドする

7.9.0 から、実行環境をデザイナーで記述できます。 [ビルダー](builder.html) がそのイメージをビルドし、プッシュして署名します。

1. リポジトリに用途 **実行環境** を設定します（設定 > リポジトリ）。定義はそこに保存されます。
2. デザイナーで **実行環境** を開き、 **新しい実行環境** をクリックして、 **ビジュアル** または **YAML** で入力します。
3. **保存** し、 **プッシュ** でリポジトリにコミットして、 **ビルド** します。ビルドは **ジョブ** ページのジョブになり、ログをライブで確認できます。

各実行環境はアプリのリリースの `ansibleforms-rte-base` からビルドされるため、タグ `app` で古いリリース向けにビルドされたイメージは、 **実行環境** ページにその旨が **再ビルド** とともに表示されます。

フォームは、ビルドが成功した実行環境を `executionEnvironment: rte-netapp` のように指定することで、そこでジョブを実行します。各ジョブを専用のコンテナーで実行するランナーが必要です（ [実行環境](../forms/ansible.html#its-execution-environment) を参照）。

---

## 定義

各実行環境はリポジトリ内のその名前の専用フォルダーで、定義だけを保持します。

```text
rte-netapp/
  rte.yaml
```

その `rte.yaml` には、イメージに入れるものを `runner_execution_environments:` の下に記述します。

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

名前以外のキーはすべて省略できます。 **YAML** タブのツールバーで、各部分をダイアログで設定できます。

7.10.0 より前のキーは `runner_rte:` で、今も読み込まれます。Designer はファイルのエントリを保存するときにその名前を変更します。

| キー | 内容 |
|---|---|
| `name` | 実行環境の名前で、フォルダーとイメージの名前にもなります。小文字、数字、ドット、ダッシュ、アンダースコアが使えます |
| `arch` | `all` は公開イメージと同じく amd64 と arm64 の 1 つのイメージ、または `amd64` か `arm64` のみ。省略時は `all` 。ビルダーのホストと異なるアーキテクチャには [そのホストの QEMU](builder.html#amd64-and-arm64) が必要です |
| `python` | イメージで実行する python。3.11 から 3.15 まで。省略時は 3.15 |
| `ansible_core` | その python で動く ansible-core のリリース（ `2.22` ）またはバージョン（ `2.22.0` ）。省略時は動く中で最新のもの |
| `ansible_collections` | コレクション。それぞれ `name` （namespace.name）と任意の `version` 。省略時は最新。各コレクション自体が必要とするもの、その `requirements.txt` と `bindep.txt` （または `meta/execution-environment.yml` ）は、ansible-builder と同じく一緒にインストールされます |
| `python_packages` | Python パッケージ。 `requirements.txt` の行として記述します |
| `os_packages` | Debian 13（trixie）のパッケージ |
| `registry` | `name` ： [接続 > レジストリ](../registries.html) のレジストリで、そのアドレス、TLS の確認、ログインを保持します。 `path` ：その中のイメージのパス、省略時はその名前。 `tag` ： `app` はアプリのリリース（ `7.9.0` ）で、再ビルドが各アップグレードに追従します。または独自のタグ |
| `sbom` | `true` でソフトウェア部品表（SBOM）をイメージに添付します |
| `sign` | `credential` ：ビルダーが cosign 3 でイメージに署名する **署名鍵** の認証情報。cosign 3 の `cosign verify --key <public key>` で確認します（cosign 2 はその署名を読めません） |

Dockerfile、 `ansible.cfg` 、requirements ファイルは、定義とアプリのリリースからビルドのたびに書き直されるため、リポジトリ内で古くなることはありません。 **ファイル** タブには、ビルダーが受け取るとおりに表示されます。

---

## 実行環境のセクション

このセクションには、ほかのセクションと同じく、デザイナーのファイルエクスプローラーとエディターがあります。エクスプローラーには各定義が表示され、そのヘッダーに **新しい実行環境** があります。 **ビジュアル** タブには実行環境の元になる **ベースイメージ** が表示され、 **YAML** タブにはテキストエディターのボタンがあり、 **検証** は開いている YAML を確認します。実行環境の履歴はそのファイルの git の履歴で、各バージョンにその項目が表示されます（ [デザイナー](../designer/) を参照）。
