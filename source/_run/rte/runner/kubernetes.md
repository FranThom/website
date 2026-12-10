---
layout: default
title: Kubernetes
parent: AnsibleForms runner
nav_order: 4
---

# The runner on Kubernetes
{: .no_toc }

Run the Runner in a cluster, each job in a pod of its own
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## How it runs

On Kubernetes each job is a pod in the Runner's namespace, or in the one `RTE_NAMESPACE` names. The Runner makes the job's pod through the Kubernetes API, writes the job on the pod's stdin, and reads the job's lines from its log. An init container copies the Runner's binary from its own image (`RTE_RUNNER_IMAGE`, by default the Runner's image of its own version), and the job's container, of `RTE_IMAGE`, runs it. In a pod the Runner picks the `kubernetes` engine without `RTE_ENGINE`.

From Runner 7.10.0 on, a pause or a resume goes on the pod's stdin too, which the pod keeps open; no new permission is needed. A job started by an earlier Runner closed its pod's stdin, so it cannot be paused after the upgrade: it runs on, the pause logged.

From Runner 7.9.0 on, the jobs' pods meet the restricted Pod Security Standard: they run as uid and gid 1000, as non-root, with the `RuntimeDefault` seccomp profile, no privilege escalation and every capability dropped. A namespace that enforces it takes them.

---

## With Helm

The AnsibleForms chart runs the Runner by default, as the runner of the server pod and in its [runner mode](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Value | What it does |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (the default) runs the Runner, each job in a pod of its own; `false` the Node runner |
| `containers.rte.podPerJob.image` | The Runner's image, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, at the app's version |
| `containers.rte.podPerJob.mounts` | Paths of the Runner's volumes in every job's pod: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Where the jobs' pods run, as [Placing the jobs' pods](#placing-the-jobs-pods) explains (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | The requests and limits of the job's container and its `agent` init container (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | How long the attach to a job's pod is tried again, and the longest wait between two tries, as [A job on a node just added](#a-job-on-a-node-just-added) explains (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | The image the jobs' pods run, the Runner's `RTE_IMAGE` |

A full install, the app with its MySQL, runs the Runner next to the app in the server pod, with nothing more to set:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

The runner mode installs only the Runner, which dials an app installed elsewhere and joins it:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Each entry of `mounts` is one of `RTE_JOB_MOUNTS`, as [The Runner's volumes in the jobs](#the-runners-volumes-in-the-jobs) explains:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

The chart adds a ServiceAccount, `<release>-rte`, unless `containers.server.serviceAccountName` names one, with [the Role](#the-role) below and its RoleBinding. In the server pod only the Runner's container gets the service account's token, never the app. The jobs' pods take the release's `imagePullSecrets`. The chart's [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) has the rest.

**What it gives.** Every job starts from a clean container, and from 7.9.0 a form can name the image its jobs run in (`executionEnvironment`). A job's pod mounts no volume unless `mounts` lists one: its playbook sees the files the job brings and what its image holds. A volume's SSH key or vars files reach it through `mounts`, or live in the image or the form's credentials.

**Upgrading from the Node runner.** A chart up to 7.8.0 ran the Node runner, every job in its container on the app's volume. A playbook that read files from that volume outside its repository needs them in its repository or image, or listed in `mounts`. Set `containers.rte.podPerJob.enabled: false` before upgrading to keep the Node runner.

---

## The Role

Without Helm, apply the Role yourself: the Runner's service account needs it on the pods of its jobs' namespace.

| Resource | Verbs | What for |
|---|---|---|
| `pods` | create, get, list, patch, delete | Make a job's pod, follow it, stop it (its deadline lowered), remove it |
| `pods/log` | get | Read the job's lines |
| `pods/attach` | create, get | Write the job, and its pauses and resumes, on the pod's stdin |
| `persistentvolumeclaims` | get | Read a claim's access modes, for `RTE_JOB_MOUNTS` (its own pod is read with `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) makes the service account `af-runner`, that Role and its binding. Apply it in the namespace of the Runner and its jobs' pods:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## The Runner's pod

Without Helm, run the Runner's pod with `serviceAccountName: af-runner`, its token in a secret and its state on a volume.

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

The claim `af-runner` is yours to make. The volume holds its spool and its files cache, so a restarted Runner finds its jobs' pods and reads on where it stopped. Private images take `RTE_IMAGE_PULL_SECRETS`, the names of the jobs' image pull secrets separated by commas.

---

## The Runner's volumes in the jobs

From 7.9.0, `RTE_JOB_MOUNTS` gives every job's pod paths of the Runner's own volumes, as it gives host folders on [Docker](docker.html#host-folders-in-the-jobs). It takes the same `runner:job[:ro|rw]` entries, the first path on one of the Runner pod's volumes. Each job's pod mounts that volume at the second path, with a subPath for a folder below the Runner's mount, read-only unless `rw`. Give the Runner its own pod's name too:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

The Runner reads its own pod (`POD_NAME`, else its host name) and the claims of its volumes once, on the first job. The volume may be a persistentVolumeClaim, a secret or a configMap, and what each job's pod gets depends on it:

| Volume | What the job's pod gets |
|---|---|
| A claim only `ReadWriteOnce` | The claim, the pod pinned to the Runner's node by a required node affinity |
| A claim `ReadWriteMany` or `ReadOnlyMany` | The claim, on any node |
| A secret or a configMap | The same secret or configMap, as the Runner's pod has it |

The Runner's `fsGroup` goes to the jobs' pods with them, so their files read as they do for the Runner. A pod mounts only volumes of its own namespace, so with `RTE_JOB_MOUNTS` the jobs' pods stay in the Runner's: a Runner whose `RTE_NAMESPACE` names another does not start.

A `ReadWriteOncePod` claim, an emptyDir, a hostPath or a mount with a subPathExpr cannot be shared, and the job fails, saying why.

---

## Placing the jobs' pods

From Runner 7.10.0 on, five variables place the jobs' pods and size their containers, as a pod's own `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` and `resources` do. The priority class is a plain name, the others hold the Kubernetes field they name as JSON, and each is left out of the pod when it is not set:

| Variable | The pod's field |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, a JSON object of strings |
| `RTE_JOB_TOLERATIONS` | `tolerations`, a JSON array of objects |
| `RTE_JOB_AFFINITY` | `affinity`, a JSON object |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, a plain name |
| `RTE_JOB_RESOURCES` | `resources` of the job's container and of its `agent` init container, a JSON object of `requests` and `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

A value that is not JSON of its shape, or a quantity of `RTE_JOB_RESOURCES` that is not one (`2 GB`), stops the Runner at its start, naming the variable. A field Kubernetes refuses fails the job, with the API's message. `RTE_JOB_RESOURCES` goes on the `agent` init container too, so a namespace whose ResourceQuota requires requests or limits takes the pod; without it a job's containers ask for nothing, and a LimitRange of the namespace gives them its defaults.

A ReadWriteOnce claim of `RTE_JOB_MOUNTS` still pins the jobs' pods to the Runner's node: the node is added to each required node term of `RTE_JOB_AFFINITY`. The Runner's node then has to match the node selector and the affinity, and its taints have to be tolerated: when it does not, the jobs' pods stay Pending, and each job fails after 10 minutes with `it did not start in 10m0s`, followed by the scheduler's reason (`Unschedulable: 0/3 nodes are available: …`). The affinity's pod affinities and preferred node terms are kept as they are.

With Helm, the same values sit under `containers.rte.podPerJob`, and the chart writes the variables. A `nodeSelector` value is a string: quote a number or a boolean, as `zone: '01'`:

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

`containers.server` still places the Runner's own pod, and `containers.rte.resources` sizes the Runner's container, not the jobs'.

---

## A job on a node just added

The Runner writes the job on its pod's stdin through the API's attach, which the API passes to the node's kubelet. On a cluster whose kubelets ask the API for their serving certificate, as EKS's do, a node just added (by Karpenter or a cluster autoscaler) is Ready, and takes pods, before that certificate is approved: until it is, the API answers that attach with a 500, and the job failed with `expected handshake response status code 101 but got 500`. On EKS the control plane approves these certificates itself, often 30 s to a minute after the node asks.

From Runner 7.11.0 on, an attach the API answers 5xx is tried again, for `RTE_JOB_ATTACH_RETRY_SECONDS` at most (120 by default): the wait between two tries starts at a second and doubles, up to `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 by default), and the last try is made at the end of that time. A retry sends the whole job. The Runner reads the pod between two tries, and gives up when the job's container or its pod ended, saying how; an abort ends the retries at once, and the job ends `aborted`. After an answer below 500 (a 404, the pod gone), or none at all (a TLS or network error between the Runner and the API), the attach is not tried again, and the job fails with that error, as before. A pause or a resume, written on the same stdin, is tried again the same way.

Past `RTE_JOB_ATTACH_RETRY_SECONDS` the job fails with the API's message and how many tries it took, and its pod is removed. The Runner logs a notice at the first retry, and another when an attach opens after several tries, with how long it took, to tune the setting by. Where certificates take longer, raise both:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Each is a whole number of seconds, `RTE_JOB_ATTACH_RETRY_SECONDS` from 0 to 3600 (0 for no retry) and `RTE_JOB_ATTACH_BACKOFF_SECONDS` from 1 to 60: another value stops the Runner at its start, naming the variable; with Helm, the chart refuses it. In the chart, they are `containers.rte.podPerJob.attachRetrySeconds` and `attachBackoffSeconds`; a value left empty is not written, and the Runner's default applies:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
