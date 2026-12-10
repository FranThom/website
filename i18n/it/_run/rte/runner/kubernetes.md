---
layout: default
title: Kubernetes
parent: Runner AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Il runner su Kubernetes
{: .no_toc }

Esegui il Runner in un cluster, ogni job in un pod proprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Come gira

Su Kubernetes ogni job è un pod nel namespace del Runner, o in quello che nomina `RTE_NAMESPACE`. Il Runner crea il pod del job tramite l'API di Kubernetes, scrive il job sullo stdin del pod, e legge le righe del job dal suo log. Un init container copia il binario del Runner dalla sua immagine (`RTE_RUNNER_IMAGE`, per impostazione predefinita l'immagine del Runner della sua stessa versione), e il container del job, di `RTE_IMAGE`, lo esegue. In un pod il Runner sceglie il motore `kubernetes` senza `RTE_ENGINE`.

Dal Runner 7.10.0 in poi, anche una pausa o una ripresa passa sullo stdin del pod, che il pod tiene aperto; non serve nessun nuovo permesso. Un job avviato da un Runner precedente ha chiuso lo stdin del suo pod, quindi non può essere messo in pausa dopo l'aggiornamento: prosegue, con la pausa registrata nel log.

Dal Runner 7.9.0 in poi, i pod dei job rispettano il Pod Security Standard restricted: girano come uid e gid 1000, non root, con il profilo seccomp `RuntimeDefault`, nessuna escalation dei privilegi e tutte le capability rimosse. Un namespace che lo impone li accetta.

---

## Con Helm

Il chart di AnsibleForms esegue il Runner per impostazione predefinita, come runner del pod del server e nella sua [modalità runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valore | Cosa fa |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (il valore predefinito) esegue il Runner, ogni job in un pod proprio; `false` il runner Node |
| `containers.rte.podPerJob.image` | L'immagine del Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, alla versione dell'app |
| `containers.rte.podPerJob.mounts` | Percorsi dei volumi del Runner nel pod di ogni job: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Dove girano i pod dei job, come spiega [Posizionare i pod dei job](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Le richieste e i limiti del container del job e del suo init container `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Per quanto tempo l'attach del pod di un job viene ritentato, e l'attesa più lunga tra due tentativi, come spiega [Un job su un nodo appena aggiunto](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | L'immagine che eseguono i pod dei job, l'`RTE_IMAGE` del Runner |

Un'installazione completa, l'app con il suo MySQL, esegue il Runner accanto all'app nel pod del server, senza altro da impostare:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

La modalità runner installa solo il Runner, che chiama un'app installata altrove e si unisce a essa:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Ogni voce di `mounts` è una di `RTE_JOB_MOUNTS`, come spiega [I volumi del Runner nei job](#the-runners-volumes-in-the-jobs):

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

Il chart aggiunge un ServiceAccount, `<release>-rte`, salvo che `containers.server.serviceAccountName` ne nomini uno, con [il Role](#the-role) qui sotto e il suo RoleBinding. Nel pod del server solo il container del Runner riceve il token del service account, mai l'app. I pod dei job prendono gli `imagePullSecrets` della release. Il [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) del chart ha il resto.

**Cosa offre.** Ogni job parte da un container pulito, e dalla 7.9.0 un modulo può nominare l'immagine in cui girano i suoi job (`executionEnvironment`). Il pod di un job non monta nessun volume salvo che `mounts` ne elenchi uno: il suo playbook vede i file che il job porta e ciò che contiene la sua immagine. La chiave SSH o i file di vars di un volume lo raggiungono tramite `mounts`, oppure stanno nell'immagine o nelle credenziali del modulo.

**Aggiornare dal runner Node.** Un chart fino alla 7.8.0 eseguiva il runner Node, ogni job nel suo container sul volume dell'app. Un playbook che leggeva file da quel volume fuori dal suo repository ne ha bisogno nel suo repository o nella sua immagine, o elencati in `mounts`. Imposta `containers.rte.podPerJob.enabled: false` prima dell'aggiornamento per tenere il runner Node.

---

## Il Role

Senza Helm, applica tu il Role: il service account del Runner ne ha bisogno sui pod del namespace dei suoi job.

| Risorsa | Verbi | A cosa serve |
|---|---|---|
| `pods` | create, get, list, patch, delete | Creare il pod di un job, seguirlo, fermarlo (abbassando la sua scadenza), rimuoverlo |
| `pods/log` | get | Leggere le righe del job |
| `pods/attach` | create, get | Scrivere il job, e le sue pause e riprese, sullo stdin del pod |
| `persistentvolumeclaims` | get | Leggere le modalità di accesso di un claim, per `RTE_JOB_MOUNTS` (il suo pod si legge con `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crea il service account `af-runner`, quel Role e il suo binding. Applicalo nel namespace del Runner e dei pod dei suoi job:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Il pod del Runner

Senza Helm, esegui il pod del Runner con `serviceAccountName: af-runner`, il suo token in un secret e il suo stato su un volume.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: af-runner
spec:
  replicas: 1
  selector:
    matchLabels: { app: af-runner }
  template:
    metadata:
      labels: { app: af-runner }
    spec:
      serviceAccountName: af-runner
      securityContext: { fsGroup: 1000 }   # the Runner's user, uid 1000, writes the volume
      containers:
        - name: runner
          image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
          env:
            - { name: CONTROLLER_URL, value: https://forms.example.com }
            - { name: RTE_NAME, value: runner-1 }
            - name: RTE_TOKEN
              valueFrom: { secretKeyRef: { name: af-runner, key: token } }
          ports:
            - containerPort: 8000
          livenessProbe:
            httpGet: { path: /live, port: 8000 }
          readinessProbe:
            httpGet: { path: /ready, port: 8000 }
          volumeMounts:
            - { name: state, mountPath: /app/dist/persistent }
      volumes:
        - name: state
          persistentVolumeClaim: { claimName: af-runner }
```

Il claim `af-runner` lo crei tu. Il volume contiene il suo spool e la sua cache dei file, così un Runner riavviato ritrova i pod dei suoi job e riprende da dove si era fermato. Le immagini private usano `RTE_IMAGE_PULL_SECRETS`, i nomi degli image pull secret dei job separati da virgole.

---

## I volumi del Runner nei job

Dalla 7.9.0, `RTE_JOB_MOUNTS` dà al pod di ogni job percorsi dei volumi del Runner, come dà cartelle dell'host su [Docker](docker.html#host-folders-in-the-jobs). Accetta le stesse voci `runner:job[:ro|rw]`, il primo percorso su uno dei volumi del pod del Runner. Il pod di ogni job monta quel volume al secondo percorso, con un subPath per una cartella sotto il mount del Runner, in sola lettura salvo `rw`. Dai al Runner anche il nome del suo pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Il Runner legge il proprio pod (`POD_NAME`, altrimenti il suo host name) e i claim dei suoi volumi una volta, al primo job. Il volume può essere un persistentVolumeClaim, un secret o una configMap, e ciò che riceve il pod di ogni job dipende da questo:

| Volume | Cosa riceve il pod del job |
|---|---|
| Un claim solo `ReadWriteOnce` | Il claim, con il pod vincolato al nodo del Runner da una node affinity obbligatoria |
| Un claim `ReadWriteMany` o `ReadOnlyMany` | Il claim, su qualsiasi nodo |
| Un secret o una configMap | Lo stesso secret o la stessa configMap, come li ha il pod del Runner |

L'`fsGroup` del Runner passa con loro ai pod dei job, così i loro file si leggono come per il Runner. Un pod monta solo volumi del proprio namespace, quindi con `RTE_JOB_MOUNTS` i pod dei job restano in quello del Runner: un Runner il cui `RTE_NAMESPACE` ne nomina un altro non si avvia.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath o un mount con un subPathExpr non possono essere condivisi, e il job fallisce, dicendo perché.

---

## Posizionare i pod dei job

Dal Runner 7.10.0 in poi, cinque variabili posizionano i pod dei job e ne dimensionano i container, come fanno i `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` e `resources` propri di un pod. La priority class è un semplice nome, le altre contengono il campo Kubernetes che nominano, in JSON, e ognuna viene omessa dal pod quando non è impostata:

| Variabile | Il campo del pod |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, un oggetto JSON di stringhe |
| `RTE_JOB_TOLERATIONS` | `tolerations`, un array JSON di oggetti |
| `RTE_JOB_AFFINITY` | `affinity`, un oggetto JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, un semplice nome |
| `RTE_JOB_RESOURCES` | `resources` del container del job e del suo init container `agent`, un oggetto JSON di `requests` e `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Un valore che non è un JSON della sua forma, o una quantità di `RTE_JOB_RESOURCES` che non lo è (`2 GB`), ferma il Runner al suo avvio, nominando la variabile. Un campo che Kubernetes rifiuta fa fallire il job, con il messaggio dell'API. `RTE_JOB_RESOURCES` va anche sull'init container `agent`, così un namespace la cui ResourceQuota richiede requests o limits accetta il pod; senza di essa i container di un job non chiedono nulla, e un LimitRange del namespace dà loro i suoi valori predefiniti.

Un claim ReadWriteOnce di `RTE_JOB_MOUNTS` vincola comunque i pod dei job al nodo del Runner: il nodo viene aggiunto a ogni termine obbligatorio di node affinity di `RTE_JOB_AFFINITY`. Il nodo del Runner deve allora soddisfare il node selector e l'affinity, e i suoi taint devono essere tollerati: altrimenti i pod dei job restano Pending, e ogni job fallisce dopo 10 minuti con `it did not start in 10m0s`, seguito dal motivo dello scheduler (`Unschedulable: 0/3 nodes are available: …`). Le pod affinity e i termini di nodo preferiti dell'affinity restano come sono.

Con Helm, gli stessi valori stanno sotto `containers.rte.podPerJob`, e il chart scrive le variabili. Un valore di `nodeSelector` è una stringa: metti un numero o un booleano tra virgolette, come `zone: '01'`:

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
      priorityClassName: ansible-jobs
      resources:
        requests: { cpu: 250m, memory: 512Mi }
        limits: { cpu: '2', memory: 2Gi }
```

`containers.server` posiziona ancora il pod del Runner stesso, e `containers.rte.resources` dimensiona il container del Runner, non quello dei job.

---

## Un job su un nodo appena aggiunto

Il Runner scrive il job sullo stdin del suo pod tramite l'attach dell'API, che l'API passa al kubelet del nodo. Su un cluster i cui kubelet chiedono all'API il proprio certificato di servizio, come quelli di EKS, un nodo appena aggiunto (da Karpenter o da un cluster autoscaler) è Ready, e accetta pod, prima che quel certificato sia approvato: finché non lo è, l'API risponde a quell'attach con un 500, e il job falliva con `expected handshake response status code 101 but got 500`. Su EKS il control plane approva da sé questi certificati, spesso tra 30 s e un minuto dopo la richiesta del nodo.

Dal Runner 7.11.0 in poi, un attach a cui l'API risponde 5xx viene ritentato, per al massimo `RTE_JOB_ATTACH_RETRY_SECONDS` (120 per impostazione predefinita): l'attesa tra due tentativi parte da un secondo e raddoppia, fino a `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 per impostazione predefinita), e l'ultimo tentativo avviene alla fine di quel tempo. Ogni nuovo tentativo invia il job intero. Il Runner legge il pod tra due tentativi, e rinuncia quando il container del job o il suo pod è terminato, dicendo come; un'interruzione ferma subito i tentativi, e il job termina `aborted`. Dopo una risposta sotto 500 (un 404, il pod sparito), o nessuna risposta (un errore TLS o di rete tra il Runner e l'API), l'attach non viene ritentato, e il job fallisce con quell'errore, come prima. Una pausa o una ripresa, scritta sullo stesso stdin, viene ritentata allo stesso modo.

Oltre `RTE_JOB_ATTACH_RETRY_SECONDS`, il job fallisce con il messaggio dell'API e il numero di tentativi fatti, e il suo pod viene rimosso. Il Runner registra un avviso al primo nuovo tentativo, e un altro quando un attach si apre dopo più tentativi, con il tempo impiegato, per regolare l'impostazione. Dove i certificati impiegano di più, aumentale entrambe:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Ognuna è un numero intero di secondi, `RTE_JOB_ATTACH_RETRY_SECONDS` da 0 a 3600 (0 per non ritentare) e `RTE_JOB_ATTACH_BACKOFF_SECONDS` da 1 a 60: un altro valore ferma il Runner al suo avvio, nominando la variabile; con Helm, il chart lo rifiuta. Nel chart, sono `containers.rte.podPerJob.attachRetrySeconds` e `attachBackoffSeconds`; un valore lasciato vuoto non viene scritto, e si applica il valore predefinito del Runner:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
