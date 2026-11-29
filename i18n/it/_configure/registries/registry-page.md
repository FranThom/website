---
layout: default
title: "La pagina di un registro"
parent: Registri
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# La pagina di un registro
{: .no_toc }

Le schede, gli ambienti di esecuzione che lo indicano, e il suo test
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Schede

La pagina di un registro mostra i passaggi della sua finestra di dialogo come schede, più gli ambienti di esecuzione che lo indicano:

| Scheda | Cosa contiene |
|---|---|
| Dettagli | Il **Nome**, quello che indica il `registry` di un ambiente di esecuzione, la **Descrizione**, l'**Indirizzo** e la **Verifica TLS**, poi **Abilitato** |
| Credenziali | La **Credenziale** con cui accede, una credenziale di Connessioni > Credenziali di tipo **Registro di container**, o nessuna per un registro pubblico |
| Usato da | Gli ambienti di esecuzione inviati a esso, con il conteggio sulla scheda, vedi [Usato da](#used-by) |

Ogni scheda ha il suo indirizzo, come `/settings/registries/<id>/used-by`, così un collegamento o un segnalibro la apre. La ricerca della riga del
titolo filtra tutte le schede insieme. Un registro conservato in un [repository git](../repositories/config-as-code.html) mostra quel repository
in cima alla sua scheda **Dettagli**.

**Abilitato** e **Verifica TLS** sono campi come gli altri: segnano la pagina come modificata e vengono scritti da **Salva**. Nella scheda
**Credenziali**, **Aggiungi credenziale** crea una nuova credenziale di tipo **Registro di container** e la sceglie. Una password o un token,
una volta salvati, non vengono più mostrati: cambiali sulla credenziale.

---

## Usato da

La scheda **Usato da** elenca gli ambienti di esecuzione del Designer il cui `registry` indica questo registro.

Una riga apre quell'ambiente di esecuzione nel Designer. Quando non ce n'è nessuno, la scheda dice
**Nessun ambiente di esecuzione è inviato a questo registro**. Finché ne elenca uno, il registro non si può eliminare.

---

## Testa connessione ed Elimina

I pulsanti in alto a destra agiscono sul registro così come è salvato.

**Testa connessione** invia una richiesta all'API v2 del registro, `https://<host>/v2/`, con l'utente e la password o il token della sua credenziale.
A un registro che chiede un token, questo viene prima chiesto con quell'accesso. Senza credenziale, basta un registro che
risponda alla sua API. Il messaggio dice **Connessione &lt;name&gt; OK**, o perché non è riuscito: `the registry refused the login`, o
`the registry needs a login: choose its credential`. Con **Verifica TLS** disattivata, il certificato non viene verificato.

**Elimina** chiede prima, poi elimina il registro e torna alla lista. Viene rifiutato finché un ambiente di esecuzione lo indica,
e li nomina uno per uno. La sua credenziale resta in **Connessioni > Credenziali**. Accanto a questi, **Salva** salva le schede Dettagli e Credenziali.
