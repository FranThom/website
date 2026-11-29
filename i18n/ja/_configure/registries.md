---
layout: default
title: レジストリ
nav_order: 10.5
has_children: true
has_toc: false
permalink: /registries.html
translated_from: 70b8bd5400fa60da18f7533caf5fff5635ea1e60
---

# レジストリ
{: .no_toc }

ランタイム環境のプッシュ先となるコンテナーレジストリ
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。7.9.0 から、デザイナーのランタイム環境のプッシュ先とプル元になるコンテナーレジストリに名前を付けます。

---

## このセクションの内容

| ページ | 内容 |
|---|---|
| [レジストリページ](registries/list.html) | レジストリのリスト、その列、レジストリを追加するダイアログ |
| [レジストリのページ](registries/registry-page.html) | レジストリのタブ、それを指定するランタイム環境、接続テストと削除 |

---

## 仕組み

7.9.0 からは、 **レジストリ** は独立した接続で、 **接続 > レジストリ** の **リポジトリ** のすぐ下で追加します。
レジストリは次のフィールドを持ちます。

| フィールド | 内容 |
|---|---|
| 名前 | ランタイム環境の `registry` がプッシュ先として指定する名前。たとえば `ghcr` |
| 説明 | 用途。任意 |
| アドレス | レジストリのホスト。ポートとパスがあればそれも含みます： `ghcr.io/myorg` 、 `registry.example.com:5000` |
| TLS チェック | 既定ではオンで、レジストリの証明書を検証します。自己署名証明書のレジストリではオフにします |
| 認証情報 | 任意： [接続 > 認証情報](credentials.html) にある種類が **コンテナーレジストリ** の認証情報。公開レジストリにはなし |
| 有効 | 既定ではオン。オフにすると、ここへのビルドもここからのプルもされません。 [レジストリをオフにする](#turning-a-registry-off) を参照 |

レジストリには常に https で接続します。 `https://` 付きで入力したアドレスはそれを除いて保存され、 `http://` を含むほかのスキームは
拒否されます。 **TLS チェック** がオフの場合、 [ビルダー](rte/builder.html) はレジストリの証明書を検証せずにイメージをプッシュして署名し、
**接続テスト** も証明書を検証しません。

**コンテナーレジストリ** の認証情報はログインだけを保持します。ユーザーとそのパスワードまたはトークンで、アドレスは持ちません。アドレスは
レジストリが保持するので、一つのログインで同じサービスの複数のレジストリに対応できます。レジストリ自体はシークレットを持ちません。

[ランタイム環境](rte/images.html#build-it-in-the-designer) は、レジストリを名前で指定し、その中のイメージのパスとタグも指定します。

```yaml
runner_rte:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

ビルドは、認証情報のログインでレジストリのアドレスにイメージをプッシュし、その TLS チェックをビルダーに送ります。そのランタイム環境を
指定するフォーム（ `executionEnvironment` ）のジョブは、同じレジストリから同じログインでイメージをプルします。

---

## レジストリをオフにする

オフにしたレジストリはそのまま保持されますが、再びオンにするまで何もそれを使いません。

行メニューの **無効にする** を使うとすぐにオフになります。 **詳細** タブの末尾にある **有効** スイッチを使う場合は、 **保存** で書き込まれます。
オフの間は、それを指定するランタイム環境のビルド、そこからイメージをプルするジョブ、その **接続テスト** が拒否され、いずれも
`The registry '<name>' is disabled` と表示されます。別のレジストリが代わりに使われることはありません。

---

## 使用中の認証情報

レジストリがサインインに使う認証情報は、データベースが接続に使う認証情報と同じく使用中になります。

レジストリがそれを指定している間は、削除も名前の変更もできません。そのページの **使用元** タブにはレジストリが表示されます（
[使用中の認証情報](credentials.html#credentials-in-use) を参照）。レジストリを削除しても、その認証情報はそのまま残ります。

ランタイム環境がレジストリを指定している間は、レジストリ自体も削除できません。拒否のメッセージにはそれぞれの名前が示されます。先にそこで別のレジストリを指定してください。

---

## レジストリを管理できるユーザー

レジストリは、ほかの接続と同じロールオプションに従います。

リスト、レジストリのページ、その API には、ロールオプション `showSettings` または `showConnectionsSettings` が必要です。 **コンテナーレジストリ**
の認証情報は、ランナーのものと同じく、変更も指定も管理者が行います（
[認証情報を変更できるユーザー](credentials.html#who-may-change-a-credential) を参照）。レジストリにその認証情報でサインインさせること、
またはそれを指定するレジストリのアドレスを変更することは管理者だけができます。そのログインがそのアドレスに送られることになるためです。
ほかのユーザーも、すでに指定されている認証情報のままレジストリを保存し直すことはできます。

[構成シード](seed/) で宣言されたレジストリは、そのページでは読み取り専用です。代わりにシードファイルで変更してください。

---

## 構成シード

シードは、 `registries:` セクションでレジストリを宣言します。このセクションは、指定する認証情報の後に適用されます。

各項目には `name` と `url` があり、任意で `description` 、種類が registry の `credential` 、 `tls_verify` （指定しなければオン）、
`enabled` （ `false` でオフ）があります。認証情報は同じシードの `credentials` セクションのものでも、アプリで作成したものでもかまいません。

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name a runtime environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

完全な [例](seed/example.html) と、シードが宣言したものをどう管理するかについては [管理対象オブジェクト](seed/managed-objects.html) を参照してください。

---

## git リポジトリ内

用途 **レジストリ** （ `use_for_registries` ）を持つリポジトリは、保持できるほかの接続と同じく、レジストリを保持します。

そのリポジトリの任意の YAML ファイルにある `controller_registries:` リストの各エントリは、シードの `registries:` セクションの一項目です。
認証情報がまだないエントリは待機し、次に認証情報がプルされたときに再び読み込まれます。ランタイム環境がまだ指定しているエントリは
削除できません。 [git での設定](repositories/config-as-code.html#registries) を参照してください。

---

## REST API

スクリプトは、ページと同じロールオプションで、 `/api/v2/registry` の下の [REST API](api/) を通じてレジストリを管理します。

| 呼び出し | 動作 |
|---|---|
| `GET /api/v2/registry` | レジストリを一覧表示します。それぞれに、それを指定するランタイム環境の数（ `used_by_count` ）が付きます |
| `GET /api/v2/registry?name=<name>` | その名前のレジストリを取得します |
| `GET /api/v2/registry/<id>` | 一つのレジストリを、それを指定するランタイム環境（ `used_by` ）とともに取得します |
| `POST /api/v2/registry` | レジストリを追加します。 `name` と `url` 、任意で `description` 、 `credential` 、 `tls_verify` 、 `enabled` |
| `PUT /api/v2/registry/<id>` | レジストリを変更します |
| `DELETE /api/v2/registry/<id>` | レジストリを削除します。ランタイム環境が指定している間は拒否されます。その認証情報は残ります |
| `POST /api/v2/registry/<id>/check` | テストします。認証情報のログインでその v2 API にサインインします |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

有効ではないアドレス、または存在しない `credential` や種類が registry ではない `credential` は `400` で拒否されます。
