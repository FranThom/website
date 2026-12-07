---
layout: default
title: Un'immagine per job
parent: Ambienti di esecuzione
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Un'immagine per job
{: .no_toc }

L'immagine di un job, le immagini che un runner consente, quelle private
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dalla 7.9.0 il [Runner](runner/) esegue ogni job nell'immagine di un ambiente di esecuzione, scelta per job.

---

## L'immagine dei job

Un job gira nell'immagine che nomina `RTE_IMAGE`, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` per impostazione predefinita, salvo che il suo modulo ne nomini un'altra. L'immagine porta python e ansible-core, e le collection e le librerie che usano i playbook. Il runner in sé non porta né l'uno né l'altro: è un piccolo binario, senza Node.js né Python. Funziona anche un'altra delle [immagini pubblicate](images.html), o una tua con python e ansible-core: costruiscila come mostra [Costruire il tuo RTE](images.html#build-your-own-rte), o nel [Designer](designer.html).

---

## Quale immagine

Dalla 7.9.0 un job può girare in un'altra immagine, che il controller invia con il job e che il runner scarica prima di avviarlo. L'immagine è quella che il suo modulo nomina con `executionEnvironment`, altrimenti l'**Immagine predefinita** del runner nella [sua pagina](../runners/runner-page.html#the-settings-tab), altrimenti `RTE_IMAGE`. Il controller offre solo le sue immagini consentite: un modulo nomina `rte-full`, `rte-core` o un ambiente di esecuzione del Designer con una build riuscita (vedi [Il suo ambiente di esecuzione](../forms/ansible.html#its-execution-environment)).

Un runner Node esegue ogni job nella propria immagine, quindi un job che nomina un'immagine lì fallisce, e lo dice.

---

## Immagini consentite

Due impostazioni del runner scelgono e limitano le immagini in cui girano i suoi job:

| Variabile | Cosa fa |
|---|---|
| `RTE_IMAGE` | L'immagine di un job che non ne nomina nessuna (l'**Immagine predefinita** della pagina del runner ha la precedenza) |
| `RTE_IMAGES_ALLOWED` | Pattern delle immagini che un job può nominare, separati da virgole, `*` per qualsiasi testo (`ghcr.io/myteam/*`); vuoto: qualsiasi |

Il runner si fida del controller per i playbook che esegue, quindi per impostazione predefinita accetta qualsiasi immagine il controller invii. `RTE_IMAGES_ALLOWED` aggiunge un controllo dal lato del runner, per un controller condiviso o meno fidato: un pattern corrisponde all'intera immagine, barre comprese, e il runner rifiuta un job la cui immagine non corrisponde a nessun pattern, nominando l'immagine.

---

## Immagini private

Un'immagine privata viene scaricata con il login del suo [registro](../registries.html), inviato sigillato con il job. Quel login viene usato per quel solo download e mai dato al job. Su Kubernetes i pod dei job scaricano invece con i secret che nomina `RTE_IMAGE_PULL_SECRETS` (vedi [Kubernetes](runner/kubernetes.html)).
