---
layout: default
title: La pagina dei registri
parent: Registri
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# La pagina dei registri
{: .no_toc }

La lista dei registri, le sue colonne, e come aggiungerne uno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La lista

La pagina in **Connessioni > Registri** elenca ogni registro con queste colonne:

| Colonna | Significato |
|---|---|
| Abilitato | Se build e job possono usarlo, vedi [Disattivare un registro](../registries.html#turning-a-registry-off) |
| Nome | Come lo indica un ambiente di esecuzione, con `registry: { name: <name> }` |
| Indirizzo | Il suo host, con la porta e il percorso se ne ha |
| Descrizione | A cosa serve |

**Colonne** aggiunge **Usato da**, disattivata per impostazione predefinita: quanti ambienti di esecuzione lo indicano (vedi [Usato da](registry-page.html#used-by)).
Nessuna colonna mostra un utente o una password: l'accesso è quello della sua credenziale, in **Connessioni > Credenziali**.

---

## Aggiungere un registro

**Aggiungi registro** apre una finestra di dialogo in tre passaggi, come quella di un runner.

| Passaggio | Campi |
|---|---|
| Registro | **Nome** e **Descrizione**. Il nome è obbligatorio, e unico |
| Connessione | **Indirizzo**, obbligatorio: `registry.example.com`, `ghcr.io/myorg`. **Verifica TLS**, attiva: disattivala per un certificato autofirmato |
| Credenziali | **Credenziale**, facoltativa: una credenziale di tipo **Registro di container**. Vengono proposte solo queste; nessuna per un registro pubblico |

Nel passaggio **Credenziali**, **Aggiungi credenziale** apre la finestra di dialogo di una nuova credenziale di tipo **Registro di container** (vedi
[La pagina delle credenziali](../credentials/list.html)) e la sceglie una volta salvata, così un registro e il suo accesso si possono aggiungere in una volta.
Quella credenziale chiede un utente e la sua **Password o token**, e nessun indirizzo.

---

## Il menu della riga

Una riga apre la pagina del registro, e il suo menu offre:

| Azione | Cosa fa |
|---|---|
| Modifica | Apre la sua pagina |
| Testa connessione | Accede all'API v2 del registro con l'accesso della sua credenziale, e dice se ha funzionato |
| Attiva o Disattiva | Lo attiva o lo disattiva subito, a seconda di com'è |
| Elimina | Elimina il registro, dopo una conferma. Rifiutato finché un ambiente di esecuzione lo indica; la sua credenziale resta |
