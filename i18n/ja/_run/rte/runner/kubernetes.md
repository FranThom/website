---
layout: default
title: Kubernetes
parent: AnsibleForms ランナー
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Kubernetes 上のランナー
{: .no_toc }

クラスター内で Runner を実行し、各ジョブを専用の Pod で動かします
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 動き方

Kubernetes では、各ジョブは Runner の名前空間、または `RTE_NAMESPACE` が指定する名前空間の Pod です。Runner は Kubernetes API でジョブの Pod を作り、Pod の標準入力にジョブを書き込み、そのログからジョブの行を読みます。init コンテナーが Runner のバイナリを Runner 自身のイメージ（ `RTE_RUNNER_IMAGE` 、既定では同じバージョンの Runner のイメージ）からコピーし、 `RTE_IMAGE` のジョブのコンテナーがそれを実行します。Pod の中では、Runner は `RTE_ENGINE` がなくても `kubernetes` エンジンを選びます。

Runner 7.10.0 から、一時停止と再開も Pod の標準入力を通り、Pod はそれを開いたままにします。新しい権限は不要です。以前の Runner が開始したジョブは Pod の標準入力を閉じているので、アップグレード後は一時停止できません。一時停止はログに記録され、ジョブは続行します。

Runner 7.9.0 から、ジョブの Pod は Pod Security Standard の restricted を満たします。uid と gid 1000 の非 root で、 `RuntimeDefault` の seccomp プロファイルを使い、権限昇格はなく、すべてのケーパビリティを外します。これを強制する名前空間でも動きます。

---

## Helm を使う

AnsibleForms のチャートは既定で Runner を実行します。サーバー Pod のランナーとしても、 [ランナーモード](../../installation/kubernetes.html#a-runner-on-kubernetes) でも同じです。

| 値 | 動作 |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` （既定）は Runner を実行し、各ジョブを専用の Pod で動かします。 `false` は Node ランナー |
| `containers.rte.podPerJob.image` | Runner のイメージ `ghcr.io/ansibleforms/ansibleforms-rte-runner` 。アプリのバージョン |
| `containers.rte.podPerJob.mounts` | 各ジョブの Pod に渡す Runner のボリュームのパス： `path` 、 `mountPath` 、 `readWrite` （ `RTE_JOB_MOUNTS` ） |
| `containers.rte.podPerJob.nodeSelector` 、 `tolerations` 、 `affinity` 、 `priorityClassName` | ジョブの Pod を動かす場所。 [ジョブの Pod の配置](#placing-the-jobs-pods) で説明します（ `RTE_JOB_NODE_SELECTOR` 、 `RTE_JOB_TOLERATIONS` 、 `RTE_JOB_AFFINITY` 、 `RTE_JOB_PRIORITY_CLASS_NAME` ） |
| `containers.rte.podPerJob.resources` | ジョブのコンテナーとその init コンテナー `agent` のリクエストとリミット（ `RTE_JOB_RESOURCES` ） |
| `containers.rte.podPerJob.attachRetrySeconds` 、 `attachBackoffSeconds` | ジョブの Pod への attach を再試行する時間と、2 回の試行のあいだの最長の待ち時間。 [追加されたばかりのノード上のジョブ](#a-job-on-a-node-just-added) で説明します（ `RTE_JOB_ATTACH_RETRY_SECONDS` 、 `RTE_JOB_ATTACH_BACKOFF_SECONDS` ） |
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

`containers.server.serviceAccountName` で指定しない限り、チャートは ServiceAccount `<release>-rte` を、下記の [Role](#the-role) とその RoleBinding とともに追加します。サーバー Pod では、サービスアカウントのトークンを受け取るのは Runner のコンテナーだけで、アプリには渡りません。ジョブの Pod はリリースの `imagePullSecrets` を使います。残りはチャートの [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) にあります。

**得られるもの。** 各ジョブはクリーンなコンテナーから始まり、7.9.0 からはフォームがジョブを動かすイメージを指定できます（ `executionEnvironment` ）。ジョブの Pod は `mounts` に挙げたものしかボリュームをマウントせず、プレイブックに見えるのはジョブが持ち込むファイルとイメージの中身です。ボリュームの SSH 鍵や vars ファイルは `mounts` で渡すか、イメージまたはフォームの認証情報に置きます。

**Node ランナーからのアップグレード。** 7.8.0 までのチャートは Node ランナーを実行し、すべてのジョブがアプリのボリューム上のそのコンテナーで動いていました。リポジトリの外にあるそのボリュームのファイルを読んでいたプレイブックは、それらをリポジトリかイメージに入れるか、 `mounts` に挙げる必要があります。Node ランナーを使い続けるには、アップグレードの前に `containers.rte.podPerJob.enabled: false` を設定してください。

---

## Role

Helm を使わない場合は Role を自分で適用します。Runner のサービスアカウントには、ジョブの名前空間の Pod に対するこの Role が必要です。

| リソース | 動詞 | 用途 |
|---|---|---|
| `pods` | create、get、list、patch、delete | ジョブの Pod を作り、追跡し、停止し（期限を短くする）、削除します |
| `pods/log` | get | ジョブの行を読みます |
| `pods/attach` | create、get | ジョブとその一時停止と再開を、Pod の標準入力に書き込みます |
| `persistentvolumeclaims` | get | `RTE_JOB_MOUNTS` のためにクレームのアクセスモードを読みます（自分の Pod は `pods` の get で読みます） |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) は、サービスアカウント `af-runner` とその Role とバインディングを作ります。Runner とそのジョブの Pod の名前空間に適用してください。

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

クレーム `af-runner` は自分で作成します。ボリュームにはスプールとファイルのキャッシュが入り、再起動した Runner はジョブの Pod を見つけて中断した所から読み続けます。プライベートイメージには `RTE_IMAGE_PULL_SECRETS` を使います。ジョブのイメージプルシークレットの名前をカンマ区切りで指定します。

---

## ジョブ内の Runner のボリューム

7.9.0 から、 [Docker](docker.html#host-folders-in-the-jobs) でホストのフォルダーを渡すように、 `RTE_JOB_MOUNTS` で各ジョブの Pod に Runner 自身のボリュームのパスを渡せます。同じ `runner:job[:ro|rw]` のエントリを取り、最初のパスは Runner の Pod のボリュームのいずれかの上にあります。各ジョブの Pod はそのボリュームを二つ目のパスにマウントし、Runner のマウントより下のフォルダーには subPath を使い、 `rw` でない限り読み取り専用です。Runner に自分の Pod の名前も渡してください。

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner は最初のジョブで一度だけ、自分の Pod（ `POD_NAME` 、なければホスト名）とそのボリュームのクレームを読みます。ボリュームはpersistentVolumeClaim、シークレット、configMap のいずれかで、ジョブの Pod が得るものはその種類によって変わります。

| ボリューム | ジョブの Pod が得るもの |
|---|---|
| `ReadWriteOnce` のみのクレーム | そのクレーム。Pod は必須のノードアフィニティで Runner のノードに固定されます |
| `ReadWriteMany` または `ReadOnlyMany` のクレーム | そのクレーム。どのノードでも動きます |
| シークレットまたは configMap | Runner の Pod が持つものと同じシークレットまたは configMap |

Runner の `fsGroup` もジョブの Pod に渡るので、ファイルは Runner と同じように読めます。Pod は自分の名前空間のボリュームしかマウントできないため、 `RTE_JOB_MOUNTS` を使うとジョブの Pod は Runner の名前空間に留まります。 `RTE_NAMESPACE` で別の名前空間を指定した Runner は起動しません。

`ReadWriteOncePod` のクレーム、emptyDir、hostPath、subPathExpr を使うマウントは共有できず、ジョブはその理由を示して失敗します。

---

## ジョブの Pod の配置

Runner 7.10.0 から、5 つの変数でジョブの Pod を配置し、そのコンテナーのサイズを決めます。Pod 自身の `nodeSelector` 、 `tolerations` 、 `affinity` 、 `priorityClassName` 、 `resources` と同じ働きです。PriorityClass は単なる名前で、ほかの変数は名前が示す Kubernetes のフィールドを JSON で持ちます。どれも設定しなければ Pod から省かれます。

| 変数 | Pod のフィールド |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector` 。文字列の JSON オブジェクト |
| `RTE_JOB_TOLERATIONS` | `tolerations` 。オブジェクトの JSON 配列 |
| `RTE_JOB_AFFINITY` | `affinity` 。JSON オブジェクト |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName` 。名前そのもの |
| `RTE_JOB_RESOURCES` | ジョブのコンテナーとその init コンテナー `agent` の `resources` 。 `requests` と `limits` の JSON オブジェクト |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

値がその形の JSON でない場合、または `RTE_JOB_RESOURCES` の数量が正しい数量でない場合（`2 GB`）、Runner は起動時にその変数名を示して停止します。Kubernetes が拒否するフィールドがあると、ジョブは API のメッセージを示して失敗します。 `RTE_JOB_RESOURCES` は init コンテナー `agent` にも付くので、requests や limits を求める ResourceQuota のある名前空間でも Pod が受け入れられます。なければジョブのコンテナーは何も要求せず、名前空間の LimitRange が既定値を与えます。

`RTE_JOB_MOUNTS` の ReadWriteOnce のクレームは、それでもジョブの Pod を Runner のノードに固定します。 `RTE_JOB_AFFINITY` の必須のノードアフィニティの各条件にそのノードが追加されます。このとき Runner のノードは nodeSelector とアフィニティに合い、その taint が許容されている必要があります。合わなければジョブの Pod は Pending のままになり、各ジョブは 10 分後に、`it did not start in 10m0s` とスケジューラーの理由（`Unschedulable: 0/3 nodes are available: …`）を示して失敗します。アフィニティの Pod アフィニティと優先（preferred）のノード条件はそのまま残ります。

Helm では、同じ値を `containers.rte.podPerJob` の下に置き、チャートが変数を書き込みます。 `nodeSelector` の値は文字列です。数値や真偽値は `zone: '01'` のように引用符で囲みます。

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
      priorityClassName: ansible-jobs
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

`containers.server` は引き続き Runner 自身の Pod を配置し、 `containers.rte.resources` はジョブではなく Runner のコンテナーのサイズを決めます。

---

## 追加されたばかりのノード上のジョブ

Runner は API の attach を通じてジョブを Pod の標準入力に書き込み、API はそれをノードの kubelet に渡します。EKS のように kubelet がサービング証明書を API に要求するクラスターでは、Karpenter やクラスターオートスケーラーで追加されたばかりのノードが、その証明書が承認される前に Ready になり、Pod を受け入れます。承認されるまで API はその attach に 500 を返し、ジョブは `expected handshake response status code 101 but got 500` で失敗していました。EKS ではコントロールプレーン自身がこれらの証明書を承認し、多くの場合ノードが要求してから 30 秒から 1 分かかります。

Runner 7.11.0 から、API が 5xx を返した attach は、最大で `RTE_JOB_ATTACH_RETRY_SECONDS` （既定 120）のあいだ再試行されます。2 回の試行のあいだの待ち時間は 1 秒から始まって倍になり、 `RTE_JOB_ATTACH_BACKOFF_SECONDS` （既定 2）まで伸び、最後の試行はその時間の終わりに行われます。再試行ではジョブ全体を送ります。Runner は試行のあいだに Pod を読み、ジョブのコンテナーまたは Pod が終了していれば、その終わり方を示してあきらめます。中止すると再試行はすぐに終わり、ジョブは `aborted` で終了します。500 未満の応答（404、Pod の消失）や応答がない場合（Runner と API のあいだの TLS やネットワークのエラー）は attach を再試行せず、これまでどおりジョブはそのエラーを示して失敗します。同じ標準入力に書き込まれる一時停止と再開も、同じように再試行されます。

`RTE_JOB_ATTACH_RETRY_SECONDS` を過ぎると、ジョブは API のメッセージと試行回数を示して失敗し、その Pod は削除されます。Runner は最初の再試行のときと、何回かの試行のあとに attach が開いたときに、かかった時間とともに notice をログに出すので、設定の調整に使えます。証明書の承認に時間がかかる環境では、両方を増やします。

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

どちらも整数の秒数で、 `RTE_JOB_ATTACH_RETRY_SECONDS` は 0 から 3600（0 なら再試行なし）、 `RTE_JOB_ATTACH_BACKOFF_SECONDS` は 1 から 60 です。ほかの値では、Runner は起動時にその変数名を示して停止し、Helm ではチャートがその値を拒否します。チャートでは `containers.rte.podPerJob.attachRetrySeconds` と `attachBackoffSeconds` です。空のままにした値は書き込まれず、Runner の既定値が使われます。

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
