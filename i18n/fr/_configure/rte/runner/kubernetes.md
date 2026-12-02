---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# Le RTE Runner sur Kubernetes
{: .no_toc }

Exécuter le Runner dans un cluster, chaque job dans un pod à lui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Comment il tourne

Sur Kubernetes, chaque job est un pod dans le namespace du Runner, ou dans celui que nomme `RTE_NAMESPACE`.

Le Runner crée le pod du job via l'API Kubernetes, écrit le job sur le stdin du pod, et lit les lignes du job dans son log.
Un init container copie le binaire du Runner depuis sa propre image (`RTE_RUNNER_IMAGE`, par défaut l'image du Runner de sa propre
version), et le conteneur du job, de `RTE_IMAGE`, l'exécute. Dans un pod, le Runner choisit le moteur `kubernetes` sans `RTE_ENGINE`.

Depuis le Runner 7.10.0, une pause ou une reprise passe aussi par le stdin du pod, que le pod garde ouvert ; aucune nouvelle permission
n'est nécessaire. Un job démarré par un Runner antérieur a fermé le stdin de son pod, il ne peut donc pas être mis en pause après la mise
à jour : il continue, la pause consignée dans le log.

Depuis le Runner 7.9.0, les pods des jobs respectent le Pod Security Standard restricted : ils tournent en uid et gid 1000, en non-root,
avec le profil seccomp `RuntimeDefault`, sans élévation de privilèges et toutes les capacités retirées. Un namespace qui l'impose les accepte.

---

## Avec Helm

Le chart AnsibleForms exécute le Runner par défaut, comme RTE du pod serveur et dans son [mode runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valeur | Ce qu'elle fait |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (par défaut) exécute le RTE Runner, chaque job dans un pod à lui ; `false` le RTE Node |
| `containers.rte.podPerJob.image` | L'image du Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, à la version de l'application |
| `containers.rte.podPerJob.mounts` | Des chemins des volumes du Runner dans le pod de chaque job : `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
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

Le chart ajoute un ServiceAccount, `<release>-rte`, sauf si `containers.server.serviceAccountName` en nomme un, avec [le Role](#the-role)
ci-dessous et son RoleBinding. Dans le pod serveur, seul le conteneur du Runner reçoit le jeton du service account, jamais l'application.
Les pods des jobs prennent les `imagePullSecrets` de la release. Le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job)
du chart donne le reste.

**Ce que cela apporte.** Chaque job part d'un conteneur propre, et depuis la 7.9.0 un formulaire peut nommer l'image dans laquelle tournent
ses jobs (`executionEnvironment`). Le pod d'un job ne monte aucun volume sauf si `mounts` en liste un : son playbook voit les fichiers
qu'apporte le job et ce que contient son image. La clé SSH ou les fichiers de vars d'un volume l'atteignent via `mounts`, ou vivent dans
l'image ou dans les identifiants du formulaire.

**Mise à jour depuis le RTE Node.** Un chart jusqu'à la 7.8.0 exécutait le RTE Node, chaque job dans son conteneur sur le volume de
l'application. Un playbook qui lisait des fichiers de ce volume hors de son dépôt en a besoin dans son dépôt ou son image, ou listés dans
`mounts`. Réglez `containers.rte.podPerJob.enabled: false` avant la mise à jour pour garder le RTE Node.

---

## Le Role

Sans Helm, appliquez le Role vous-même : le service account du Runner en a besoin sur les pods du namespace de ses jobs.

| Ressource | Verbes | À quoi il sert |
|---|---|---|
| `pods` | create, get, list, patch, delete | Créer le pod d'un job, le suivre, l'arrêter (son échéance abaissée), le supprimer |
| `pods/log` | get | Lire les lignes du job |
| `pods/attach` | create, get | Écrire le job, ainsi que ses pauses et reprises, sur le stdin du pod |
| `persistentvolumeclaims` | get | Lire les modes d'accès d'un claim, pour `RTE_JOB_MOUNTS` (son propre pod se lit avec `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crée le service account
`af-runner`, ce Role et son binding. Appliquez-le dans le namespace du Runner et des pods de ses jobs :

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

Le claim `af-runner` est à vous de créer. Le volume contient son spool et son cache de fichiers, pour qu'un Runner redémarré retrouve les
pods de ses jobs et reprenne là où il s'était arrêté. Les images privées prennent `RTE_IMAGE_PULL_SECRETS`, les noms des secrets de pull
d'image des jobs, séparés par des virgules.

---

## Les volumes du Runner dans les jobs

Depuis la 7.9.0, `RTE_JOB_MOUNTS` donne au pod de chaque job des chemins des propres volumes du Runner, comme il donne des dossiers de
l'hôte sur [Docker](docker.html#host-folders-in-the-jobs).

Il prend les mêmes entrées `runner:job[:ro|rw]`, le premier chemin sur l'un des volumes du pod du Runner. Le pod de chaque job monte ce
volume au second chemin, avec un subPath pour un dossier sous le montage du Runner, en lecture seule sauf `rw`. Donnez aussi au Runner le
nom de son propre pod :

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Le Runner lit son propre pod (`POD_NAME`, sinon son nom d'hôte) et les claims de ses volumes une fois, au premier job. Le volume peut être
un persistentVolumeClaim, un secret ou une configMap, et ce que reçoit le pod de chaque job en dépend :

| Volume | Ce que reçoit le pod du job |
|---|---|
| Un claim seulement `ReadWriteOnce` | Le claim, le pod lié au nœud du Runner par une node affinity requise |
| Un claim `ReadWriteMany` ou `ReadOnlyMany` | Le claim, sur n'importe quel nœud |
| Un secret ou une configMap | Le même secret ou la même configMap, tels que le pod du Runner les a |

Le `fsGroup` du Runner passe aux pods des jobs avec eux, pour que leurs fichiers se lisent comme pour le Runner. Un pod ne monte que des
volumes de son propre namespace, donc avec `RTE_JOB_MOUNTS` les pods des jobs restent dans celui du Runner : un Runner dont
`RTE_NAMESPACE` en nomme un autre ne démarre pas.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath ou un montage avec un subPathExpr ne peuvent pas être partagés, et le job échoue en
disant pourquoi.
