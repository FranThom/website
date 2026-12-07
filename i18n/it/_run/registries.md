---
layout: default
title: Registri
parent: Ambienti di esecuzione
nav_order: 4
permalink: /registries.html
redirect_from:
  - /registries/list.html
  - /registries/registry-page.html
translated_from: 969aeb901b8b1a6bb5ae029a5ae8e653d4d9a048
---

# Registri
{: .no_toc }

Dove le immagini degli ambienti di esecuzione vengono inviate e scaricate
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dai un nome ai registri di container in cui gli ambienti di esecuzione del Designer sono inviati e da cui sono scaricati, dalla 7.9.0.

---

## Come funziona

Dalla 7.9.0 un **registro** è una connessione a sé, aggiunta in **Connessioni > Registri**, subito sotto **Repository**. Ha questi campi:

| Campo | Cos'è |
|---|---|
| Nome | Il nome che il `registry` di un ambiente di esecuzione indica per esservi inviato, come `ghcr` |
| Descrizione | A cosa serve, facoltativa |
| Indirizzo | L'host del registro, con la porta e il percorso se ne ha: `ghcr.io/myorg`, `registry.example.com:5000` |
| Verifica TLS | Attiva per impostazione predefinita: il certificato del registro viene verificato. Disattivala per un registro con un certificato autofirmato |
| Credenziale | Facoltativa: una credenziale di [Connessioni > Credenziali](credentials.html), di tipo **Registro di container**. Nessuna per un registro pubblico |
| Abilitato | Attivo per impostazione predefinita. Disattivato, nulla viene costruito verso di esso né scaricato da esso, vedi [Disattivare un registro](#turning-a-registry-off) |

Un registro si raggiunge sempre in https. Un indirizzo scritto con `https://` viene conservato senza, e ogni altro schema, `http://` compreso, viene rifiutato. Con **Verifica TLS** disattivata, un [builder](rte/builder.html) invia l'immagine e la firma senza verificare il certificato del registro, e nemmeno **Testa connessione** lo verifica.

Una credenziale **Registro di container** è solo un accesso: un utente e la sua password o il suo token, senza indirizzo. Il registro conserva l'indirizzo, così un solo accesso può servire più registri dello stesso servizio. Un registro non ha alcun segreto proprio.

Un [ambiente di esecuzione](rte/designer.html) indica il suo registro per nome, con il percorso dell'immagine al suo interno e il suo tag:

```yaml
runner_execution_environments:
  - name: rte-netapp
    registry:
      name: ghcr               # a registry of Connections > Registries
      path: af/rte-netapp      # the image's path in it, its name when left out
      tag: app                 # the app's release, or a tag of your own
```

Una build invia l'immagine all'indirizzo del registro con l'accesso della sua credenziale, e passa la sua verifica TLS al builder. Un job di un modulo che indica quell'ambiente di esecuzione (`executionEnvironment`) scarica l'immagine dallo stesso registro, con lo stesso accesso.

---

## La lista

La pagina in **Connessioni > Registri** elenca ogni registro con queste colonne:

| Colonna | Significato |
|---|---|
| Abilitato | Se build e job possono usarlo, vedi [Disattivare un registro](#turning-a-registry-off) |
| Nome | Come lo indica un ambiente di esecuzione, con `registry: { name: <name> }` |
| Indirizzo | Il suo host, con la porta e il percorso se ne ha |
| Descrizione | A cosa serve |

**Colonne** aggiunge **Usato da**, disattivata per impostazione predefinita: quanti ambienti di esecuzione lo indicano (vedi [Usato da](#used-by)). Nessuna colonna mostra un utente o una password: l'accesso è quello della sua credenziale, in **Connessioni > Credenziali**.

---

## Aggiungere un registro

**Aggiungi registro** apre una finestra di dialogo in tre passaggi, come quella di un runner.

| Passaggio | Campi |
|---|---|
| Registro | **Nome** e **Descrizione**. Il nome è obbligatorio, e unico |
| Connessione | **Indirizzo**, obbligatorio: `registry.example.com`, `ghcr.io/myorg`. **Verifica TLS**, attiva: disattivala per un certificato autofirmato |
| Credenziali | **Credenziale**, facoltativa: una credenziale di tipo **Registro di container**. Vengono proposte solo queste; nessuna per un registro pubblico |

Nel passaggio **Credenziali**, **Aggiungi credenziale** apre la finestra di dialogo di una nuova credenziale di tipo **Registro di container** (vedi [La pagina delle credenziali](credentials/list.html)) e la sceglie una volta salvata, così un registro e il suo accesso si possono aggiungere in una volta. Quella credenziale chiede un utente e la sua **Password o token**, e nessun indirizzo.

---

## Il menu della riga

Una riga apre la pagina del registro, e il suo menu offre:

| Azione | Cosa fa |
|---|---|
| Modifica | Apre la sua pagina |
| Testa connessione | Accede all'API v2 del registro con l'accesso della sua credenziale, e dice se ha funzionato |
| Attiva o Disattiva | Lo attiva o lo disattiva subito, a seconda di com'è |
| Elimina | Elimina il registro, dopo una conferma. Rifiutato finché un ambiente di esecuzione lo indica; la sua credenziale resta |

---

## La pagina di un registro

La pagina di un registro mostra i passaggi della sua finestra di dialogo come schede, più gli ambienti di esecuzione che lo indicano:

| Scheda | Cosa contiene |
|---|---|
| Dettagli | Il **Nome**, quello che indica il `registry` di un ambiente di esecuzione, la **Descrizione**, l'**Indirizzo** e la **Verifica TLS**, poi **Abilitato** |
| Credenziali | La **Credenziale** con cui accede, una credenziale di Connessioni > Credenziali di tipo **Registro di container**, o nessuna per un registro pubblico |
| Usato da | Gli ambienti di esecuzione inviati a esso, con il conteggio sulla scheda, vedi [Usato da](#used-by) |

Ogni scheda ha il suo indirizzo, come `/settings/registries/<id>/used-by`, così un collegamento o un segnalibro la apre. La ricerca della riga del titolo filtra tutte le schede insieme. Un registro conservato in un [repository git](repositories/config-as-code.html) mostra quel repository in cima alla sua scheda **Dettagli**.

**Abilitato** e **Verifica TLS** sono campi come gli altri: segnano la pagina come modificata e vengono scritti da **Salva**. Nella scheda **Credenziali**, **Aggiungi credenziale** crea una nuova credenziale di tipo **Registro di container** e la sceglie. Una password o un token, una volta salvati, non vengono più mostrati: cambiali sulla credenziale.

---

## Usato da

La scheda **Usato da** elenca gli ambienti di esecuzione del Designer il cui `registry` indica questo registro. Una riga apre quell'ambiente di esecuzione nel Designer. Quando non ce n'è nessuno, la scheda dice **Nessun ambiente di esecuzione è inviato a questo registro**. Finché ne elenca uno, il registro non si può eliminare.

---

## Testa connessione ed Elimina

I pulsanti in alto a destra agiscono sul registro così come è salvato. **Testa connessione** invia una richiesta all'API v2 del registro, `https://<host>/v2/`, con l'utente e la password o il token della sua credenziale. A un registro che chiede un token, questo viene prima chiesto con quell'accesso. Senza credenziale, basta un registro che risponda alla sua API. Il messaggio dice **Connessione &lt;name&gt; OK**, o perché non è riuscito: `the registry refused the login`, o `the registry needs a login: choose its credential`. Con **Verifica TLS** disattivata, il certificato non viene verificato.

**Elimina** chiede prima, poi elimina il registro e torna alla lista. Viene rifiutato finché un ambiente di esecuzione lo indica, e li nomina uno per uno. La sua credenziale resta in **Connessioni > Credenziali**. Accanto a questi, **Salva** salva le schede Dettagli e Credenziali.

---

## Disattivare un registro

Un registro disattivato resta com'è, ma nulla lo usa finché non viene riattivato. Disattivalo con **Disattiva** nel menu della sua riga, subito, o con l'interruttore **Abilitato** in fondo alla scheda **Dettagli**, scritto da **Salva**. Finché è disattivato, la build di un ambiente di esecuzione che lo indica, un job la cui immagine viene scaricata da esso e il suo **Testa connessione** vengono rifiutati, ognuno con `The registry '<name>' is disabled`. Nessun altro registro prende mai il suo posto.

---

## Credenziali in uso

Una credenziale con cui accede un registro è in uso, come quella con cui si connette un database. Non si può eliminare né rinominare finché un registro la indica, e la scheda **Usato da** della sua pagina elenca i registri (vedi [Credenziali in uso](credentials.html#credentials-in-use)). Eliminare un registro lascia la sua credenziale com'è.

Un registro stesso non si può eliminare finché un ambiente di esecuzione lo indica: il rifiuto li nomina uno per uno. Indica prima lì un altro registro.

---

## Chi gestisce i registri

I registri seguono le opzioni di ruolo delle altre connessioni. La lista, la pagina di un registro e la sua API richiedono l'opzione di ruolo `showSettings` o `showConnectionsSettings`. Una credenziale **Registro di container** spetta a un admin modificarla e indicarla, come quella di un runner (vedi [Chi può modificare una credenziale](credentials.html#who-may-change-a-credential)): solo un admin può far accedere un registro con una di esse, o cambiare l'indirizzo di un registro che ne indica una, perché il suo accesso andrebbe allora a quell'indirizzo. Un altro utente può salvare di nuovo un registro con la credenziale che indica già.

Un registro dichiarato nel [config seed](seed/) è in sola lettura nella sua pagina: modificalo invece nel file del seed.

---

## Il config seed

Un seed dichiara i suoi registri in una sezione `registries:`, applicata dopo le credenziali che indicano. Ogni elemento ha un `name` e un `url` e, facoltativamente, una `description`, una `credential` di tipo registry, `tls_verify` (attivo se non indicato) ed `enabled` (`false` lo disattiva). La credenziale può venire dalla sezione `credentials` dello stesso seed o essere una creata nell'app:

```yaml
credentials:
  items:
    - name: ghcr-login
      credential_type: registry   # a user and its password or token, no address
      user: af-bot
      password: ${SEED_GHCR_TOKEN}

registries:
  items:
    - name: ghcr                  # the name an execution environment's registry gives
      description: The team's images
      url: ghcr.io/myorg
      credential: ghcr-login      # a credential of type registry; none for a public registry
    - name: lab
      url: registry.lab.example.com:5000
      tls_verify: false           # a self-signed certificate
```

Vedi l'[esempio](seed/example.html) completo e [Oggetti gestiti](seed/managed-objects.html) per come il seed possiede ciò che dichiara.

---

## In un repository git

Un repository con l'uso **Registri** (`use_for_registries`) contiene i registri, come le altre connessioni che può contenere. Ogni voce di una lista `controller_registries:`, in qualsiasi file YAML di quel repository, è un elemento della sezione `registries:` del seed. Una voce la cui credenziale non c'è ancora resta in attesa, e viene riletta al prossimo pull delle credenziali. Una voce ancora indicata da un ambiente di esecuzione non può essere rimossa. Vedi [Configurazione in git](repositories/config-as-code.html#registries).

---

## L'API REST

Gli script gestiscono i registri tramite l'[API REST](api/), sotto `/api/v2/registry`, con le stesse opzioni di ruolo della pagina.

| Chiamata | Cosa fa |
|---|---|
| `GET /api/v2/registry` | Elenca i registri, ognuno con quanti ambienti di esecuzione lo indicano (`used_by_count`) |
| `GET /api/v2/registry?name=<name>` | Restituisce il registro con quel nome |
| `GET /api/v2/registry/<id>` | Restituisce un registro, con gli ambienti di esecuzione che lo indicano (`used_by`) |
| `POST /api/v2/registry` | Aggiunge un registro: il suo `name` e il suo `url` e, facoltativamente, `description`, `credential`, `tls_verify` ed `enabled` |
| `PUT /api/v2/registry/<id>` | Modifica un registro |
| `DELETE /api/v2/registry/<id>` | Elimina un registro, rifiutato finché un ambiente di esecuzione lo indica; la sua credenziale resta |
| `POST /api/v2/registry/<id>/check` | Lo testa: accede alla sua API v2 con l'accesso della sua credenziale |

```bash
curl -X POST https://forms.example.com/api/v2/registry \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{ "name": "ghcr", "url": "ghcr.io/myorg", "credential": "ghcr-login" }'
```

Un indirizzo non valido, o una `credential` che non esiste o che non è di tipo registry, viene rifiutato con `400`.
