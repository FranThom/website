---
layout: default
title: Aggiungere un repository
parent: Repository Git
nav_order: 1
translated_from: 1a9675b7d6f448fc564170d122cedda1da002d71
---

# Aggiungere un repository
{: .no_toc }

La pagina Repository, ogni campo di un repository, e come dichiararne uno nel config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La pagina Repository

I repository si gestiscono in **Impostazioni > Connessioni > Repository**, che richiede l'[opzione di ruolo](../repositories/roles.html#role-options) `showSettings` o, dalla 7.3.0, `showConnectionsSettings`. Alcune modifiche sono riservate a un amministratore, vedi [sotto](#who-may-change-a-repository).

![Repository](../assets/screenshots/git.jpg)

L'elenco mostra **Abilitato** (dalla 7.9.0), **Nome**, **Branch**, **Head** (l'hash breve del commit su cui è fatto il checkout), **Descrizione**, **Pull** e **Push**. La scheda **Dettagli** di un repository mostra gli stessi badge Pull e Push sopra il suo head:

| Colonna | Cosa dice |
|---|---|
| **Pull** | L'ultimo clone, pull o reset: **In esecuzione** mentre git lavora, poi **Riuscito** o **Fallito**; un trattino prima del primo |
| **Push** | **Fallito** quando l'ultimo push non è riuscito; **Modifiche in sospeso** quando le modifiche salvate qui, dal designer, non sono ancora state inviate al remoto; **Riuscito** quando non c'è nulla in attesa; un trattino prima del primo push |

**Riuscito** nella colonna Push significa solo che non c'è nulla in attesa di push: il remoto potrebbe comunque contenere commit più recenti che un pull porta dentro. Il menu di ogni riga contiene queste azioni:

| Azione | Cosa fa |
|---|---|
| **Modifica** | Cambia i campi qui sotto |
| **Pull** | Clona il repository, o ne fa il pull quando la copia di lavoro esiste già |
| **Push** | Fa il commit e il push della copia di lavoro; solo sui repository con un tipo di utilizzo spuntato, e attivo solo finché ci sono modifiche non ancora inviate |
| **Reimposta** | Elimina la copia di lavoro e la clona di nuovo, scartando le modifiche locali |
| **Modifica credenziali** | Apre la scheda **Credenziali** del repository, per scegliere la credenziale che usa git |
| **Attiva** o **Disattiva** | Lo attiva o lo disattiva subito, a seconda di com'è (dalla 7.9.0), vedi [Disattivare un repository](#turning-a-repository-off) |
| **Mostra output dell'ultimo pull** | Mostra l'output di git dell'ultimo clone, pull o reset, con la password mascherata |
| **Mostra output dell'ultimo push** | Mostra l'output di git dell'ultimo push, con la password mascherata |
| **Elimina** | Rimuove il record e la sua copia di lavoro sotto `REPO_PATH`; riservato a un amministratore |

**Pull di tutti**, sopra l'elenco, fa il pull di tutti i repository in una volta, esclusi quelli disattivati. Dalla 7.9.0 ogni riga ha una casella di controllo: le righe spuntate vengono eliminate insieme, tranne un repository che contiene oggetti dell'app, il cui elimina pone la propria domanda dalla sua riga.

Su un repository gira una sola operazione git alla volta. Una seconda viene rifiutata con `Repository '<name>' not found or already running, try again later`.

---

## Aggiungere un repository

Fai clic su **Aggiungi repository**: un wizard chiede i campi in quattro passi (**Repository**, **Credenziali**, **Utilizzo**, **Pianificazione del pull**), e AnsibleForms avvia il clone in background appena salvi.

![Modifica repository](../assets/screenshots/git-edit.jpg)

| Campo | Obbligatorio | Significato |
|---|---|---|
| **Nome** | sì | Il nome della cartella sotto `REPO_PATH`; lettere, cifre, trattino, trattino basso e punto |
| **Branch** | sì | Il branch da clonare, da cui fare il pull e su cui fare il push, per esempio `main`; obbligatorio dalla 7.3.0. Solo un repository del config seed può ometterlo, per clonare il branch predefinito del remoto |
| **Cartella** | no | Dalla 7.10.0, per esempio `prod`. Tutto viene letto da questa cartella in giù. Vuota: tutto il repository. Vedi [Una cartella come radice](#one-folder-as-the-root) |
| **Credenziale** | no | Una credenziale di [Connessioni > Credenziali](../credentials.html) con la password o il token che usa git, l'utente facoltativo; **Aggiungi credenziale** ne crea una |
| **URI** | sì | Il remoto, `https://...` o SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| **Attiva il pull pianificato** | no | Fa il pull del repository secondo una pianificazione |
| **Pianificazione del pull** | no | Quando fare il pull, come espressione cron; compare quando il pull pianificato è attivo |
| **Descrizione** | sì | Una descrizione a testo libero |
| **Utilizzo** | no | I tipi di utilizzo, cosa contiene il repository: una casella ciascuno, sotto sei intestazioni, vedi [Configurazione in git](config-as-code.html#the-usage-types) |
| **Pull all'avvio dell'app** | no | Clona il repository, o ne fa il pull, ogni volta che AnsibleForms si avvia |
| **Abilitato** | no | Dalla 7.9.0, in fondo ai **Dettagli** della sua pagina, attivo per impostazione predefinita: vedi [Disattivare un repository](#turning-a-repository-off) |

Rinominare un repository sposta la sua copia di lavoro nella nuova cartella e sposta con essa la sua pianificazione del pull. Un repository di prima della 7 che ha ancora un proprio utente lo segnala nella sua scheda **Credenziali**: scegli una credenziale per sostituirlo.

---

## Una cartella come radice

Dalla 7.10.0 un repository può leggere una delle sue cartelle come se fosse l'intero repository: il suo campo **Cartella** (`path` nel seed). Così più istanze condividono un repository di configurazione e un branch, ognuna leggendo la propria cartella. Per esempio un'istanza di dev e una di prod, ognuna con il proprio runner, le proprie credenziali, il proprio provider SSO, la propria etichetta e le proprie pianificazioni:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

Il repository dell'istanza di dev ha la cartella `dev`, quello dell'istanza di prod `prod`. Una promozione è allora una semplice pull request che copia una modifica da `dev/` a `prod/`, senza un branch per ambiente. Con una cartella:

| Cosa | Come funziona |
|---|---|
| **Lettura** | Moduli, playbook, inventari, workflow, ruoli, categorie, costanti e gli oggetti di ogni tipo di utilizzo sono letti solo dalla cartella; i file fuori sono ignorati, quindi due cartelle possono contenere un oggetto con lo stesso nome |
| **Scrittura** | Ciò che l'app riscrive va nella cartella: i salvataggi del Designer, gli oggetti creati o modificati nell'app e i file che mostrano gli [explorer del Designer](designer.html), tutti relativi a essa |
| **Push** | Mette in stage e fa il commit solo della cartella: l'app non fa mai il commit di un'altra cartella del repository |
| **Git** | Clone, pull, reimpostazione e la cronologia di un file lavorano sempre sull'intero repository, la cui copia di lavoro resta sotto `REPO_PATH/<name>` |
| **Cartella mancante** | Il pull di un branch senza la cartella fallisce, dicendolo nel suo output; non si legge nulla e gli oggetti che contiene restano come sono |
| **Cambiarla** | Rilegge il repository dalla nuova cartella, come una reimpostazione: un oggetto che la nuova cartella dà viene ripreso, uno che le manca viene scollegato e tenuto nell'app. Rifiutato finché il repository ha modifiche non ancora inviate |

La cartella è relativa al repository: `dev` o `envs/prod`, lettere, cifre, punti, trattini e trattini bassi, senza `/` iniziale, `..`, `//` né cartelle nascoste. Un `/` finale viene tolto. Come l'**URI** e il **Branch**, la cambia solo un admin.

La cartella deve già esistere nel branch: l'app non la crea, quindi fatene prima il commit in git.

---

## Disattivare un repository

Dalla 7.9.0 un repository disattivato conserva le sue impostazioni e la sua copia di lavoro, ma l'app non ne fa il pull né lo legge. Disattivalo con **Disattiva** nel menu della sua riga, subito, o con l'interruttore **Abilitato** in fondo alla scheda **Dettagli**, scritto da **Salva**. Finché è disattivato:

- non ne viene fatto il pull: non secondo la sua pianificazione, non all'avvio, non con **Pull di tutti**, e un **Pull**, **Push** o **Reimposta** su di esso viene rifiutato con `The repository '<name>' is disabled`;
- non si legge nulla da esso: i suoi moduli, playbook, inventari, workflow, ruoli, categorie, costanti, ambienti di esecuzione e gli oggetti dei suoi tipi di utilizzo sono esclusi, come se non ci fosse;
- non vi si salva nulla: un salvataggio del Designer o di un oggetto che contiene viene rifiutato, dicendolo.

Riattivato, ne viene fatto subito il pull in background, o il clone se non è mai stato clonato. Un repository aggiunto disattivato non viene clonato finché non viene attivato.

---

## Chi può modificare un repository

Il contenuto di un repository diventa ciò che AnsibleForms carica ed esegue, quindi dalla 7.3.0 un utente senza il ruolo `admin` non può più:

- aggiungere o eliminare un repository;
- cambiarne l'**URI**, il **Branch** o, dalla 7.10.0, la **Cartella**;
- spuntare o togliere la spunta a uno qualsiasi dei suoi tipi di utilizzo.

Può comunque cambiarne la descrizione, la pianificazione del pull e la credenziale, e farne il pull, il push o il reset. Una credenziale usata da un runner, una connessione o un metodo di accesso non può essere scelta da lui; il rifiuto la nomina, e non dice nulla di ciò che contiene.

---

## Dichiarare repository nel config seed

I repository si possono dichiarare anche nel [config seed](../seed/), così una nuova istanza li clona al primo avvio.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

I campi sono quelli della pagina, compresi `credential` (una credenziale del seed o dell'app), `rebase_on_start` (**Pull all'avvio dell'app**) e `cron` (la pianificazione del pull); `user` e `password` sono ancora accettati al posto di una credenziale. Un repository del seed è in sola lettura nell'interfaccia, e viene clonato di nuovo all'avvio quando manca la sua copia di lavoro; vedi [Oggetti gestiti](../seed/managed-objects.html).

Dalla 7.10.0 `path` è la **Cartella**. Con una cartella, il seed è tutto ciò che un'istanza tiene fuori dal repository. L'istanza di prod dell'esempio sopra dichiara:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Un repository con `enabled: false` è disattivato, e la voce `controller_repositories:` di un repository lo scrive quando è disattivato. Ogni tipo di utilizzo è un flag `use_for_<type>`, come `use_for_credentials`. Dalla 7.8.0 `use_for_config` è un alias deprecato di `use_for_roles`, `use_for_categories` e `use_for_constants`, ancora letto con un avviso e rimosso nella 8.0.
