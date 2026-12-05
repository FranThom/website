---
layout: default
title: Mettere in pausa i job
parent: Job
nav_order: 3.5
translated_from: 91a2130642f25e7f03d73d9ee3a1a5176db287e5
---

# Mettere in pausa i job
{: .no_toc }

Fermare un job in esecuzione tra due passi, e lasciarlo proseguire più tardi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dalla 7.10.0 un job di playbook o di workflow può essere messo in pausa e ripreso, e un playbook sopravvive al riavvio del suo runner.

---

## Cosa fa una pausa

Una pausa non ferma mai un job a metà: ciò che gira ora finisce, e il job si ferma prima del passo successivo.

| Job | Va in pausa | Mentre è in pausa |
|---|---|---|
| Un playbook su un runner AnsibleForms | Prima del suo task successivo | Il suo processo attende, vivo, e occupa un posto del suo runner |
| Un workflow | Quando i nodi in esecuzione sono finiti, prima del nodo successivo | Non gira nulla; qualsiasi nodo controller lo riprende |

Un workflow va in pausa per intero: un nodo che esegue un playbook lo porta a termine, e nessun nodo si ferma da solo.

Gli altri job non possono andare in pausa e offrono solo **Interrompi**:

* i job di AWX, AAP e Ascender, e quelli di Semaphore, Rundeck e Jenkins;
* un job multistep (deprecato).

L'output indica `Paused by` e `Resumed by` con l'utente, e la durata del job esclude il tempo passato in pausa.

---

## Chi può mettere in pausa un job

Mettere in pausa e riprendere richiedono gli stessi diritti dell'interruzione, senza un'opzione di ruolo propria:

| Utente | Può mettere in pausa e riprendere |
|---|---|
| Il proprietario del job | I propri job |
| Admin (ruolo `admin`), o opzione di ruolo `manageAllJobs` | Qualsiasi job |

`showAllJobLogs` mostra i job degli altri utenti, ma non permette di metterli in pausa.

---

## Mettere in pausa e riprendere

Un job che può andare in pausa ha un pulsante arancione nella pagina, tra **In esecuzione** e **Interrompi**, e nel modulo:

* **Pausa dopo il task corrente**, per un playbook;
* **Pausa dopo il passo corrente**, per un workflow.

Una volta richiesta, il pulsante dice **Pausa richiesta** finché il job non raggiunge la pausa. Il job passa a `paused`, il tempo si ferma, e la pagina si apre alla fine dell'output, con **Riprendi** in arancione e il riquadro **Ora di pausa**.

La riga del titolo della pagina offre anche **Metti in pausa il job** e **Riprendi job**. Tramite l'API sono `POST /api/v2/job/{id}/pause` e `POST /api/v2/job/{id}/resume`; una ripresa prima della pausa la annulla.

---

## L'elenco In pausa

Il menu **Job** li elenca sotto **Presente**, come **In pausa** (`/jobs/paused`), con il contatore arancione se ce n'è uno. I job spuntati vengono ripresi insieme con **Riprendi**, o interrotti con **Interrompi**, che chiede conferma. Il menu della riga (⋮) di un job in pausa offre anche **Riprendi** e **Interrompi**, e un clic sulla riga apre la sua pagina.

---

## Il limite di tempo della pausa

Un job in pausa troppo a lungo viene interrotto: un playbook in pausa occupa un posto del runner e memoria.

| Impostazione | Predefinito | Cosa imposta |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Le ore che un job può restare in pausa; `0` non ne interrompe mai uno |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Quando gira il controllo |

L'[attività di sistema](system-tasks.html) **Interrompi i job in pausa scaduti** controlla i job in pausa ogni 5 minuti e interrompe quelli oltre il limite. Il limite si imposta in **Impostazioni > Sistema > Generale**, scheda **Job**.

---

## Riprendere dopo un riavvio del runner

Un playbook salva dei checkpoint mentre gira, così che un riavvio del suo runner non lo chiuda come abbandonato. Dopo ogni task il runner registra i facts di ogni host, i risultati registrati, i valori di `set_fact` e `include_vars` e il primo task non finito, cifrati nel database, mai mostrati, e rimossi quando il job finisce.

Se il runner si è riavviato senza di lui, il playbook va in pausa invece di essere abbandonato, e l'output dice dove si è fermato. **Riprendi** lo riavvia dal primo task non finito, con facts e variabili, senza gli host falliti.

Un playbook riprende bene quando:

* ogni task ha un `name` senza Jinja, che nessun altro task del playbook usa;
* usa `import_tasks` e `import_role`, nessun `include_tasks`, `include_role`, `add_host` o `group_by`;
* i suoi task sono idempotenti: il task in corso all'arresto del runner gira di nuovo, su ogni host;
* i suoi play girano con la strategia `linear`, senza `serial` né `vars_prompt`.

Una ripresa è rifiutata dove nulla si può ripristinare, ad esempio in un blocco con `rescue` o `always`, o finché un handler notificato non è girato. La pagina nasconde allora **Riprendi**, l'output dice perché, e resta solo **Interrompi**.

---

## Quali runner possono mettere in pausa

Mettere in pausa un playbook richiede un runner 7.10.0 o successivo, e i suoi checkpoint un runner in una modalità socket:

| Runner | Pausa e ripresa | Ripresa dopo un riavvio |
|---|---|---|
| [Runner Node](../rte/run.html), modalità `outbound` o `inbound` | Sì | Sì |
| Runner Node, modalità `database` deprecata | Sì | No: il job finisce come abbandonato |
| [Runner](../rte/runner/#pause-and-resume) in Go | Sì, su Docker, Podman e Kubernetes | Sì |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | No | No |

Su Kubernetes, un job che il Runner ha avviato prima del suo aggiornamento alla 7.10.0 non può andare in pausa: registra la pausa e il job prosegue. Un playbook avviato prima della 7.10.0 non ha salvato checkpoint e non può riprendere dopo un riavvio.
