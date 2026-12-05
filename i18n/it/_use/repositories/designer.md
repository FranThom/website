---
layout: default
title: Designer e push
parent: Repository Git
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Designer e push
{: .no_toc }

Modificare i moduli nel designer e inviarli al repository con push
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Modificare e fare il push dal designer

Con un repository usato per i moduli, il designer modifica i file nella sua copia di lavoro e li invia di nuovo al remoto con push.

| Pulsante | Cosa fa |
|---|---|
| **Salva (locale)** | Scrive i moduli, le categorie e le costanti nelle copie di lavoro, senza fare commit |
| **Salva (repository)** | Fa il commit e il push delle modifiche salvate; attivo quando ci sono modifiche non ancora inviate |
| **Carica (repository)** | Fa il pull dei repository dei moduli e ricarica il designer, dopo una conferma se ci sono modifiche non salvate |

I moduli restano nel loro repository; quelli nuovi attendono, già utilizzabili, in [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) finché non fai il push. Un modulo salvato in una sottocartella mantiene il suo percorso relativo: `team/deploy.yaml` viene inviato in `team/deploy.yaml` sotto la cartella dei moduli del repository. Un nuovo modulo il cui percorso esiste già lì non viene sovrascritto; resta nello staging, quindi rinominalo. Con più repository di moduli, **Salva (repository)** e **Carica (repository)** chiedono quale, proponendo per primo quello che contiene il file di configurazione combinato di prima, altrimenti il primo; dalla 7.9.0 il push lo chiede nella finestra di [Inviare il contenuto locale](#pushing-local-content), con **Push di tutti** accanto a **Push**.

Un push mette in stage tutte le modifiche, ne fa il commit come `AnsibleForms` con il messaggio `Forms sync by <user>`, poi fa il fetch, il rebase sul remoto e il push, riprovando fino a cinque volte. Un conflitto di rebase viene annullato e i file in conflitto vengono elencati; correggili nel remoto, oppure usa **Reimposta** nella pagina Repository. **Push** nella pagina Repository fa la stessa cosa.

Quando un unico repository di moduli viene clonato vuoto, AnsibleForms copia la configurazione di base e i moduli nella sua copia di lavoro, così un push (**Salva (repository)**, o **Push** nella pagina Repository) li pubblica. Altro sul designer si trova in [Designer e git](../gui/designer-and-git.html).

---

## Inviare il contenuto locale

Dalla 7.9.0 il contenuto che non è ancora in nessun repository ha anch'esso un **Push**, che chiede dove va, nella stessa finestra in ogni sezione. Il contenuto locale è un modulo in modalità locale (nessun repository di moduli), le categorie o le costanti che nessun repository contiene, un playbook, un file di variabili o un file di workflow delle cartelle locali, e un [inventario locale](../designer/#local-inventories). Una volta salvato, il suo **Push**, intitolato **Push in un repository**, diventa arancione. Apre un'unica finestra: i repository della sezione in un menu a discesa, e **Nuovo repository** su una riga a sé sotto di esso, che apre la finestra **Nuovo** dei repository con l'utilizzo della sezione spuntato e sceglie il nuovo una volta clonato. **Push** sposta poi il contenuto nel repository scelto e ne fa il push:

| Sezione | Cosa fa Push |
|---|---|
| **Moduli** | Un nuovo repository di moduli prende i moduli locali al suo primo clone; il repository di moduli viene poi sottoposto a commit e push |
| **Categorie**, **Costanti** | I loro file locali si spostano nel repository, negli stessi file, poi ne viene fatto il push |
| **Playbook**, **File di variabili** | Ogni file locale si sposta allo stesso percorso nel repository, poi ne viene fatto il push |
| **Workflow** | Il file aperto si sposta allo stesso percorso nel repository, poi ne viene fatto il push |
| **Inventari** | Solo un nuovo repository: ogni repository di inventari è un inventario. Prende il nome dell'inventario, che vi si sposta una volta clonato, e ne viene fatto subito il push |

Un file mantiene il suo percorso nel repository. Quando il repository ha già un file a un percorso spostato, lo spostamento viene rifiutato e nulla si sposta.

**Nuovo repository** richiede l'accesso a **Impostazioni > Repository**; senza, il menu a discesa offre i repository che ci sono, e se non ce n'è nessuno la finestra dice `No repository yet: an admin adds one in Settings > Repositories.` Il contenuto già in un repository mantiene il suo **Push** con un solo clic, che non chiede nulla.
