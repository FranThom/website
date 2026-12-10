---
layout: default
title: Kubernetes
parent: AnsibleForms-Runner
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Der Runner auf Kubernetes
{: .no_toc }

Den Runner in einem Cluster betreiben, jeden Job in einem eigenen Pod
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wie er läuft

Auf Kubernetes ist jeder Job ein Pod im Namespace des Runners oder in dem, den `RTE_NAMESPACE` nennt. Der Runner legt den Pod des Jobs über die Kubernetes-API an, schreibt den Job auf das stdin des Pods und liest die Zeilen des Jobs aus dessen Log. Ein Init-Container kopiert die Binärdatei des Runners aus dessen eigenem Image (`RTE_RUNNER_IMAGE`, standardmäßig das Runner-Image seiner eigenen Version), und der Container des Jobs, von `RTE_IMAGE`, führt sie aus. In einem Pod wählt der Runner ohne `RTE_ENGINE` die Engine `kubernetes`.

Ab Runner 7.10.0 geht auch ein Pausieren oder Fortsetzen auf das stdin des Pods, das der Pod offen hält; es ist keine neue Berechtigung nötig. Ein von einem früheren Runner gestarteter Job hat das stdin seines Pods geschlossen, daher kann er nach dem Upgrade nicht pausiert werden: Er läuft weiter, und die Pause wird protokolliert.

Ab Runner 7.9.0 erfüllen die Pods der Jobs den Pod Security Standard restricted: Sie laufen als uid und gid 1000, nicht als root, mit dem seccomp-Profil `RuntimeDefault`, ohne Rechteausweitung und ohne jede Capability. Ein Namespace, der ihn durchsetzt, nimmt sie an.

---

## Mit Helm

Das AnsibleForms-Chart betreibt den Runner standardmäßig, als Runner des Server-Pods und in seinem [Runner-Modus](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Wert | Was er bewirkt |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (der Standard) betreibt den Runner, jeden Job in einem eigenen Pod; `false` den Node-Runner |
| `containers.rte.podPerJob.image` | Das Image des Runners, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, in der Version der App |
| `containers.rte.podPerJob.mounts` | Pfade der Volumes des Runners im Pod jedes Jobs: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Wo die Pods der Jobs laufen, wie [Die Pods der Jobs platzieren](#placing-the-jobs-pods) erklärt (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Die Requests und Limits des Containers des Jobs und seines Init-Containers `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Wie lange das Attach an den Pod eines Jobs erneut versucht wird, und die längste Wartezeit zwischen zwei Versuchen, wie [Ein Job auf einem gerade hinzugefügten Node](#a-job-on-a-node-just-added) erklärt (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | Das Image, das die Pods der Jobs ausführen, das `RTE_IMAGE` des Runners |

Eine vollständige Installation, die App mit ihrem MySQL, betreibt den Runner neben der App im Server-Pod, ohne weitere Einstellung:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Der Runner-Modus installiert nur den Runner, der sich zu einer anderswo installierten App verbindet und ihr beitritt:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Jeder Eintrag von `mounts` ist einer von `RTE_JOB_MOUNTS`, wie [Die Volumes des Runners in den Jobs](#the-runners-volumes-in-the-jobs) erklärt:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

Das Chart legt einen ServiceAccount `<release>-rte` an, sofern `containers.server.serviceAccountName` keinen nennt, mit [der Role](#the-role) unten und ihrem RoleBinding. Im Server-Pod erhält nur der Container des Runners das Token des Service-Accounts, nie die App. Die Pods der Jobs nehmen die `imagePullSecrets` des Releases. Das [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) des Charts enthält den Rest.

**Was es bringt.** Jeder Job startet in einem sauberen Container, und ab 7.9.0 kann ein Formular das Image nennen, in dem seine Jobs laufen (`executionEnvironment`). Der Pod eines Jobs hängt kein Volume ein, außer `mounts` listet eines: Sein Playbook sieht die Dateien, die der Job mitbringt, und was sein Image enthält. Der SSH-Schlüssel oder die Vars-Dateien eines Volumes erreichen ihn über `mounts`, oder sie liegen im Image oder in den Anmeldedaten des Formulars.

**Upgrade vom Node-Runner.** Ein Chart bis 7.8.0 betrieb den Node-Runner, jeden Job in seinem Container auf dem Volume der App. Ein Playbook, das Dateien von diesem Volume außerhalb seines Repositorys las, braucht sie in seinem Repository oder Image oder in `mounts` gelistet. Setzen Sie `containers.rte.podPerJob.enabled: false` vor dem Upgrade, um den Node-Runner zu behalten.

---

## Die Role

Ohne Helm wenden Sie die Role selbst an: Der Service-Account des Runners braucht sie auf den Pods im Namespace seiner Jobs.

| Ressource | Verben | Wofür |
|---|---|---|
| `pods` | create, get, list, patch, delete | Den Pod eines Jobs anlegen, verfolgen, stoppen (seine Frist gesenkt), entfernen |
| `pods/log` | get | Die Zeilen des Jobs lesen |
| `pods/attach` | create, get | Den Job und seine Pausen und Fortsetzungen auf das stdin des Pods schreiben |
| `persistentvolumeclaims` | get | Die Zugriffsmodi eines Claims lesen, für `RTE_JOB_MOUNTS` (den eigenen Pod liest `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) legt den Service-Account `af-runner`, diese Role und ihr Binding an. Wenden Sie sie im Namespace des Runners und der Pods seiner Jobs an:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Der Pod des Runners

Ohne Helm betreiben Sie den Pod des Runners mit `serviceAccountName: af-runner`, sein Token in einem Secret und seinen Zustand auf einem Volume.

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

Den Claim `af-runner` legen Sie selbst an. Das Volume enthält seinen Spool und seinen Datei-Cache, damit ein neu gestarteter Runner die Pods seiner Jobs findet und dort weiterliest, wo er aufgehört hat. Private Images nehmen `RTE_IMAGE_PULL_SECRETS`, die durch Kommas getrennten Namen der Image-Pull-Secrets der Jobs.

---

## Die Volumes des Runners in den Jobs

Ab 7.9.0 gibt `RTE_JOB_MOUNTS` dem Pod jedes Jobs Pfade der eigenen Volumes des Runners, wie es auf [Docker](docker.html#host-folders-in-the-jobs) Host-Ordner gibt. Es nimmt dieselben Einträge `runner:job[:ro|rw]`, der erste Pfad auf einem der Volumes des Runner-Pods. Der Pod jedes Jobs hängt dieses Volume am zweiten Pfad ein, mit einem subPath für einen Ordner unterhalb des Mounts des Runners, schreibgeschützt außer mit `rw`. Geben Sie dem Runner auch den Namen seines eigenen Pods:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Der Runner liest seinen eigenen Pod (`POD_NAME`, sonst seinen Hostnamen) und die Claims seiner Volumes einmal, beim ersten Job. Das Volume kann ein persistentVolumeClaim, ein Secret oder eine configMap sein, und davon hängt ab, was der Pod jedes Jobs erhält:

| Volume | Was der Pod des Jobs erhält |
|---|---|
| Ein Claim nur `ReadWriteOnce` | Den Claim, der Pod per verpflichtender Node-Affinität an den Node des Runners gebunden |
| Ein Claim `ReadWriteMany` oder `ReadOnlyMany` | Den Claim, auf jedem Node |
| Ein Secret oder eine configMap | Dasselbe Secret oder dieselbe configMap, wie der Pod des Runners sie hat |

Die `fsGroup` des Runners geht mit an die Pods der Jobs, damit ihre Dateien sich für sie so lesen wie für den Runner. Ein Pod hängt nur Volumes seines eigenen Namespaces ein, daher bleiben die Pods der Jobs mit `RTE_JOB_MOUNTS` in dem des Runners: Ein Runner, dessen `RTE_NAMESPACE` einen anderen nennt, startet nicht.

Ein Claim `ReadWriteOncePod`, ein emptyDir, ein hostPath oder ein Mount mit subPathExpr lässt sich nicht teilen, und der Job scheitert mit dem Grund.

---

## Die Pods der Jobs platzieren

Ab Runner 7.10.0 platzieren fünf Variablen die Pods der Jobs und bemessen ihre Container, wie es die eigenen `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` und `resources` eines Pods tun. Die Priority Class ist ein einfacher Name, die anderen enthalten das Kubernetes-Feld, das sie nennen, als JSON, und jede fehlt im Pod, wenn sie nicht gesetzt ist:

| Variable | Das Feld des Pods |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, ein JSON-Objekt aus Strings |
| `RTE_JOB_TOLERATIONS` | `tolerations`, ein JSON-Array von Objekten |
| `RTE_JOB_AFFINITY` | `affinity`, ein JSON-Objekt |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, ein einfacher Name |
| `RTE_JOB_RESOURCES` | `resources` des Containers des Jobs und seines Init-Containers `agent`, ein JSON-Objekt aus `requests` und `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Ein Wert, der kein JSON seiner Form ist, oder eine Mengenangabe in `RTE_JOB_RESOURCES`, die keine ist (`2 GB`), verhindert den Start des Runners, und die Meldung nennt die Variable. Ein Feld, das Kubernetes ablehnt, lässt den Job scheitern, mit der Meldung der API. `RTE_JOB_RESOURCES` gilt auch für den Init-Container `agent`, damit ein Namespace, dessen ResourceQuota Requests oder Limits verlangt, den Pod annimmt; ohne sie fordern die Container eines Jobs nichts an, und ein LimitRange des Namespaces gibt ihnen seine Standardwerte.

Ein Claim ReadWriteOnce von `RTE_JOB_MOUNTS` bindet die Pods der Jobs weiterhin an den Node des Runners: Der Node wird jedem verpflichtenden Node-Term von `RTE_JOB_AFFINITY` hinzugefügt. Der Node des Runners muss dann den Node-Selector und die Affinität erfüllen, und seine Taints müssen toleriert werden: Sonst bleiben die Pods der Jobs Pending, und jeder Job scheitert nach 10 Minuten mit `it did not start in 10m0s`, gefolgt vom Grund des Schedulers (`Unschedulable: 0/3 nodes are available: …`). Die Pod-Affinitäten und bevorzugten Node-Terme der Affinität bleiben, wie sie sind.

Mit Helm liegen dieselben Werte unter `containers.rte.podPerJob`, und das Chart schreibt die Variablen. Ein Wert von `nodeSelector` ist ein String: Setzen Sie eine Zahl oder einen booleschen Wert in Anführungszeichen, etwa `zone: '01'`:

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

`containers.server` platziert weiterhin den eigenen Pod des Runners, und `containers.rte.resources` bemisst den Container des Runners, nicht die der Jobs.

---

## Ein Job auf einem gerade hinzugefügten Node

Der Runner schreibt den Job über das Attach der API auf das stdin seines Pods; die API gibt das Attach an das Kubelet des Nodes weiter. In einem Cluster, dessen Kubelets ihr Serving-Zertifikat bei der API anfordern, wie die von EKS, ist ein gerade hinzugefügter Node (durch Karpenter oder einen Cluster-Autoscaler) Ready und nimmt Pods an, bevor dieses Zertifikat genehmigt ist: Bis dahin beantwortet die API dieses Attach mit einem 500, und der Job scheiterte mit `expected handshake response status code 101 but got 500`. Auf EKS genehmigt die Control Plane diese Zertifikate selbst, oft 30 s bis eine Minute nachdem der Node sie angefordert hat.

Ab Runner 7.11.0 wird ein Attach, das die API mit 5xx beantwortet, erneut versucht, höchstens `RTE_JOB_ATTACH_RETRY_SECONDS` lang (standardmäßig 120): Die Wartezeit zwischen zwei Versuchen beginnt bei einer Sekunde und verdoppelt sich bis zu `RTE_JOB_ATTACH_BACKOFF_SECONDS` (standardmäßig 2), und der letzte Versuch erfolgt am Ende dieser Zeit. Jeder neue Versuch sendet den ganzen Job. Der Runner liest den Pod zwischen zwei Versuchen und gibt auf, wenn der Container des Jobs oder sein Pod beendet ist, und sagt, wie; ein Abbruch beendet die Versuche sofort, und der Job endet `aborted`. Nach einer Antwort unter 500 (ein 404, der Pod ist weg) oder gar keiner Antwort (ein TLS- oder Netzwerkfehler zwischen Runner und API) wird das Attach nicht erneut versucht, und der Job scheitert mit diesem Fehler, wie bisher. Ein Pausieren oder Fortsetzen, das auf dasselbe stdin geschrieben wird, wird ebenso erneut versucht.

Nach Ablauf von `RTE_JOB_ATTACH_RETRY_SECONDS` scheitert der Job mit der Meldung der API und der Zahl der Versuche, und sein Pod wird entfernt. Der Runner protokolliert beim ersten erneuten Versuch einen Hinweis und einen weiteren, wenn ein Attach nach mehreren Versuchen öffnet, mit der benötigten Zeit, um die Einstellung danach zu richten. Wo Zertifikate länger brauchen, erhöhen Sie beide:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Beide Variablen sind ganze Sekundenzahlen, `RTE_JOB_ATTACH_RETRY_SECONDS` von 0 bis 3600 (0 für keinen erneuten Versuch) und `RTE_JOB_ATTACH_BACKOFF_SECONDS` von 1 bis 60: Ein anderer Wert verhindert den Start des Runners, und die Meldung nennt die Variable; mit Helm lehnt das Chart ihn ab. Im Chart sind es `containers.rte.podPerJob.attachRetrySeconds` und `attachBackoffSeconds`; ein leer gelassener Wert wird nicht geschrieben, und der Standardwert des Runners gilt:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
