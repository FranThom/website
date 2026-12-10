---
layout: default
title: Kubernetes
parent: Runner AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Le runner sur Kubernetes
{: .no_toc }

Exécuter le Runner dans un cluster, chaque job dans un pod à lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Comment il tourne

Sur Kubernetes, chaque job est un pod dans le namespace du Runner, ou dans celui que nomme `RTE_NAMESPACE`. Le Runner crée le pod du job via l'API Kubernetes, écrit le job sur le stdin du pod, et lit les lignes du job dans son log. Un init container copie le binaire du Runner depuis sa propre image (`RTE_RUNNER_IMAGE`, par défaut l'image du Runner de sa propre version), et le conteneur du job, de `RTE_IMAGE`, l'exécute. Dans un pod, le Runner choisit le moteur `kubernetes` sans `RTE_ENGINE`.

Depuis le Runner 7.10.0, une pause ou une reprise passe aussi par le stdin du pod, que le pod garde ouvert ; aucune nouvelle permission n'est nécessaire. Un job démarré par un Runner antérieur a fermé le stdin de son pod, il ne peut donc pas être mis en pause après la mise à jour : il continue, la pause consignée dans le log.

Depuis le Runner 7.9.0, les pods des jobs respectent le Pod Security Standard restricted : ils tournent en uid et gid 1000, en non-root, avec le profil seccomp `RuntimeDefault`, sans élévation de privilèges et toutes les capacités retirées. Un namespace qui l'impose les accepte.

---

## Avec Helm

Le chart AnsibleForms exécute le Runner par défaut, comme runner du pod serveur et dans son [mode runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valeur | Ce qu'elle fait |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (par défaut) exécute le Runner, chaque job dans un pod à lui ; `false` le runner Node |
| `containers.rte.podPerJob.image` | L'image du Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, à la version de l'application |
| `containers.rte.podPerJob.mounts` | Des chemins des volumes du Runner dans le pod de chaque job : `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Où tournent les pods des jobs, comme l'explique [Placer les pods des jobs](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Les requests et limits du conteneur du job et de son init container `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Pendant combien de temps l'attach au pod d'un job est réessayé, et le délai maximal entre deux tentatives, comme l'explique [Un job sur un nœud qui vient d'être ajouté](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | L'image qu'exécutent les pods des jobs, le `RTE_IMAGE` du Runner |

Une installation complète, l'application avec son MySQL, exécute le Runner à côté de l'application dans le pod serveur, sans rien de plus à régler :

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Le mode runner n'installe que le Runner, qui appelle une application installée ailleurs et la rejoint :

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Chaque entrée de `mounts` est une entrée de `RTE_JOB_MOUNTS`, comme l'explique [Les volumes du Runner dans les jobs](#the-runners-volumes-in-the-jobs) :

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # dans le conteneur du Runner
          mountPath: /home/node/.ssh         # dans le pod de chaque job
```

Le chart ajoute un ServiceAccount, `<release>-rte`, sauf si `containers.server.serviceAccountName` en nomme un, avec [le Role](#the-role) ci-dessous et son RoleBinding. Dans le pod serveur, seul le conteneur du Runner reçoit le jeton du service account, jamais l'application. Les pods des jobs prennent les `imagePullSecrets` de la release. Le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) du chart donne le reste.

**Ce que cela apporte.** Chaque job part d'un conteneur propre, et depuis la 7.9.0 un formulaire peut nommer l'image dans laquelle tournent ses jobs (`executionEnvironment`). Le pod d'un job ne monte aucun volume sauf si `mounts` en liste un : son playbook voit les fichiers qu'apporte le job et ce que contient son image. La clé SSH ou les fichiers de vars d'un volume l'atteignent via `mounts`, ou vivent dans l'image ou dans les identifiants du formulaire.

**Mise à jour depuis le runner Node.** Un chart jusqu'à la 7.8.0 exécutait le runner Node, chaque job dans son conteneur sur le volume de l'application. Un playbook qui lisait des fichiers de ce volume hors de son dépôt en a besoin dans son dépôt ou son image, ou listés dans `mounts`. Réglez `containers.rte.podPerJob.enabled: false` avant la mise à jour pour garder le runner Node.

---

## Le Role

Sans Helm, appliquez le Role vous-même : le service account du Runner en a besoin sur les pods du namespace de ses jobs.

| Ressource | Verbes | À quoi il sert |
|---|---|---|
| `pods` | create, get, list, patch, delete | Créer le pod d'un job, le suivre, l'arrêter (son échéance abaissée), le supprimer |
| `pods/log` | get | Lire les lignes du job |
| `pods/attach` | create, get | Écrire le job, ainsi que ses pauses et reprises, sur le stdin du pod |
| `persistentvolumeclaims` | get | Lire les modes d'accès d'un claim, pour `RTE_JOB_MOUNTS` (son propre pod se lit avec `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crée le service account `af-runner`, ce Role et son binding. Appliquez-le dans le namespace du Runner et des pods de ses jobs :

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Le pod du Runner

Sans Helm, exécutez le pod du Runner avec `serviceAccountName: af-runner`, son jeton dans un secret et son état sur un volume.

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
      securityContext: { fsGroup: 1000 }   # l'utilisateur du Runner, uid 1000, écrit sur le volume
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

Le claim `af-runner` est à vous de créer. Le volume contient son spool et son cache de fichiers, pour qu'un Runner redémarré retrouve les pods de ses jobs et reprenne là où il s'était arrêté. Les images privées prennent `RTE_IMAGE_PULL_SECRETS`, les noms des secrets de pull d'image des jobs, séparés par des virgules.

---

## Les volumes du Runner dans les jobs

Depuis la 7.9.0, `RTE_JOB_MOUNTS` donne au pod de chaque job des chemins des propres volumes du Runner, comme il donne des dossiers de l'hôte sur [Docker](docker.html#host-folders-in-the-jobs). Il prend les mêmes entrées `runner:job[:ro|rw]`, le premier chemin sur l'un des volumes du pod du Runner. Le pod de chaque job monte ce volume au second chemin, avec un subPath pour un dossier sous le montage du Runner, en lecture seule sauf `rw`. Donnez aussi au Runner le nom de son propre pod :

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Le Runner lit son propre pod (`POD_NAME`, sinon son nom d'hôte) et les claims de ses volumes une fois, au premier job. Le volume peut être un persistentVolumeClaim, un secret ou une configMap, et ce que reçoit le pod de chaque job en dépend :

| Volume | Ce que reçoit le pod du job |
|---|---|
| Un claim seulement `ReadWriteOnce` | Le claim, le pod lié au nœud du Runner par une node affinity requise |
| Un claim `ReadWriteMany` ou `ReadOnlyMany` | Le claim, sur n'importe quel nœud |
| Un secret ou une configMap | Le même secret ou la même configMap, tels que le pod du Runner les a |

Le `fsGroup` du Runner passe aux pods des jobs avec eux, pour que leurs fichiers se lisent comme pour le Runner. Un pod ne monte que des volumes de son propre namespace, donc avec `RTE_JOB_MOUNTS` les pods des jobs restent dans celui du Runner : un Runner dont `RTE_NAMESPACE` en nomme un autre ne démarre pas.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath ou un montage avec un subPathExpr ne peuvent pas être partagés, et le job échoue en disant pourquoi.

---

## Placer les pods des jobs

Depuis le Runner 7.10.0, cinq variables placent les pods des jobs et dimensionnent leurs conteneurs, comme le font les propres `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` et `resources` d'un pod. La priority class est un simple nom, les autres contiennent le champ Kubernetes qu'elles nomment, en JSON, et chacune est omise du pod quand elle n'est pas réglée :

| Variable | Le champ du pod |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, un objet JSON de chaînes |
| `RTE_JOB_TOLERATIONS` | `tolerations`, un tableau JSON d'objets |
| `RTE_JOB_AFFINITY` | `affinity`, un objet JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, un simple nom |
| `RTE_JOB_RESOURCES` | `resources` du conteneur du job et de son init container `agent`, un objet JSON de `requests` et `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Une valeur qui n'est pas du JSON de sa forme, ou une quantité de `RTE_JOB_RESOURCES` qui n'en est pas une (`2 GB`), arrête le Runner à son démarrage, en nommant la variable. Un champ que Kubernetes refuse fait échouer le job, avec le message de l'API. `RTE_JOB_RESOURCES` va aussi sur l'init container `agent`, pour qu'un namespace dont le ResourceQuota exige des requests ou des limits accepte le pod ; sans elle, les conteneurs d'un job ne demandent rien, et un LimitRange du namespace leur donne ses valeurs par défaut.

Un claim ReadWriteOnce de `RTE_JOB_MOUNTS` continue d'attacher les pods des jobs au nœud du Runner : le nœud est ajouté à chaque terme de nœud requis de `RTE_JOB_AFFINITY`. Le nœud du Runner doit alors correspondre au node selector et à l'affinity, et ses taints doivent être tolérés : sinon, les pods des jobs restent Pending, et chaque job échoue au bout de 10 minutes avec `it did not start in 10m0s`, suivi de la raison du scheduler (`Unschedulable: 0/3 nodes are available: …`). Les pod affinities et les termes de nœud préférés de l'affinity sont gardés tels quels.

Avec Helm, les mêmes valeurs se trouvent sous `containers.rte.podPerJob`, et le chart écrit les variables. Une valeur de `nodeSelector` est une chaîne : mettez un nombre ou un booléen entre guillemets, comme `zone: '01'` :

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

`containers.server` place toujours le propre pod du Runner, et `containers.rte.resources` dimensionne le conteneur du Runner, pas ceux des jobs.

---

## Un job sur un nœud qui vient d'être ajouté

Le Runner écrit le job sur le stdin de son pod via l'attach de l'API, que l'API transmet au kubelet du nœud. Sur un cluster dont les kubelets demandent leur certificat serveur à l'API, comme ceux d'EKS, un nœud qui vient d'être ajouté (par Karpenter ou un cluster autoscaler) est Ready et reçoit des pods avant que ce certificat soit approuvé : d'ici là, l'API répond à cet attach par une erreur 500, et le job échouait avec `expected handshake response status code 101 but got 500`. Sur EKS, le plan de contrôle approuve lui-même ces certificats, souvent entre 30 s et une minute après la demande du nœud.

Depuis le Runner 7.11.0, un attach auquel l'API répond par un 5xx est réessayé, pendant au plus `RTE_JOB_ATTACH_RETRY_SECONDS` (120 par défaut) : l'attente entre deux tentatives commence à une seconde et double à chaque fois, jusqu'à `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 par défaut), et la dernière tentative a lieu au bout de ce délai. Chaque nouvelle tentative envoie le job en entier. Entre deux tentatives, le Runner consulte le pod et abandonne si le conteneur du job ou son pod s'est terminé, en indiquant comment il s'est terminé ; une interruption met fin aux tentatives sur-le-champ, et le job se termine `aborted`. Après une réponse inférieure à 500 (un 404 : le pod a disparu) ou en l'absence de réponse (une erreur TLS ou réseau entre le Runner et l'API), l'attach n'est pas réessayé, et le job échoue avec cette erreur, comme avant. Une pause ou une reprise, écrite sur le même stdin, est réessayée de la même façon.

Au-delà de `RTE_JOB_ATTACH_RETRY_SECONDS`, le job échoue avec le message de l'API et le nombre de tentatives effectuées, et son pod est supprimé. Le Runner journalise la première nouvelle tentative, puis l'ouverture d'un attach après plusieurs tentatives, avec le temps qu'il a fallu : de quoi ajuster le réglage. Là où les certificats mettent plus longtemps à être approuvés, augmentez les deux :

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Toutes deux sont des nombres entiers de secondes, `RTE_JOB_ATTACH_RETRY_SECONDS` de 0 à 3600 (0 pour ne pas réessayer) et `RTE_JOB_ATTACH_BACKOFF_SECONDS` de 1 à 60 : toute autre valeur arrête le Runner dès son démarrage, avec un message qui nomme la variable ; avec Helm, c'est le chart qui la refuse. Dans le chart, ce sont `containers.rte.podPerJob.attachRetrySeconds` et `attachBackoffSeconds` ; une valeur laissée vide n'est pas écrite, et la valeur par défaut du Runner s'applique :

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
