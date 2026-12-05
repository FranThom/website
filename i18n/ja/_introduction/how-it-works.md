---
layout: default
title: 仕組み
nav_order: 2
translated_from: afe682d33f3cbbc1748917c8a035793e1b6e74fe
---

# 仕組み
{: .no_toc }

インストールの構成要素、起動時に起きること、データの保存場所
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## アーキテクチャ

コントローラーは、MySQL データベースを使って Web アプリケーションと REST API を提供する Node.js サーバーです。フォームは YAML ファイルから読み取り、自分では何も実行しません。各ジョブを [ランナー](runners.html) に渡します。プレイブックは [AnsibleForms ランナー](rte/runner/) に渡され、ランナーはジョブごとに [ランタイム環境](runtime-environments.html) のイメージから専用のコンテナーで `ansible-playbook` を実行します。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins に渡されます。

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms のアーキテクチャ</title>
<desc id="afd-desc">ブラウザーと任意の MCP クライアントがコントローラーと通信します。コントローラーはデータを MySQL と永続フォルダーに保存し、データソース、シークレットストア、Git リポジトリ、ログインプロバイダー、通知チャネル、Syslog サーバー、任意のモデルプロバイダーに接続します。各ジョブはランナーに渡します。プレイブックは 1 つ以上ある AnsibleForms ランナーのいずれかにそれぞれ 1 本の WebSocket で渡し、ランナーはジョブごとのコンテナーで ansible-playbook を実行して出力を返します。コンテナーはランタイム環境のイメージから作られます。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins に渡します。</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">ブラウザー</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">フォーム、ジョブ、チャット</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP クライアント</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">任意</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">コントローラー</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web アプリと REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">フォームエンジン、式</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">ワークフロー、スケジュール</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP サーバー（任意）</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">データソース</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">DB、REST API、ファイル</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">シークレットストア</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git リポジトリ</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">フォーム、プレイブック、設定</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">ログインプロバイダー</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">通知チャネル</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">メール、Slack、Teams など</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog サーバー</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">ログ、監査証跡</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">モデルプロバイダー</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">任意、チャットアシスタント</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">永続フォルダー</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">設定、フォーム、プレイブック</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">ジョブ、ユーザー、認証情報</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">ランナー</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle" style="font-size:12px">AnsibleForms ランナー</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">1 つ以上</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">ジョブのコンテナー</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">RTE イメージから</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">ジョブごとのコンテナー</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">ジョブ、出力</text>
<text class="afd-s" x="448" y="364">WebSocket でプレイブック</text>
</svg>
</div>

図の各コンポーネントには、それぞれ次の役割があります。

| コンポーネント | 役割 |
|---|---|
| **ブラウザー** | Vue の Web アプリケーション。フォーム、 [デザイナー](gui/designer-and-git.html) 、ジョブ履歴、設定 |
| **コントローラー** | フォームを評価し、ジョブを記録し、ワークフローとスケジュールを実行し、各ジョブをそのランナーに渡して追跡し、 [REST API](api/) を提供します |
| **ランナー** | ジョブの実行場所で、 **接続 > ランナー** で追加します。フォームは `runner: <name>` で 1 つを指定するか、その種類の既定のランナーを使います（ [ランナー](runners.html) を参照） |
| **AnsibleForms ランナー** | 1 つ以上の [AnsibleForms ランナー](rte/runner/) です。それぞれが [ansible フォーム](forms/ansible.html) を、 [ランタイム環境](runtime-environments.html) のイメージから、その python ライブラリとコレクションとともにジョブごとのコンテナーで実行し、出力と最終的なステータスを 1 本の WebSocket でコントローラーに返します。データベースの認証情報は持ちません（ [ジョブの実行の流れ](run/) を参照） |
| **AWX / AAP / Ascender、Semaphore、Rundeck、Jenkins** | テンプレートとジョブ用のランナーです。 [AWX フォーム](forms/awx.html) はジョブテンプレートまたはワークフローテンプレートを起動し、 [Semaphore](forms/semaphore.html) 、 [Rundeck](forms/rundeck.html) 、 [Jenkins](forms/jenkins.html) のフォームはそれぞれのジョブを起動して、コントローラーがその出力を追跡します |
| **MySQL / MariaDB** | ジョブとその出力、ユーザー、認証情報、接続を保持します。読み書きするのはコントローラーだけです |
| **永続フォルダー** | どのリポジトリも保持しないロール、カテゴリ、定数、フォームファイル、プレイブック、ログ、バックアップを保持します |
| **データソース** | フィールドを埋めます。 [データベースのクエリ](formfields/enum.html) 、 [REST API](expressions/rest-apis.html) 、ファイル、 [その他の関数](expressions/remote.html) です |
| **シークレットストア** | 使用時に認証情報のユーザーとパスワードを提供します。 [シークレットストア](secret-stores/) を参照してください |
| **Git リポジトリ** | フォーム、プレイブック、アプリの設定をバージョン管理します |
| **ログインプロバイダー** | ローカルユーザーに加えて、 [LDAP、Entra ID、OIDC](authentication/) でユーザーをサインインさせます |
| **通知チャネル** | [通知](forms/notifications.html) と承認依頼を運びます。 [メール、Slack、Microsoft Teams、Telegram、Webhook](notification-channels.html) です |
| **Syslog サーバー** | ログと監査証跡を書き込まれるそばから受け取ります。 [Syslog](production/logs.html#syslog) を参照してください |
| **MCP クライアント、チャット** | 任意で、どちらも既定ではオフです。 [MCP サーバー](mcp/) と [チャットアシスタント](chat/) で、チャットアシスタントにはモデルプロバイダーが必要です |

既定では、1 つのコンテナーがコントローラーを Web アプリとバックグラウンド処理とともに実行し、その隣で 1 つの AnsibleForms ランナーが動きます。ロードバランサーの背後に複数のアプリノードを置く構成とバックグラウンド処理を実行するワーカーについては [スケーリング](production/scaling.html) を、ランナーの追加については [複数のランナー](rte/several.html) を参照してください。

### 使用している技術

各部分は、次のコンポーネントで構築されています。

| 部分 | 技術 |
|---|---|
| **コントローラー** | Node.js と Express |
| **データベース** | MySQL または MariaDB |
| **Web インターフェース** | Vue 3、Bootstrap 5、Font Awesome |
| **AnsibleForms ランナー** | Go。各ジョブを Docker、Podman、Kubernetes で実行します |

---

## フォームを起動すると何が起きるか

起動は、ブラウザーからでも [REST API](api/jobs.html) からでも、同じステップを通ります。

1. **読み込み** : コントローラーはユーザーの [ロール](repositories/roles.html) が許可するフォームだけを送り、サーバー側の式を評価します
2. **送信** : ブラウザーはフィールドの値を extravars に変換し、 `POST /api/v2/job` に送ります
3. **チェック** : コントローラーはユーザーのロールでフォームを読み込み直し、 [起動時の検証](launch-validation/) が有効なら値をチェックします
4. **記録** : ジョブがステータス `running` で保存され、AnsibleForms がジョブについて playbook に伝える内容 (ID、フォーム、ユーザー、バージョン) が `__ansibleforms__` として extravars に追加されます
5. **承認** : [`approval`](forms/approval.html) ポイントを持つフォームは、承認者がジョブを受け入れるまで待ちます
6. **認証情報** : プレイブックの場合、コントローラー（ランナーではありません）がフォームの認証情報をデータベースまたは [シークレットストア](secret-stores/) から読み取ります
7. **実行** : ジョブはそのランナー、つまりフォームが `runner:` で指定したもの、またはその種類の既定のランナーに渡されます。プレイブックの場合、コントローラーはその AnsibleForms ランナー用に封をした認証情報とともに、ランナーの WebSocket 経由でジョブを送り、ランナーが新しいコンテナーで `ansible-playbook` を実行します（ [ジョブの実行の流れ](run/) を参照）。テンプレートやジョブは AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins が実行します。 [ワークフロー](workflows/) はそのノードを、それぞれ専用のランナー上の個別のジョブとして実行します
8. **追跡** : コントローラーは届いた出力をデータベースに保存します。プレイブックの場合はランナーがソケット経由で送り、それ以外はほかのランナーから読み取ります。フォームのページは 2 秒ごとにジョブを読み直し、「ジョブ」ページはコントローラーが変更を通知するたびにライブで追従します
9. **終了** : ジョブは最終的なステータスになり、フォームが求めていれば、その [`notifications`](forms/notifications.html) がメールと [通知チャネル](notification-channels.html) に送られます

---

## 保存場所

AnsibleForms は状態を 2 か所に保存します。MySQL データベースと永続フォルダーです。両方をバックアップしてください。

### データベース
{: .no_toc }

データベース `AnsibleForms` は初回起動時に作成され（ `ALLOW_SCHEMA_CREATION` が `0` の場合を除く）、次のものを保持します。

* ジョブ、その extravars と出力、スケジュール、保存済みジョブ
* ローカルユーザー、グループ、API トークン
* `ENCRYPTION_SECRET` で暗号化された認証情報と、シークレットストアの接続
* ランナー、通知チャネル（メールを含む）、Syslog サーバー、そして LDAP、SSO、リポジトリ、チャットアシスタントの設定
* 監査ログ

### 永続フォルダー
{: .no_toc }

イメージでは `/app/dist/persistent` 、ソースからの場合は `server/persistent` です。各パスには専用の [変数](customization/paths.html) があります。

| 既定のパス | 変数 | 内容 |
|---|---|---|
| 基本設定 | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | どのリポジトリも保持しないロール（ [ロール](repositories/roles.html) を参照） |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | どのリポジトリも保持しないカテゴリ（ [カテゴリ](repositories/categories.html) を参照） |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | どのリポジトリも保持しない定数（ [定数](repositories/constants.html) を参照） |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | フォームファイル（ `.yaml` または `.yml` ）。必要ならサブフォルダーに分けられます |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | `ansible` フォームのプレイブックと、その作業ディレクトリ |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Git リポジトリのクローン |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | デザイナーが保存の前に作成するコピー |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | データベースのバックアップ |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | `file` フィールドでアップロードされたファイル |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` と `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | `HTTPS` が `1` の場合の証明書と鍵 |
| `.env` | | 設定ページから保存された環境変数（ `ALLOW_ENV_EDIT` が `0` の場合を除く） |

生成された SSH キーは [`HOME_PATH`](customization/paths.html#env_HOME_PATH) にあり、既定では永続フォルダーの外です。
