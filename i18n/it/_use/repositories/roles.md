---
layout: default
title: Ruoli
parent: Repository Git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: d8f1e94b5f472de55673a33593062db118cf8d52
---

# Ruoli
{: .no_toc }

Associa utenti e gruppi ai ruoli, tenuti sotto controller_roles: in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin: i ruoli dicono chi può accedere, quali moduli ogni utente vede ed esegue, e cos'altro può fare nell'app.

---

## I ruoli in un repository

I ruoli sono una lista sotto `controller_roles:`, letta dal repository con il tipo di utilizzo **Ruoli**, un repository al massimo.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

Il tipo di utilizzo **Ruoli** si trova sotto **Accesso** nel passo **Utilizzo** di un repository (vedi [I tipi di utilizzo](config-as-code.html#the-usage-types)). Ogni file YAML del repository, con qualsiasi nome e in qualsiasi cartella, che dà `controller_roles:` al primo livello contiene dei ruoli: un solo file può contenerli tutti, oppure possono essere distribuiti su più file, serviti nell'ordine dei loro file. Un ruolo viene trovato dal suo nome, quindi è dato una sola volta, in un solo file.

Ogni ruolo viene controllato per conto suo: uno non valido viene rifiutato da solo, intanto viene servita l'ultima versione letta, e gli altri vengono serviti. Un ruolo che indica un gruppo o un utente locale, un runner o un archivio di segreti che non esiste viene servito così com'è, e il nome viene segnalato nella pagina del repository e nell'output del suo pull, così un errore di battitura non passa inosservato. I ruoli `admin` e `default` ci sono sempre: uno che un pull non dà più mantiene la sua ultima versione, altrimenti `admin` contiene `local/admins` e `default` nient'altro che i valori predefiniti dell'app.

Senza un repository per loro, i ruoli sono quelli della configurazione di base: la sua copia nel database, o il file in [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (vedi [Da dove si legge la configurazione di base](../customization/configuration.html#where-the-base-configuration-is-read-from)). Attivare **Ruoli** per un repository ve li scrive, in attesa del suo **Push** (vedi [Attivare o disattivare un utilizzo](config-as-code.html#turning-a-usage-on-or-off)).

---

## Campi di un ruolo

Ogni voce di `controller_roles:` ha questi campi; un ruolo indica almeno un gruppo o un utente, a parte il ruolo `default`.

| Campo | Cosa contiene |
|---|---|
| `name` | Il nome del ruolo, unico tra i ruoli; un modulo lo elenca nei suoi `roles` |
| `description` | A cosa serve il ruolo, mostrato nell'elenco dei ruoli |
| `groups` | I gruppi i cui membri ricevono il ruolo, ciascuno con il suo prefisso: `local/operators`, `ldap/Domain Admins` |
| `users` | Gli utenti che ricevono il ruolo, ciascuno con il suo prefisso: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Cosa possono fare gli utenti del ruolo, vedi [Opzioni dei ruoli](#role-options) |
| `credentials` | Le credenziali che gli utenti del ruolo possono usare, come espressioni regolari che corrispondono al nome intero (dalla 7.0.0) |
| `secretStores` | Gli archivi di segreti che gli utenti del ruolo possono leggere in linea, per nome (dalla 7.0.0) |
| `runners` | I runner su cui possono girare i job del ruolo, per nome (dalla 7.0.0) |

Un utente nessuno dei cui ruoli elenca `credentials` può usare ogni credenziale. Appena uno dei suoi ruoli le elenca, può usare ciò che consente uno qualsiasi dei ruoli che le elencano, e il ruolo `admin` non è mai limitato; `__self__` è il database di AnsibleForms stesso. Un avvio che richiede una credenziale che i ruoli non consentono viene rifiutato prima che il job venga creato. `secretStores` e `runners` si combinano tra i ruoli allo stesso modo: `runners` limita il `runner` del modulo, o il runner predefinito quando non ne indica nessuno.

---

## Chi riceve un ruolo

Un ruolo indica i suoi membri con la loro origine e il loro nome, e un utente riceve ogni ruolo che indica lui o uno dei suoi gruppi.

| Prefisso | Indica | Corrispondenza |
|---|---|---|
| `local/` | Un utente o un gruppo locale | [Account locali](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un utente LDAP con il suo username, un gruppo con il suo CN, entrambi sensibili alle maiuscole | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un utente Microsoft Entra ID con il suo UPN, un gruppo con il suo object id (preferibile) o il nome visualizzato | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un utente OIDC con il suo `preferred_username`, un gruppo come lo dà la claim dei gruppi del provider | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, il prefisso Entra ID di prima della 7.3, funziona ancora come `entraid/`, deprecato e rimosso nella 8.0; l'app scrive `entraid/`. Un bearer token [JWT](../authentication/jwt.html) viene confrontato come un accesso OIDC. Come un accesso trova i gruppi di un utente è descritto in [Dall'utente ai ruoli](../authentication/#from-user-to-roles), e le viste [Account](../profile/account.html) e [Permessi](../profile/permissions.html) del profilo mostrano a ogni utente cosa ha ricevuto.

---

## I ruoli admin e default

Ogni insieme di ruoli ha un ruolo `admin` e un ruolo `default`, e la pagina dei ruoli li mostra entrambi come **Obbligatorio**: un salvataggio senza uno dei due viene rifiutato. I membri di `admin` sono amministratori: ogni modulo, il designer, le impostazioni e gli utenti. Un ruolo con un altro nome rende amministratori anche i suoi membri con l'[opzione `admin`](#role-options), così un team mantiene la propria nomenclatura (`platformAdmins`, `infra_admins`). Quando i ruoli non si possono leggere affatto, i membri di `local/admins` ricevono comunque il ruolo `admin`, così possono accedere e correggerli.

Ogni utente che ha effettuato l'accesso ha il ruolo `default`, quindi un modulo con `roles: [default]` è aperto a chiunque possa accedere. Non esiste un accesso anonimo: nessuno riceve questo ruolo senza accedere. Non indica gruppi né utenti, perché si applica già a tutti, e le sue `options` sono i valori predefiniti di tutti, come descritto in [Opzioni dei ruoli](#role-options).

`default` si chiamava `public` prima della 7.0.0, e il vecchio nome continua a funzionare:

- **In un modulo**, `roles: [public]` corrisponde ancora a ogni utente, quindi i moduli nei tuoi repository non vanno modificati.
- **Nella configurazione di base**, un ruolo chiamato `public` viene rinominato `default` quando viene caricato, dopo un backup.
- **In un template ytt**, il ruolo viene rinominato solo in ciò che produce, con un avviso; la 8.0 lì rifiuta `public`.

Un insieme di ruoli con sia un ruolo `default` sia un ruolo `public` viene rifiutato, perché sono lo stesso ruolo.

---

## Modificare i ruoli nell'app

I ruoli si modificano anche in **Impostazioni > Accesso > Ruoli**, e un salvataggio li riscrive dove vengono letti. **Aggiungi ruolo** apre la procedura guidata **Nuovo ruolo**, in quattro passaggi dalla 7.8.0:

| Passaggio | Cosa chiede |
|---|---|
| **Dettagli** | Il nome, unico tra i ruoli, e la descrizione. **Successivo** attende un nome che nessun altro ruolo abbia |
| **Permessi** | Le [opzioni dei ruoli](#role-options), nei loro quattro gruppi, partendo dai valori predefiniti di tutti |
| **Utenti** | Gli utenti che il ruolo indica, ciascuno scelto con **Aggiungi utente** |
| **Gruppi** | I gruppi che il ruolo indica, ciascuno scelto con **Aggiungi gruppo** |

**Salva**, all'ultimo passaggio, aggiunge il ruolo e salva i ruoli; se il salvataggio viene rifiutato, la procedura guidata resta aperta e non viene aggiunto nulla. Una riga dell'elenco apre la pagina del ruolo, con le schede **Dettagli** (nome, descrizione e permessi), **Utenti**, **Gruppi** e **Moduli**. **Aggiungi ruolo** è disattivato finché i ruoli non possono essere salvati dalla pagina, ad esempio quando provengono da un template ytt.

Un utente con accesso alle impostazioni modifica i ruoli, ma solo un amministratore cambia chi il ruolo `admin` rende amministratore, e nessun salvataggio può togliere l'amministrazione all'amministratore che salva. Un salvataggio viene rifiutato finché qualcuno tiene il [blocco del designer](../designer/lock.html).

Con un repository per i ruoli, un salvataggio scrive solo i ruoli che ha cambiato, ciascuno nel suo file, mantenendo i commenti e le altre voci, e la modifica attende il **Push** del repository. Viene rifiutato finché il repository non è clonato, finché i suoi ruoli sono un template ytt, o finché git contiene un ruolo che l'app rifiuta: correggilo prima in git.

---

## Opzioni dei ruoli

Le `options` di un ruolo attivano o disattivano funzionalità per i suoi membri. La pagina del ruolo le mostra in quattro gruppi, ogni opzione con una (i) che dice cosa concede, lo stesso testo mostrato dalla vista **Permessi** del profilo:

| Opzione | Permette all'utente di | Predefinito |
|---|---|---|
| **Impostazioni** | | |
| `showSettings` | Vedere e modificare ogni pagina delle impostazioni; il log del server e i backup hanno opzioni proprie | Solo admin |
| `showAppearanceSettings` | Modificare le impostazioni dell'aspetto, senza le altre impostazioni (dalla 7.3.0) | Disattivato |
| `showConnectionsSettings` | Gestire le impostazioni delle connessioni (credenziali, runner e altro), senza le altre impostazioni (dalla 7.3.0) | Disattivato |
| `showLogs` | Vedere il log del server | Solo admin |
| `showAuditLog` | Vedere il log di audit, senza le altre impostazioni (dalla 7.3.0) | Solo admin |
| `allowBackupOps` | Fare il backup del database e ripristinarlo | Solo admin |
| **Designer** | | |
| `showDesigner` | Vedere e usare il designer | Solo admin |
| `allowFormDesign` | Modificare i moduli, le categorie e le costanti nel designer. Senza, sola lettura (dalla 7.3.0) | Attivo |
| `designAllForms` | Vedere e modificare tutti i moduli nel designer. Senza, solo i moduli dei ruoli dell'utente (dalla 7.5.0) | Attivo |
| `allowPlaybookDesign` | Modificare i playbook nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `designAllPlaybooks` | Vedere e modificare tutti i playbook nel designer. Senza, solo quelli usati dai moduli dell'utente o che nessun modulo usa ancora (dalla 7.5.0) | Attivo |
| `allowWorkflowDesign` | Modificare i workflow nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `designAllWorkflows` | Vedere e modificare tutti i workflow nel designer. Senza, solo quelli usati dai moduli dell'utente o che nessun modulo usa ancora (dalla 7.5.0) | Attivo |
| `allowInventoryDesign` | Modificare gli inventari nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `allowVarsFileDesign` | Modificare i file di variabili nel designer: salvarli, crearli, rimuoverli e farne push. Senza, sola lettura | Attivo |
| `allowRteDesign` | Modificare gli [ambienti di esecuzione](../rte/designer.html) nel designer. Senza, sola lettura (dalla 7.8.0) | Attivo |
| `allowRteBuild` | Costruire gli ambienti di esecuzione su un [builder](../rte/builder.html) (dalla 7.8.0) | Solo admin |
| `manageBuilders` | Aggiungere, approvare, rifiutare e rimuovere i builder (dalla 7.8.0) | Solo admin |
| **Job** | | |
| `showJobs` | Vedere la pagina dei job | Attivo |
| `showAllJobLogs` | Vedere i job di tutti gli utenti, non solo i propri | Solo admin |
| `manageAllJobs` | Interrompere, eliminare e rilanciare i job di tutti gli utenti; eliminare e rilanciare richiedono anche le due opzioni qui sotto (dalla 7.3.0) | Solo admin |
| `showExtravars` | Vedere le extravars di un modulo e di un job | Attivo |
| `showDebugButtons` | Vedere i pulsanti di debug in un modulo | Attivo |
| `showArtifacts` | Vedere gli artefatti di un job: ciò che restituisce un job AWX, o ciò che un playbook ha raccolto con `set_stats` | Attivo |
| `allowVerboseMode` | Eseguire i job in modalità verbose | Attivo |
| `allowJobRelaunch` | Rilanciare un job con i dati del modulo di un'esecuzione precedente | Solo admin |
| `allowJobDeletion` | Eliminare i job: i propri, o quelli di tutti gli utenti con `manageAllJobs`. Senza, la cronologia dei job resta intera (dalla 7.3.0) | Attivo |
| `allowScheduledJobs` | Creare e gestire pianificazioni ricorrenti e una tantum, nella pagina **Pianificazioni** (vedi l'avviso qui sotto) | Solo admin |
| `allowPlannedJobs` | Pianificare un job da eseguire una volta a un'ora stabilita (**Esegui più tardi**) | Attivo |
| `allowStoredJobs` | Salvare i dati di un modulo e caricarli di nuovo in seguito | Attivo |
| `allowStoredJobsShare` | Condividere un [job salvato](../jobs/stored-jobs.html) con altri utenti, che lo caricano dal modulo; resta loro (dalla 7.5.0) | Solo admin |
| `allowStoredJobsViewAll` | Vedere e caricare i job salvati che altri utenti hanno condiviso (dalla 7.5.0) | Solo admin |
| `allowFileUploads` | Caricare file tramite i campi file di un modulo (dalla 7.3.0) | Attivo |
| **Accesso e integrazioni** | | |
| `admin` | Essere amministratore, come i membri del ruolo `admin`: ogni modulo, il designer, le impostazioni e gli utenti (dalla 7.6.0) | Disattivato; sempre attivo per `admin`, mai per `default` |
| `allowLogin` | Accedere ad AnsibleForms | Attivo |
| `allowChat` | Usare l'[assistente chat](../chat/), quando è abilitato | Attivo |
| `allowMcp` | Usare il [server MCP](../mcp/) da un agente IA, quando è abilitato | L'`allowChat` del ruolo |
| `allowApiTokens` | Creare [token API](../profile/api-token.html) per gli script, fino alla durata massima consentita dall'istanza (dalla 7.3.0) | Solo admin |
| `extendedTokenExpiration` | Creare anche token API che non scadono mai; richiede `allowApiTokens` | Disattivato |

Alcune opzioni ne includono altre, e la pagina del ruolo mostra quelle incluse attive e in grigio:

- **`showSettings`** concede anche `showAppearanceSettings`, `showConnectionsSettings` e `showAuditLog`.
- **`manageAllJobs`** concede anche `showAllJobLogs`, perché agire sui job di tutti gli utenti significa vederli.
- **Le opzioni di design** contano solo con `showDesigner`, e `extendedTokenExpiration` solo con `allowApiTokens`.

Fino alla 7.2.0, `showAllJobLogs` permetteva anche a un utente di interrompere ed eliminare i job che mostrava; dalla 7.3.0 serve `manageAllJobs`. Un ruolo di prima della 7.3.0 con `extendedTokenExpiration` e senza `allowApiTokens` riceve `allowApiTokens`, così mantiene i suoi token.

`designAllForms`, `designAllPlaybooks` e `designAllWorkflows` sono sempre attive per gli admin, e ciò che il designer mostra a un utente senza di esse è descritto in [Designer limitati](../designer/#limited-designers).

`admin` rende amministratori gli utenti di un ruolo comunque si chiami: ricevono il ruolo `admin` all'accesso, con i suoi valori predefiniti. Solo un amministratore lo attiva per un ruolo che ha membri, o aggiunge membri a un ruolo così, e un salvataggio dei ruoli che toglierebbe l'amministrazione all'amministratore che salva viene rifiutato.

**Solo admin** significa attivo per gli utenti che hanno il ruolo `admin`, e disattivo per tutti gli altri. Quando un utente corrisponde a più ruoli, le opzioni si combinano così:

- **Tra i ruoli dell'utente**, un'opzione è attiva solo quando tutti i ruoli che la impostano sono d'accordo: vince un `false` esplicito.
- **Il ruolo `default`** completa le opzioni che nessuno degli altri ruoli dell'utente imposta, quindi può contenere i valori predefiniti per tutti.
- **Le opzioni non impostate da nessuna parte** prendono il valore predefinito della tabella.

`showExtraVars`, con la V maiuscola, è accettata come grafia alternativa di `showExtravars`; quando una delle due grafie è `false`, l'opzione è disattivata.

{: .warning }
> Considera `allowScheduledJobs` un'opzione di livello admin. Le pianificazioni non appartengono all'utente che le ha create: ogni utente con l'opzione vede e può modificare tutte le pianificazioni. Una pianificazione inoltre viene eseguita con diritti di admin, per qualsiasi modulo, qualunque sia l'accesso di chi l'ha creata. Concedila solo ai ruoli di cui ti fideresti come admin.

{: .warning }
> `allowLogin: false` sul ruolo `default` blocca fuori ogni utente i cui altri ruoli non impostano `allowLogin: true`, compresi gli admin. Riconcedila ai ruoli che devono accedere prima di salvare.
