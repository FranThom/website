---
layout: default
title: Docker と Podman
parent: RTE Runner
grand_parent: RTE
nav_order: 1
translated_from: adefbdd29f7fd364ef24321136ac32d8fd3b4873
---

# Docker と Podman 上の RTE Runner
{: .no_toc }

コンテナーホスト上で Runner を実行し、そのジョブを隣のコンテナーで動かします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 始める前に

Runner はエンジンの API を通じてジョブごとにコンテナーを起動するので、必要なのはエンジンのソケットだけで、ホストのほかのものは使いません。

1. 16 文字以上のトークンを選び、 `RTE_TOKEN` にします。参加すると、コントローラーがそれを Runner のために保存します。
2. 任意で、 [参加トークン](../../runners/registration.html#join-tokens) （ `afj_...` ）を `RTE_JOIN_TOKEN` に指定します。初回に
   Runner がすぐに承認されます。ない場合は、管理者が **接続 > ランナー** で承認します（
   [RTE の承認](../../runners/registration.html#approving-an-rte) を参照）。
3. `RTE_NAME` で名前を付けます。ない場合の名前は `rte-<hostname>-<port>` で、コンテナーとともに変わります。

各ジョブのコンテナーは、 `RTE_IMAGE` が指定するイメージ（既定は `ghcr.io/ansibleforms/ansibleforms-rte-core:7` ）で動きます。ホストに
なければホストがプルします。

---

## Docker

Docker ソケットをマウントし、Runner のユーザー（uid 1000）がソケットを開けるように、ソケットのグループを与えます。

```bash
docker run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_JOIN_TOKEN=<a join token, afj_...> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

`/app/dist/persistent` のボリュームにはスプールとファイルのキャッシュが入ります。再起動した Runner が中断した所から読み続けられるよう、残してください。
アウトバウンドの Runner には外部から到達するものがないので、ポートは公開しません。

---

## Docker Compose

同じものをサービスとして実行し、状態は名前付きボリュームに置きます。

```yaml
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    restart: unless-stopped
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: runner-1
      RTE_TOKEN: ${RTE_TOKEN}
      RTE_JOIN_TOKEN: ${RTE_JOIN_TOKEN}
    group_add:
      - ${DOCKER_GID}           # the group of /var/run/docker.sock on the host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - runner:/app/dist/persistent
volumes:
  runner:
```

---

## Podman

`RTE_ENGINE=podman` を設定し、Runner が探す場所 `/run/podman/podman.sock` に Podman ソケットをマウントします。

```bash
podman run -d --name af-runner --restart unless-stopped \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_ENGINE=podman \
  -v /run/podman/podman.sock:/run/podman/podman.sock \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

Runner は uid 1000 で動くので、そのユーザーがソケットを開ける必要があります。rootless の Podman のソケットは
`$XDG_RUNTIME_DIR/podman/podman.sock` にあるので、代わりにそれをマウントします。別の場所にマウントしたソケットは `RTE_ENGINE_SOCKET` で指定します。

---

## インバウンド

インバウンドの Runner は自分の `PORT` で待ち受け、コントローラーがそこに接続します。

```bash
docker run -d --name af-runner --restart unless-stopped -p 8000:8000 \
  -e RTE_MODE=inbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_URL=http://runner-1.example.com:8000 \
  -e RTE_NAME=runner-1 -e RTE_TOKEN=<at least 16 characters> \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v af-runner:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

`CONTROLLER_URL` があると参加を申請し、 `RTE_URL` はコントローラーが接続するアドレスです。 `CONTROLLER_URL` がない場合は何も呼び出しません。
[インバウンド](../modes.html#inbound) のとおり、 **接続 > ランナー** で種類 RTE、モード **インバウンド** のランナーを追加してください。

---

## ジョブ内のホストのフォルダー

7.9.0 から、AWX の「Paths to expose to isolated jobs」のように、 `RTE_JOB_MOUNTS` で各ジョブのコンテナーにホストのフォルダーやファイルを渡せます。

これはカンマ区切りの `host:container[:ro|rw]` の一覧で、どちらのパスも絶対パスです。 `rw` でない限り読み取り専用で、ホストに置いた
`ansible.cfg` 、ロール、コレクション、python パッケージに使います。誤ったエントリがある Runner は起動せず、どのエントリかを示します。

```bash
-e RTE_JOB_MOUNTS=/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ssh:/home/node/.ssh
```

最初のパスは Runner 自身のパスです。同じエンジンのコンテナー内では、Runner は最初のジョブで自分のマウントを調べ、そのパスを含むマウントの背後にある
ホストのフォルダーをジョブに渡します。上の例では `af-runner` ボリュームのフォルダーです。 [バイナリ](#the-binary) のようにホスト上で直接動く場合は、
Runner のパスがそのままホストのパスです。

Runner に `PYTHONPATH` が設定されていれば、それも各ジョブに届きます。この方法でマウントした python パッケージのためです。Kubernetes では、
同じ設定が代わりに Runner の Pod のボリュームをマウントします（ [ジョブ内の Runner のボリューム](kubernetes.html#the-runners-volumes-in-the-jobs) を参照）。

---

## バイナリ

[ansibleforms/runner](https://github.com/ansibleforms/runner/releases) の各リリースには、amd64 と arm64 用の Linux 静的バイナリがあります。

```bash
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/ansibleforms-rte-runner_linux_amd64
curl -fLO https://github.com/ansibleforms/runner/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 0755 ansibleforms-rte-runner_linux_amd64 /usr/local/bin/ansibleforms-rte-runner
```

バイナリは同じ [設定](settings.html) を環境から読み込み、各ジョブをやはりコンテナーで実行するので、ホストには Docker か Podman が必要で、
バイナリのユーザーにはソケットへのアクセスが必要です。バイナリは自分自身を各ジョブのコンテナーにコピーします。スプールとファイルのキャッシュは
既定で `/app/dist/persistent` の下のフォルダーです。ホスト上では `RTE_SPOOL_PATH` と `RTE_CACHE_PATH` を自分のフォルダーに向けてください。

```bash
CONTROLLER_URL=https://forms.example.com \
RTE_NAME=runner-1 RTE_TOKEN=<at least 16 characters> \
RTE_SPOOL_PATH=/var/lib/af-runner/spool RTE_CACHE_PATH=/var/lib/af-runner/files \
ansibleforms-rte-runner
```

`ansibleforms-rte-runner version` はバージョンを表示し、 `ansibleforms-rte-runner health` は動作中の Runner が `PORT` で待ち受けているかを確認します。
