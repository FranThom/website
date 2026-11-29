---
layout: default
title: Designer
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 15ee9e7ed707905ec0b9c4004cd241952e1afcb9
---

# Designer
{: .no_toc }

Modificare moduli, playbook, inventari e workflow nel browser
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chi scrive i moduli: le sezioni del designer, e cosa mostra ciascuna delle loro schede.

Il designer richiede l'[opzione di ruolo](../config/roles.html#role-options) `showDesigner`. Modifica un elemento alla volta, un
modulo, un playbook o un file di workflow, con le sue sezioni nel menu a sinistra. Ogni tipo di file richiede anche una propria opzione, tutte
attive per impostazione predefinita: `allowPlaybookDesign` per i **Playbook**, `allowWorkflowDesign` per i **Workflow**,
`allowInventoryDesign` per gli **Inventari** e `allowVarsFileDesign` per i **File di variabili**. Senza, la sua sezione è
in sola lettura e il server rifiuta di salvare, creare, rimuovere o inviare con push i suoi file; moduli e workflow possono comunque sceglierli. I
**Moduli**, le **Categorie** e le **Costanti** richiedono allo stesso modo `allowFormDesign`: senza, sono in sola lettura, e il server
rifiuta di salvarli, di farne il pull o il push. Modifica una sola persona alla volta: vedi [Il blocco del designer](lock.html).
Un ruolo può anche nascondere i moduli, i playbook e i workflow degli altri team: vedi [Designer limitati](#limited-designers).

---

## Le sue sezioni

Ogni sezione modifica un tipo di file, conservato in locale o in un [repository](../repositories/):

| Sezione | Cosa modifica |
|---|---|
| **Moduli** | I file dei moduli |
| **Categorie** | Le categorie, in un solo file o distribuite su più file (vedi [Ruoli, categorie e costanti](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Costanti** | Le costanti, in un solo file o distribuite su più file, come le categorie |
| **File di variabili** | I file di variabili caricati dai moduli |
| **Playbook** | I playbook eseguiti da moduli e workflow: quelli del primo repository di playbook, poi ogni altro in una cartella con il suo nome |
| **Inventari** | Gli inventari: `inventory.yaml`, `group_vars` e `host_vars` |
| **Workflow** | I file di [workflow](../workflows/) |
| **Ambienti di esecuzione** | Gli [ambienti di esecuzione](../rte/images.html#build-it-in-the-designer) che costruisce un builder, dalla 7.9.0 |

Ogni sezione elenca i suoi file in un esploratore dei file accanto al suo editor e apre il primo; una sezione che non ha ancora file lo dice.

---

## Gli esploratori dei file

Dalla 7.9.0 l'esploratore dei file di ogni sezione funziona allo stesso modo, con gli stessi pulsanti nella sua intestazione.

| Pulsante | Cosa fa |
|---|---|
| **>** | Chiude l'esploratore, per dare spazio all'editor; lo stesso pulsante lo riporta |
| **Comprimi tutto** | Chiude ogni cartella, e le riapre tutte quando sono tutte chiuse |
| **Cerca** | La lente d'ingrandimento apre una casella che filtra i file per nome |
| **Nuova cartella**, **Nuovo file** | Una cartella o un file al percorso che digiti. In Moduli, Categorie, Costanti, Playbook, File di variabili e Workflow |

Il file su cui si fa clic è quello che apre l'editor, e un file si elimina con la **×** rossa sulla sua riga, dopo una domanda che lo nomina. Una
cartella resta una volta salvato un file al suo interno. Gli Inventari elencano ogni inventario con i suoi file `group_vars` e `host_vars`, e gli
Ambienti di esecuzione ogni definizione, con **Nuovo ambiente di esecuzione** nell'intestazione.

La casella di ricerca sulla riga del titolo trova un testo nello YAML aperto: evidenzia ogni punto in cui compare. Funziona nella
scheda **YAML**, una volta che il blocco del designer è tuo.

---

## Le sue schede

Ogni sezione ha le stesse tre schede, tutte sullo stesso YAML: una modifica in una si vede nelle altre, e **Salva** la salva.

- **YAML** è il file così com'è scritto.
- **Visuale** lo modifica con dei campi. Cambiano solo le chiavi toccate da una modifica, così i commenti e il resto restano come sono scritti.
- **Anteprima** mostra cosa fa, e non modifica nulla.

Cosa mostrano le schede Visuale e Anteprima, sezione per sezione:

| Sezione | Visuale | Anteprima |
|---|---|---|
| **Moduli** | Le impostazioni del modulo e i suoi campi, con elenchi dei playbook (e del loro repository), inventari e workflow del designer | Il modulo com'è ora, modifiche non salvate comprese; il suo invio non esegue nulla |
| **Categorie** | Le categorie come tabella, modificabile | Il menu della pagina Moduli, costruito a partire da esse |
| **Costanti** | Le costanti come struttura ad albero, modificabile (una chiave si sposta con i tasti freccia) | Ogni costante con il suo riferimento, `$(NAME)`, da copiare, e i moduli che la usano |
| **File di variabili** | Le variabili, modificabili | Ogni variabile con il suo riferimento in un playbook, {% raw %}`{{ name }}`{% endraw %}, da copiare, e i moduli che caricano il file |
| **Playbook** | I play: per ogni play il nome, gli host, **Become**, **Raccogli facts** e i ruoli, e i suoi task, ognuno con il suo modulo e i suoi argomenti | La struttura del playbook: i suoi play, con host, ruoli e task, e i playbook che importa |
| **Inventari** | I gruppi, i loro gruppi figli, i loro host, e le variabili impostate da ciascuno | L'inventario come albero, con i suoi `group_vars` e `host_vars` |
| **Workflow** | Il grafo del workflow, per [modificarlo](../workflows/designer.html) | Una [prova a vuoto](../workflows/designer.html#trying-it-out): fai clic su un nodo per farlo fallire |

Quando lo YAML non si riesce a leggere, le schede Visuale e Anteprima dicono perché, con **Mostra in YAML** per aprire lo YAML alla riga.

---

## La barra degli strumenti

Dalla 7.9.0 ogni sezione ha la stessa barra degli strumenti: la stessa azione ha la stessa icona, nello stesso posto, in ogni sezione.

Un pulsante che una sezione ha è sempre mostrato, e disattivato finché non può agire, come **Push** prima che ci sia qualcosa da inviare.

| Pulsante | Cosa fa |
|---|---|
| **Nuovo file** | Per primo in ogni barra: un nuovo file di moduli, un nuovo file di categorie o costanti, un playbook, un file di variabili. Negli Inventari è **Nuovo inventario**, nei Workflow **Nuovo workflow**, negli Ambienti di esecuzione **Nuovo ambiente di esecuzione** |
| **Importa** | Porta contenuto da un file del tuo computer, vedi [Importa](#import) |
| **Valida** | Controlla ciò che è aperto. In Moduli, Categorie e Costanti l'intera configurazione, come prima; in ogni file YAML (playbook, file di variabili, inventari, workflow, ambienti di esecuzione) il suo YAML: `The YAML is valid.`, o perché no |
| **Salva** | Scrive le modifiche; **Salva (locale)** in una sezione con un repository |
| **Push** | Fa il commit e il push del repository, arancione finché le modifiche salvate lo aspettano. Il contenuto ancora in nessun repository chiede dove va, vedi [Inviare il contenuto locale](../repositories/designer.html#pushing-local-content) |
| **Ripristina** | Rimette una versione precedente, vedi [Ripristinare una versione precedente](#restore-an-earlier-version) |
| **Aggiungi** | Nella scheda Visuale: un campo, una categoria, una costante, o una variabile del file di variabili aperto |
| **Ricarica** | Uno in ogni sezione. Moduli, Categorie e Costanti prima fanno il pull dei loro repository quando ce ne sono (**Carica (repository)**), altrimenti rileggono; le altre sezioni rileggono i loro file |
| **Ripristina ultimo stato salvato** | Torna al file com'era all'ultimo salvataggio |

La scheda YAML aggiunge in ogni sezione i pulsanti dell'editor di testo, anche negli Ambienti di esecuzione: annulla, ripeti, taglia, copia, incolla,
formatta, trova e sostituisci, le modifiche dall'ultimo salvataggio, e **Scarica YAML**.

---

## Importa

Dalla 7.9.0 ogni sezione ha un **Importa**, disattivato finché la sezione non può scrivere.

| Sezione | Cosa importa |
|---|---|
| **Moduli** | I moduli di un file YAML, spuntati in un elenco, nel file di moduli scelto; un nome già preso viene importato con un nuovo nome |
| **Categorie**, **Costanti**, **Ambienti di esecuzione** | Le voci di un file YAML, spuntate in un elenco. Le categorie e le costanti vanno nel file aperto, un ambiente di esecuzione viene salvato come nuovo; un nome già presente è contrassegnato **già presente** e saltato |
| **Playbook**, **File di variabili**, **Workflow** | Un file del tuo computer come nuovo file, al percorso che indichi, controllato mentre lo digiti. Un file di variabili o un file di workflow deve essere YAML |
| **Inventari** | Un file YAML o INI come nuovo [inventario locale](#local-inventories): il suo `inventory.yaml` o `inventory.ini`, con il nome che indichi, controllato come lo controlla **Nuovo inventario** |

---

## Ripristinare una versione precedente

Dalla 7.9.0 ogni sezione può rimettere una versione precedente di ciò che è aperto, in un'unica finestra di dialogo.

| Sezione | Le versioni elencate |
|---|---|
| **Playbook**, **File di variabili**, **Inventari**, **Workflow** | Un file in un repository: la sua cronologia git, gli ultimi 30 commit, seguendo i rinomini. Un file locale: un'istantanea di ogni salvataggio, il testo che il salvataggio ha sostituito, le ultime 10 per file |
| **Ambienti di esecuzione** | La cronologia git del file che contiene la definizione, ogni versione con la voce di quella definizione |
| **Moduli**, **Categorie**, **Costanti** | I backup della configurazione, come prima (solo senza un repository di moduli, o con la configurazione nel database) |

**Ripristina una versione precedente** elenca le versioni, la più recente per prima. Una versione scelta mostra come differisce dal testo aperto, sotto
**Cosa cambia Ripristina**; **Ripristina** la mette nell'editor, non salvata, così **Salva** la conserva e **Ripristina ultimo stato salvato** la scarta. Una versione del file di
un ambiente di esecuzione senza la sua voce mostra l'intero file, e non si può ripristinare. Le istantanee locali sono conservate in una
cartella nascosta di [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Inventari locali

Dalla 7.9.0 **Nuovo inventario** crea l'inventario prima nella cartella degli inventari locali, quindi non serve un repository per iniziarne uno.

Chiede prima il nome dell'inventario, controllato mentre lo digiti: lettere, cifre, punti, trattini e trattini bassi, e nessun inventario con quel
nome. L'inventario è poi una cartella di [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) con il suo
`inventory.yaml` e `group_vars/all.yaml`, e un modulo lo nomina con `inventory:` come ogni altro.

Il suo **Push**, arancione una volta salvato, lo salva in git: ogni repository di inventari è un inventario, quindi va sempre in un nuovo
repository. Si apre la finestra **Nuovo** dei repository, con il nome dell'inventario e l'utilizzo **Inventari** spuntato; una volta
clonato il repository, l'inventario vi si sposta e ne viene fatto il push. Servono `allowInventoryDesign` e l'accesso a
**Impostazioni > Repository**.

---

## Designer limitati

Dalla 7.5.0 tre opzioni di ruolo limitano quali moduli, playbook e workflow mostra il designer, così ogni team progetta i propri.
Tutte e tre sono attive per impostazione predefinita e sempre attive per gli admin:

| Opzione | Disattivata, il designer mostra solo |
|---|---|
| `designAllForms` (**Modificare Tutti i Moduli**) | I moduli i cui `roles` contengono uno dei ruoli dell'utente, e i sottomoduli che nessun modulo nascosto usa |
| `designAllPlaybooks` (**Modificare Tutti i Playbook**) | I playbook che i moduli dell'utente eseguono, e quelli che nessun modulo usa ancora |
| `designAllWorkflows` (**Modificare Tutti i Workflow**) | I file di workflow che i moduli dell'utente eseguono, annidati compresi, e quelli che nessun modulo usa ancora |

Un modulo esegue un playbook tramite il suo `playbook`, i suoi passi ansible e i workflow che esegue, contato con il
repository che indica (`playbookRepository`, dalla 7.8.0, dove `__self__` è quello in cui si trova il modulo): `playbooks/site.yml` di un repository non è `site.yml` di un altro.
Vedi [Un repository nella struttura propria di Ansible](../repositories/ansible-layout.html). Cosa non può fare un designer limitato:

- **Vedere un file nascosto.** Non viene mai elencato né nominato: aprirne uno risponde come un file mancante, e un nuovo file con il suo nome
  come un file già presente.
- **Puntare a uno di essi.** Un modulo che nomina un modulo nascosto come sottomodulo non ne mostra nulla, e un modulo o un file di workflow
  che nomina un playbook o un workflow nascosto viene rifiutato.
- **Cambiare un sottomodulo condiviso.** Un sottomodulo usato anche da un modulo nascosto è in sola lettura, e un modulo salvato deve mantenere
  uno dei ruoli dell'utente.
- **Toccare i moduli nascosti di un file.** Un file con più moduli mantiene quelli nascosti come sono al salvataggio, e il ripristino di un
  backup dei moduli viene rifiutato.
- **Aggiungere codice eseguito dal server.** Un modulo salvato non può acquisire un'espressione o una query eseguita dal server, e l'anteprima di
  un modulo non ancora salvato non esegue alcuna espressione propria.
- **Leggere nomi di file nell'output di git.** L'output di un pull o di un push omette le righe che nominano file.

`allowFormDesign`, `allowPlaybookDesign` e `allowWorkflowDesign` decidono ancora se i file mostrati si possono modificare.
Inventari, file di variabili, categorie e costanti restano visibili a ogni designer. Un utente con solo una parte delle impostazioni vede solo
i propri moduli e file di workflow nelle schede **Moduli** delle pagine delle impostazioni e nella scheda **Usato da** di una credenziale.
