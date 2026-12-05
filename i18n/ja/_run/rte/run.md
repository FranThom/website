---
layout: default
title: Node ランナー
parent: AnsibleForms ランナー
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# Node ランナー
{: .no_toc }

Node.js で書かれたランナー：非推奨、8.0 でデータベースモードとともに削除
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。Node ランナーは 7.x の間ずっと動作しますが、新しいランナーには各ジョブをコンテナーで実行する Go の [ランナー](runner/) を使います。

---

## Node ランナーとは

Node ランナーは、 `AF_ROLE=rte` で起動した コントローラーで、python と ansible を備え、Web インターフェースはありません。AnsibleForms 7 の最初のランナーで、非推奨のデータベースモードで通信できる唯一のランナーです。そのイメージ自体がランタイム環境です。 [公開イメージ](images.html) の `ansibleforms-rte-base` 、 `-core` 、 `-full` のいずれか、またはそれらをベースにビルドしたもので、すべてのプレイブックはそのコンテナー内で子プロセスとして実行されます。非推奨で、8.0 でデータベースモードとともに削除されます。

---

## ジョブの実行方法

Node ランナーは、コントローラーの隣または別のネットワークで自分で実行するコンテナーです。AnsibleForms が作成することはありません。ここでは、コントローラーと何を共有するか、そしてフォームが起動されてからプレイブックのプロセスがなくなるまでにその中で何が起きるかを順に説明します。

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Node ランナーがプレイブックを実行する仕組み</title>
<desc id="afr-desc">運用者が管理するコンテナーホストまたは Kubernetes クラスター上で、コントローラーのコンテナーと一つ以上の Node ランナーのコンテナーが、それぞれの間に一本の WebSocket を持ちます。ソケットはコントローラー（インバウンド）またはランナー（アウトバウンド）が開きます。データベースと通信するのはコントローラーだけです。1：ブラウザーがコントローラーでフォームを起動します。2：コントローラーはジョブをデータベースに保存し、ランナーを選び、そのランナー向けにジョブのシークレットを封印します。3：コントローラーがソケットでジョブを送ります。4：ランナーがジョブを受け取り、ジョブのファイルをキャッシュまたはコントローラーから取得します。5：ランナーが ansible-playbook を子プロセスとして、ジョブごとに一つ、RTE_MAX_JOBS まで起動します。6：プレイブックが管理対象のホストに接続します。7：ランナーが出力、イベント、終了をスプールに書き込み、ソケットで送ります。コントローラーはそれらをデータベースに保存して確認応答します。8：ブラウザーはコントローラーを通じてジョブを追跡します。コントローラーのボリュームがランナーにマウントされるのは RTE_FILES=local の場合だけです。</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">コンテナーホストまたは Kubernetes クラスター</text>
<text class="afr-s" x="181" y="61">管理は利用者。アウトバウンドのランナーは別のネットワークでも可</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">ブラウザー</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">フォーム、ジョブ</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">コントローラー</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">Web、API、ワーカー</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">ランナー</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">シークレットを封印</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">ランナーハブ</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">保存して確認応答</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Node ランナー</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">ジョブのファイル</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">ハッシュでキャッシュ</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">最大 RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">スプール</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">確認応答まで保持</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">一本の</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">管理対象のホスト</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">アプリのボリューム</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">Playbook、インベントリ</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">RTE_FILES=local のみ</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">コントローラー専用</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

図は、どちらの側が開いたかにかかわらず、ランナーごとに一つのソケットを示しています。インバウンドのランナーにはコントローラーが接続し、アウトバウンドのランナーはコントローラーに接続します（ [モード](modes.html) を参照）。開いた後は同じメッセージが双方向に流れ、データベースを読み書きするのはコントローラーだけです。

**中身。** プレイブックの実行に必要なものだけを備えた、一つのコンテナーです。

* **サーバー** ：コントローラーと同じ Node.js サーバーで、 `tini` の下で `AF_ROLE=rte` （イメージで設定）で起動します
* **省かれているもの** ：Web インターフェース、ログイン、スケジューラー、ワーカー、すべてのデータベースモジュール。このロールでは読み込まれません
* **待ち受けるもの** ：その `PORT` （ `8000` ）。プローブ用の `/live` と `/ready` 、Prometheus 用の `/metrics` 、そしてインバウンドの場合はコントローラーが接続するソケット `/rte/v1/socket` 。アウトバウンドのランナーはコントローラーからの接続を受けません
* **Python と ansible** ：選んだイメージのレイヤーが提供します（ [RTE イメージ](images.html#the-rte-images) を参照）
* **ユーザー** ：サーバーとすべてのプレイブックは `node` （uid 1000）で実行され、root では実行されません

**コントローラーと共有するもの。** トークンと、 `RTE_FILES=local` の場合はコントローラーのファイルです。既定の `RTE_FILES=transfer` では、プレイブックとインベントリは各ジョブとともに届き、ランナーに共有ディスクは不要です。

| コントローラーと共有するもの | ランナーでの使い方 |
|---|---|
| `RTE_TOKEN` | コントローラーに接続するとき（アウトバウンド）に提示するか、コントローラーが接続してきたとき（インバウンド）に確認します。コントローラーはランナーの AnsibleForms 認証情報に同じ値を保持し、ジョブのシークレットはそれで封印されます |
| 永続ボリューム `/app/dist/persistent` 。 `RTE_FILES=local` の場合のみ | プレイブックのフォルダー（ [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) ）、またはワーカーが [`REPO_PATH`](../customization/paths.html#env_REPO_PATH) の下にクローンしたプレイブックのリポジトリ、インベントリ（ [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) とインベントリのリポジトリ）、アップロード。ランナーはジョブの extravars ファイルをプレイブックのフォルダーに書き込むので、読み書き可能でマウントしてください |
| ssh フォルダー `/home/node/.ssh` | プレイブックの ssh 接続が使う秘密鍵と `known_hosts` 。設定ページで管理しているコントローラーのものをマウントするか、ランナーに独自のものを与えます |

ランナーは何もクローンしません。リポジトリはジョブのファイルとして、またはコントローラーと共有するボリューム上でランナーに届きます。コレクション、ロール、 `ansible.cfg` は、イメージから、 `/etc/ansible/collections` 、 `/etc/ansible/roles` 、 `/etc/ansible/ansible.cfg` にマウントした場合はそれらのフォルダーから（Docker Compose プロジェクトはそうしています）、またはプレイブックの隣にある `ansible.cfg` から取得されます。

**ジョブのライフサイクル。** 以下の番号は、ブラウザーまたは API から起動したプレイブックフォームについての、図の番号です。

1. **起動** ：コントローラーはフォームとその値を確認し、extravars を組み立て、ステータス `running` でジョブを保存します。 [承認](../forms/approval.html) のあるフォームは、承認者が承認するまでここで止まり、それまでどのランナーにも届きません
2. **ランナーの選択** ：コントローラーは、フォームが `runner: <name>` で指定したランナー、なければ既定の AnsibleForms ランナーを選び、その名前をジョブに保存します。データベースまたは [シークレットストア](../secret-stores/) からジョブの認証情報、ansible のログイン、vault パスワードを解決し、そのランナーのトークンとジョブ ID から導出したキーで AES-256-GCM により封印します
3. **引き渡し** ：ランナーのソケットを持つコントローラーノードが、ジョブをランナーに送ります。extravars、フォームのオプション、封印されたシークレット、ジョブのファイルのハッシュです。どのコントローラーノードでもジョブを起動でき、ソケットを持つノードが 2 秒以内に送ります。ランナーが満杯か接続していない場合、ジョブは最大 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) まで待機します
4. **受け取り** ：ランナーは `claimed` と答えるか、満杯、停止中、シークレットを開けない、またはジョブが自分とは異なる [契約](images.html#the-contract) で届いた場合は `refused` と答えます。 `RTE_FILES=transfer` では、プレイブックとインベントリをハッシュでキャッシュから取り出し、持っていないハッシュはコントローラーに要求し、ジョブ専用のフォルダーに展開します
5. **開始** ：プレイブックのフォルダー（存在する必要があるフォームの `playbookSubPath` を加えたもの）に二つのファイルを書き込みます。フォームの値と認証情報を含む `extravars_<id>.json` と、ansible のログインを含む隠しファイルです。その後、 `ansible-playbook` を自分の子プロセスとして、シェルを使わず、独自のプロセスグループで起動します。それらのファイルを `-e @` で、インベントリごとに `-i` を一つ渡し、フォームのタグ、limit、check、diff、詳細度も渡します。vault パスワードは stdin で渡され、ファイルやコマンドラインには決して置かれません。プロセスはフィルターされた環境で `node` として実行されます（下記を参照）
6. **実行** ：プレイブックはランナーのコンテナーから管理対象のホストに接続します。 `/home/node/.ssh` のキーと `known_hosts` を使った ssh、パスワードログインの場合は `sshpass` 、またはモジュールが呼び出す API 経由です。到達できる必要があるのはコントローラーではなくランナーです
7. **出力と終了** ：ランナーは stdout と stderr を 0.5 秒ごとまたは 64 KB ごとにまとめ、認証情報をマスクし、各バッチに番号を付けます。送信する前に、各項目をディスク上のジョブのスプールに書き込みます。出力、イベント、 `.joblogs/job_log_<id>.log` のジョブログ（2 秒ごと）、開始、そして最終ステータス（ `success` 、 `failed` 、 `aborted` ）を伴う終了です。コントローラーは各項目を一度だけ保存して確認応答し、終了が保存されるとランナーはスプールを破棄します。一つのストリームで [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) バイト（既定は 50 MB）を超えるとそれ以上は送らず、プレイブックは続行します。その後、コントローラーはフォームの [通知](../forms/notifications.html) を送ります
8. **追跡** ：ブラウザーがランナーと通信することはありません。フォームのページは 2 秒ごとにコントローラーを通じてジョブを読み直し、ジョブページはコントローラーが各項目を保存するたびにライブで追跡します

**ソケットが切断された場合。** プレイブックは続行します。ランナーが再接続する（アウトバウンド）か、コントローラーノードが再び接続し（インバウンド）、コントローラーがまだ確認応答していないものを再送します。コントローラーはすでに保存したものを飛ばすので、行が失われたり二重に保存されたりすることはありません。これが成り立つのは、 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) （既定は 60）以内にソケットが戻る場合です。コントローラーはソケットが開いている間だけランナーのハートビートを書き込み、そのハートビートがそれより古くなると、プレイブックがまだ動作していても、ワーカーはそのランナーの実行中のジョブを放棄されたものとして終了し、 [チェックポイント](../jobs/pausing.html#resuming-after-a-runner-restart) を残したジョブは一時停止にします。再起動したランナーが保持していたものを送れるよう、スプール（ [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) ）はボリューム上に置いてください。ランナーの再起動時に実行中だったプレイブックは続行できません。ランナーがそれを持たずに戻ってくると、コントローラーはそのジョブを放棄されたものとして終了します。

**中止。** 中止するとジョブの中止フラグが設定され、ランナーのソケットを持つコントローラーノードが 2 秒以内に `cancel` を送ります。ランナーはプレイブックのプロセスグループに `SIGTERM` を送るので、 `ansible-playbook` とそれが起動したすべてのフォークが一緒に停止し、ジョブは `aborted` で終了します。ジョブより先に届いた cancel は 1 分間保持され、そのジョブは中止された状態で開始されます。

**後片付け。** プロセスが終了するとすぐに、結果にかかわらず、ランナーは二つの extravars ファイル（ `keepExtravars` のあるフォームは表示されるほうを残しますが、隠しファイルは決して残しません）、 `/tmp` のアーティファクトファイル、ジョブログのファイル、ジョブ専用のファイルのフォルダーを削除します。終了は一度だけ保存されます。ランナーがすでに終了したジョブをコントローラーが失敗にするなど、二度目の書き込みは何も変えません。

**ジョブごとに一つのプロセスであり、ジョブごとに一つのコンテナーではありません。** AWX と AAP は、ジョブごとに実行環境のイメージから新しい Pod またはコンテナーを起動します。Node ランナーは何も起動しません。そのコンテナーはすでに動作しており、各ジョブはその中の子プロセスです。ジョブはイメージのプルも Pod のスケジューリングもなしに始まり、AnsibleForms にはコンテナーエンジンやクラスターに対する権限は不要です。その代わり、一つの Node ランナーで動作するプレイブックは、その CPU、メモリ、 `/tmp` 、ホームフォルダー、python を共有します。フォークを含めた `RTE_MAX_JOBS` 個のプレイブックに十分なリソースをコンテナーに与えてください。プレイブックが使えるものを変えるには、ジョブではなくイメージを変更します。

---

## 設定

ランナーに必要なものはモードによって異なります（ [モード](modes.html) を参照）。すべてのランナーが次のものを読み込みます。

| 変数 | 意味 |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | 7.3.0 から： `outbound` （コントローラーに接続する）、 `inbound` （コントローラーが接続してくる）、 `database` （非推奨。7.x の間の既定） |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | コントローラーとランナーの間のトークン。16 文字以上。これがないとランナーは起動を拒否します |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | 同時に実行するプレイブックの数。既定は `10` （ `0` で無制限）。満杯のランナーへのジョブは、プレイブックが終わるまで待機します |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | 停止時に実行中のプレイブックを待つ時間。既定は `25` 。その時点でまだ実行中のものは放棄されたものとして終了します |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | ランナーではなく、コントローラーノードとワーカーが読み込みます。満杯または停止中のランナーをジョブが待つ時間。既定は `60` |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) 、 `PROCESS_MAX_BUFFER` | プレイブックのフォルダーと出力の上限。ランナーが読み込むので、その環境で設定してください |
| `LISTEN_HOST` | 7.3.0 から：リスナーがバインドするアドレス。既定ではすべてのインターフェース。外部から何も接続してこない場合（アウトバウンドのランナー）は `127.0.0.1` |

ソケットモード（ `outbound` または `inbound` ）のランナーは、さらに次のものを読み込み、 `DB_*` と `ENCRYPTION_SECRET` は読み込みません。

| 変数 | 意味 |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | 利用者が開くコントローラーのアドレス。例： `https://forms.example.com` 。アウトバウンド：接続先のアドレス。インバウンド：一度だけの登録の呼び出し先のアドレス |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` （既定）：コントローラーの証明書が有効である必要があります。 `0` は何でも受け入れます。信頼できる一つのネットワークの中でだけ使います |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | ランナーの名前で、フォームは `runner:` でこれを指定します。未設定の場合はノード ID `rte-<hostname>-<port>` で、コンテナーとともに変わります。本番環境では設定してください |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | 任意。初回のみ：API で作成する参加トークン。管理者を待たずにすぐにランナーを承認します（ [参加トークン](../runners/list.html#join-tokens) を参照） |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | インバウンドで参加を申請する場合：コントローラーが接続するアドレス。例： `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` （既定）：コントローラーがプレイブックとインベントリをジョブとともに送ります。 `local` ：マウントした自分のフォルダーから実行します |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | 各ジョブの出力、イベント、終了が、コントローラーが保存するまで待機する場所。既定は `<persistent>/rte-spool` 。ボリューム上に置いてください |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | `transfer` の場合：コントローラーが送ったフォルダーを保持する場所。既定は `<persistent>/rte-files` |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | `transfer` の場合：それらのフォルダーが使える容量。既定は `1024` 。最も長く使われていないものから削除され、 `0` では何も保持しません |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | ランナーではなくコントローラーが読み込みます： `transfer` で送る最大のフォルダー。既定は `512` |

`CONTROLLER_URL` と `CONTROLLER_TLS_VERIFY` は 7.8.0 で追加されました。それより古いリリースのランナーは `APP_URL` と `APP_TLS_VERIFY` を読み込みます。古い名前は 7.8.0 から非推奨で、8.0 で削除されます。新しい名前が設定されていない場合、ランナーは起動時に警告を出したうえで古い名前をまだ読み込みます。両方が設定されている場合は新しい名前が優先されます。

ソケットモードのランナーでは、 `RTE_MAX_JOBS` 、 `RTE_DRAIN_SECONDS` 、 `RTE_FILES` 、 `RTE_CACHE_MB` をランナーのページの設定タブでも設定できます。そこでの値が変数より優先され、変数は空のままのフィールドを埋めるだけになります（ [設定タブ](../runners/runner-page.html#the-settings-tab) を参照）。範囲外の値は上限または下限に合わせられ、ランナーは起動時にその旨を伝えます。

データベースモード（非推奨）のランナーは、代わりにデータベースの設定を読み込み、自分自身を登録します。

| 変数 | 意味 |
|---|---|
| `DB_HOST` 、 `DB_PORT` 、 `DB_USER` 、 `DB_PASSWORD` | コントローラーと同じ値。ランナーはデータベースからジョブを読み込み、そこに出力を書き込みます |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | コントローラーがランナーを呼び出すアドレス。例： `http://rte:8000` 。ランナーはホスト名（ `rte` ）にちなんで名前が付くので、フォームでは `runner: rte` を使えます |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | 7.3.0 でデータベースモードとともに非推奨になりました。ソケットモードのランナーは代わりに参加トークンで参加します。 `1` （既定）：ランナーは起動時に **接続 > ランナー** に自分自身を追加し、最初のものが既定のランナーになります。 `0` ：そこで、または [構成シード](../seed/) で自分で追加します |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | コントローラーと同じ値。自分自身を登録する場合にだけ必要です（ランナーのトークンは暗号化して保存されます）。 `RTE_REGISTER=0` では省きます |

データベースモードで `RTE_URL` がない場合、ランナーは自分の IP アドレスとポートを `rte-<hostname>-<port>` という名前で登録しますが、これはコンテナーを再作成すると変わります。本番環境では `RTE_URL` を設定してください。自分で登録したランナーは、その最後のハートビートから 10 分後にワーカーが削除します。

---

## 起動

ランナーはプレイブックを実行するので、プレイブックが使う秘密鍵と `known_hosts` を含む ssh フォルダーと、スプールとコントローラーが送るファイルのための永続フォルダーが必要です。モードを選んでください。

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">アウトバウンド</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">インバウンド</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">データベース (非推奨)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

コントローラーに到達できる任意のホストで、独自のトークンと一覧に表示される名前を指定してランナーを起動します。

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

ランナーはコントローラーに接続して参加を申請します。 **接続 > ランナー** にはランナー `rte-dmz` が承認待ちとして表示され、そのログにはトークンのフィンガープリントが表示されます。確認画面に同じフィンガープリントが表示されていることを確かめてから **承認** します（ [ランナーの承認](../runners/list.html#approving-a-runner) を参照）。以降は自分の `RTE_TOKEN` でサインインしてジョブを受け取ります。無人で起動するには `-e RTE_JOIN_TOKEN=<a join token, afj_...>` を追加すると、すぐに承認されます。このホストに到達する必要のあるものは何もないので、ポートは公開しません。その `PORT` で待ち受けるのは、プローブ用の `/live` 、 `/ready` 、 `/metrics` だけです。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

コントローラーが到達できる場所でランナーを起動します。この例ではコントローラーの隣で動作し、そのフォルダーからプレイブックを実行します（ `RTE_FILES=local` ）。

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

次に、コントローラーにランナーを与えます。 [構成シード](../seed/) で、AnsibleForms 認証情報と、それを使ってサインインするインバウンドのランナーを宣言します。

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

または、同じ二つを手動で追加します。認証情報は **接続 > 認証情報** で種類 AnsibleForms として、ランナーは **接続 > ランナー** で種類 AnsibleForms、モード **インバウンド** として、その認証情報を指定します。代わりにランナーに参加を申請させるには、 `CONTROLLER_URL` と `RTE_URL` を指定して起動し、 **接続 > ランナー** で承認します（ [インバウンド](modes.html#inbound) を参照）。

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

7.3.0 から非推奨で、8.0.0 で削除されます。ランナーは自分のディスクからプレイブックを実行するので、コントローラーの永続ボリューム（プレイブック、リポジトリ、アップロード）と ssh フォルダーもマウントします。同じネットワーク上でコントローラーに `ansibleforms` として到達できるDocker の例：

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

インバウンドのランナーは公開ネットワークに置かないでください。そのソケットは、トークンを持つどの呼び出し元にも応答します。 `docker stop` はコンテナーを強制終了するまで10 秒しか待たないので、ランナーにはより長い停止タイムアウト（ `--stop-timeout` 、compose では `stop_grace_period` ）を与えるか、 `RTE_DRAIN_SECONDS` を下げてください。Kubernetes は既定で 30 秒待ちます。

[インストーラー](../installation/installer.html) は、専用のサーバー上で、Docker または Podman で [ランナー](runner/) を、または [コンテナーを使わずに](../installation/native.html) Node ランナーを構成し、承認に使うフィンガープリントを表示します。別のデータセンターでランナーを手動で構成するには、 [別のデータセンター](another-datacenter.html) に従ってください。

---

## データベースモード（非推奨）

`RTE_MODE` のない 7.0 から 7.2 の Node ランナーは 7.x の間ずっと動作し、8.0.0 で削除されます。上の手順とは四つの点で異なります。

* **データベースを持つ** ：その `DB_*` 設定と、自分自身を登録する場合は `ENCRYPTION_SECRET` （ [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) ）
* **引き渡しが HTTP の呼び出し** ：コントローラーがトークンと封印されたシークレットを付けて `POST <address>/rte/v1/jobs` を呼び出し、ランナーはデータベースのジョブに自分の名前を書き込んで受け取ります（手順 3 と 4）
* **出力を自分で書き込む** ：データベースに、バッチで、スプールなしで書き込みます（手順 7）。中止は、2 秒ごとに読み込むジョブの中止フラグと、 `/cancel` の呼び出しで届きます
* **ファイルをコントローラーのボリュームから読む** ： `RTE_FILES=local` の場合と同じく、コントローラーと同じディスクが必要です

そのページには [設定タブ](../runners/runner-page.html#the-settings-tab) のフィールドは一つもありません。自分の変数を読み込むためです。ソケットモードに移すには、 [モード](modes.html#database-deprecated) を参照してください。
