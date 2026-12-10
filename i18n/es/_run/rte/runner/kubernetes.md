---
layout: default
title: Kubernetes
parent: Runner de AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# El runner en Kubernetes
{: .no_toc }

Ejecuta el Runner en un clúster, cada trabajo en un pod propio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cómo se ejecuta

En Kubernetes cada trabajo es un pod en el namespace del Runner, o en el que nombra `RTE_NAMESPACE`. El Runner crea el pod del trabajo a través de la API de Kubernetes, escribe el trabajo en el stdin del pod y lee las líneas del trabajo de su log. Un init container copia el binario del Runner desde su propia imagen (`RTE_RUNNER_IMAGE`, por defecto la imagen del Runner de su misma versión), y el contenedor del trabajo, de `RTE_IMAGE`, lo ejecuta. En un pod el Runner elige el motor `kubernetes` sin `RTE_ENGINE`.

Desde el Runner 7.10.0, una pausa o una reanudación también pasa por el stdin del pod, que el pod mantiene abierto; no hace falta ningún permiso nuevo. Un trabajo arrancado por un Runner anterior cerró el stdin de su pod, así que no se puede pausar tras la actualización: sigue ejecutándose, y la pausa queda en el log.

Desde el Runner 7.9.0, los pods de los trabajos cumplen el Pod Security Standard restricted: se ejecutan con uid y gid 1000, sin root, con el perfil seccomp `RuntimeDefault`, sin escalada de privilegios y con todas las capacidades eliminadas. Un namespace que lo exige los admite.

---

## Con Helm

El chart de AnsibleForms ejecuta el Runner por defecto, como el runner del pod del servidor y en su [modo runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valor | Qué hace |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (por defecto) ejecuta el Runner, cada trabajo en un pod propio; `false`, el runner de Node |
| `containers.rte.podPerJob.image` | La imagen del Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, en la versión de la app |
| `containers.rte.podPerJob.mounts` | Rutas de los volúmenes del Runner en el pod de cada trabajo: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Dónde se ejecutan los pods de los trabajos, como explica [Ubicar los pods de los trabajos](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Los requests y limits del contenedor del trabajo y de su init container `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Cuánto tiempo se vuelve a intentar el attach del pod de un trabajo, y la espera más larga entre dos intentos, como explica [Un trabajo en un nodo recién añadido](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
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

El chart añade una ServiceAccount, `<release>-rte`, salvo que `containers.server.serviceAccountName` nombre una, con [el Role](#the-role) de abajo y su RoleBinding. En el pod del servidor solo el contenedor del Runner recibe el token de la service account, nunca la app. Los pods de los trabajos usan los `imagePullSecrets` de la release. El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) del chart tiene el resto.

**Qué aporta.** Cada trabajo parte de un contenedor limpio, y desde la 7.9.0 un formulario puede nombrar la imagen en la que se ejecutan sus trabajos (`executionEnvironment`). El pod de un trabajo no monta ningún volumen salvo que `mounts` lo liste: su playbook ve los archivos que trae el trabajo y lo que contiene su imagen. La clave SSH o los archivos de vars de un volumen le llegan a través de `mounts`, o viven en la imagen o en las credenciales del formulario.

**Actualizar desde el runner de Node.** Un chart hasta la 7.8.0 ejecutaba el runner de Node, cada trabajo en su contenedor sobre el volumen de la app. Un playbook que leía archivos de ese volumen fuera de su repositorio los necesita en su repositorio o su imagen, o listados en `mounts`. Define `containers.rte.podPerJob.enabled: false` antes de actualizar para conservar el runner de Node.

---

## El Role

Sin Helm, aplica el Role tú mismo: la service account del Runner lo necesita sobre los pods del namespace de sus trabajos.

| Recurso | Verbos | Para qué |
|---|---|---|
| `pods` | create, get, list, patch, delete | Crear el pod de un trabajo, seguirlo, detenerlo (bajando su plazo), eliminarlo |
| `pods/log` | get | Leer las líneas del trabajo |
| `pods/attach` | create, get | Escribir el trabajo, y sus pausas y reanudaciones, en el stdin del pod |
| `persistentvolumeclaims` | get | Leer los modos de acceso de un claim, para `RTE_JOB_MOUNTS` (su propio pod se lee con `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) crea la service account `af-runner`, ese Role y su binding. Aplícalo en el namespace del Runner y de los pods de sus trabajos:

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

El claim `af-runner` lo creas tú. El volumen guarda su spool y su caché de archivos, para que un Runner reiniciado encuentre los pods de sus trabajos y siga leyendo donde se detuvo. Las imágenes privadas usan `RTE_IMAGE_PULL_SECRETS`, los nombres de los image pull secrets de los trabajos separados por comas.

---

## Los volúmenes del Runner en los trabajos

Desde la 7.9.0, `RTE_JOB_MOUNTS` da al pod de cada trabajo rutas de los propios volúmenes del Runner, como da carpetas del host en [Docker](docker.html#host-folders-in-the-jobs). Acepta las mismas entradas `runner:job[:ro|rw]`, la primera ruta en uno de los volúmenes del pod del Runner. El pod de cada trabajo monta ese volumen en la segunda ruta, con un subPath para una carpeta bajo el montaje del Runner, de solo lectura salvo `rw`. Da también al Runner el nombre de su propio pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

El Runner lee su propio pod (`POD_NAME`, si no su nombre de host) y los claims de sus volúmenes una vez, en el primer trabajo. El volumen puede ser un persistentVolumeClaim, un secret o un configMap, y lo que recibe el pod de cada trabajo depende de ello:

| Volumen | Qué recibe el pod del trabajo |
|---|---|
| Un claim solo `ReadWriteOnce` | El claim, con el pod fijado al nodo del Runner por una node affinity obligatoria |
| Un claim `ReadWriteMany` o `ReadOnlyMany` | El claim, en cualquier nodo |
| Un secret o un configMap | El mismo secret o configMap, tal como lo tiene el pod del Runner |

El `fsGroup` del Runner pasa con ellos a los pods de los trabajos, para que sus archivos se lean igual que para el Runner. Un pod solo monta volúmenes de su propio namespace, así que con `RTE_JOB_MOUNTS` los pods de los trabajos se quedan en el del Runner: un Runner cuyo `RTE_NAMESPACE` nombra otro no arranca.

Un claim `ReadWriteOncePod`, un emptyDir, un hostPath o un montaje con un subPathExpr no se pueden compartir, y el trabajo falla diciendo por qué.

---

## Ubicar los pods de los trabajos

Desde el Runner 7.10.0, cinco variables ubican los pods de los trabajos y dimensionan sus contenedores, como lo hacen los propios `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` y `resources` de un pod. La priority class es un nombre simple, las demás contienen el campo de Kubernetes que nombran, en JSON, y cada una se omite del pod cuando no está definida:

| Variable | El campo del pod |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, un objeto JSON de cadenas |
| `RTE_JOB_TOLERATIONS` | `tolerations`, un array JSON de objetos |
| `RTE_JOB_AFFINITY` | `affinity`, un objeto JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, un nombre simple |
| `RTE_JOB_RESOURCES` | `resources` del contenedor del trabajo y de su init container `agent`, un objeto JSON de `requests` y `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Un valor que no es JSON de su forma, o una cantidad de `RTE_JOB_RESOURCES` que no lo es (`2 GB`), detiene el Runner al arrancar, nombrando la variable. Un campo que Kubernetes rechaza hace fallar el trabajo, con el mensaje de la API. `RTE_JOB_RESOURCES` va también en el init container `agent`, para que un namespace cuyo ResourceQuota exige requests o limits acepte el pod; sin ella los contenedores de un trabajo no piden nada, y un LimitRange del namespace les da sus valores predeterminados.

Un claim ReadWriteOnce de `RTE_JOB_MOUNTS` sigue fijando los pods de los trabajos al nodo del Runner: el nodo se añade a cada término de nodo obligatorio de `RTE_JOB_AFFINITY`. El nodo del Runner tiene entonces que cumplir el node selector y la affinity, y sus taints tienen que estar tolerados: si no, los pods de los trabajos se quedan en Pending, y cada trabajo falla a los 10 minutos con `it did not start in 10m0s`, seguido del motivo del planificador (`Unschedulable: 0/3 nodes are available: …`). Las pod affinities y los términos de nodo preferidos de la affinity se conservan tal cual.

Con Helm, los mismos valores van bajo `containers.rte.podPerJob`, y el chart escribe las variables. Un valor de `nodeSelector` es una cadena: pon un número o un booleano entre comillas, como `zone: '01'`:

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

`containers.server` sigue ubicando el propio pod del Runner, y `containers.rte.resources` dimensiona el contenedor del Runner, no los de los trabajos.

---

## Un trabajo en un nodo recién añadido

El Runner escribe el trabajo en el stdin de su pod a través del attach de la API, que la API pasa al kubelet del nodo. En un clúster cuyos kubelets piden su certificado de servicio a la API, como los de EKS, un nodo recién añadido (por Karpenter o por un cluster autoscaler) está Ready, y acepta pods, antes de que ese certificado esté aprobado: hasta entonces, la API responde a ese attach con un 500, y el trabajo fallaba con `expected handshake response status code 101 but got 500`. En EKS el plano de control aprueba él mismo esos certificados, a menudo entre 30 s y un minuto después de que el nodo los pida.

Desde el Runner 7.11.0, un attach al que la API responde con un 5xx se vuelve a intentar, durante `RTE_JOB_ATTACH_RETRY_SECONDS` como máximo (120 por defecto): la espera entre dos intentos empieza en un segundo y se duplica, hasta `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 por defecto), y el último intento se hace al final de ese tiempo. Cada nuevo intento envía el trabajo entero. El Runner lee el pod entre dos intentos, y desiste cuando el contenedor del trabajo o su pod ha terminado, diciendo cómo; abortar detiene los intentos enseguida, y el trabajo termina `aborted`. Tras una respuesta por debajo de 500 (un 404, el pod ya no está), o ninguna respuesta (un error de TLS o de red entre el Runner y la API), el attach no se vuelve a intentar, y el trabajo falla con ese error, como antes. Una pausa o una reanudación, escritas en el mismo stdin, se vuelven a intentar igual.

Pasado `RTE_JOB_ATTACH_RETRY_SECONDS`, el trabajo falla con el mensaje de la API y cuántos intentos hicieron falta, y su pod se elimina. El Runner registra un aviso en el primer reintento, y otro cuando un attach se abre tras varios intentos, con cuánto tardó, para ajustar el valor. Donde los certificados tardan más, aumenta ambos:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Cada una es un número entero de segundos, `RTE_JOB_ATTACH_RETRY_SECONDS` de 0 a 3600 (0 para no volver a intentarlo) y `RTE_JOB_ATTACH_BACKOFF_SECONDS` de 1 a 60: otro valor detiene el Runner al arrancar, nombrando la variable; con Helm, el chart lo rechaza. En el chart, son `containers.rte.podPerJob.attachRetrySeconds` y `attachBackoffSeconds`; un valor que se deja vacío no se escribe, y se aplica el valor por defecto del Runner:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
