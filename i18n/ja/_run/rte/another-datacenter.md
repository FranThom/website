---
layout: default
title: 別のデータセンター
parent: AnsibleForms ランナー
nav_order: 6
translated_from: d5b9dd3a9ee230f5206fa2cec9a3b4f8e266471e
---

# 別のデータセンターのランナー
{: .no_toc }

手順書：2 つ目のデータセンターの何もないホストから最初のジョブまで
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

管理者向けです。2 つ目のデータセンターの管理対象ホストに、1 つ目のデータセンターからではなく、そのデータセンターのランナーから接続したい場合に使います。

{: .note }
> **簡単な方法。** [インストーラー](../installation/installer.html#a-runner) は、以下のすべての手順をランナーのホスト上で一つのコマンドで行います。
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> すぐに承認させるには `--join afj_...` を付けます。この手順書は同じことを Docker または Podman で手動で行うので、各部分を確認し、ご自分のデータセンターに合わせて調整できます。

---

## 最終的な構成

コントローラー、そのワーカー、データベースは、データセンター 1 のそのままの場所に残ります。データセンター 2 には、[AnsibleForms ランナー](runner/) をアウトバウンドモード（ `RTE_MODE=outbound` 。 [モード](modes.html#outbound) を参照）で実行するホストを置きます。ランナーはHTTPS でコントローラーに接続して WebSocket を一本開いたままにし、独自のランナーとして参加し、それを指定するフォームの各ジョブを、ジョブごとの新しいコンテナーでデータセンター 2 の管理対象ホストに対して実行します。

| 場所 | そこで動作するもの | 通信先 |
|---|---|---|
| データセンター 1 | コントローラーノード、ワーカー、データベース（現状のまま） | 新しいものはありません。いつもの HTTPS のアドレスでランナーのソケットを受けます |
| データセンター 2 のランナーホスト | Docker または Podman と、ランナーのコンテナー | HTTPS で `CONTROLLER_URL` のコントローラー、およびこのホスト上のエンジンのソケット |
| データセンター 2 のジョブのコンテナー | ジョブごとに一つ。 [ランタイム環境](../runtime-environments.html) のイメージから作られ、終了時に削除されます | データセンター 2 の管理対象ホスト |

ランナーはデータベースの認証情報も `ENCRYPTION_SECRET` も持たず、自分のトークンだけを持ちます。ランナーに接続してくるものはないので、開いたポートも、DNS 名も、証明書も不要です。コントローラーはプレイブック、インベントリ、ジョブの認証情報を封印して各ジョブとともに送るので（ `RTE_FILES=transfer` 、既定）、ホストにそのコピーも共有ディスクも不要です。

特に記載がない限り、以下のコマンドはすべてランナーのホスト上で、 `sudo` を使えるユーザーとして実行します。所要時間は約 20 分です。

---

## 0. 始める前に

次のものを集めてください。

| もの | 入手先 |
|---|---|
| コントローラーのアドレス | `CONTROLLER_URL` ：利用者がブラウザーで開くアドレス。例： `https://forms.example.com` 。ベースパスがあればそれも含めます |
| コントローラーの証明書 | 公的な CA、プライベート CA（その証明書が必要です。手順 5）、または自己署名の証明書 |
| プロキシ | このデータセンターがデータセンター 1 に到達するのに使う `HTTPS_PROXY` （ある場合） |
| ランナーの名前 | **接続 > ランナー** での名前で、フォームは `runner:` でこれを指定します。例： `rte-dc2` 。英字、数字、 `_ . : @ -` |
| 参加トークン | 任意： [参加トークン](../runners/list.html#join-tokens) （ `afj_...` ）があればランナーはすぐに承認されます。ない場合は管理者が承認します（手順 8） |
| ssh ログイン | **接続 > 認証情報** の SSH 認証情報で、プレイブックがログインに使うキーを持つもの（手順 3） |
| イメージ | このホストがイメージを入手する場所： `ghcr.io` 、独自のレジストリ、または持ち込むファイル（手順 4） |

コントローラーは 7.9.0 以降を使ってください。このリリースから、コントローラーが各ジョブのイメージを選びます（ [ジョブごとのイメージ](job-image.html) を参照）。このランナー専用の参加トークンを作るには、管理者が API を一度呼び出します（ [参加トークン](../runners/list.html#join-tokens) を参照）。

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. ホストの準備

ランナーはエンジンのソケットを通じてジョブごとにコンテナーを起動するので、ホストに必要なのはコンテナーエンジンだけです。

| 必要なもの | 理由 |
|---|---|
| **x86_64** （amd64）または **aarch64** （arm64）の Linux | ランナーのイメージと RTE イメージは両方向けに公開されています |
| 2 CPU と 4 GB 以上のメモリ | 最大 [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) 個（10）のジョブが同時に、それぞれフォークを持つコンテナーとして実行されます。それに合わせてサイズを決めてください |
| 20 GB の空きディスク | `-rte-full` イメージは約 3.3 GB で、さらに更新時の新しいイメージ、コントローラーが送るジョブのファイル、ジョブのコンテナーが加わります |
| Docker、またはソケットを有効にした Podman | ランナーはこれを通じてジョブのコンテナーを起動します |
| NTP で合わせた時刻 | ジョブの時刻はコントローラーの時刻と比較されます |

ホストに Python と ansible は不要です。それらはランタイム環境のイメージに含まれ、ランナーは一つの Go バイナリです。

**Docker** 、Ubuntu または Debian の場合（ほかのディストリビューション： [docs.docker.com/engine/install](https://docs.docker.com/engine/install/) ）：

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman** 、RHEL、Rocky、Alma Linux の場合。ランナーが通信するソケットも有効にします：

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Podman では、以下のすべてのコマンドで `docker` を `sudo podman` に、 `docker compose` を `sudo podman-compose` に読み替えてください。ランナーは`/run/podman/podman.sock` を通じて root の Podman を使うので、root の Podman が持つイメージを使います。ほかに変わる点は手順 6 にあります。

---

## 2. ネットワークとファイアウォール

ランナーとそのジョブは、すべての接続を自分で開きます。外部からホストに届くものはありません。

| 送信元 | 宛先 | ポート | 理由 |
|---|---|---|---|
| ランナーのコンテナー | `CONTROLLER_URL` のコントローラー（設定されていれば `HTTPS_PROXY` 経由） | コントローラーのポート。多くのプロキシの背後では `443` | ジョブ、そのファイル、その出力が流れるソケット |
| ホスト経由のジョブのコンテナー | データセンター 2 の管理対象ホスト | ssh（ `22` ）、WinRM、それらの API | プレイブックはここから実行されます |
| ホスト上の Docker または Podman | `ghcr.io` 、または独自のレジストリ | `443` | イメージを取得するため。ファイルから取得する場合は不要です（手順 4） |

ランナーのために着信ポートは開かないでください。その `PORT` （ `8000` ）が提供するのは、このホスト上のプローブ用の `/live` と `/ready` だけです。プルはランナーではなくエンジン自身が行います。そのためのプロキシは、ランナーの設定ではなく Docker または Podman に設定します。

ランナーは、 `CONTROLLER_URL` に `/api/v2/rte/socket` を付けたアドレスに WebSocket として接続します。コントローラーの前にあるリバースプロキシは、そのパスでアップグレードを通す必要があります（ [ランナーの WebSocket](../production/reverse-proxy.html#runner-websockets) を参照）。ここからコントローラーが応答することを確認します。

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. フォルダー

すべては `/opt/af-rte` の下に置きます。ランナーはユーザー `node` （uid 1000）で動作するので、そのデータはその uid の所有にします。

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| フォルダー | ランナー内 | 保持するもの |
|---|---|---|
| `data/` | `/app/dist/persistent` | スプール（ `rte-spool` ：コントローラーが保存するまでの各ジョブの出力と終了）、コントローラーが送ったジョブのファイル（ `rte-files` ）、プライベート CA |
| `data/ssh/` | すべてのジョブの `/home/node/.ssh` | プレイブックの `known_hosts` と、使う場合はキーファイル |
| `data/ansible/` | すべてのジョブの `/etc/ansible/roles` と `/etc/ansible/collections` | イメージに組み込む代わりにマウントする、独自のロールとコレクション |

`data/` はホスト上に置いてください。再起動したランナーも、コントローラーが保存していなかったものを送り、ジョブのファイルのキャッシュを保持します。ジョブは`ssh` と `ansible` のフォルダーを [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs) で受け取ります。これは手順 5 で設定します。

**ssh キー。** ジョブのコンテナーは空の状態で起動するので、キーはジョブとともに届きます。 **秘密鍵** でログインする SSH 認証情報をフォームの `ansibleCredentials` で指定すると、そのジョブのプレイブックだけに届きます（[SSH 認証情報の秘密鍵](../credentials/types.html#an-ssh-credentials-private-key) を参照）。その公開鍵を管理対象ホストに渡し、ssh がホストを信頼するように、ホストのホスト鍵をここに保持します。

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Node ランナーのようにファイルとして保持するキーも `data/ssh/` に置くと、すべてのジョブが `~/.ssh` でそれを見つけます。

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

次に、すべてを uid 1000 に渡し、キーは所有者だけが読めるようにします。

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. イメージ

ホストには二つのイメージが必要です。ランナー自身のイメージと、そのジョブが動くランタイム環境のイメージです。

| イメージ | 内容 |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | ランナー：Alpine 上の一つの Go バイナリで、python も ansible も含みません |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | ランタイム環境：python、ansible-core、プレイブックが使うコレクション（ [イメージの中身](images.html) を参照） |

各ジョブの前に、ランナーはホストにジョブのイメージがない場合だけ、エンジンにそれをプルさせます。ホストにすでにあるイメージはそのまま使われます。ジョブのイメージは、フォームが指定するもの、なければランナーのページの **既定のイメージ** 、なければランナーの `RTE_IMAGE` （手順 5）です。

### 選択肢 A：公式イメージ
{: .no_toc }

どちらも GitHub Container Registry にあり、公開されていてログインは不要です。データセンター 1 と同じランタイム環境を使ってください。 `:7` は、コントローラーの `:7` と同じく最新の 7 系リリースに追従します。

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

インターネットにアクセスできないホストは、アクセスできるホストから両方を一つのファイルで入手します。

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

データセンター 2 のフォームが指定するすべてのイメージも読み込んでください。フォームの `rte-core` は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` で、ホストにないイメージのジョブは、エンジンがそれをプルできないと失敗します。または、 `docker tag` と `docker push` で一度だけ独自のレジストリにイメージをプッシュし、以降の手順ではその名前を使います。

### 選択肢 B：独自のランタイム環境
{: .no_toc }

データセンター 2 のプレイブックが、公式イメージにないコレクションや python ライブラリ（たとえば、このデータセンターの vCenter 用の VMware のもの）を必要とする場合は、ランタイム環境をビルドし、このホストが到達できるレジストリにプッシュします。方法は二つあります。

| 方法 | やり方 | ジョブがそれを得る仕組み |
|---|---|---|
| デザイナーで | **ランタイム環境** で記述します。 [ビルダー](builder.html) がそれをビルドし、 [レジストリ](../registries.html) にプッシュします | フォームが `executionEnvironment` で、またはランナーのページの **既定のイメージ** で指定します。ランナーは、ジョブとともに封印して送られるレジストリのログインでそれをプルします |
| Dockerfile | 以下のように `ansibleforms-rte-core:7` の上にビルドし、独自のレジストリにプッシュします | その名前を `RTE_IMAGE` （手順 5）にすると、イメージを指定しないフォームの、このランナーのすべてのジョブに使われます |

このデータセンターのコレクションと python ライブラリを含む Dockerfile：

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

ランナーは `RTE_IMAGE` を自分のログインなしでプルします。プライベートレジストリからの場合は、このホストで一度 `docker login` して `docker pull` し、リビルドのたびに繰り返します。オフラインの場合は、選択肢 A と同じように `docker save` と `docker load` で移します。残りについては [デザイナーで](designer.html) と[プライベートイメージ](job-image.html#private-images) を参照してください。

---

## 5. 設定

16 文字以上の、新しい独自の [`RTE_TOKEN`](runner/settings.html#the-controller) を用意します。これがこのランナーのパスワードです。コントローラーはそれをランナーの AnsibleForms 認証情報に保持し、それで各ジョブのシークレットを封印します。

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| 変数 | 意味 |
|---|---|
| `RTE_MODE` | `outbound` （既定）：ランナーがコントローラーに接続します |
| `CONTROLLER_URL` | コントローラーのアドレス。 `http://` または `https://` で、ベースパスがあればそれも含めます |
| `RTE_NAME` | ランナーの名前。未設定の場合は `rte-<hostname>-<port>` で、コンテナーとともに変わります |
| `RTE_TOKEN` | 独自のトークン。16 文字以上。保管しておいてください。以降、ランナーはこれでサインインします |
| `RTE_JOIN_TOKEN` | 任意：参加トークン。ランナーがまだ存在しないか承認待ちの間だけ使われます |
| `RTE_IMAGE` | フォームもランナーのページもイメージを指定しないジョブのイメージ。未設定の場合は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | ジョブが指定できるイメージのパターン（カンマ区切り）。空の場合は、コントローラーが送るどのイメージも使えます |
| `RTE_JOB_MOUNTS` | すべてのジョブが受け取るフォルダー。 `runner path:job path` の形で、 `:rw` がなければ読み取り専用です。ランナーは自分のパスの背後にあるホストのフォルダーを見つけます |

ネットワークに必要な場合は、次のものを追加します。

| 変数 | 使う場面 |
|---|---|
| `HTTPS_PROXY` 、 `NO_PROXY` | ランナーがプロキシ経由でコントローラーに到達する場合： `HTTPS_PROXY=http://proxy.dc2.example.com:3128` 。 `NO_PROXY` に記載したホスト（カンマ区切り。ドメインは `.example.com` ）には直接接続します |
| `NODE_EXTRA_CA_CERTS` | コントローラーの証明書がプライベート CA のものである場合：CA の証明書を `/opt/af-rte/data/certificates/ca.pem` に置き、 `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` を設定します |
| `CONTROLLER_TLS_VERIFY` | `0` は、自己署名のものも含め、コントローラーのどの証明書も受け入れます。信頼できる一つのネットワークの中でだけ使い、 `NODE_EXTRA_CA_CERTS` を優先してください |
| `LOG_LEVEL` | 既定は `notice` 。問題を調べる間は `debug` 、出力を減らすには `warning` または `error` |

ランナーが読み込むすべての設定は [設定](runner/settings.html) にあります。 `RTE_MAX_JOBS` 、 `RTE_CACHE_MB` 、 `RTE_FILES` は、後からランナーのページで設定することもでき、 **既定のイメージ** も同様です。そちらの値が変数より優先されます（[設定タブ](../runners/runner-page.html#the-settings-tab) を参照）。

---

## 6. 起動

compose ファイルを使うと、定義全体を設定の隣にまとめられます。ランナーには Docker のソケットと、それを開くためのグループを与えます。

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

Docker は再起動後に再び起動し（ `unless-stopped` ）、イメージは `ansibleforms-rte-runner health` で自分を確認します。ソケットはこのホスト上での Docker の権限をランナーに与えます。ランナーのコンテナーは、コントローラーのものと同じように慎重に扱ってください。

Podman では、同じファイルを次のように変更します（ [Podman](runner/docker.html#podman) を参照）。

- `runner.env` に `RTE_ENGINE=podman`
- Docker のソケットの代わりに `/run/podman/podman.sock:/run/podman/podman.sock`
- `DOCKER_GID` は `stat -c %g /run/podman/podman.sock` から
- `sudo systemctl enable --now podman-restart` ：Podman には再起動後にそれを起動するデーモンがありません
- SELinux が enforcing の場合： `./data` に `:Z` 、ソケットのために `security_opt: [label=disable]`

compose を使わない場合、同じコンテナーを一つのコマンドで起動できます。

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. ホストでの確認

コンテナーの状態、ログ、準備状態から、ランナーがコントローラーに到達したかどうかがわかります。

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

ログには、ランナーが起動し、コントローラーに接続し、接続が確立したことが、各行の時刻に続けて表示されます。

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

参加トークンがない場合は、トークンのフィンガープリントとともに、待機中であることを示す行がもう一つ表示されます。そのフィンガープリントを控えておいてください。`warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)` 。

ソケットが開くまで、 `/ready` は `not connected to the controller` とともに `503` を返します。ヘルスチェックが示すのは、プロセスが待ち受けていることだけです。

---

## 8. 承認

参加トークンがない場合、ランナーは参加を申請しています。 **接続 > ランナー** では、リストの上にオレンジ色の通知**1 件のランナーが承認を待っています** が表示されます。それを開き、 **フィンガープリント** がランナーのログのものと同じで、 **モード** がアウトバウンドであることを確認してから、 **承認** します（ [ランナーの承認](../runners/list.html#approving-a-runner) を参照）。24 時間以内に誰も処理しなかった申請は削除され、ランナーは次にコントローラーに接続したときに再び申請します。

参加トークンがある場合、ランナーはすぐに承認され、その説明には参加トークンの名前が入ります。どちらの場合も、コントローラーはランナーのトークンを新しい AnsibleForms 認証情報 `rte-dc2-rte` に保持し、以降ランナーは自分の `RTE_TOKEN` でサインインします。 `RTE_JOIN_TOKEN` はもう使われないので、 `runner.env` から削除してかまいません。

---

## 9. AnsibleForms での確認

**接続 > ランナー** のランナーの項目で、接続しているかどうかと、そのジョブがどのイメージで動くかがわかります。

1. **接続 > ランナー** に、種類 AnsibleForms のランナー `rte-dc2` が表示されます。 **列 > 接続** をオンにすると、リストに **接続済み** が表示されます
2. それを開きます。 **設定** タブには **モード** アウトバウンドと、 **接続** のバッジ **接続済み** が表示されます。ポインターを重ねると、ソケットを持つコントローラーノード、ランナーのリリース、実行中のジョブの数が表示されます
3. 同じタブの **既定のイメージ** は **自身のイメージ (RTE_IMAGE)** のままにするか、このランナーのジョブ用に別のイメージを指定します
4. **接続テスト** をクリックすると、 **ランナーの接続は正常です** と表示されます。何も呼び出さず、どのコントローラーノードがランナーのソケットを持っているか（ `runner_leases` ）を読み、ランナーが接続時に使った契約を確認します
5. *データセンター 2* のような説明を付けます
6. `runner:` のないすべてのプレイブックフォームをデータセンター 2 で実行したい場合を除き、 **既定** はデータセンター 1 のランナーのままにします

**ステータス** ページには、新しいランナーがほかのランナーと並んでバージョンとともに表示されます。

---

## 10. 最初のジョブ

何も変更しないプレイブックで、経路全体を確かめます。データセンター 1 と同じように、コントローラーのプレイブックに `ping-dc2.yaml` を追加します。

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

次に、デザイナーで、新しいランナーと手順 3 の SSH 認証情報を指定するフォームを追加します。

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

起動します。出力は `ok: [Running on runner rte-dc2 (outbound)]` で始まり、すべてのホストで `pong` と表示され、ジョブは成功で終わります。ジョブのページには、ジョブが動いた **イメージ** が表示されます。実行中は、ホストで `docker ps --filter label=ansibleforms.job` を実行するとジョブのコンテナーが表示され、ジョブが終わるとランナーがそのコンテナーを削除します。

コントローラーはプレイブックのフォルダーとインベントリをジョブとともに送り、ランナーはそれらをハッシュで保持するので、変更されていないフォルダーが二度送られることはありません。 [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) （既定は512）より大きいフォルダーは送られず、ジョブは失敗してその旨を示します。

---

## 11. フォームの送り先にする

フォームは指定したランナーで実行されるので、データセンター 2 向けのすべてのフォームに同じ行を追加し、必要ならそのランタイム環境も指定します。

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: a runtime environment of the Designer (step 4, option B)
```

既定のランナーとほかの種類のランナーについては [ランナー](../runners.html) を参照してください。

---

## 失敗したとき

ランナーは `notice` 以上を `docker logs` に書き込みます。失敗した接続もその原因とともに書き込まれ、続いている間は 5 分ごとに繰り返されます。詳しく見るには、 `runner.env` に `LOG_LEVEL=debug` を設定し、もう一度 `docker compose up -d` を実行します。

| 表示されるもの | 場所 | 対処 |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `runner.env` に `RTE_TOKEN` がないか、短すぎます |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | `runner.env` に `CONTROLLER_URL` を設定します |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` は `https://` （または `http://` ）で始めます |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | `RTE_JOB_MOUNTS` の各項目は `runner path:job path` で、任意で `:ro` または `:rw` を付けます |
| `cannot reach the controller at wss://...: the name ... does not resolve` 、 `nothing listens at ...` 、 `the network did not get through ...` | `docker logs` | 手順 2 のネットワーク：このホストからコントローラーに `curl` し、その DNS 名とプロキシ（ `HTTPS_PROXY` 、 `NO_PROXY` ）を確認します |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | `NODE_EXTRA_CA_CERTS` でプライベート CA を指定します（手順 5） |
| `no runner socket at this address (HTTP 404 ...)` 、または `the socket was not let through (HTTP 400 ...)` | `docker logs` | リバースプロキシが `/api/v2/rte/socket` で WebSocket を通していないか、 `CONTROLLER_URL` にコントローラーのベースパスがありません |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | `HTTPS_PROXY` で指定します： `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | 別のトークンを持つランナー `rte-dc2` が存在します。ランナーにそのトークン（その認証情報のパスワード）を与えるか、ランナーを削除して参加を申請させます。または、参加トークンが不明、失効、期限切れ、使用済みです。新しいものを作るか、 `RTE_JOIN_TOKEN` を削除してランナーを承認します（手順 8） |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | ランナー `rte-dc2` は存在して承認済みで、参加トークンでは新しいトークンを与えられません。その認証情報のトークンを使うか、管理者に変更してもらいます |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | 拒否の後に表示されます。原因を修正したら、待たずに `docker restart af-runner-dc2` を実行します |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | 承認します（手順 8）。接続はしていますが、それまではジョブを受け取りません |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | コントローラーとランナーが異なる [契約](images.html#the-contract) のリリースで動作しています。ランナーをコントローラーのリリースに更新します（「更新」を参照） |
| **未接続** 、または **接続テスト** で *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* と表示される | コントローラー | どのコントローラーノードもそのソケットを持っていません。ランナーが停止しているか、コントローラーに到達できません。その `docker logs` を確認します |
| ジョブが待機した後、 *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* で失敗する | ジョブの出力 | ジョブが待機している間、ランナーが接続していませんでした |
| `[ERROR]: the job's container could not start: ... permission denied` | ジョブの出力 | ランナーがエンジンのソケットを開けません。ソケットのグループを与えます（ `DOCKER_GID` 、手順 6） |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | ジョブの出力 | エンジンがレジストリに到達できません。ホストにイメージを読み込むか（手順 4）、エンジンのプロキシを設定するか、レジストリにログインします |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | ジョブの出力 | そのイメージのパターンを `RTE_IMAGES_ALLOWED` に追加するか、許可されたイメージを指定します |
| `[ERROR]: Failed to get ansible credentials` | ジョブの出力 | フォームの `ansibleCredentials` が、存在しない認証情報か、ユーザーが使えない認証情報を指定しています |
| 管理対象ホストで `UNREACHABLE` | ジョブの出力 | このホストからの ssh：ホスト上の認証情報のキー、 `data/ssh` の `known_hosts` （手順 3）、ホストへのファイアウォール |

コントローラー側では、拒否されたランナーはコントローラーのログに `Refused a runner socket from <address>: <why>` として表示されます。

---

## 更新

コントローラーが新しいリリースに移ったら、このホストでも追従してください。同じ契約のランナーはその間も動作し続けます。リリースで契約が変わる場合は、そのリリースノートに記載されます（ [契約](images.html#the-contract) を参照）。 `compose.yml` と `RTE_IMAGE` に `:7` を指定している場合：

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

その間、実行中のジョブは自分のコンテナーで続きます。同じホスト名を持つ新しいランナーのコンテナーがそれを見つけ、再び追跡します（ `job <n>'s container is still there: following it again` ）。オフラインの場合は、 `docker compose up -d` の前に新しいイメージを `docker load` します（手順 4）。独自のランタイム環境もリリースごとにリビルドしてください。デザイナーの **再ビルド** で行うか、もう一度 `docker build` と `docker push` を実行します。

---

## ロールバック

ランナーを停止し、そのジョブが残したコンテナーがあれば削除します。

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

ソケットが閉じ、ランナーはすぐに **未接続** と表示されます。どのコントローラーノードもそのソケットを持たなくなるためです（ `runner_leases` ）。ソケットを閉じずにいなくなったホストは、コントローラーノードがソケットから何も受け取らなくなってから約 1 分以内に **未接続** と表示されます。ランナーは残ります。ソケットで参加したランナーが自動的に削除されることはありません。 **接続 > ランナー** でランナーを、**接続 > 認証情報** でその認証情報 `rte-dc2-rte` を削除してください。先に、それを指定していたフォームから `runner:` の行を削除します。そうしないと、それらのジョブは最大 `RTE_QUEUE_MINUTES` の間ランナーを待ち、失敗します。

---

## データセンター 2 の容量の追加

データセンター 2 のほかのホストで手順 1 から 9 を繰り返し、それぞれに `rte-dc2-b` のような独自の `RTE_NAME` と `RTE_TOKEN` を与えます。それぞれが独自のランナーとして参加し、自分のエンジンで最大 [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) 個のジョブを実行します。フォームは`runner:` でその一つを選びます。同じ `RTE_NAME` を持つ二つのランナーは作業を分担しません。2 つ目が 1 つ目からソケットを引き継ぎます（[複数のランナー](several.html#several-runners) を参照）。

---

## まだ Node ランナーの場合

AnsibleForms ランナーより前、この手順書は Node ランナーを構成していました。イメージ `ansibleforms-rte-full:7` そのものを `rte.env` で起動し、そのコンテナーの中でプレイブックを実行するものです。7.x の間はずっと動作し、8.0 で削除されます。 [Node ランナー](run.html) で説明しています。

そうしたホストを移行するには、プレイブックが実行されていないときに `/opt/af-rte` で `docker compose down` で停止し、同じフォルダーで手順 4 から 7 に従います。その `rte.env` の `RTE_NAME` と `RTE_TOKEN` を使えば、ランナーは項目をそのまま保ち、新たな承認は不要です。まだデータベースモードの Node ランナーは、 [データベース（非推奨）](modes.html#database-deprecated) のとおり、先にアウトバウンドに移します。
