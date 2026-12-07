---
layout: default
title: Kubernetes
parent: インストール
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Helm チャートで AnsibleForms とその MySQL データベースをインストールします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Helm チャートは、AnsibleForms を MySQL と、そのプレイブックを実行するランナーと一緒にデプロイします（ [values リファレンス](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) を参照）。[インストーラー](installer.html) もいくつかの質問に答えるだけでこのチャートをインストールでき、インストーラーがインストールしていないリリースもアップグレードできます。同じチャートで、別の場所で動いている AnsibleForms 用のランナーまたはビルダーだけをインストールすることもできます（ [Kubernetes 上のランナー](#a-runner-on-kubernetes) と [Kubernetes 上のビルダー](#a-builder-on-kubernetes) を参照）。

---

## 前提条件

始める前に、次のものが必要です。

* **Kubernetes クラスター** : `kubectl` から接続できるように設定されていること
* **Helm 3** : チャートのインストールとアップグレードに使います
* **ストレージ** : 動的プロビジョニング用の StorageClass、または事前に作成した PersistentVolume
* **Ingress コントローラー** : Ingress で AnsibleForms を公開する場合のみ

---

## 1. チャートの values を取得する

チャートリポジトリまたは OCI レジストリから、チャートの既定の values を自分用のファイルに取得します。

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">チャートリポジトリ</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">OCI レジストリ</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

リポジトリを追加する必要はありません。チャートは GitHub Container Registry から取得されます。

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. ストレージを設定する

AnsibleForms と MySQL はどちらも永続ボリュームにデータを保存します。それぞれの StorageClass とサイズを設定します。

```yaml
storages:
  server:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
  mysql:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
```

`className` を空にすると、クラスターの既定の StorageClass を使います。アクセスモードの既定は `ReadWriteMany` ですが、多くのストレージクラスはこれに対応していません。レプリカが 1 つなら `ReadWriteOnce` で問題ありません。事前に作成した PersistentVolume を使う場合は、チャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) を参照してください。

---

## 3. 認証情報を設定する

AnsibleForms には、管理者アカウント、データベースのパスワード、そして AnsibleForms に保存される認証情報を暗号化する鍵 `ENCRYPTION_SECRET` が必要です。後でこの鍵を変更するには、1 回の起動の間だけ [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) に古い鍵を設定します。保存されているすべてのシークレットが新しい鍵で再暗号化されます。これらは次の 3 つの方法のいずれかで指定します。

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">values ファイルで指定</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">チャートが生成</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">既存の Secret</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

`my_values.yaml` に設定します。チャートはこれを `<release>-secrets` という名前の Secret に保存します。

```yaml
applications:
  server:
    env:
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: a-strong-password
      ENCRYPTION_SECRET: a-random-string-of-32-characters
  mysql:
    password: a-strong-database-password
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="generate" markdown="1" hidden>

指定しなかったものを、初回インストール時にチャートに生成させます。以降のアップグレードでも同じ値が保持されます。

```bash
--set secrets.generate=true
```

これは、クラスターにアクセスせずにチャートをレンダリングする Argo CD や Flux では機能しません。生成された Secret は `helm uninstall` の後も残ります。 `ENCRYPTION_SECRET` は復元できないため、バックアップしておいてください。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

External Secrets、Sealed Secrets、SOPS などで自分が管理する Secret をチャートに指定します。この場合、チャートは Secret を作成しません。

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

Secret には `DB_USER` 、 `DB_PASSWORD` 、 `ENCRYPTION_SECRET` 、 `ADMIN_USERNAME` 、 `ADMIN_PASSWORD` が含まれている必要があります。

</div>
</div>

---

## 4. RTE イメージを選ぶ

AnsibleForms 7 は自分ではプレイブックを実行せず、ランナーが実行します（ [ジョブの実行の流れ](../run/) を参照）。チャートはランナーの一つをサーバー Pod の 2 つ目のコンテナー（ `containers.rte` ）として動かし、既定のランナー `rte` として登録するため、プレイブックのフォームは設定なしで動作します。7.3.0 以降、アプリは `127.0.0.1` のランナーに接続して 1 本の WebSocket を開いたままにします（ `RTE_MODE=inbound` 、 [モード](../rte/modes.html) を参照）。ランナーはデータベースの設定も暗号化キーも受け取りません。チャートの設定シードは、トークンとそのアドレスを持つ種類 AnsibleForms の認証情報と、それでサインインするモード inbound のランナーを宣言しています。このランナーは Go で書かれた [AnsibleForms ランナー](../rte/runner/) で、各ジョブをリリースの Namespace でランタイム環境のイメージ `containers.rte.image` から専用の Pod で実行し、ジョブが終わるとその Pod を削除します。アプリはジョブのファイルをソケットで送るため、どのジョブもクリーンなコンテナーから始まり、共有ボリュームは必要ありません。チャートは Runner に必要な ServiceAccount、Role、RoleBinding を追加し（ [Kubernetes 上のランナー](../rte/runner/kubernetes.html#with-helm) を参照）、そのトークンを受け取るのはランナーのコンテナーだけで、アプリには決して渡りません。

既定のイメージ `ghcr.io/ansibleforms/ansibleforms-rte-full` には、ansible とそのコレクション、そして 6.5 のイメージにあった Python ライブラリが含まれています。これより多く、または少なくしたい場合は、3 つの RTE レイヤー（ `ansibleforms-rte-base` 、 `-rte-core` 、 `-rte-full` 。[RTE イメージ](../rte/images.html) を参照）のいずれかをベースに独自のイメージをビルドし、チャートでそれを指定します。

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # ジョブの Pod が実行するイメージ
    podPerJob:
      enabled: true                             # false: Node ランナー、各ジョブをそのコンテナーで実行
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**ジョブのボリューム。** ジョブの Pod は、 `containers.rte.podPerJob.mounts` に指定がない限りボリュームをマウントしません。プレイブックから見えるのは、ジョブが持ち込むファイル（プレイブック、そのリポジトリ、そのインベントリ）とイメージの内容だけです。各エントリはランナーのコンテナーのパスをすべてのジョブの Pod に渡し、 `readWrite` を指定しない限り読み取り専用です。

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # ランナーのコンテナー内
          mountPath: /home/node/.ssh         # 各ジョブの Pod 内
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

パスはランナーのコンテナーのボリュームのいずれかにあります。 `/app/dist/persistent` と `/home/node/.ssh` にあるアプリのボリューム、または `containers.rte.extraVolumeMounts` でマウントした `extraVolumes` の Secret や ConfigMap です。 `ReadWriteOnce` だけのクレームでは、すべてのジョブの Pod が ランナーの Pod と同じノードに固定されます。 `ReadWriteMany` なら、どのノードでも実行できます。

**ジョブの配置。** Runner 7.10.0 から、 `containers.rte.podPerJob` はジョブの Pod 用に `nodeSelector` 、 `tolerations` 、 `affinity` 、 `priorityClassName` 、 `resources` を受け付けます。 `containers.server` がサーバー Pod 用にこれらを受け付けるのと同じで、そこでの `resources` はアプリのコンテナーのサイズを決めます（ランナーのものは `containers.rte.resources` ）。ジョブの `resources` はジョブの 2 つのコンテナー、ジョブのコンテナーとその init コンテナー `agent` の両方に付きます。なければ何も要求せず、名前空間の LimitRange が既定値を与えます。 `nodeSelector` の値は文字列です。数値や真偽値は `zone: '01'` のように引用符で囲みます。

```yaml
containers:
  rte:
    podPerJob:
      nodeSelector:
        workload: jobs
      tolerations:
        - key: workload
          operator: Equal
          value: jobs
          effect: NoSchedule
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

`mounts` の `ReadWriteOnce` のクレームは、それでもジョブをランナーのノードに固定し、そのノードはこれらにも合う必要があります（ [ジョブの Pod の配置](../rte/runner/kubernetes.html#placing-the-jobs-pods) を参照）。

**Node ランナー。** `containers.rte.podPerJob.enabled: false` にすると、 `containers.rte.image` 自体から [Node ランナー](../rte/run.html) をこれまでとまったく同じく実行します。各ジョブはそのランナー自身のコンテナーでアプリのボリューム上で実行され、チャートは ServiceAccount、Role、RoleBinding をレンダリングしません。

**Node ランナーからのアップグレード。** 7.8.0 までのチャートは Node ランナーを実行していました。ジョブはランナーのコンテナーでアプリのボリューム上で実行される代わりに、専用の Pod で実行されるようになりました。リポジトリの外にあるそのボリュームのファイル（ `/home/node/.ssh` の SSH 鍵や `/app/dist/persistent` の下の vars ファイルなど）を読んでいたプレイブックは、それらをリポジトリやイメージに入れるか、フォームの認証情報にするか、 `mounts` に指定する必要があります。Node ランナーを使い続けるには、アップグレードの前に `containers.rte.podPerJob.enabled: false` を設定してください。

アプリとランナーの間のトークンと、セッションに署名する鍵は、初回インストール時に `<release>-keys` Secret に生成され、アップグレードのたびに保持されます。独自の設定シードを使う場合は、その認証情報とランナーをシードに追加してください。方法はインストール後に Helm が表示するノートに記載されています（チャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) を参照）。

---

## 5. チャートをインストールする

自分の values を使って、専用の Namespace にチャートをインストールします。

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

OCI レジストリを使う場合は、チャートとして `oci://ghcr.io/ansibleforms/charts/ansibleforms` を指定します。無人で実行するものでは、`--version` でチャートのバージョンを固定し、新しいリリースが勝手にインストールされないようにしてください。

---

## 6. インストールを確認する

チャートには、Web サーバーとデータベース接続の両方を確認するテストが含まれています。

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

AnsibleForms が応答し、データベースが接続を受け付ければ、テストは `OK` で終わります。

---

## 7. AnsibleForms を開く

AnsibleForms へのアクセス方法は、サーバーの公開方法によって異なります。

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">ポートフォワード</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

既定の `ClusterIP` サービスで Ingress がない場合、クラスターの外には何も公開されません。ローカルのポートをフォワードして確認します。

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

その後 `http://127.0.0.1:8080/` を開きます。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

`services.server.type: LoadBalancer` を設定し（必要に応じて `services.server.loadbalancer.ip` に固定アドレスを指定）、サービスにアドレスが割り当てられるまで待ちます。

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Ingress を有効にし、Ingress コントローラーにルーティングされるホスト名を設定します。

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

Ingress の背後での TLS については、サーバーで HTTPS を使う場合に必要なバックエンドの設定も含め、チャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) で説明しています。

</div>
</div>

---

## 8. サインインする

管理者ユーザー（既定は `admin` ）としてサインインします。Secret からパスワードを読み取るには次のようにします。

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

`secrets.existingSecret` を使っている場合は、代わりに自分の Secret から読み取ります。

---

## Kubernetes 上のランナー

`runner.enabled` を指定すると、チャートはランナーだけをインストールします。別の Namespace、別のクラスター、または VM など、別の場所にインストールされた AnsibleForms 用のランナーです。ランナーはアプリに接続して 1 本の WebSocket を開いたままにするため（ `RTE_MODE=outbound` 、 [モード](../rte/modes.html) を参照）、データベースも暗号化キーもインバウンドのポートも必要ありません。アプリ、MySQL、Service、Ingress はレンダリングされません。

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| 値 | 内容 |
|---|---|
| `runner.enabled` | ランナーだけをインストールします。アプリ、MySQL、Service、Ingress はありません |
| `runner.appUrl` | 利用者が開くアプリのアドレス。 `BASE_URL` があればそれも含めます。必須です |
| `runner.name` | 参加するときのランナー名（ `RTE_NAME` ）。空の場合はリリース名 |
| `runner.joinToken` | アプリの API で作成した [参加トークン](../runners/list.html#join-tokens) 。初回起動時に読み取られ、ランナーをすぐに承認します |
| `runner.appTlsVerify` | `false` にするとアプリの自己署名証明書を受け入れます（ `APP_TLS_VERIFY=0` ）。信頼できる 1 つのネットワーク内でのみ使ってください |
| `containers.rte.podPerJob.enabled` | `true` （既定）では [AnsibleForms ランナー](../rte/runner/) をジョブごとの Pod で実行します。 `false` では Node ランナー |

参加トークンがない場合、ランナーは参加を求め、管理者が **接続 > ランナー** で承認するまで待ちます。承認されると、`<release>-keys` Secret に保存された自分の `RTE_TOKEN` でサインインします。この Secret はリリースと一緒に保持してください。ランナーの役割と Kubernetes を選んだ場合、 [インストーラー](installer.html#kubernetes) もこのランナーモードをインストールします。

**ジョブごとの Pod。** 既定では、サーバー Pod と同じく、Pod は AnsibleForms ランナー（ `containers.rte.podPerJob.image` ）を実行します。各ジョブは `containers.rte.image` から専用の Pod で実行され、Runner 自身の Pod に残るのはスプールとジョブのファイルのキャッシュだけです。ジョブは `containers.rte.podPerJob.mounts` に指定がない限りボリュームをマウントせず、 `containers.server` ではなく `containers.rte.podPerJob` で配置されます（ [ジョブの Pod の配置](../rte/runner/kubernetes.html#placing-the-jobs-pods) を参照）。 `containers.rte.podPerJob.enabled: false` にすると代わりに Node ランナーを実行し、各ジョブをその Pod で実行します。Node ランナーから移行する場合、プレイブックのファイルには [サーバー Pod のランナー](#4-choose-the-rte-image) と同じ注意が必要です。Role などの詳細は [Kubernetes 上のランナー](../rte/runner/kubernetes.html#with-helm) を参照してください。

---

## Kubernetes 上のビルダー

`builder.enabled` を指定すると、チャートは [RTE ビルダー](../rte/builder.html) だけをインストールします。別の場所にインストールされた 7.9.0 以降の AnsibleForms が定義する RTE イメージをビルドし、それぞれのレジストリにプッシュします。ランナーと同じようにアプリに接続して 1 本の WebSocket を開いたままにするため、データベースも暗号化キーもインバウンドのポートも必要なく、アプリとレジストリへの外向きの経路だけが必要です。Pod には **privileged** の Pod Security レベルの Namespace が必要です（下の [Pod Security](#pod-security) を参照）。

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| 値 | 内容 |
|---|---|
| `builder.enabled` | ビルダーだけをインストールします。アプリ、MySQL、ランナー、Service、Ingress はありません |
| `builder.appUrl` | 利用者が開くアプリのアドレス。 `BASE_URL` があればそれも含めます（ `CONTROLLER_URL` ）。必須です |
| `builder.name` | 参加するときのビルダー名（ `RTE_NAME` ）。空の場合はリリース名 |
| `builder.joinToken` | アプリの API で作成した [参加トークン](../runners/list.html#join-tokens) 。初回起動時に読み取られ、ビルダーをすぐに承認します |
| `builder.appTlsVerify` | `false` にするとアプリの自己署名証明書を受け入れます（ `CONTROLLER_TLS_VERIFY=0` ）。信頼できる 1 つのネットワーク内でのみ使ってください |
| `builder.token` 、 `builder.existingTokenSecret` | 16 文字以上の専用のトークン、またはそれを保持する Secret。空の場合は一度だけ生成され、 `<release>-keys` に保存されます |
| `builder.buildkitHost` | ビルドに使う別の BuildKit（ `BUILDKIT_HOST` ）。空の場合は専用の rootless buildkitd |
| `builder.image` | ビルダーのイメージ `ghcr.io/ansibleforms/ansibleforms-rte-builder` 。アプリのリリースに合わせてください |
| `builder.resources` | CPU とメモリ。ビルドはビルダーの中で実行されるため、要求は 500m と 1Gi、上限は 4 CPU と 8Gi です |
| `builder.storage` | スプール、ビルドのファイル、buildkitd のキャッシュ用のボリューム。50Gi、既定のクラス、 `ReadWriteOnce` |
| `builder.env` | 環境変数。 `HTTPS_PROXY` 、 `NO_PROXY` 、 `NODE_EXTRA_CA_CERTS` 、 `LOG_LEVEL` など |

レンダリングされるのは、レプリカ 1 つの Deployment `<release>-builder` 、そのボリューム、 `<release>-keys` Secret です。 `helm template` 、Argo CD、Flux では `builder.token` または `builder.existingTokenSecret` を設定してください。そこではチャートが生成したトークンを読み戻せません。`runner.enabled` と `builder.enabled` を同時に指定すると拒否されます。ランナーとビルダーは 2 つのリリースとしてインストールしてください。残りは [values リファレンス](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) に記載されています。

参加トークンがない場合、ビルダーは参加を求め、管理者が **接続 > ビルダー** で承認するまで待ちます。承認されると、自分の `RTE_TOKEN` でサインインします。 `<release>-keys` Secret はリリースと一緒に保持してください。ビルダーの役割と Kubernetes を選んだ場合、[インストーラー](installer.html#kubernetes) もこのビルダーモードをインストールします。

確認するには、 `kubectl logs deploy/<release>-builder` に `dialing the controller at ...` と表示されること、アプリに迎え入れられると Pod が Ready になることを見ます。 `helm test` は、 `builder.appUrl` のアプリがビルダーの Namespace から応答することを確認します。

### Pod Security

ビルダーは専用の rootless buildkitd でビルドし、buildkitd はユーザー名前空間を作ります。Pod は uid 1000 で動き、root にも特権付きにもなりませんが、次の設定を使います。

| 設定 | 理由 |
|---|---|
| `seccompProfile: Unconfined` | 既定のプロファイルは、buildkitd が作るユーザー名前空間を拒否します |
| `appArmorProfile: Unconfined` | AppArmor のあるノードでは、ランタイムの AppArmor プロファイルがマウントを拒否します。Kubernetes 1.30 以降が必要です |
| `allowPrivilegeEscalation: true` | newuidmap と newgidmap は、これがある場合にのみファイルケーパビリティを得ます |
| `capabilities: drop ALL, add SETUID SETGID` | それらのファイルケーパビリティの 2 つのケーパビリティだけで、ほかにはありません |

これらは **baseline** と **restricted** の Pod Security Standards に違反するため、Pod を受け入れるのは **privileged** の Namespace だけです。それ以外では ReplicaSet が `violates PodSecurity` を報告し、Pod は起動しません。Ubuntu 23.10 以降のノードは、AppArmor で非特権のユーザー名前空間も制限します。ビルダーを実行するノードで `kernel.apparmor_restrict_unprivileged_userns=0` を設定してください。 `builder.buildkitHost` で到達できる BuildKit を指定した場合、ビルダーは buildkitd を起動せず、Pod は **restricted** の要件どおりに動きます。

---

## アンインストール

`helm uninstall` はリリースを削除しますが、同じリリースを再びインストールしたときに見つかるよう、そのデータは残します。

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

残るのは、チャートが作成したすべての PersistentVolumeClaim、 `<release>-keys` Secret、そしてチャートが生成した場合（ `secrets.generate` ）は `<release>-secrets` Secret です。同じリリースを同じ Namespace に再びインストールすると、それらをそのまま引き継ぎます。同じデータベース、同じ暗号化キー、そしてランナーやビルダーならアプリが承認したときと同じ `RTE_TOKEN` です。これは既定で有効な `keepOnUninstall` によるもので、インストールの前に `false` に設定すると、 `helm uninstall` はそれらもほかのものと一緒に削除します。

残したものを削除するには、データを消してよいことを確認してから次のようにします。

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Namespace を削除すると、その中のものもすべて削除されます。StorageClass の回収ポリシーが `Retain` のボリュームは、クレームが削除された後も PersistentVolume として残ります。削除する場合は `kubectl delete pv` を使ってください。

---

## 次のステップ

設定のその他の部分は、チャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) で説明しています。

* **独自のデータベース** : `mysql.enabled: false` を設定し、AnsibleForms を既存の MySQL サーバーに向けます
* **ConfigMap からのフォーム** : 基本設定とフォームファイルを ConfigMap で提供します
* **Ingress の背後での HTTPS** 、リソース、ノードの配置、プライベートレジストリ
* **アプリの隣のランナー** : そのトークン、独自のランタイム環境、またはランナーをまったく使わない構成

新しいリリースに移行するには、 [Kubernetes でのアップグレード](../upgrading/kubernetes.html) を参照してください。
