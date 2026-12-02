---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# Kubernetes 上の RTE Runner
{: .no_toc }

クラスター内で Runner を実行し、各ジョブを専用の Pod で動かします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 動き方

Kubernetes では、各ジョブは Runner の名前空間、または `RTE_NAMESPACE` が指定する名前空間の Pod です。

Runner は Kubernetes API でジョブの Pod を作り、Pod の標準入力にジョブを書き込み、そのログからジョブの行を読みます。
init コンテナーが Runner のバイナリを Runner 自身のイメージ（ `RTE_RUNNER_IMAGE` 、既定では同じバージョンの Runner のイメージ）からコピーし、
`RTE_IMAGE` のジョブのコンテナーがそれを実行します。Pod の中では、Runner は `RTE_ENGINE` がなくても `kubernetes` エンジンを選びます。

Runner 7.10.0 から、一時停止と再開も Pod の標準入力を通り、Pod はそれを開いたままにします。新しい権限は不要です。
以前の Runner が開始したジョブは Pod の標準入力を閉じているので、アップグレード後は一時停止できません。一時停止はログに記録され、ジョブは続行します。

Runner 7.9.0 から、ジョブの Pod は Pod Security Standard の restricted を満たします。uid と gid 1000 の非 root で、
`RuntimeDefault` の seccomp プロファイルを使い、権限昇格はなく、すべてのケーパビリティを外します。これを強制する名前空間でも動きます。

---

## Helm を使う

AnsibleForms のチャートは既定で Runner を実行します。サーバー Pod の RTE としても、 [ランナーモード](../../installation/kubernetes.html#a-runner-on-kubernetes) でも同じです。

| 値 | 動作 |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` （既定）は RTE Runner を実行し、各ジョブを専用の Pod で動かします。 `false` は Node RTE |
| `containers.rte.podPerJob.image` | Runner のイメージ `ghcr.io/ansibleforms/ansibleforms-rte-runner` 。アプリのバージョン |
| `containers.rte.podPerJob.mounts` | 各ジョブの Pod に渡す Runner のボリュームのパス： `path` 、 `mountPath` 、 `readWrite` （ `RTE_JOB_MOUNTS` ） |
| `containers.rte.image` | ジョブの Pod が動かすイメージ。Runner の `RTE_IMAGE` |

フルインストール（アプリとその MySQL）では、サーバー Pod の中でアプリの隣に Runner が動きます。追加の設定は不要です。

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

ランナーモードは Runner だけをインストールし、Runner は別の場所にインストールされたアプリに接続して参加します。

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

`mounts` の各エントリは `RTE_JOB_MOUNTS` の一つです。 [ジョブ内の Runner のボリューム](#the-runners-volumes-in-the-jobs) で説明します。

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

`containers.server.serviceAccountName` で指定しない限り、チャートは ServiceAccount `<release>-rte` を、下記の [Role](#the-role) と
その RoleBinding とともに追加します。サーバー Pod では、サービスアカウントのトークンを受け取るのは Runner のコンテナーだけで、アプリには渡りません。
ジョブの Pod はリリースの `imagePullSecrets` を使います。残りはチャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) にあります。

**得られるもの。** 各ジョブはクリーンなコンテナーから始まり、7.9.0 からはフォームがジョブを動かすイメージを指定できます
（ `executionEnvironment` ）。ジョブの Pod は `mounts` に挙げたものしかボリュームをマウントせず、プレイブックに見えるのはジョブが持ち込むファイルと
イメージの中身です。ボリュームの SSH 鍵や vars ファイルは `mounts` で渡すか、イメージまたはフォームの認証情報に置きます。

**Node RTE からのアップグレード。** 7.8.0 までのチャートは Node RTE を実行し、すべてのジョブがアプリのボリューム上のそのコンテナーで動いていました。
リポジトリの外にあるそのボリュームのファイルを読んでいたプレイブックは、それらをリポジトリかイメージに入れるか、 `mounts` に挙げる必要があります。
Node RTE を使い続けるには、アップグレードの前に `containers.rte.podPerJob.enabled: false` を設定してください。

---

## Role

Helm を使わない場合は Role を自分で適用します。Runner のサービスアカウントには、ジョブの名前空間の Pod に対するこの Role が必要です。

| リソース | 動詞 | 用途 |
|---|---|---|
| `pods` | create、get、list、patch、delete | ジョブの Pod を作り、追跡し、停止し（期限を短くする）、削除します |
| `pods/log` | get | ジョブの行を読みます |
| `pods/attach` | create、get | ジョブとその一時停止と再開を、Pod の標準入力に書き込みます |
| `persistentvolumeclaims` | get | `RTE_JOB_MOUNTS` のためにクレームのアクセスモードを読みます（自分の Pod は `pods` の get で読みます） |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) は、サービスアカウント
`af-runner` とその Role とバインディングを作ります。Runner とそのジョブの Pod の名前空間に適用してください。

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Runner の Pod

Helm を使わない場合は、 `serviceAccountName: af-runner` で Runner の Pod を実行し、トークンはシークレットに、状態はボリュームに置きます。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: af-runner
spec:
  replicas: 1
  selector:
    matchLabels: { app: af-runner }
  template:
    metadata:
      labels: { app: af-runner }
    spec:
      serviceAccountName: af-runner
      securityContext: { fsGroup: 1000 }   # the Runner's user, uid 1000, writes the volume
      containers:
        - name: runner
          image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
          env:
            - { name: CONTROLLER_URL, value: https://forms.example.com }
            - { name: RTE_NAME, value: runner-1 }
            - name: RTE_TOKEN
              valueFrom: { secretKeyRef: { name: af-runner, key: token } }
          ports:
            - containerPort: 8000
          livenessProbe:
            httpGet: { path: /live, port: 8000 }
          readinessProbe:
            httpGet: { path: /ready, port: 8000 }
          volumeMounts:
            - { name: state, mountPath: /app/dist/persistent }
      volumes:
        - name: state
          persistentVolumeClaim: { claimName: af-runner }
```

クレーム `af-runner` は自分で作成します。ボリュームにはスプールとファイルのキャッシュが入り、再起動した Runner はジョブの Pod を見つけて中断した所から読み続けます。
プライベートイメージには `RTE_IMAGE_PULL_SECRETS` を使います。ジョブのイメージプルシークレットの名前をカンマ区切りで指定します。

---

## ジョブ内の Runner のボリューム

7.9.0 から、 [Docker](docker.html#host-folders-in-the-jobs) でホストのフォルダーを渡すように、 `RTE_JOB_MOUNTS` で各ジョブの Pod に Runner 自身のボリュームのパスを渡せます。

同じ `runner:job[:ro|rw]` のエントリを取り、最初のパスは Runner の Pod のボリュームのいずれかの上にあります。各ジョブの Pod はそのボリュームを
二つ目のパスにマウントし、Runner のマウントより下のフォルダーには subPath を使い、 `rw` でない限り読み取り専用です。Runner に自分の Pod の名前も渡してください。

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner は最初のジョブで一度だけ、自分の Pod（ `POD_NAME` 、なければホスト名）とそのボリュームのクレームを読みます。ボリュームは
persistentVolumeClaim、シークレット、configMap のいずれかで、ジョブの Pod が得るものはその種類によって変わります。

| ボリューム | ジョブの Pod が得るもの |
|---|---|
| `ReadWriteOnce` のみのクレーム | そのクレーム。Pod は必須のノードアフィニティで Runner のノードに固定されます |
| `ReadWriteMany` または `ReadOnlyMany` のクレーム | そのクレーム。どのノードでも動きます |
| シークレットまたは configMap | Runner の Pod が持つものと同じシークレットまたは configMap |

Runner の `fsGroup` もジョブの Pod に渡るので、ファイルは Runner と同じように読めます。Pod は自分の名前空間のボリュームしかマウントできないため、
`RTE_JOB_MOUNTS` を使うとジョブの Pod は Runner の名前空間に留まります。 `RTE_NAMESPACE` で別の名前空間を指定した Runner は起動しません。

`ReadWriteOncePod` のクレーム、emptyDir、hostPath、subPathExpr を使うマウントは共有できず、ジョブはその理由を示して失敗します。
