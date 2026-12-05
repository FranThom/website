---
layout: default
title: Pulizia
parent: Job
nav_order: 6
translated_from: 8b8e6b6c844bf00db3a39016dbfcc9d05f32e27e
---

# Pulizia
{: .no_toc }

I job interrotti da un riavvio, e per quanto tempo vengono conservati i job terminati
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Job abbandonati

Un job in esecuzione viene seguito dal processo AnsibleForms che l'ha avviato. Quando questo monitoraggio si interrompe, il job viene contrassegnato come `abandoned`:

* **All'avvio**, i job che questo processo seguiva prima di riavviarsi, e i job precedenti alla 7 che nessun processo segue, vengono contrassegnati come abbandonati se sono ancora `running` o in interruzione; il log mostra `Abandoned <n> jobs`. Un job che gira su un runner AnsibleForms non viene toccato: prosegue senza il processo che l'ha avviato.
* **Ogni minuto**, l'[attività di sistema](system-tasks.html) **Libera i nodi fermati** contrassegna come abbandonati i job seguiti da un altro processo AnsibleForms, o da un runner in modalità database, che ha smesso di rispondere da 2 minuti; il log mostra `Abandoned <n> jobs followed by a node that stopped answering`. Un runner in una modalità socket ha [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (60 per impostazione predefinita) per tornare, e un job senza il quale torna viene abbandonato subito. Un playbook che ha salvato dei [checkpoint](pausing.html#resuming-after-a-runner-restart) viene invece messo in pausa.
* **Ogni ora**, l'attività di sistema **Termina i job abbandonati** contrassegna come abbandonati i job partiti più di un giorno fa, ancora `running` e che non hanno scritto output per un giorno. Anche qui un job che gira su un runner AnsibleForms viene lasciato stare: quel runner sistema i propri job quando si riavvia.

Dalla 7.3.0 un job di template su AWX, AAP o Ascender abbandonato a causa di un riavvio o di un nodo fermo viene ripreso, se è partito nelle ultime 24 ore: un processo AnsibleForms lo prende in carico, lo segue di nuovo sul runner, e il job termina con ciò che è davvero successo lì. I job sugli altri runner, i playbook, i workflow e i job multistep restano abbandonati.

Un playbook abbandonato potrebbe essere girato in parte. Controlla gli host gestiti prima di rilanciarlo; vedi [Un job mostra lo stato abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned).

---

## Conservazione dei job

I job terminati vengono conservati per il numero di giorni che l'amministratore imposta in [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS). L'attività di sistema notturna **Rimuovi i job vecchi** (alle 2:30) elimina i job terminati, con il loro output e i loro passi, che sono finiti da più di quel numero di giorni. Rimuove solo i job con stato `success`, `failed`, `warning`, `aborted`, `rejected` o `abandoned`, quindi i job in esecuzione e quelli in attesa di approvazione vengono conservati per quanto vecchi siano. Il valore predefinito è `90` dalla 7.6.0 (`0` prima), e `0` conserva ogni job.

Questi orari sono quelli predefiniti: dalla 7.8.0 un admin li cambia nella pagina dell'attività, sotto **Job > Sistema**, e vi vede ogni sua esecuzione (vedi [Attività di sistema](system-tasks.html)).
