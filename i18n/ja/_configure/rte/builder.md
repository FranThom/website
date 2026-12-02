---
layout: default
title: RTE ビルダー
parent: RTE
nav_order: 6
translated_from: 27445559c75fb7a1d78274482495e78a7280c470
---

# RTE ビルダー
{: .no_toc }

デザイナーのランタイム環境をビルドするビルダーを実行します
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ビルダーとは

RTE ビルダーは独立した小さな製品 [ansibleforms/builder](https://github.com/ansibleforms/builder) で、AnsibleForms の各リリースと同じバージョンでリリースされます。

ランナーと同じく **設定 > 接続 > ビルダー** で追加し、自分の名前とトークンでコントローラーに接続します。
誰かがランタイム環境をビルドすると、コントローラーはその Dockerfile を書き、オンラインのビルダーにビルドを渡します。
レジストリのログイン情報と署名鍵は、そのビルダー向けに封印されます。ビルダーは BuildKit でイメージをビルドしてプッシュし、求められれば署名して、
ビルドのログを **ジョブ** ページのジョブとして送り返します。

プッシュ先は、ランタイム環境が指定するレジストリ（ [接続 > レジストリ](../registries.html) のいずれか）で、そのレジストリのアドレスと
認証情報のログインを使います。レジストリの **TLS チェック** がオフの場合は、自己署名証明書のために、証明書を確認せずにプッシュと署名を行います。

ビルダーには、ランタイム環境を持つコントローラー（AnsibleForms 7.9.0 以降）が必要です。コントローラーのデータベースもリポジトリも読まず、プレイブックも実行しません。

---

## インストール

ビルダーはコントローラーとプッシュ先のレジストリに接続し、外部からビルダーに到達するものはありません。次の三つの方法でインストールします。

| 方法 | 説明のある場所 |
|---|---|
| インストーラー | [ビルダー](../installation/installer.html#a-builder) ： `--role builder` 。Docker、Podman、Kubernetes 上、またはサーバー上に直接。BuildKit は root のサービスです |
| Helm チャート | [Kubernetes 上のビルダー](../installation/kubernetes.html#a-builder-on-kubernetes) ：チャートのビルダーモード、 `builder.enabled` |
| 手動 | 下記の [Docker](#docker) 、 [Docker Compose](#docker-compose) 、 [Podman](#podman) |

インストーラーとチャートはビルダーに専用のトークンを与え、参加を申請させるか、参加トークンで参加させます。
[コントローラーへの参加](#joining-the-controller) を参照してください。

---

## コントローラーへの参加

コントローラーは、 [ランナー](../runners/registration.html) と同じく、次の三つの方法のいずれかでビルダーを受け入れます。

| 方法 | 手順 |
|---|---|
| 先に追加する | **設定 > 接続 > ビルダー** を開いて **新規** をクリックし、名前と RTE トークンの認証情報を指定します（一覧の下の **認証情報を追加** で、16 文字以上のトークンを持つものを作成できます）。その名前を `RTE_NAME` に、認証情報のトークンを `RTE_TOKEN` にしてビルダーを起動すると、すぐに接続します |
| 管理者が承認する | 名前と専用のトークンで起動したビルダーは、参加を申請して待ちます。管理者は、表示されたフィンガープリントがインストーラーの出力と同じであることを確認してから、 **ビルダー** の一覧の上の通知で承認します |
| 参加トークンを使う | `POST /api/v2/runner/jointoken` で作成した [参加トークン](../runners/registration.html#join-tokens) （ビルダー一つなら `maxUses: 1` ）を `RTE_JOIN_TOKEN` に指定すると、初回にビルダーが承認されます。その後は自分の `RTE_TOKEN` でサインインします |

承認されたビルダーは自分の `RTE_TOKEN` でサインインし、コントローラーはそれを認証情報に保存します。このトークンはビルダーの側で保管してください。

---

## Docker

ビルダーは専用の rootless BuildKit を実行し、ユーザー名前空間を作るために二つのセキュリティオプションが必要です。

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

参加を申請するビルダーには、16 文字以上の専用トークンを `RTE_TOKEN` に指定し、すぐに承認させるには `RTE_JOIN_TOKEN` も指定します。
ビルダーの [README](https://github.com/ansibleforms/builder#readme) にも同じコマンドがあります。

---

## Docker Compose

同じものをサービスとして実行します。作業フォルダーをボリュームに置くので、再起動しても BuildKit のキャッシュが残ります。

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

root の Podman では、Docker と同じコマンドの `docker run` を `podman run` に置き換えてビルダーを実行します。

rootless の Podman では、さらに二つのオプション `--user 0` と `--privileged` が必要です。

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

rootless のコンテナーはすでにユーザー名前空間の中で動いており、そこでは rootlesskit がイメージの従属 ID を再びマッピングできません。そのため
ビルダーはコンテナーの root として動き、buildkitd を直接起動します。この root はホストのユーザー自身の特権のない ID で、 `--privileged` は
そのユーザーの名前空間の中でだけケーパビリティを与えます。コンテナーは、実行するユーザーがホスト上ですでに持っている以上のものを得ません。
buildkitd は作業ボリューム上で `overlayfs` スナップショッターを使います。 `BUILDKIT_SNAPSHOTTER` で別のものを指定できます（ `native` は
どこでも動きますが低速で、 `fuse-overlayfs` には `--device /dev/fuse` が必要です）。rootless の Podman では、
[インストーラー](../installation/installer.html#a-builder) がこれらのオプションを自動で書き込みます。

---

## amd64 と arm64

ランタイム環境の `arch` は、ビルドの対象を示します。 `all` （既定）は amd64 と arm64 の両方に対応するイメージを一つ作ります。
ビルダーはホスト自身のアーキテクチャをネイティブにビルドし、もう一方は QEMU でエミュレートします。ホストに一度登録しておく必要があります。

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

ホストの再起動後に再度実行するか、ホストとともに起動するようにしてください。そのアーキテクチャ用の wheel がないパッケージを pip がコンパイルする場合、
エミュレートしたビルドは数倍遅くなることがよくあります。QEMU がない場合、それを必要とするビルドはその旨を伝えて停止します。ランタイム環境の
`arch` をホスト自身のものにするか、QEMU を登録してください。Kubernetes では、ビルダーが動くノードに登録します。
[ネイティブのビルダー](../installation/installer.html#a-native-builder) にはどれも不要です。その BuildKit が専用の QEMU エミュレーターを備えています。

---

## Kubernetes

Helm チャートのビルダーモードは、リリースごとにビルダーを一つ実行します。 [Kubernetes 上のビルダー](../installation/kubernetes.html#a-builder-on-kubernetes) を参照してください。

ユーザー名前空間のため、その Pod には Pod Security レベルが **privileged** の名前空間が必要です。それが許されない場合は、BuildKit を
独立したサービス（BuildKit プロジェクトの Helm チャートまたはマニフェスト）として実行し、 `BUILDKIT_HOST=tcp://buildkitd:1234`
（ `builder.buildkitHost` ）でビルダーをそこに向けます。するとビルダーに特別なオプションは不要になり、その Pod は **restricted** レベルの要求どおりに動きます。

---

## 設定

各設定はビルダーのコンテナーの環境変数です。必須なのは最初の三つだけです。

| 変数 | 設定する内容 |
|---|---|
| `CONTROLLER_URL` | 利用者が開くコントローラーのアドレス |
| `RTE_NAME` | **ビルダー** での名前（既定は `builder-<hostname>-<port>` ） |
| `RTE_TOKEN` | その認証情報のトークン。16 文字以上 |
| `RTE_JOIN_TOKEN` | **新規** で追加していないビルダーのみ：初回にビルダーを承認する参加トークン |
| `CONTROLLER_TLS_VERIFY` | `0` はコントローラーの自己署名証明書を受け入れます。信頼できる一つのネットワークの中でだけ使います |
| `BUILDKIT_HOST` | ビルドに使う別の BuildKit。空の場合は専用の rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | rootless の Podman のみ：buildkitd のスナップショッター（ `overlayfs` ）、 `native` または `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | スプール、ビルドのファイル、BuildKit のキャッシュ（ `/home/node/work` ） |
| `HTTPS_PROXY` 、 `NO_PROXY` | コントローラーへの接続に使うプロキシ |
| `PORT` | `/live` と `/ready` （8000） |
| `LOG_LEVEL` | `debug` 、 `info` 、 `notice` （既定）、 `warning` または `error` |

---

## トラブルシューティング

起動や参加ができない理由はビルダーのログに出ます。ビルド自体のエラーはそのジョブのログにあります。

| 表示される内容 | 確認すること |
|---|---|
| `buildkitd stopped` 、 `failed to setup UID/GID map` | 二つのセキュリティオプションを付けて実行するか、 `BUILDKIT_HOST` を設定します。rootless の Podman では `--user 0 --privileged` を追加します |
| `violates PodSecurity` で Pod が起動しない | 名前空間が **privileged** レベルではありません。ラベルを付けるか、 `builder.buildkitHost` を設定します |
| 接続が 401 で拒否される | `RTE_NAME` または `RTE_TOKEN` がビルダーの名前とその認証情報のトークンではないか、参加トークンが使い切られた、期限切れ、または取り消し済みです |
| 接続が 409 で拒否される | ビルダーではなくランナーがその名前を持っています。別の `RTE_NAME` を設定します |
| `waiting for an admin to approve it` | **設定 > 接続 > ビルダー** で承認します |
| プッシュで `unauthorized` と表示される | レジストリの認証情報のユーザー、パスワード、トークン。レジストリの **接続テスト** で確認できます |
| プッシュで `x509: certificate signed by unknown authority` と表示される | レジストリの証明書が自己署名です。その **TLS チェック** をオフにします |
| `server gave HTTP response to HTTPS client` | レジストリが平文の http で応答しています。レジストリには https でのみ接続します |
| **ビルド** で `The registry '<name>' is disabled` と表示される | レジストリがオフです。 **接続 > レジストリ** でオンにします |
| 署名が `decrypt` で失敗する | 署名鍵の認証情報のパスワードが鍵のものではありません。イメージは署名なしでプッシュされています |
