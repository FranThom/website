---
layout: default
title: Runner
nav_order: 2
has_children: true
has_toc: false
permalink: /runners.html
translated_from: b0acd9139ce587c4e85cdbf9b9b04b01cf7b8e60
---

# Runner
{: .no_toc }

Dove girano i job: il runner di AnsibleForms, AWX, AAP, Ascender e altri
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: aggiungi i runner su cui girano i tuoi job, scegli il predefinito di ogni tipo, approva i runner che chiedono di unirsi, provali.

---

## In questa sezione

| Pagina | Cosa tratta |
|---|---|
| [Tipi di runner](runners/types.html) | I prodotti che un runner può essere, il loro indirizzo e il loro accesso |
| [Aggiungere un runner](runners/list.html) | Chi può aggiungerne uno, la lista, il predefinito di ogni tipo, e approvare un runner che chiede di unirsi |
| [Impostazioni di un runner](runners/runner-page.html) | Le schede di un runner, le impostazioni del runner di AnsibleForms, e Testa connessione |

---

## Come funziona

Dalla versione 7 l'app non esegue nulla da sola: ogni job gira su un **runner**, aggiunto in **Connessioni > Runner**. Il tipo di un modulo decide di quale tipo di runner ha bisogno:

| Tipo di modulo | Gira su un runner di tipo | Cosa gira |
|---|---|---|
| `ansible` | AnsibleForms | Un playbook, in un container di un ambiente di esecuzione |
| `awx`, `aap`, `ascender` | AWX (le varianti AWX, AAP e Ascender) | Un job template o un workflow template |
| `semaphore` | Semaphore | Un template di Semaphore UI |
| `rundeck` | Rundeck | Un job di Rundeck |
| `jenkins` | Jenkins | Un job di Jenkins |

Un modulo `workflow` o `subform` non ha un runner proprio: ogni nodo di un [workflow](workflows/) sceglie il suo. Un nodo con un `runner:` gira su quel runner (quello di AnsibleForms, o un template o un job su AWX, Semaphore, Rundeck o Jenkins), ogni altro sul runner AnsibleForms predefinito, quindi i nodi di uno stesso job possono girare su runner diversi. Il modulo `multistep`, deprecato dalla 7 e sostituito dai workflow, funziona allo stesso modo: ognuno dei suoi passaggi gira sul runner richiesto dal proprio tipo.

Un modulo sceglie il suo runner in uno di due modi:

- **Per nome**: `runner: <name>` sul modulo, su un nodo di workflow, o su un passaggio di un multistep deprecato (anche nelle impostazioni del modulo nel designer). Il runner deve essere del tipo richiesto dal modulo, altrimenti il job fallisce. Il vecchio `awx: <name>` funziona ancora, registra un avviso di deprecazione, e sparirà nella 8.
- **Come predefinito**: un modulo che non indica nessun runner gira sul runner predefinito del suo tipo. Senza, il job fallisce con un messaggio che dice quale tipo di runner aggiungere.

Un runner disattivato in **Connessioni > Runner** non riceve nessun job, né per nome né come predefinito: il job fallisce e dice di attivarlo o di indicare un altro runner (vedi [Predefinito e Abilitato](runners/list.html#default-and-enabled)).
