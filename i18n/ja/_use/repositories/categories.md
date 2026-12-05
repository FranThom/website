---
layout: default
title: カテゴリ
parent: Git リポジトリ
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# カテゴリ
{: .no_toc }

フォームページのフォームをまとめ、controller_categories: の下に保持する
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者とデザイナー向けです: カテゴリはフォームページのメニューのツリーをアイコン付きで作り、フォームは自分が属するカテゴリを指定します。

---

## リポジトリ内のカテゴリ

カテゴリは `controller_categories:` の下のリストで、用途の種類 **カテゴリ** を持つリポジトリ (多くても 1 つ) から読み取られます。

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # required, exactly so
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategories
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

用途の種類 **カテゴリ** は、リポジトリの **用途** ステップの **デザイナー** の下にあります ( [用途の種類](config-as-code.html#the-usage-types) を参照)。リポジトリ内で最上位に `controller_categories:` を持つ YAML ファイルは、名前やフォルダーに関係なくカテゴリを保持します。1 つのファイルにすべてを入れることも、複数のファイルに分けることもでき、各カテゴリは一度だけ記述します。まだカテゴリを持たないリポジトリでは、最初のカテゴリが `categories/categories.yaml` に入ります。

カテゴリのリポジトリがない場合、7.9.0 からカテゴリはローカルフォルダー [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) にある同じ形式のファイルで、デザイナーの **プッシュ** でリポジトリに移せます ( [ローカルの内容のプッシュ](designer.html#pushing-local-content) を参照)。

---

## カテゴリのフィールド

`controller_categories:` の各項目と、カテゴリの `items` の各項目には次のフィールドがあります。

| フィールド | 内容 |
|---|---|
| `name` | カテゴリの名前。`/` を含まない 2 から 50 文字で、同じ階層のカテゴリの中で一意。必須 |
| `icon` | 無料の [Font Awesome 6](https://fontawesome.com/search?ic=free) アイコンの名前: `bars`、 `database`、 `server`。必須 |
| `items` | サブカテゴリ。それぞれ同じフィールドを持つカテゴリです (3.1.0 から) |

`Default` カテゴリは必須で、最上位に `name: Default` と `icon: bars` のとおりに置きます。名前やアイコンを変える、移動する、 `items` を持たせると、すべての保存が失敗します。カテゴリを指定していないフォームはここに入ります。

---

## フォームでの使い方

フォームは `categories` にカテゴリをパスで並べます: サブカテゴリのパスは、親の名前、 `/` 、自分の名前です。

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

フォームは指定した各カテゴリの下に表示され、常に **すべてのフォーム** の下にも表示されます。 `categories` のないフォームは **Default** の下に表示されます。カテゴリを移動したり名前を変えたりすると、そのパスとサブカテゴリのパスが変わります: 古いパスを指定したままのフォームはその下に表示されなくなり、デザイナーがそのパスを挙げて警告します。

---

## デザイナーでの編集

デザイナーの **カテゴリ** セクションでカテゴリを編集するには、 `allowFormDesign` [ロールオプション](roles.html#role-options) が必要です。ない場合は読み取り専用です。ファイルエクスプローラーには `controller_categories:` を持つファイルが並び、 **新しいフォルダー** と **新しいファイル** で追加し、行の赤い × で削除します。開いたファイルは 3 つのタブに表示されます。

| タブ | 表示する内容 |
|---|---|
| **ビジュアル** | カテゴリの表: **カテゴリを追加** 、 **サブカテゴリを追加** 、上下への移動、上のカテゴリの下に入れる、親から出す |
| **YAML** | ファイルそのもの。コメントは保たれ、最上位のキーは `controller_categories:` だけです |
| **プレビュー** | カテゴリから作られるフォームページのメニュー |

**保存** でファイルを書き込みます。リポジトリがある場合、デザイナーでのすべての保存と同じく、変更はその **プッシュ** を待ちます ( [デザイナーとプッシュ](designer.html) を参照)。セクション、ツールバー、エクスプローラーについて詳しくは [デザイナー](../designer/) を参照してください。
