---
layout: default
title: 定数
parent: Git リポジトリ
nav_order: 8
redirect_from:
  - /config/constants.html
translated_from: 67f41310ac3a4099980c597b279e7bfe14483cf2
---

# 定数
{: .no_toc }

すべてのフォームで再利用できる値を、git の controller_constants: の下に保持する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

デザイナー向けです: 定数は、サーバーのアドレスやデータセンターの一覧など、多くのフォームが共有する値を保持します。一度書けば、どのフォームからも名前で参照できます。

---

## リポジトリ内の定数

定数は `controller_constants:` の下の 1 つのマップで、用途の種類 **定数** を持つリポジトリ (多くても 1 つ) から読み取られます。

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

用途の種類 **定数** は、リポジトリの **用途** ステップの **デザイナー** の下にあります ( [用途の種類](config-as-code.html#the-usage-types) を参照)。リポジトリ内で最上位に `controller_constants:` を持つ YAML ファイルは、名前やフォルダーに関係なく定数を保持します。1 つのファイルにすべてを入れることも、複数のファイルに分けることもでき、各定数は一度だけ記述します。まだ定数を持たないリポジトリでは、最初の定数が `constants/constants.yaml` に入ります。

定数の値は自由です: テキスト、数値、真偽値、リスト、マップのいずれでもよく、好きなだけ深く入れ子にできます。キーが定数の名前で、同じ階層のキーの中で一意です。

定数のリポジトリがない場合、7.9.0 から定数はローカルフォルダー [`CONSTANTS_PATH`](../customization/#env_CONSTANTS_PATH) にある同じ形式のファイルで、デザイナーの **プッシュ** でリポジトリに移せます ( [ローカルの内容のプッシュ](designer.html#pushing-local-content) を参照)。

---

## フォームでの使い方

どのフォームもすべての定数を持ち、フィールドと同じように [プレースホルダー](../expressions/placeholders.html) で名前を指定します: `$(SERVERX)` 、またはその一部を `$(VCENTER.fqdn)` で指定します。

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

プレースホルダーは、expression フィールドの中に入るのと同じように定数の中に入ります: `$(VCENTER)` はマップ全体を、 `$(VCENTER.fqdn)` はその値の 1 つを、 `$(DATACENTERS[0])` はリストの最初の項目を返します。フォームの `varsFiles` の値も同じように名前で指定するので、その名前は定数の名前と重ならないようにしてください。

定数はそれだけでは extravar になりません: プレイブックが受け取るのはフォームのフィールドで、定数ではありません。定数を渡すには、上の `local_out` フィールド `vcenter` のようにフィールドに与えます ( [ローカル式](../expressions/local.html) を参照)。再実行や保存したジョブは定数を保持せず、その時点の定数を読み取ります。

---

## デザイナーでの編集

デザイナーの **定数** セクションで定数を編集するには、 `allowFormDesign` [ロールオプション](roles.html#role-options) が必要です。ない場合は読み取り専用です。ファイルエクスプローラーには `controller_constants:` を持つファイルが並び、 **新しいフォルダー** と **新しいファイル** で追加し、行の赤い × で削除します。開いたファイルは 3 つのタブに表示されます。

| タブ | 表示する内容 |
|---|---|
| **ビジュアル** | 定数のアウトライン: **定数を追加** 、 **サブキーを追加** 、上のキーの下に入れる、親のキーから出す |
| **YAML** | ファイルそのもの。コメントは保たれ、最上位のキーは `controller_constants:` だけです |
| **プレビュー** | 各定数と、コピーできるその参照 `$(NAME)` 、それを使うフォーム |

**保存** でファイルを書き込みます。リポジトリがある場合、デザイナーでのすべての保存と同じく、変更はその **プッシュ** を待ちます ( [デザイナーとプッシュ](designer.html) を参照)。フォームのセクションでは、ツールバーの **定数を挿入** で、YAML のカーソル位置に定数の参照を入れます。
