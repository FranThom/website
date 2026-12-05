---
layout: default
title: ジョブの実行
nav_order: 1
permalink: /run/
translated_from: 003c147557e6e91d15e4598052ecfc9a0fdffc20
---

# ジョブの実行の流れ
{: .no_toc }

起動したフォームから、ランタイム環境のイメージのコンテナーまで
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。AnsibleForms のジョブがどこで実行されるか、そしてジョブをそこへ運ぶこのセクションの三つの部分を説明します。

---

## フォームからコンテナーまで

起動したフォームはジョブになり、ジョブはコントローラーから実行するプレイブックまで三つの段階を経ます。

1. **コントローラー** ：フォームを確認し、ジョブを保存して、フォームが指定するランナー、またはその種類の既定のランナーに渡します
2. **ランナー** ：プレイブックとワークフロー用の AnsibleForms 独自のランナー、または AWX、AAP、Ascender、Jenkins、Rundeck、Semaphore
3. **コンテナー** ：AnsibleForms のランナーは、ジョブのためにランタイム環境のイメージからコンテナーを起動し、終了時に削除します

コントローラー自身はプレイブックを実行しません。非推奨の Node ランナーは、代わりにすべてのプレイブックを自身のコンテナーで実行し、そのイメージがランタイム環境になります。別の製品のランナーは、テンプレートやジョブをその製品のやり方で実行します。

---

## AnsibleForms ランナーでは

AnsibleForms ランナー (Go の Runner) でのプレイブックのジョブは、図の番号どおり次の手順で進みます。

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">AnsibleForms ランナーでのジョブの実行</title>
<desc id="afg-desc">ブラウザー、コントローラー、AnsibleForms ランナー、ジョブのコンテナー、レジストリ、管理対象のホストと、図の下のリストの手順 1 から 8。</desc>
<style>
.afg-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afg-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afg-solid{fill:var(--body-background-color)}
.afg-back{stroke-opacity:.45}
.afg-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afg-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afg-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afg-opt{stroke-dasharray:5 4}
.afg-t{fill:currentColor;font-size:13px;font-weight:600}
.afg-p{fill:currentColor;font-size:12px;font-weight:600}
.afg-s{fill:var(--af-muted);font-size:11px}
.afg-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afg-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afg-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afg-n{fill:var(--link-color)}
.afg-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afg-zone" x="165" y="20" width="420" height="390" rx="14"/>
<text class="afg-h" x="181" y="44">コンテナーホストまたは Kubernetes クラスター</text>
<text class="afg-s" x="181" y="61">管理は利用者。アウトバウンドのランナーは別のネットワークでも可</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">ブラウザー</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">フォーム、ジョブ</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">コントローラー</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">Web、API、ワーカー</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">ランナー</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">シークレットを封印</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">ランナーハブ</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">保存して確認応答</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">AnsibleForms ランナー</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">Go のバイナリ 1 つ、uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker、Podman、Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">スプール</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">確認応答まで保持</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">一本の</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">ジョブのコンテナー</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">または Pod、ジョブごとに 1 つ</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python、ansible-core、</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">コレクション</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">終了時に削除</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">レジストリ</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">ランタイム環境</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">管理対象のホスト</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">コントローラー専用</text>
<line class="afg-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="330" y1="158" x2="388" y2="158" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="388" y1="208" x2="332" y2="208" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="440" y1="220" x2="440" y2="262" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="520" y1="262" x2="520" y2="222" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="598" y1="282" x2="572" y2="282" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="572" y1="356" x2="598" y2="356" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="225" y1="352" x2="225" y2="438" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="295" y1="352" x2="295" y2="438" marker-end="url(#afg-arrow)"/>
<circle class="afg-n" cx="148" cy="124" r="9"/><text class="afg-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afg-n" cx="225" cy="405" r="9"/><text class="afg-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afg-n" cx="359" cy="158" r="9"/><text class="afg-nt" x="359" y="162" text-anchor="middle">3</text>
<circle class="afg-n" cx="586" cy="268" r="9"/><text class="afg-nt" x="586" y="272" text-anchor="middle">4</text>
<circle class="afg-n" cx="440" cy="241" r="9"/><text class="afg-nt" x="440" y="245" text-anchor="middle">5</text>
<circle class="afg-n" cx="586" cy="342" r="9"/><text class="afg-nt" x="586" y="346" text-anchor="middle">6</text>
<circle class="afg-n" cx="520" cy="241" r="9"/><text class="afg-nt" x="520" y="245" text-anchor="middle">7</text>
<circle class="afg-n" cx="359" cy="208" r="9"/><text class="afg-nt" x="359" y="212" text-anchor="middle">7</text>
<circle class="afg-n" cx="295" cy="405" r="9"/><text class="afg-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afg-n" cx="148" cy="152" r="9"/><text class="afg-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

1. **起動** : ブラウザーがフォームを起動し、コントローラーがフォームとその値を確認してジョブを保存します
2. **選択と封印** : コントローラーはフォームが指定するランナー、なければその種類の既定のランナーを選び、ジョブのシークレットをそのランナー向けに封印します
3. **引き渡し** : ランナーのソケットを持つコントローラーノードが、ファイルと封印されたシークレットとともにジョブを送ります
4. **プル** : ジョブのイメージ (ランタイム環境) が、そのレジストリのログインでレジストリからプルされます
5. **開始** : ランナーはそのイメージの新しいコンテナー (Kubernetes では Pod) を起動し、ジョブをその stdin に書き込みます
6. **実行** : そのコンテナーで ansible-core がプレイブックを実行し、ssh、WinRM、または API で管理対象のホストに接続します
7. **出力** : ランナーはコンテナーのログからジョブの行を読み、スプールに保持してソケットで送ります。コントローラーは各行を一度だけ保存して確認応答します
8. **追跡** : ブラウザーはコントローラーを通じてジョブを追い、ジョブが終わるとコンテナーは削除されます

ランナーはデータベースに接続せず、コントローラーはコンテナーエンジンと通信しません。[AnsibleForms ランナー](../rte/runner/)を参照してください。

---

## このセクションの内容

このセクションの各グループが、それらの部分の一つを扱います。

| グループ | 内容 |
|---|---|
| [ランナー](../runners.html) | ランナーの種類、追加、参加を申請したランナーの承認、ランナーの設定 |
| [AnsibleForms ランナー](../rte/runner/) | AnsibleForms 独自のランナー：モードと設定、Docker、Podman、Kubernetes 上での実行、複数のランナー |
| [ランタイム環境](../runtime-environments.html) | ジョブのイメージの中身、デザイナーでの定義、ビルダー、レジストリ |
