---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# El RTE Runner en Kubernetes
{: .no_toc }

Ejecuta el Runner en un clúster, cada trabajo en un pod propio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cómo se ejecuta

En Kubernetes cada trabajo es un pod en el namespace del Runner, o en el que nombra `RTE_NAMESPACE`.

El Runner crea el pod del trabajo a través de la API de Kubernetes, escribe el trabajo en el stdin del pod y lee las líneas del trabajo de
su log. Un init container copia el binario del Runner desde su propia imagen (`RTE_RUNNER_IMAGE`, por defecto la imagen del Runner de su
misma versión), y el contenedor del trabajo, de `RTE_IMAGE`, lo ejecuta. En un pod el Runner elige el motor `kubernetes` sin `RTE_ENGINE`.

Desde el Runner 7.10.0, una pausa o una reanudación también pasa por el stdin del pod, que el pod mantiene abierto; no hace falta ningún
permiso nuevo. Un trabajo arrancado por un Runner anterior cerró el stdin de su pod, así que no se puede pausar tras la actualización:
sigue ejecutándose, y la pausa queda en el log.

Desde el Runner 7.9.0, los pods de los trabajos cumplen el Pod Security Standard restricted: se ejecutan con uid y gid 1000, sin root,
con el perfil seccomp `RuntimeDefault`, sin escalada de privilegios y con todas las capacidades eliminadas. Un namespace que lo exige los admite.

---

## Con Helm

El chart de AnsibleForms ejecuta el Runner por defecto, como el RTE del pod del servidor y en su [modo runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valor | Qué hace |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (por defecto) ejecuta el RTE Runner, cada trabajo en un pod propio; `false`, el RTE de Node |
| `containers.rte.podPerJob.image` | La imagen del Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, en la versión de la app |
| `containers.rte.podPerJob.mounts` | Rutas de los volúmenes del Runner en el pod de cada trabajo: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.image` | La imagen que ejecutan los pods de los trabajos, el `RTE_IMAGE` del Runner |

Una instalación completa, la app con su MySQL, ejecuta el Runner junto a la app en el pod del servidor, sin nada más que ajustar:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

El modo runner instala solo el Runner, que llama a una app instalada en otro sitio y se une a ella:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Cada entrada de `mounts` es una de `RTE_JOB_MOUNTS`, como explica [Los volúmenes del Runner en los trabajos](#the-runners-volumes-in-the-jobs):

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

El chart añade una ServiceAccount, `<release>-rte`, salvo que `containers.server.serviceAccountName` nombre una, con [el Role](#the-role)
de abajo y su RoleBinding. En el pod del servidor solo el contenedor del Runner recibe el token de la service account, nunca la app. Los
pods de los trabajos usan los `imagePullSecrets` de la release. El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) del chart tiene el resto.

**Qué aporta.** Cada trabajo parte de un contenedor limpio, y desde la 7.9.0 un formulario puede nombrar la imagen en la que se ejecutan
sus trabajos (`executionEnvironment`). El pod de un trabajo no monta ningún volumen salvo que `mounts` lo liste: su playbook ve los archivos
que trae el trabajo y lo que contiene su imagen. La clave SSH o los archivos de vars de un volumen le llegan a través de `mounts`, o viven
en la imagen o en las credenciales del formulario.

**Actualizar desde el RTE de Node.** Un chart hasta la 7.8.0 ejecutaba el RTE de Node, cada trabajo en su contenedor sobre el volumen de
la app. Un playbook que leía archivos de ese volumen fuera de su repositorio los necesita en su repositorio o su imagen, o listados en
`mounts`. Define `containers.rte.podPerJob.enabled: false` antes de actualizar para conservar el RTE de Node.

---

## El Role

Sin Helm, aplica el Role tú mismo: la service account del Runner lo necesita sobre los pods del namespace de sus trabajos.

| Recurso | Verbos | Para qué |
|---|---|---|
| `pods` | create, get, list, patch, delete | Crear el pod de un trabajo, seguirlo, detenerlo (bajando su plazo), eliminarlo |
| `pods/log` | get | Leer las líneas del trabajo |
| `pods/attach` | create, get | Escribir el trabajo, y sus pausas y reanudaciones, en el stdin del pod |
| `persistentvolumeclaims` | get | Leer los modos de acceso de un claim, para `RTE_JOB_MOUNTS` (su propio pod se lee con `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crea la service
account `af-runner`, ese Role y su binding. Aplícalo en el namespace del Runner y de los pods de sus trabajos:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## El pod del Runner

Sin Helm, ejecuta el pod del Runner con `serviceAccountName: af-runner`, su token en un secret y su estado en un volumen.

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

El claim `af-runner` lo creas tú. El volumen guarda su spool y su caché de archivos, para que un Runner reiniciado encuentre los pods de
sus trabajos y siga leyendo donde se detuvo. Las imágenes privadas usan `RTE_IMAGE_PULL_SECRETS`, los nombres de los image pull secrets
de los trabajos separados por comas.

---

## Los volúmenes del Runner en los trabajos

Desde la 7.9.0, `RTE_JOB_MOUNTS` da al pod de cada trabajo rutas de los propios volúmenes del Runner, como da carpetas del host en [Docker](docker.html#host-folders-in-the-jobs).

Acepta las mismas entradas `runner:job[:ro|rw]`, la primera ruta en uno de los volúmenes del pod del Runner. El pod de cada trabajo monta
ese volumen en la segunda ruta, con un subPath para una carpeta bajo el montaje del Runner, de solo lectura salvo `rw`. Da también al
Runner el nombre de su propio pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

El Runner lee su propio pod (`POD_NAME`, si no su nombre de host) y los claims de sus volúmenes una vez, en el primer trabajo. El volumen
puede ser un persistentVolumeClaim, un secret o un configMap, y lo que recibe el pod de cada trabajo depende de ello:

| Volumen | Qué recibe el pod del trabajo |
|---|---|
| Un claim solo `ReadWriteOnce` | El claim, con el pod fijado al nodo del Runner por una node affinity obligatoria |
| Un claim `ReadWriteMany` o `ReadOnlyMany` | El claim, en cualquier nodo |
| Un secret o un configMap | El mismo secret o configMap, tal como lo tiene el pod del Runner |

El `fsGroup` del Runner pasa con ellos a los pods de los trabajos, para que sus archivos se lean igual que para el Runner. Un pod solo monta
volúmenes de su propio namespace, así que con `RTE_JOB_MOUNTS` los pods de los trabajos se quedan en el del Runner: un Runner cuyo
`RTE_NAMESPACE` nombra otro no arranca.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath o un montaje con un subPathExpr no se pueden compartir, y el trabajo falla diciendo por qué.
