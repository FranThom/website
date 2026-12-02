---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# De RTE Runner op Kubernetes
{: .no_toc }

Draai de Runner in een cluster, elke job in een eigen pod
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Hoe hij draait

Op Kubernetes is elke job een pod in de namespace van de Runner, of in de namespace die `RTE_NAMESPACE` noemt.

De Runner maakt de pod van de job via de Kubernetes-API, schrijft de job op de stdin van de pod, en leest de regels van de job uit zijn log.
Een init-container kopieert de binary van de Runner uit zijn eigen image (`RTE_RUNNER_IMAGE`, standaard het image van de Runner in zijn eigen
versie), en de container van de job, van `RTE_IMAGE`, draait hem. In een pod kiest de Runner de engine `kubernetes` zonder `RTE_ENGINE`.

Vanaf Runner 7.10.0 gaat ook een pauze of een hervatting over de stdin van de pod, die de pod openhoudt; er is geen nieuwe permissie nodig.
Een job die een eerdere Runner startte, sloot de stdin van zijn pod, dus hij kan na de upgrade niet gepauzeerd worden: hij draait door, de pauze gelogd.

Vanaf Runner 7.9.0 voldoen de pods van de jobs aan de restricted Pod Security Standard: ze draaien als uid en gid 1000, als non-root, met het
seccomp-profiel `RuntimeDefault`, zonder privilege-escalatie en met elke capability weggelaten. Een namespace die hem afdwingt, neemt ze aan.

---

## Met Helm

De AnsibleForms-chart draait standaard de Runner, als de RTE van de serverpod en in zijn [runnermodus](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Waarde | Wat ze doet |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (de standaard) draait de RTE Runner, elke job in een eigen pod; `false` de Node-RTE |
| `containers.rte.podPerJob.image` | Het image van de Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, in de versie van de app |
| `containers.rte.podPerJob.mounts` | Paden van de volumes van de Runner in de pod van elke job: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.image` | Het image dat de pods van de jobs draaien, de `RTE_IMAGE` van de Runner |

Een volledige installatie, de app met zijn MySQL, draait de Runner naast de app in de serverpod, zonder iets extra in te stellen:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

De runnermodus installeert alleen de Runner, die een elders geïnstalleerde app belt en er lid van wordt:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Elke invoer van `mounts` is er een van `RTE_JOB_MOUNTS`, zoals [De volumes van de Runner in de jobs](#the-runners-volumes-in-the-jobs) uitlegt:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

De chart voegt een ServiceAccount toe, `<release>-rte`, tenzij `containers.server.serviceAccountName` er een noemt, met [de Role](#the-role)
hieronder en haar RoleBinding. In de serverpod krijgt alleen de container van de Runner het token van het serviceaccount, nooit de app. De pods
van de jobs nemen de `imagePullSecrets` van de release. De [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) van de chart bevat de rest.

**Wat het oplevert.** Elke job start vanuit een schone container, en vanaf 7.9.0 kan een formulier het image noemen waarin zijn jobs draaien
(`executionEnvironment`). De pod van een job koppelt geen volume tenzij `mounts` er een opsomt: zijn playbook ziet de bestanden die de job
meebrengt en wat zijn image bevat. De SSH-sleutel of vars-bestanden van een volume bereiken hem via `mounts`, of staan in het image of in de
referenties van het formulier.

**Upgraden vanaf de Node-RTE.** Een chart tot en met 7.8.0 draaide de Node-RTE, elke job in zijn container op het volume van de app. Een
playbook dat bestanden van dat volume buiten zijn repository las, heeft ze nodig in zijn repository of image, of opgesomd in `mounts`. Zet
`containers.rte.podPerJob.enabled: false` voor de upgrade om de Node-RTE te houden.

---

## De Role

Zonder Helm pas je de Role zelf toe: het serviceaccount van de Runner heeft haar nodig op de pods in de namespace van zijn jobs.

| Resource | Verbs | Waarvoor |
|---|---|---|
| `pods` | create, get, list, patch, delete | De pod van een job maken, volgen, stoppen (met verlaagde deadline), verwijderen |
| `pods/log` | get | De regels van de job lezen |
| `pods/attach` | create, get | De job, en zijn pauzes en hervattingen, op de stdin van de pod schrijven |
| `persistentvolumeclaims` | get | De toegangsmodi van een claim lezen, voor `RTE_JOB_MOUNTS` (zijn eigen pod wordt gelezen met `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) maakt het serviceaccount
`af-runner`, die Role en haar binding. Pas het toe in de namespace van de Runner en de pods van zijn jobs:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## De pod van de Runner

Zonder Helm draai je de pod van de Runner met `serviceAccountName: af-runner`, zijn token in een secret en zijn toestand op een volume.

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

De claim `af-runner` maak je zelf. Het volume bevat zijn spool en zijn bestandscache, zodat een herstarte Runner de pods van zijn jobs terugvindt
en verder leest waar hij stopte. Privé-images nemen `RTE_IMAGE_PULL_SECRETS`, de namen van de image pull secrets van de jobs gescheiden door komma's.

---

## De volumes van de Runner in de jobs

Vanaf 7.9.0 geeft `RTE_JOB_MOUNTS` de pod van elke job paden van de eigen volumes van de Runner, zoals het op [Docker](docker.html#host-folders-in-the-jobs) hostmappen geeft.

Het neemt dezelfde invoer `runner:job[:ro|rw]`, het eerste pad op een van de volumes van de pod van de Runner. De pod van elke job koppelt dat
volume op het tweede pad, met een subPath voor een map onder de koppeling van de Runner, alleen-lezen tenzij `rw`. Geef de Runner ook de naam
van zijn eigen pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

De Runner leest zijn eigen pod (`POD_NAME`, anders zijn hostnaam) en de claims van zijn volumes één keer, bij de eerste job. Het volume kan
een persistentVolumeClaim, een secret of een configMap zijn, en wat de pod van elke job krijgt, hangt daarvan af:

| Volume | Wat de pod van de job krijgt |
|---|---|
| Een claim alleen `ReadWriteOnce` | De claim, met de pod vastgezet op de node van de Runner door een verplichte node affinity |
| Een claim `ReadWriteMany` of `ReadOnlyMany` | De claim, op elke node |
| Een secret of een configMap | Dezelfde secret of configMap, zoals de pod van de Runner hem heeft |

De `fsGroup` van de Runner gaat met de pods van de jobs mee, zodat hun bestanden leesbaar zijn zoals voor de Runner. Een pod koppelt alleen
volumes van zijn eigen namespace, dus met `RTE_JOB_MOUNTS` blijven de pods van de jobs in die van de Runner: een Runner waarvan `RTE_NAMESPACE`
een andere noemt, start niet.

Een claim `ReadWriteOncePod`, een emptyDir, een hostPath of een koppeling met een subPathExpr kan niet gedeeld worden, en de job mislukt met de reden.
