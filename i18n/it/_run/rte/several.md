---
layout: default
title: Più runner
parent: Runner AnsibleForms
nav_order: 5
translated_from: 19d7eb119c2c76f4dfd5227527f42b865d3a1a67
---

# Più runner
{: .no_toc }

Quanti job esegue un runner, altri runner, e quando uno si ferma o muore
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Più job su un runner

Un runner esegue fino a [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbook in parallelo, 10 per impostazione predefinita (`0` non imposta alcun limite). Un job per un runner pieno non viene preso in carico. In una modalità socket il controller non lo invia finché l'ultimo rapporto di salute del runner non mostra uno slot libero, e un runner pieno o in arresto risponde `refused` perché occupato; in modalità database il runner risponde `503`. In entrambi i casi il controller scrive `Waiting for a free slot on runner <name>` una volta nell'output e ripropone il job ogni 10 secondi, per al massimo [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (60 per impostazione predefinita). Poi il job fallisce con *the runner '&lt;name&gt;' stayed busy for 60 minutes (RTE_QUEUE_MINUTES)*. Un job interrotto mentre attende termina `aborted` senza mai raggiungere il runner.

---

## Più runner

Il controller non distribuisce da solo i job sui runner: ogni job va a un solo runner, quello che il modulo indica o il predefinito. Più container di runner aiutano in due modi:

* **Come runner propri** : ognuno ha il suo `RTE_NAME` e la sua voce in **Connessioni > Runner**: chiede di unirsi e un admin lo approva, oppure presenta un join token (vedi [Chiedere di unirsi](../runners/list.html#asking-to-join)). Un modulo ne sceglie uno con `runner: <name>`, per esempio un runner con le collection VMware, o uno in un'altra zona di rete; gli altri girano sul runner predefinito
* **Come repliche dietro un solo indirizzo** (solo modalità database) : più container di runner con lo stesso `RTE_URL` e lo stesso `RTE_TOKEN`, come i pod dietro un Service di Kubernetes, condividono un runner, e l'indirizzo distribuisce le chiamate tra di loro. Una replica piena risponde `503`, e il tentativo successivo può finire su un'altra. Il controller segue un job tramite il database, quindi non importa quale replica risponda alle sue chiamate di stato

In una modalità socket (vedi [Modalità](modes.html)) una voce in **Connessioni > Runner** tiene un socket, verso un solo runner: un secondo runner che accede con lo stesso `RTE_NAME` prende il socket al primo. Dai a ogni runner un nome proprio, e lascia che i moduli scelgano tra di loro con `runner:`.

Ogni runner in modalità database scrive un heartbeat nel database ogni 10 secondi, e uno che si registra da solo controlla la sua riga di runner ogni 30 secondi. Per un runner in una modalità socket, il nodo del controller che detiene il suo socket scrive l'heartbeat per lui ogni 20 secondi, finché il socket è aperto. La pagina **Stato** elenca ogni runner con la sua versione. Il worker rimuove la voce che un runner in modalità database ha registrato da solo quando quel runner non scrive un heartbeat da 10 minuti, e quando il predefinito è una voce del genere il cui runner si è fermato, il successivo runner che controlla prende il ruolo di predefinito. Un runner del config seed, aggiunto a mano o unito tramite un socket non viene mai rimosso in quel modo.

---

## Quando un runner si ferma o muore

**Quando un runner si ferma.** Con `SIGTERM` (`docker stop`, un rolling update, uno scale down) il runner smette di accettare job: `/ready` risponde `503`, e un nuovo job viene rifiutato perché occupato (`503` in modalità database), quindi il controller attende, oppure in modalità database l'indirizzo lo manda a un'altra replica. I playbook in esecuzione hanno [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) per finire, 25 per impostazione predefinita, poi il runner esce. **Quando un runner muore.** Un runner Node ucciso (memoria esaurita, un nodo perso, la fine del timeout di arresto) si porta via i suoi playbook: niente li sposta su un altro runner, e niente li riesegue. I loro job vengono terminati come `abandoned`, dal runner stesso o dal controller quando torna con lo stesso id, che un container riavviato mantiene (`rte-<hostname>-<port>`), o dal worker, quando l'heartbeat del runner ha due minuti in modalità database, o [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) in una modalità socket (60 per impostazione predefinita). Un playbook che ha salvato dei [checkpoint](../jobs/pausing.html#resuming-after-a-runner-restart) viene invece messo in pausa. Verifica sugli host gestiti cosa ha fatto il playbook prima di avviarlo di nuovo.

Un [Runner](runner/) in Go esegue i suoi job in container propri, che proseguono senza di lui: riavviato, li ritrova e riprende a leggere da dove si era fermato. Un container di un job che viene ucciso termina il suo job come `abandoned` allo stesso modo.

**Mentre un runner è giù.** In una modalità socket un nuovo job per lui attende il suo socket, fino a `RTE_QUEUE_MINUTES` più un minuto, poi fallisce con *no controller node holds a socket to runner '&lt;name&gt;' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?*. In modalità database fallisce subito con *the runner at ... is unreachable*, a meno che un'altra replica non risponda al suo indirizzo.
