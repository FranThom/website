---
layout: default
title: クリーンアップ
parent: ジョブ
nav_order: 6
translated_from: 8b8e6b6c844bf00db3a39016dbfcc9d05f32e27e
---

# クリーンアップ
{: .no_toc }

再起動で中断されたジョブと、終了したジョブの保持期間
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 放棄されたジョブ

実行中のジョブは、それを開始した AnsibleForms のプロセスによって追跡されます。その追跡が止まると、ジョブは `abandoned` としてマークされます。

* **起動時**: このプロセスが再起動前に追跡していたジョブと、どのプロセスも追跡していないバージョン 7 より前のジョブは、まだ `running` または中止処理中であれば放棄としてマークされます。ログには `Abandoned <n> jobs` と表示されます。AnsibleForms ランナーで実行されるジョブは対象外で、開始したプロセスがなくても実行を続けます。
* **1 分ごと**: [システム処理](system-tasks.html) **停止したノードを解放** が、2 分間応答しなくなった別の AnsibleForms プロセスまたはデータベースモードのランナーが追跡していたジョブを放棄としてマークします。ログには `Abandoned <n> jobs followed by a node that stopped answering` と表示されます。ソケットモードのランナーには、戻ってくるまで [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (既定は 60) の猶予があり、戻ってきたときに持っていなかったジョブはすぐに放棄されます。 [チェックポイント](pausing.html#resuming-after-a-runner-restart) を残した playbook は、代わりに一時停止になります。
* **1 時間ごと**: システム処理 **放棄されたジョブを終了** が、1 日以上前に開始され、まだ `running` で、1 日間出力がないジョブを放棄としてマークします。ここでも AnsibleForms ランナーで実行されるジョブは対象外です。そのランナーが再起動時に自分のジョブを処理します。

7.3.0 以降、再起動や停止したノードによって放棄された AWX、AAP、Ascender のテンプレートジョブは、過去 24 時間以内に開始されたものであれば再び引き継がれます。1 つの AnsibleForms プロセスがそれを引き継いでランナー上で再び追跡し、ジョブは実際にそこで起きた結果で終了します。ほかのランナーのジョブ、playbook、ワークフロー、マルチステップのジョブは放棄されたままです。

放棄された playbook は、一部だけ実行されている可能性があります。再起動する前に管理対象ホストを確認してください。[ジョブのステータスが abandoned になる](../troubleshooting.html#a-job-shows-the-status-abandoned) を参照してください。

---

## ジョブの保持

終了したジョブは、管理者が [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) に設定した日数だけ保持されます。毎晩 (2:30) 実行されるシステム処理 **古いジョブを削除** が、指定した日数より前に終了したジョブを、その出力とステップとともに削除します。削除されるのはステータスが `success`、 `failed`、 `warning`、 `aborted`、 `rejected`、 `abandoned` のジョブだけなので、実行中のジョブと承認待ちのジョブは、どれだけ古くても保持されます。既定値は 7.6.0 から `90` （それ以前は `0` ）で、 `0` ではすべてのジョブが保持されます。

これらの時刻は既定値です。7.8.0 からは、管理者が **ジョブ > システム** の処理のページで変更でき、そこで各実行を確認できます（ [システム処理](system-tasks.html) を参照）。
