---
layout: default
title: Kubernetes
parent: Runner d'AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# El runner a Kubernetes
{: .no_toc }

Executa el Runner en un clúster, cada tasca en un pod propi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Com s'executa

A Kubernetes cada tasca és un pod a l'espai de noms del Runner, o al que nomena `RTE_NAMESPACE`. El Runner crea el pod de la tasca a través de l'API de Kubernetes, escriu la tasca a l'stdin del pod, i llegeix les línies de la tasca del seu log. Un init container copia el binari del Runner de la seva pròpia imatge (`RTE_RUNNER_IMAGE`, per defecte la imatge del Runner de la seva mateixa versió), i el contenidor de la tasca, de `RTE_IMAGE`, l'executa. En un pod el Runner tria el motor `kubernetes` sense `RTE_ENGINE`.

A partir del Runner 7.10.0, una pausa o un reprendre també passa per l'stdin del pod, que el pod manté obert; no cal cap permís nou. Una tasca iniciada per un Runner anterior va tancar l'stdin del seu pod, així que no es pot pausar després de l'actualització: continua, i la pausa queda al log.

A partir del Runner 7.9.0, els pods de les tasques compleixen el Pod Security Standard restricted: s'executen com a uid i gid 1000, no com a root, amb el perfil seccomp `RuntimeDefault`, sense escalada de privilegis i amb totes les capacitats eliminades. Un espai de noms que l'imposa els accepta.

---

## Amb Helm

El chart d'AnsibleForms executa el Runner per defecte, com a runner del pod del servidor i en el seu [mode runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valor | Què fa |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (per defecte) executa el Runner, cada tasca en un pod propi; `false` el runner de Node |
| `containers.rte.podPerJob.image` | La imatge del Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, a la versió de l'aplicació |
| `containers.rte.podPerJob.mounts` | Camins dels volums del Runner al pod de cada tasca: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | On s'executen els pods de les tasques, com explica [Ubicar els pods de les tasques](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Els requests i limits del contenidor de la tasca i del seu init container `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Quant de temps es torna a intentar l'attach del pod d'una tasca, i l'espera més llarga entre dos intents, com explica [Una tasca en un node acabat d'afegir](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | La imatge que executen els pods de les tasques, l'`RTE_IMAGE` del Runner |

Una instal·lació completa, l'aplicació amb el seu MySQL, executa el Runner al costat de l'aplicació al pod del servidor, sense res més per configurar:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

El mode runner només instal·la el Runner, que truca a una aplicació instal·lada en un altre lloc i s'hi uneix:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Cada entrada de `mounts` és una de `RTE_JOB_MOUNTS`, com explica [Els volums del Runner a les tasques](#the-runners-volumes-in-the-jobs):

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

El chart afegeix un ServiceAccount, `<release>-rte`, tret que `containers.server.serviceAccountName` en nomeni un, amb [el Role](#the-role) de més avall i el seu RoleBinding. Al pod del servidor només el contenidor del Runner rep el token del compte de servei, mai l'aplicació. Els pods de les tasques prenen els `imagePullSecrets` de la release. El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) del chart té la resta.

**Què aporta.** Cada tasca comença des d'un contenidor net, i des de la 7.9.0 un formulari pot nomenar la imatge on s'executen les seves tasques (`executionEnvironment`). El pod d'una tasca no munta cap volum tret que `mounts` n'hi llisti un: el seu playbook veu els fitxers que porta la tasca i el que conté la seva imatge. La clau SSH o els fitxers de vars d'un volum hi arriben a través de `mounts`, o viuen a la imatge o a les credencials del formulari.

**Actualitzar des del runner de Node.** Un chart fins a la 7.8.0 executava el runner de Node, cada tasca al seu contenidor, al volum de l'aplicació. Un playbook que llegia fitxers d'aquell volum fora del seu repositori els necessita al seu repositori o a la imatge, o llistats a `mounts`. Defineix `containers.rte.podPerJob.enabled: false` abans d'actualitzar per conservar el runner de Node.

---

## El Role

Sense Helm, aplica tu mateix el Role: el compte de servei del Runner el necessita sobre els pods de l'espai de noms de les seves tasques.

| Recurs | Verbs | Per a què |
|---|---|---|
| `pods` | create, get, list, patch, delete | Crear el pod d'una tasca, seguir-lo, aturar-lo (abaixant-ne el termini), eliminar-lo |
| `pods/log` | get | Llegir les línies de la tasca |
| `pods/attach` | create, get | Escriure la tasca, i les seves pauses i represes, a l'stdin del pod |
| `persistentvolumeclaims` | get | Llegir els modes d'accés d'un claim, per a `RTE_JOB_MOUNTS` (el seu propi pod es llegeix amb `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crea el compte de servei `af-runner`, aquest Role i el seu binding. Aplica'l a l'espai de noms del Runner i dels pods de les seves tasques:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## El pod del Runner

Sense Helm, executa el pod del Runner amb `serviceAccountName: af-runner`, el seu token en un secret i el seu estat en un volum.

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

El claim `af-runner` l'has de crear tu. El volum conté el seu spool i la memòria cau de fitxers, perquè un Runner reiniciat trobi els pods de les seves tasques i continuï llegint on s'havia aturat. Les imatges privades prenen `RTE_IMAGE_PULL_SECRETS`, els noms dels image pull secrets de les tasques separats per comes.

---

## Els volums del Runner a les tasques

Des de la 7.9.0, `RTE_JOB_MOUNTS` dona al pod de cada tasca camins dels volums del Runner mateix, com dona carpetes de l'amfitrió a [Docker](docker.html#host-folders-in-the-jobs). Pren les mateixes entrades `runner:job[:ro|rw]`, el primer camí en un dels volums del pod del Runner. El pod de cada tasca munta aquell volum al segon camí, amb un subPath per a una carpeta sota el muntatge del Runner, de només lectura tret de `rw`. Dona també al Runner el nom del seu pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

El Runner llegeix el seu propi pod (`POD_NAME`, si no el seu nom d'amfitrió) i els claims dels seus volums una vegada, a la primera tasca. El volum pot ser un persistentVolumeClaim, un secret o un configMap, i el que rep el pod de cada tasca en depèn:

| Volum | Què rep el pod de la tasca |
|---|---|
| Un claim només `ReadWriteOnce` | El claim, amb el pod fixat al node del Runner per una node affinity obligatòria |
| Un claim `ReadWriteMany` o `ReadOnlyMany` | El claim, a qualsevol node |
| Un secret o un configMap | El mateix secret o configMap, tal com el té el pod del Runner |

L'`fsGroup` del Runner passa als pods de les tasques amb ells, perquè els seus fitxers es llegeixin com per al Runner. Un pod només munta volums del seu propi espai de noms, així que amb `RTE_JOB_MOUNTS` els pods de les tasques es queden al del Runner: un Runner el `RTE_NAMESPACE` del qual en nomena un altre no arrenca.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath o un muntatge amb un subPathExpr no es poden compartir, i la tasca falla, dient per què.

---

## Ubicar els pods de les tasques

A partir del Runner 7.10.0, cinc variables ubiquen els pods de les tasques i en dimensionen els contenidors, com ho fan els propis `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` i `resources` d'un pod. La priority class és un nom simple, les altres contenen el camp de Kubernetes que nomenen, en JSON, i cadascuna es deixa fora del pod quan no està definida:

| Variable | El camp del pod |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, un objecte JSON de cadenes |
| `RTE_JOB_TOLERATIONS` | `tolerations`, un array JSON d'objectes |
| `RTE_JOB_AFFINITY` | `affinity`, un objecte JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, un nom simple |
| `RTE_JOB_RESOURCES` | `resources` del contenidor de la tasca i del seu init container `agent`, un objecte JSON de `requests` i `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Un valor que no és JSON de la seva forma, o una quantitat de `RTE_JOB_RESOURCES` que no ho és (`2 GB`), atura el Runner en arrencar, i en nomena la variable. Un camp que Kubernetes rebutja fa fallar la tasca, amb el missatge de l'API. `RTE_JOB_RESOURCES` va també a l'init container `agent`, perquè un espai de noms el ResourceQuota del qual exigeixi requests o limits accepti el pod; sense ella els contenidors d'una tasca no demanen res, i un LimitRange de l'espai de noms els dona els seus valors per defecte.

Un claim ReadWriteOnce de `RTE_JOB_MOUNTS` encara fixa els pods de les tasques al node del Runner: el node s'afegeix a cada terme de node obligatori de `RTE_JOB_AFFINITY`. Llavors el node del Runner ha de complir el node selector i l'affinity, i els seus taints han d'estar tolerats: si no, els pods de les tasques es queden en Pending, i cada tasca falla al cap de 10 minuts amb `it did not start in 10m0s`, seguit del motiu del planificador (`Unschedulable: 0/3 nodes are available: …`). Les pod affinities i els termes de node preferits de l'affinity es conserven tal com són.

Amb Helm, els mateixos valors van sota `containers.rte.podPerJob`, i el chart escriu les variables. Un valor de `nodeSelector` és una cadena: posa un nombre o un booleà entre cometes, com `zone: '01'`:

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

`containers.server` continua ubicant el pod del Runner mateix, i `containers.rte.resources` dimensiona el contenidor del Runner, no els de les tasques.

---

## Una tasca en un node acabat d'afegir

El Runner escriu la tasca a l'stdin del seu pod a través de l'attach de l'API, que l'API passa al kubelet del node. En un clúster on els kubelets demanen el seu certificat de servei a l'API, com els d'EKS, un node acabat d'afegir (per Karpenter o per un cluster autoscaler) està Ready, i accepta pods, abans que aquest certificat estigui aprovat: fins que ho estigui, l'API respon a aquest attach amb un 500, i la tasca fallava amb `expected handshake response status code 101 but got 500`. A EKS el pla de control aprova ell mateix aquests certificats, sovint entre 30 s i un minut després que el node els demani.

A partir del Runner 7.11.0, un attach al qual l'API respon amb un 5xx es torna a intentar, durant `RTE_JOB_ATTACH_RETRY_SECONDS` com a màxim (120 per defecte): l'espera entre dos intents comença en un segon i es duplica, fins a `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 per defecte), i l'últim intent es fa al final d'aquest temps. Cada nou intent envia la tasca sencera. El Runner llegeix el pod entre dos intents, i desisteix quan el contenidor de la tasca o el seu pod ha acabat, i diu com; un avortament atura els intents de seguida, i la tasca acaba `aborted`. Després d'una resposta per sota de 500 (un 404, el pod ja no hi és), o de cap resposta (un error de TLS o de xarxa entre el Runner i l'API), l'attach no es torna a intentar, i la tasca falla amb aquest error, com abans. Una pausa o una represa, escrites al mateix stdin, es tornen a intentar de la mateixa manera.

Passat `RTE_JOB_ATTACH_RETRY_SECONDS`, la tasca falla amb el missatge de l'API i el nombre d'intents que ha calgut, i el seu pod s'elimina. El Runner registra un avís al primer nou intent, i un altre quan un attach s'obre després de diversos intents, amb el temps que ha trigat, per ajustar-ne el valor. On els certificats triguen més, augmenta tots dos valors:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Cadascuna és un nombre sencer de segons, `RTE_JOB_ATTACH_RETRY_SECONDS` del 0 al 3600 (0 per no tornar a intentar-ho) i `RTE_JOB_ATTACH_BACKOFF_SECONDS` de l'1 al 60: un altre valor atura el Runner en arrencar, i en nomena la variable; amb Helm, el chart el rebutja. Al chart, són `containers.rte.podPerJob.attachRetrySeconds` i `attachBackoffSeconds`; un valor que es deixa buit no s'escriu, i s'aplica el valor per defecte del Runner:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
