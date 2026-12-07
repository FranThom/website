---
layout: default
title: Kubernetes
parent: Installazione
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Installa AnsibleForms e il suo database MySQL con il chart Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Il chart Helm distribuisce AnsibleForms con MySQL e il runner che ne esegue i playbook (vedi il [riferimento dei valori](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). Anche l'[installer](installer.html) installa il chart, a partire da poche domande, e aggiorna una release che non ha installato lui. Lo stesso chart installa anche un Runner o un Builder da solo, per un AnsibleForms che gira altrove (vedi [Un Runner su Kubernetes](#a-runner-on-kubernetes) e [Un Builder su Kubernetes](#a-builder-on-kubernetes)).

---

## Prerequisiti

Prima di iniziare ti servono:

* **Cluster Kubernetes** : con `kubectl` configurato per raggiungerlo
* **Helm 3** : per installare e aggiornare il chart
* **Storage** : una StorageClass per il provisioning dinamico, o dei PersistentVolume creati in anticipo
* **Ingress controller** : solo se vuoi esporre AnsibleForms tramite un ingress

---

## 1. Ottieni i valori del chart

Scarica i valori predefiniti del chart in un tuo file, dal repository del chart o dal registry OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repository del chart</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Registry OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

Nessun repository da aggiungere: il chart viene scaricato dal GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Configura lo storage

Sia AnsibleForms sia MySQL salvano i loro dati su un volume persistente. Imposta la StorageClass e la dimensione di ciascuno:

```yaml
storages:
  server:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
  mysql:
    className: longhorn
    size: 5Gi
    accessMode: ReadWriteOnce
```

Un `className` vuoto usa la StorageClass predefinita del cluster. La modalità di accesso predefinita è `ReadWriteMany`, che molte classi di storage non offrono; `ReadWriteOnce` va bene con una sola replica. Per i PersistentVolume creati in anticipo, vedi il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart.

---

## 3. Imposta le credenziali

AnsibleForms ha bisogno di un account admin, di una password del database e di un `ENCRYPTION_SECRET`, la chiave che cifra le credenziali salvate in AnsibleForms. Per cambiare quella chiave in seguito, imposta [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) su quella vecchia per un avvio: ogni segreto salvato viene allora cifrato di nuovo con la nuova chiave. Forniscile in uno di tre modi:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">Nel file dei valori</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Generate dal chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret esistente</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Impostale in `my_values.yaml`. Il chart le salva in un Secret chiamato `<release>-secrets`:

```yaml
applications:
  server:
    env:
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: a-strong-password
      ENCRYPTION_SECRET: a-random-string-of-32-characters
  mysql:
    password: a-strong-database-password
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="generate" markdown="1" hidden>

Lascia che il chart generi quello che non fornisci, alla prima installazione. In seguito mantiene gli stessi valori a ogni aggiornamento:

```bash
--set secrets.generate=true
```

Questo non funziona con Argo CD o Flux, che fanno il render del chart senza accesso al cluster. Il Secret generato sopravvive a `helm uninstall`; fanne un backup, perché `ENCRYPTION_SECRET` non si può recuperare.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Fai puntare il chart a un Secret che gestisci tu, per esempio con External Secrets, Sealed Secrets o SOPS. Il chart allora non ne crea nessuno:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

Il Secret deve contenere `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` e `ADMIN_PASSWORD`.

</div>
</div>

---

## 4. Scegli l'immagine RTE

AnsibleForms 7 non esegue da sé nessun playbook: lo fa un runner (vedi [Come gira un job](../run/)). Il chart ne esegue uno come secondo container nel pod del server (`containers.rte`) e lo registra come runner predefinito `rte`, così i moduli playbook funzionano senza alcuna configurazione. Dalla 7.3.0 l'app lo contatta su `127.0.0.1` e tiene aperto un WebSocket (`RTE_MODE=inbound`, vedi [Modalità](../rte/modes.html)): il runner non riceve impostazioni del database né chiave di cifratura. Il config seed del chart dichiara una credenziale di tipo AnsibleForms con il token e quell'indirizzo, e il runner, in modalità inbound, che accede con essa. Quel runner è il [runner AnsibleForms](../rte/runner/), scritto in Go, che esegue ogni job in un pod proprio, nel namespace della release e a partire dall'immagine di un ambiente di esecuzione, `containers.rte.image`, rimosso al termine del job. L'app invia i file del job tramite il socket, così ogni job parte da un container pulito e non ha bisogno di un volume condiviso. Il chart aggiunge il ServiceAccount, il Role e il RoleBinding di cui il Runner ha bisogno (vedi [Il runner su Kubernetes](../rte/runner/kubernetes.html#with-helm)), e solo il container del runner riceve il loro token, mai l'app.

L'immagine predefinita, `ghcr.io/ansibleforms/ansibleforms-rte-full`, contiene ansible con le sue collection e le librerie Python che aveva l'immagine 6.5. Per averne di più, o di meno, crea la tua su uno dei tre livelli RTE (`ansibleforms-rte-base`, `-rte-core` o `-rte-full`, vedi [Le immagini RTE](../rte/images.html)) e fai puntare il chart a essa:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # l'immagine che eseguono i pod dei job
    podPerJob:
      enabled: true                             # false: il runner Node, ogni job nel suo container
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**I volumi nei job.** Il pod di un job non monta alcun volume a meno che `containers.rte.podPerJob.mounts` non ne elenchi uno: il suo playbook vede i file che il job porta con sé (il playbook, il suo repository, il suo inventario) e ciò che contiene la sua immagine. Ogni voce dà al pod di ogni job un percorso del container del runner, in sola lettura salvo `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # nel container del runner
          mountPath: /home/node/.ssh         # nel pod di ogni job
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

Il percorso si trova su uno dei volumi del container del runner: quello dell'app, in `/app/dist/persistent` e `/home/node/.ssh`, o un Secret o ConfigMap di `extraVolumes` montato con `containers.rte.extraVolumeMounts`. Un claim solo `ReadWriteOnce` vincola il pod di ogni job al nodo del pod del runner; `ReadWriteMany` permette loro di girare su qualsiasi nodo.

**Posizionare i job.** Dal Runner 7.10.0 in poi, `containers.rte.podPerJob` accetta `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` e `resources` per i pod dei job, come `containers.server` li accetta per il pod del server, dove `resources` dimensiona il container dell'app (quello del runner è `containers.rte.resources`). Le `resources` dei job vanno su entrambi i container di un job, quello del job e il suo init container `agent`; senza di esse non chiedono nulla, e un LimitRange del namespace dà loro i suoi valori predefiniti. Un valore di `nodeSelector` è una stringa: metti un numero o un booleano tra virgolette, come `zone: '01'`:

```yaml
containers:
  rte:
    podPerJob:
      nodeSelector:
        workload: jobs
      tolerations:
        - key: workload
          operator: Equal
          value: jobs
          effect: NoSchedule
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

Un claim `ReadWriteOnce` in `mounts` vincola comunque i job al nodo del runner, che deve allora soddisfare anche questi (vedi [Posizionare i pod dei job](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**Il runner Node.** `containers.rte.podPerJob.enabled: false` esegue il [runner Node](../rte/run.html) da `containers.rte.image` stesso, esattamente come prima: ogni job gira nel suo container, sul volume dell'app, e il chart non genera nessun ServiceAccount, Role né RoleBinding.

**Aggiornare dal runner Node.** Un chart fino alla 7.8.0 eseguiva il runner Node. Ora i job girano in pod propri invece che nel container del runner sul volume dell'app. Un playbook che leggeva file da quel volume fuori dal suo repository, come la chiave SSH in `/home/node/.ssh` o file di vars sotto `/app/dist/persistent`, ne ha bisogno nel suo repository o nella sua immagine, come credenziali del modulo, o elencati in `mounts`. Per mantenere il runner Node, imposta `containers.rte.podPerJob.enabled: false` prima di aggiornare.

Il token tra l'app e il runner, e la chiave che firma le sessioni, vengono generati alla prima installazione nel Secret `<release>-keys` e mantenuti a ogni aggiornamento. Con un tuo config seed, aggiungici quella credenziale e quel runner: le note che Helm stampa dopo l'installazione mostrano come (vedi il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).

---

## 5. Installa il chart

Installa il chart nel suo namespace con i tuoi valori:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Con il registry OCI, usa `oci://ghcr.io/ansibleforms/charts/ansibleforms` come chart. In tutto ciò che gira senza interazione, fissa la versione del chart con `--version`, così una nuova release non viene mai installata da sola.

---

## 6. Controlla l'installazione

Il chart include un test che controlla sia il server web sia la connessione al database:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

Il test termina con `OK` quando AnsibleForms risponde e il suo database accetta connessioni.

---

## 7. Apri AnsibleForms

Come raggiungi AnsibleForms dipende da come è esposto il server:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Con il servizio `ClusterIP` predefinito e senza ingress, nulla è esposto fuori dal cluster. Inoltra una porta locale per dare un'occhiata:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Poi apri `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Imposta `services.server.type: LoadBalancer` (eventualmente con un indirizzo fisso in `services.server.loadbalancer.ip`), poi aspetta che il servizio ottenga il suo indirizzo:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Abilita l'ingress e imposta il nome host che porta al tuo ingress controller:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

Il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart tratta il TLS dietro un ingress, compresa l'impostazione del backend necessaria per l'HTTPS sul server.

</div>
</div>

---

## 8. Accedi

Accedi come utente admin, `admin` per impostazione predefinita. Per leggere la password dal Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Con `secrets.existingSecret`, leggila invece dal tuo Secret.

---

## Un Runner su Kubernetes

Con `runner.enabled`, il chart installa solo un runner: un Runner per un AnsibleForms installato altrove, in un altro namespace, in un altro cluster o su una VM. Contatta l'app e tiene aperto un WebSocket (`RTE_MODE=outbound`, vedi [Modalità](../rte/modes.html)), quindi non ha bisogno di database, chiave di cifratura né porta in ingresso. Non crea app, MySQL, Service né Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valore | Cosa fa |
|---|---|
| `runner.enabled` | Installa solo il Runner: niente app, niente MySQL, niente Service, niente Ingress |
| `runner.appUrl` | L'indirizzo dell'app come lo aprono le persone, con il suo `BASE_URL` se presente. Obbligatorio |
| `runner.name` | Il nome di runner con cui si unisce (`RTE_NAME`). Vuoto: il nome della release |
| `runner.joinToken` | Un [token di adesione](../runners/list.html#join-tokens) creato con l'API dell'app, letto al primo avvio per approvare subito il Runner |
| `runner.appTlsVerify` | `false` accetta il certificato autofirmato dell'app (`APP_TLS_VERIFY=0`), solo all'interno di una rete fidata |
| `containers.rte.podPerJob.enabled` | `true` (il predefinito) esegue il [runner AnsibleForms](../rte/runner/), un pod per job; `false` il runner Node |

Senza un token di adesione, il Runner chiede di unirsi e aspetta che un admin lo approvi in **Connessioni > Runner**. Una volta approvato, accede con il suo `RTE_TOKEN`, conservato nel Secret `<release>-keys`: conserva quel Secret insieme alla release. Anche l'[installer](installer.html#kubernetes) installa questa modalità runner, quando scegli il ruolo Runner e Kubernetes.

**Un pod per job.** Per impostazione predefinita il pod esegue il runner AnsibleForms (`containers.rte.podPerJob.image`), come fa il pod del server: ogni job gira in un pod proprio a partire da `containers.rte.image`, e il pod del Runner conserva solo il suo spool e la sua cache dei file dei job. I job non montano alcun volume a meno che `containers.rte.podPerJob.mounts` non ne elenchi uno, e sono posizionati da `containers.rte.podPerJob`, non da `containers.server` (vedi [Posizionare i pod dei job](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` esegue invece il runner Node, ogni job nel suo pod. Venendo dal runner Node, i file dei suoi playbook richiedono la stessa cura che per [il runner del pod del server](#4-choose-the-rte-image). Vedi [Il runner su Kubernetes](../rte/runner/kubernetes.html#with-helm) per il Role e il resto.

---

## Un Builder su Kubernetes

Con `builder.enabled`, il chart installa solo il [builder RTE](../rte/builder.html), che costruisce le immagini RTE definite da un AnsibleForms installato altrove, dalla 7.9.0, e le invia al loro registry. Contatta l'app come fa un Runner e tiene aperto un WebSocket, quindi non ha bisogno di database, chiave di cifratura né porta in ingresso, solo della sua via d'uscita verso l'app e i registry. Il suo pod ha bisogno di un namespace al livello Pod Security **privileged** (vedi [Pod Security](#pod-security) più sotto):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valore | Cosa fa |
|---|---|
| `builder.enabled` | Installa solo il builder: niente app, niente MySQL, niente runner, niente Service, niente Ingress |
| `builder.appUrl` | L'indirizzo dell'app come lo aprono le persone, con il suo `BASE_URL` se presente (`CONTROLLER_URL`). Obbligatorio |
| `builder.name` | Il nome di builder con cui si unisce (`RTE_NAME`). Vuoto: il nome della release |
| `builder.joinToken` | Un [token di adesione](../runners/list.html#join-tokens) creato con l'API dell'app, letto al primo avvio per approvare subito il builder |
| `builder.appTlsVerify` | `false` accetta il certificato autofirmato dell'app (`CONTROLLER_TLS_VERIFY=0`), solo all'interno di una rete fidata |
| `builder.token`, `builder.existingTokenSecret` | Il suo token, di 16 caratteri o più, o un Secret che lo contiene. Vuoto: generato una volta e conservato in `<release>-keys` |
| `builder.buildkitHost` | Un altro BuildKit con cui costruire (`BUILDKIT_HOST`). Vuoto: il suo buildkitd rootless |
| `builder.image` | L'immagine del builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: tienila sulla release dell'app |
| `builder.resources` | La sua CPU e memoria: 500m e 1Gi richiesti, al massimo 4 CPU e 8Gi, perché le build girano al suo interno |
| `builder.storage` | Il suo volume per lo spool, i file delle sue build e la cache di buildkitd: 50Gi, la classe predefinita, `ReadWriteOnce` |
| `builder.env` | Il suo ambiente, come `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` o `LOG_LEVEL` |

Genera un Deployment, `<release>-builder`, con una replica, il suo volume e il Secret `<release>-keys`. Con `helm template`, Argo CD o Flux, imposta `builder.token` o `builder.existingTokenSecret`: lì il chart non può rileggere un token generato. `runner.enabled` e `builder.enabled` vengono rifiutati insieme: installa un Runner e un builder come due release. Il [riferimento dei valori](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) elenca il resto.

Senza un token di adesione, il builder chiede di unirsi e aspetta che un admin lo approvi in **Connessioni > Builder**. Una volta approvato, accede con il suo `RTE_TOKEN`: conserva il Secret `<release>-keys` insieme alla release. Anche l'[installer](installer.html#kubernetes) installa questa modalità builder, quando scegli il ruolo Builder e Kubernetes.

Per controllarlo, `kubectl logs deploy/<release>-builder` dice `dialing the controller at ...`, e il pod diventa Ready quando l'app lo ha accolto. `helm test` controlla che l'app a `builder.appUrl` risponda dal namespace del builder.

### Pod Security

Il builder costruisce con un suo buildkitd rootless, che crea user namespace. Il suo pod gira come uid 1000, mai come root e mai privileged, ma con queste impostazioni:

| Impostazione | Perché |
|---|---|
| `seccompProfile: Unconfined` | Il profilo predefinito rifiuta lo user namespace che crea buildkitd |
| `appArmorProfile: Unconfined` | Il profilo AppArmor del runtime rifiuta i suoi mount, sui nodi con AppArmor. Richiede Kubernetes 1.30 o successivo |
| `allowPrivilegeEscalation: true` | newuidmap e newgidmap ottengono le loro file capability solo con esso |
| `capabilities: drop ALL, add SETUID SETGID` | Le due capability di quelle file capability, nessun'altra |

Violano i Pod Security Standards **baseline** e **restricted**, quindi solo un namespace al livello **privileged** ammette il pod; altrove il suo ReplicaSet segnala `violates PodSecurity` e nessun pod parte. Anche i nodi con Ubuntu 23.10 o successivo limitano gli user namespace non privilegiati tramite AppArmor: imposta `kernel.apparmor_restrict_unprivileged_userns=0` sui nodi che eseguono il builder. Con `builder.buildkitHost` che indica invece un BuildKit raggiungibile, il builder non avvia nessun buildkitd, e il suo pod gira come richiede **restricted**.

---

## Disinstallazione

`helm uninstall` rimuove la release ma ne mantiene i dati, così la stessa release installata di nuovo li ritrova:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Lascia ogni PersistentVolumeClaim creato dal chart, il Secret `<release>-keys` e il Secret `<release>-secrets` quando il chart lo ha generato (`secrets.generate`). Installare di nuovo la stessa release nello stesso namespace li riprende così come sono: lo stesso database, la stessa chiave di cifratura e, per un Runner o un builder, lo stesso `RTE_TOKEN` con cui l'app lo ha approvato. È `keepOnUninstall`, attivo per impostazione predefinita; impostalo a `false` prima di installare e `helm uninstall` li elimina con il resto.

Per eliminare ciò che è stato conservato, quando sei sicuro che i dati possono sparire:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Eliminare il namespace porta via anche tutto ciò che contiene. Un volume la cui StorageClass ha la reclaim policy `Retain` resta come PersistentVolume dopo che il suo claim è sparito: eliminalo con `kubectl delete pv` se è ciò che vuoi.

---

## Prossimi passi

Il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart tratta il resto della configurazione:

* **Il tuo database** : imposta `mysql.enabled: false` e fai puntare AnsibleForms a un server MySQL esistente
* **Moduli da ConfigMap** : fornisci la configurazione di base e i file dei moduli tramite ConfigMap
* **HTTPS dietro un ingress**, risorse, posizionamento sui nodi e registry privati
* **Il runner accanto all'app** : il suo token, un tuo ambiente di esecuzione, o nessuno

Per passare a una release più recente, vedi [Aggiornamento su Kubernetes](../upgrading/kubernetes.html).
