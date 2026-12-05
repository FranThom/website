---
layout: default
title: Aggiungere un runner
parent: Runner
nav_order: 2
redirect_from:
  - /runners/registration.html
  - /runners/permissions.html
translated_from: 9f6a3cdf6969efc5281815990e6800f8ccefbede
---

# Aggiungere un runner
{: .no_toc }

Chi può aggiungere un runner, la lista, e approvarne uno che chiede di unirsi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Chi può aggiungerne uno

Un runner riceve le credenziali di ogni job che esegue, quindi solo il ruolo **admin** gestisce i runner. Un admin aggiunge, modifica, attiva o disattiva ed elimina i runner, e approva o rifiuta un runner che ha chiesto di unirsi. Gli utenti con accesso alle impostazioni li vedono e possono provarli, ma non possono modificarli. Un runner dichiarato nel [config seed](../seed/) è in sola lettura nella sua pagina: modificalo invece nel file del seed.

---

## La lista

La pagina in **Connessioni > Runner** elenca ogni runner con queste colonne:

| Colonna | Significato |
|---|---|
| Abilitato | Se riceve job. Un runner disattivato non riceve nessun job, nemmeno come predefinito del suo tipo. |
| Nome | Come lo indicano i moduli, con `runner: <name>`. |
| Tipo | AnsibleForms, AWX, Ansible Automation Platform, Ascender, Semaphore UI, Rundeck o Jenkins. Il runner predefinito del suo tipo ha una pillola **Predefinito** dopo di esso. |
| Descrizione | A cosa serve. |

**Colonne** ne aggiunge altre due, disattivate per impostazione predefinita: **Modalità**, la modalità di un runner AnsibleForms (In uscita, In entrata o Database (deprecato), vedi [Modalità](../rte/modes.html)), e **Connessione**, se un nodo del controller detiene un socket verso un runner in una modalità socket: **Connesso** o **Non connesso**.

Dalla 7.3.0 i runner in attesa di approvazione non sono nella lista ma in un avviso sopra di essa, vedi [Approvare un runner](#approving-a-runner). **Aggiungi runner** apre una finestra di dialogo a passaggi: **Runner** (nome e descrizione), **Tipo** e **Credenziali**. Un runner AnsibleForms ne ha due in più dopo **Tipo**: **Modalità** (In uscita, il predefinito per uno nuovo, In entrata o Database (deprecato)) e **Immagine**, l'immagine eseguita dal suo container, da cui avviarlo. Nel passaggio **Tipo** ogni prodotto ha un suggerimento: quello di AnsibleForms dice *Il runner proprio di AnsibleForms, per playbook e workflow*. Una riga apre la pagina del runner, e il suo menu offre:

| Azione | Cosa fa |
|---|---|
| Modifica | Apre la sua pagina |
| Testa connessione | Verifica che risponda e accetti la sua credenziale, vedi [Testa connessione](runner-page.html#test-connection) |
| Attiva, Disattiva | Lo attiva o lo disattiva, a seconda di com'è |
| Modifica credenziali | Apre la scheda Credenziali della sua pagina |
| Elimina | Lo rimuove |

---

## Predefinito e Abilitato

Il predefinito di ogni tipo è dove girano i moduli di quel tipo quando non indicano nessun runner:

| Predefinito per | Dove girano questi moduli quando non indicano nessun runner |
|---|---|
| Form playbook e workflow | I moduli `ansible` e i workflow, su un runner AnsibleForms |
| Form AWX, AAP e Ascender | I moduli `awx`, `aap` e `ascender`, su un runner AWX |
| Form Semaphore | I moduli `semaphore` |
| Form Rundeck | I moduli `rundeck` |
| Form Jenkins | I moduli `jenkins` |

Il primo runner di un tipo diventa il suo predefinito, quindi un solo runner per tipo non richiede passaggi aggiuntivi. Per rendere predefinito un altro runner, attiva l'interruttore **Predefinito** nella sua pagina (vedi [Impostazioni di un runner](runner-page.html)).

Un runner disattivato resta nella lista con le sue impostazioni, ma nessun job va a lui, nemmeno come predefinito del suo tipo. Un job per lui fallisce con *Runner '&lt;name&gt;' is disabled - enable it under Connections > Runners, or name another runner on the form with runner: &lt;name&gt;*. Attivalo o disattivalo con **Attiva** o **Disattiva** nel menu della sua riga, o con l'interruttore **Abilitato** nella sua pagina. Un nuovo runner è attivo, e i runner che esistevano prima della 7.3.0 sono attivi dopo l'aggiornamento. Il [config seed](../seed/example.html) può disattivarne uno con `enabled: false`.

---

## Chiedere di unirsi

Dalla 7.3.0, un runner AnsibleForms in una modalità socket (`outbound` o `inbound`) che il controller non conosce ancora chiede di unirsi. Si presenta con il proprio `RTE_TOKEN` e il suo `RTE_NAME`: un runner in uscita quando contatta il controller la prima volta, uno in entrata nella sua unica chiamata di registrazione. Senza un join token, il controller allora:

1. Salva l'`RTE_TOKEN` del runner in una nuova credenziale di tipo AnsibleForms chiamata `<name>-rte` (con un numero aggiunto quando quel nome è già in uso), e per un runner in entrata il suo indirizzo, `RTE_URL`
2. Aggiunge un runner chiamato come `RTE_NAME`, tipo AnsibleForms, nella sua modalità, che accede con quella credenziale, contrassegnato come **In attesa di approvazione** e disattivato. La sua descrizione indica l'host da cui ha fatto la richiesta

Un runner in uscita resta connesso mentre attende, ma non riceve job. Il controller non contatta uno in entrata finché non è approvato. Entrambi registrano che attendono l'approvazione di un admin in **Connessioni > Runner**, con l'impronta del loro token.

Un runner in entrata con un `RTE_URL` `https://` invia anche il suo certificato quando chiede di unirsi, e il controller lo fissa: da quel momento il controller contatta quel runner solo quando presenta lo stesso certificato, quindi uno autofirmato funziona senza una CA (vedi [In entrata](../rte/modes.html#inbound)).

Al massimo 20 runner possono attendere l'approvazione contemporaneamente: gli altri vengono rifiutati finché alcuni non vengono approvati o rifiutati. Una richiesta che nessuno gestisce entro 24 ore viene rimossa dal worker, con la sua credenziale.

Un runner che porta il nome di uno che il controller conosce già, ma con un altro token, viene rifiutato e non chiede di unirsi. Dagli il token di quel runner, o elimina il runner così che chieda di unirsi. Un [join token](#join-tokens) aiuta solo finché quel runner attende ancora l'approvazione.

---

## Approvare un runner

I runner in attesa di approvazione lasciano la lista di **Connessioni > Runner** per un avviso arancione sopra di essa, come **2 Runner attendono l'approvazione**, con una riga per runner: il suo nome, host, indirizzo IP, modalità, indirizzo e impronta. La campanella dell'intestazione li conta, per gli utenti che possono vedere i runner (vedi [la campanella](../jobs/#the-jobs-page)). Un clic sull'avviso apre la finestra **Esamina approvazione** per ogni runner a turno; un clic su un nome apre solo quello. La sua pagina mostra gli stessi dati in un riquadro giallo, **Questo runner ha chiesto di unirsi**. Verifica che sia uno che hai avviato tu prima di approvarlo:

| Campo | Cosa mostra |
|---|---|
| Impronta | Le prime 8 cifre esadecimali dello SHA-256 del suo `RTE_TOKEN`, come `abcd-ef12`. Il runner la registra al suo avvio, e l'[installer](../installation/installer.html#a-runner) la stampa alla fine. Deve essere la stessa |
| Impronta del certificato | Nella finestra di dialogo, per un runner in entrata su HTTPS: le prime 8 cifre esadecimali dello SHA-256 del certificato che il controller fissa (i suoi byte DER), come `abcd-ef12`. Il runner la registra al suo avvio e l'[installer](../installation/installer.html#a-runner) la stampa alla fine. Deve essere la stessa |
| Host | L'host su cui gira |
| Indirizzo IP | L'indirizzo da cui ha chiamato il controller |
| Modalità | In uscita o In entrata |
| URI | L'indirizzo di un runner in entrata, dove il controller lo contatta |
| Versione | La sua versione |
| Richiesto il | Quando ha chiesto di unirsi |

**Approva** e **Rifiuta**, nella finestra di dialogo o nel riquadro della sua pagina, decidono:

| Azione | Cosa succede |
|---|---|
| Approva | Il runner viene abilitato e riceve job da quel momento. Diventa il predefinito del suo tipo quando non ce n'è uno |
| Rifiuta | Il runner viene rimosso con la sua credenziale, e il suo socket viene chiuso. Può chiedere di nuovo di unirsi; allora attende di nuovo l'approvazione |

Solo un admin approva o rifiuta un runner.

---

## Join token

Un join token approva subito un runner, per le installazioni non presidiate: un runner avviato con [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN), o installato con il `--join` dell'installer, lo presenta una volta e viene aggiunto abilitato, senza attendere. I join token non hanno una pagina nell'interfaccia: un admin li crea tramite l'[API REST](../api/), sotto `/api/v2/runner`:

| Chiamata | Cosa fa |
|---|---|
| `POST /api/v2/runner/jointoken` | Crea un join token. Il corpo contiene il suo `name`, e facoltativamente `expiresInHours` (nessuno: non scade mai) e `maxUses` (nessuno: qualsiasi numero di runner) |
| `GET /api/v2/runner/jointoken` | Elenca i join token, dal più recente, con i loro utilizzi e se sono ancora utilizzabili; mai i token stessi |
| `POST /api/v2/runner/jointoken/<id>/revoke` | Lo revoca: non aggiunge più nessun runner, e resta nella lista |
| `DELETE /api/v2/runner/jointoken/<id>` | Lo elimina |

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "dmz-runners", "expiresInHours": 24, "maxUses": 5 }'
```

La risposta contiene il token, che inizia con `afj_`, solo questa volta: viene salvato solo il suo SHA-256. Un runner che lo presenta riceve la stessa credenziale e lo stesso runner di uno che [chiede di unirsi](#asking-to-join), abilitato, e la sua descrizione indica il join token. Da quel momento il runner accede con il proprio token, quindi il join token può scadere o essere revocato senza effetti su di esso. Revocare o eliminare un join token lascia i runner che ha aggiunto.

Un join token non dà mai un nuovo token a un runner approvato. Quando esiste già un runner AnsibleForms con quel nome:

| Il runner | Cosa succede |
|---|---|
| Attende l'approvazione | Riceve il nuovo token nella sua credenziale, e attende ancora l'approvazione di un admin |
| È approvato | Rifiutato con `409`: *runner '&lt;name&gt;' exists and is approved: a join token cannot give it a new token. Use its current RTE_TOKEN, or have an admin change the token in its credential (or remove the runner) under Connections*. Il join token non viene consumato |
| Viene dal [config seed](../seed/) | Rifiutato: *runner '&lt;name&gt;' is managed by the config seed: its token is set there* |

Un runner reinstallato con un nuovo token accede quindi con il token della sua credenziale, oppure un admin cambia quel token in **Connessioni > Credenziali**, o elimina il runner così che si unisca come nuovo.

---

## Registrazione in modalità database

Un runner Node in modalità database, deprecata dalla 7.3.0, si registra da solo per impostazione predefinita, al suo `RTE_URL` o altrimenti al proprio indirizzo e porta. Il worker rimuove un runner del genere quando non scrive un heartbeat da 10 minuti. Un runner aggiunto a mano, dal config seed o da un runner in una modalità socket non viene mai rimosso in quel modo. [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER), che attiva o disattiva questa registrazione, è deprecata nella 7.3.0 insieme alla modalità database: un runner in una modalità socket chiede di unirsi, o si unisce con un join token. Per gestire tu questi runner nel frattempo, avvia il runner con `RTE_REGISTER=0` e aggiungilo qui con tipo AnsibleForms, modalità **Database (deprecato)**, e una credenziale AnsibleForms con il suo indirizzo e lo stesso token. Per passarlo a una modalità socket, vedi [Modalità](../rte/modes.html#database-deprecated).
