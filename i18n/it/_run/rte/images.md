---
layout: default
title: Cosa contiene
parent: Ambienti di esecuzione
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# Cosa contiene un ambiente di esecuzione
{: .no_toc }

Le tre immagini pubblicate, la tua, e il contratto che parla un runner
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le immagini RTE

Un ambiente di esecuzione è l'immagine in cui gira un job: python, ansible-core, e le collection e le librerie usate dai playbook. Tre sono pubblicate in livelli, ognuno costruito su quello precedente, con gli stessi tag del controller (vedi [Tag delle immagini](../installation/#image-tags)):

| Immagine | Cosa contiene | Quando usarla |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js e il controller (il [runner Node](run.html)), git, ssh e sshpass. Niente python e niente ansible, quindi da sola non esegue nessun playbook | Per costruire un'immagine con le tue versioni di python e ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | La base, più python 3.14, ansible-core e alcune librerie comuni (`jmespath`, `netaddr`, `requests`, `paramiko`). Nessuna collection | Per costruire un'immagine più piccola con solo le collection e le librerie usate dai tuoi playbook |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | Il core, più il pacchetto `ansible` sullo stesso ansible-core, e ciò che aveva l'immagine di AnsibleForms 6.5: le collection NetApp, AWS e community, `pandas`, `pyvmomi`, `boto3`, il client mariadb, ytt e alcuni strumenti di sistema | Eseguila così com'è: i playbook della 6.5 trovano ciò che usavano |

Il [Runner](runner/) esegue ogni job in un container di una di esse, `rte-core` salvo diversa impostazione, e il runner Node gira lui stesso in una di esse. Ogni livello gira come utente `node` (uid 1000), e anche i playbook girano come quell'utente.

Dalla 7.6.0 ogni livello è pubblicato per `linux/amd64` e `linux/arm64` con lo stesso tag. Un'immagine che costruisci tu ha l'architettura della macchina che la costruisce: per gli host arm64, costruiscila su uno di essi, o con `docker buildx build --platform linux/arm64`.

---

## Costruire il tuo RTE

Parti da `ansibleforms-rte-core` e aggiungi le collection e le librerie python dei tuoi playbook, come questo Dockerfile NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

L'ambiente python e la cartella delle collection appartengono a `node`, quindi queste installazioni non richiedono root. Un livello che installa pacchetti di sistema passa a `USER root` per farlo e torna a `USER node` alla fine. Per portare il tuo python e il tuo ansible, parti da `ansibleforms-rte-base`, che non ha né l'uno né l'altro.

Tieni l'immagine allineata alla versione del controller: `:7` segue il `:7` del controller. Collection e ruoli si possono anche montare invece di integrarli nell'immagine, in `/etc/ansible/collections` e `/etc/ansible/roles`. Così non serve ricostruire a ogni modifica, ma ciò che gira dipende da quel volume; le librerie python vanno sempre nell'immagine. Integrare tutto è riproducibile e parte in fretta, ed è quindi la strada per la produzione.

Il Designer può anche definire un'immagine così e costruirla per te: vedi [Nel Designer](designer.html).

---

## Il contratto

Ciò che il controller e un runner AnsibleForms devono condividere è il loro contratto, un numero che entrambi riportano. Un runner di una versione più vecchia continua a funzionare con un controller più recente finché entrambi parlano lo stesso contratto; quando una versione lo cambia, le sue note di rilascio dicono che i runner vanno aggiornati. Ogni modalità ha il suo:

| Modalità | Contratto | In caso di discrepanza |
|---|---|---|
| In uscita, In entrata | 3, novità della 7.3.0 | Il controller chiude il socket del runner con il codice `4409` e registra *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Un runner in uscita registra *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Un job inviato con un altro contratto viene rifiutato |
| Database (deprecata) | 2, dalla 7.0.0 | Il runner rifiuta i job del controller |

**Testa connessione** sul runner dice quale contratto parla e quale richiede il controller (vedi [Testa connessione](../runners/runner-page.html#test-connection)), e la riga **Runner** della pagina **Stato** esegue lo stesso controllo.
