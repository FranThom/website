---
layout: default
title: Kubernetes
parent: Instalación
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Instala AnsibleForms y su base de datos MySQL con el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

El chart de Helm despliega AnsibleForms con MySQL y el runner que ejecuta sus playbooks (consulta la [referencia de valores](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). El [instalador](installer.html) también instala el chart a partir de unas pocas preguntas, y actualiza una release que no instaló él. El mismo chart instala también un Runner o un Builder por sí solo, para un AnsibleForms que se ejecuta en otro sitio (consulta [Un Runner en Kubernetes](#a-runner-on-kubernetes) y [Un Builder en Kubernetes](#a-builder-on-kubernetes)).

---

## Requisitos previos

Antes de empezar, necesitas:

* **Clúster de Kubernetes** : con `kubectl` configurado para acceder a él
* **Helm 3** : para instalar y actualizar el chart
* **Almacenamiento** : una StorageClass con aprovisionamiento dinámico, o PersistentVolumes creados de antemano
* **Controlador de ingress** : solo si quieres exponer AnsibleForms a través de un ingress

---

## 1. Obtén los valores del chart

Descarga los valores predeterminados del chart a un archivo propio, desde el repositorio de charts o desde el registro OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repositorio de charts</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Registro OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

No hay que añadir ningún repositorio: el chart se descarga del GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Configura el almacenamiento

Tanto AnsibleForms como MySQL guardan sus datos en un volumen persistente. Indica la StorageClass y el tamaño de cada uno:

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

Un `className` vacío usa la StorageClass predeterminada del clúster. El modo de acceso es `ReadWriteMany` de forma predeterminada, y muchas clases de almacenamiento no lo ofrecen; `ReadWriteOnce` basta con una sola réplica. Para PersistentVolumes creados de antemano, consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart.

---

## 3. Define las credenciales

AnsibleForms necesita una cuenta de administrador, una contraseña de base de datos y un `ENCRYPTION_SECRET`, la clave que cifra las credenciales guardadas en AnsibleForms. Para cambiar esa clave más adelante, pon la antigua en [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) durante un arranque: todos los secretos guardados se vuelven a cifrar con la clave nueva. Puedes proporcionarlos de tres maneras:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">En el archivo de valores</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Generadas por el chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret existente</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Defínelas en `my_values.yaml`. El chart las guarda en un Secret llamado `<release>-secrets`:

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

Deja que el chart genere lo que no proporciones, en la primera instalación. Después conserva los mismos valores en cada actualización:

```bash
--set secrets.generate=true
```

Esto no funciona con Argo CD ni con Flux, que renderizan el chart sin acceso al clúster. El Secret generado sobrevive a `helm uninstall`; haz una copia de seguridad, porque `ENCRYPTION_SECRET` no se puede recuperar.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Apunta el chart a un Secret que gestiones tú, por ejemplo con External Secrets, Sealed Secrets o SOPS. El chart no crea entonces ninguno:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

El Secret debe contener `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` y `ADMIN_PASSWORD`.

</div>
</div>

---

## 4. Elige la imagen del RTE

AnsibleForms 7 no ejecuta ningún playbook por sí mismo: lo hace un runner (consulta [Cómo se ejecuta un trabajo](../run/)). El chart ejecuta uno como un segundo contenedor en el pod del servidor (`containers.rte`) y lo registra como el runner predeterminado `rte`, así que los formularios de playbook funcionan sin configurar nada. Desde la 7.3.0, la aplicación lo llama en `127.0.0.1` y mantiene abierto un WebSocket (`RTE_MODE=inbound`, consulta [Modos](../rte/modes.html)): el runner no recibe ajustes de base de datos ni clave de cifrado. La semilla de configuración del chart declara una credencial de tipo AnsibleForms con el token y esa dirección, y el runner, en modo entrante, que inicia sesión con ella. Ese runner es el [runner de AnsibleForms](../rte/runner/), escrito en Go, que ejecuta cada trabajo en un pod propio, en el namespace de la release y a partir de la imagen de un entorno de ejecución, `containers.rte.image`, eliminado cuando el trabajo termina. La aplicación envía los archivos del trabajo por el socket, así que cada trabajo empieza en un contenedor limpio y no necesita ningún volumen compartido. El chart añade el ServiceAccount, el Role y el RoleBinding que necesita el Runner (consulta [El runner en Kubernetes](../rte/runner/kubernetes.html#with-helm)), y solo el contenedor del runner recibe su token, nunca la aplicación.

La imagen predeterminada, `ghcr.io/ansibleforms/ansibleforms-rte-full`, contiene ansible con sus colecciones y las bibliotecas de Python que tenía la imagen 6.5. Para más, o para menos, construye la tuya sobre una de las tres capas del RTE (`ansibleforms-rte-base`, `-rte-core` o `-rte-full`, consulta [Las imágenes del RTE](../rte/images.html)) y apunta el chart a ella:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # la imagen que ejecutan los pods de los trabajos
    podPerJob:
      enabled: true                             # false: el runner de Node, cada trabajo en su contenedor
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Los volúmenes en los trabajos.** El pod de un trabajo no monta ningún volumen salvo que `containers.rte.podPerJob.mounts` liste uno: su playbook ve los archivos que trae el trabajo (el playbook, su repositorio, su inventario) y lo que contiene su imagen. Cada entrada da al pod de cada trabajo una ruta del contenedor del runner, de solo lectura salvo con `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # en el contenedor del runner
          mountPath: /home/node/.ssh         # en el pod de cada trabajo
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

La ruta está en uno de los volúmenes del contenedor del runner: el de la aplicación, en `/app/dist/persistent` y `/home/node/.ssh`, o un Secret o ConfigMap de `extraVolumes` montado con `containers.rte.extraVolumeMounts`. Un claim que solo es `ReadWriteOnce` fija el pod de cada trabajo al nodo del pod del runner; `ReadWriteMany` les permite ejecutarse en cualquier nodo.

**Ubicar los trabajos.** Desde el Runner 7.10.0, `containers.rte.podPerJob` acepta `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` y `resources` para los pods de los trabajos, como `containers.server` los acepta para el pod del servidor, donde `resources` dimensiona el contenedor de la aplicación (el del runner es `containers.rte.resources`). Los `resources` de los trabajos van en los dos contenedores de un trabajo, el del trabajo y su init container `agent`; sin ellos no piden nada, y un LimitRange del namespace les da sus valores predeterminados. Un valor de `nodeSelector` es una cadena: pon un número o un booleano entre comillas, como `zone: '01'`:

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

Un claim `ReadWriteOnce` en `mounts` sigue fijando los trabajos al nodo del runner, que entonces también tiene que cumplir estos valores (consulta [Ubicar los pods de los trabajos](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**El runner de Node.** `containers.rte.podPerJob.enabled: false` ejecuta el [runner de Node](../rte/run.html) a partir del propio `containers.rte.image`, exactamente como antes: cada trabajo se ejecuta en su propio contenedor, sobre el volumen de la aplicación, y el chart no renderiza ningún ServiceAccount, Role ni RoleBinding.

**Actualizar desde el runner de Node.** Un chart hasta la 7.8.0 ejecutaba el runner de Node. Ahora los trabajos se ejecutan en pods propios en lugar de en el contenedor del runner sobre el volumen de la aplicación. Un playbook que leía archivos de ese volumen fuera de su repositorio, como la clave SSH en `/home/node/.ssh` o archivos de vars bajo `/app/dist/persistent`, los necesita en su repositorio o en su imagen, como credenciales del formulario, o listados en `mounts`. Para conservar el runner de Node, pon `containers.rte.podPerJob.enabled: false` antes de actualizar.

El token entre la aplicación y el runner, y la clave que firma las sesiones, se generan en la primera instalación en el Secret `<release>-keys` y se conservan en cada actualización. Con una semilla de configuración propia, añade a ella esa credencial y ese runner: las notas que Helm muestra tras la instalación indican cómo (consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).

---

## 5. Instala el chart

Instala el chart en su propio namespace con tus valores:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Con el registro OCI, usa `oci://ghcr.io/ansibleforms/charts/ansibleforms` como chart. En todo lo que se ejecute de forma desatendida, fija la versión del chart con `--version`, para que nunca se instale una nueva release por su cuenta.

---

## 6. Comprueba la instalación

El chart incluye una prueba que comprueba tanto el servidor web como la conexión con la base de datos:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

La prueba termina con `OK` cuando AnsibleForms responde y su base de datos acepta conexiones.

---

## 7. Abre AnsibleForms

Cómo llegas a AnsibleForms depende de cómo esté expuesto el servidor:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Con el servicio `ClusterIP` predeterminado y sin ingress, no hay nada expuesto fuera del clúster. Redirige un puerto local para echar un vistazo:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Después abre `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Pon `services.server.type: LoadBalancer` (opcionalmente con una dirección fija en `services.server.loadbalancer.ip`) y espera a que el servicio obtenga su dirección:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Activa el ingress e indica el nombre de host que se enruta a tu controlador de ingress:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart cubre TLS detrás de un ingress, incluido el ajuste del backend que necesita HTTPS en el servidor.

</div>
</div>

---

## 8. Inicia sesión

Inicia sesión como el usuario administrador, `admin` de forma predeterminada. Para leer la contraseña del Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Con `secrets.existingSecret`, léela de tu propio Secret.

---

## Un Runner en Kubernetes

Con `runner.enabled`, el chart instala solo un runner: un Runner para un AnsibleForms instalado en otro sitio, en otro namespace, otro clúster o en una VM. Llama a la aplicación y mantiene abierto un WebSocket (`RTE_MODE=outbound`, consulta [Modos](../rte/modes.html)), así que no necesita base de datos, ni clave de cifrado, ni puerto de entrada. No renderiza ni aplicación, ni MySQL, ni Service, ni Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valor | Qué hace |
|---|---|
| `runner.enabled` | Instala solo el Runner: sin aplicación, sin MySQL, sin Service, sin Ingress |
| `runner.appUrl` | La dirección de la aplicación tal como la abren los usuarios, con su `BASE_URL` si lo hay. Obligatorio |
| `runner.name` | El nombre de runner con el que se une (`RTE_NAME`). Vacío: el nombre de la release |
| `runner.joinToken` | Un [token de unión](../runners/list.html#join-tokens) creado con la API de la aplicación, que se lee en el primer arranque para aprobar el Runner al momento |
| `runner.appTlsVerify` | `false` acepta el certificado autofirmado de la aplicación (`APP_TLS_VERIFY=0`), solo dentro de una red de confianza |
| `containers.rte.podPerJob.enabled` | `true` (el predeterminado) ejecuta el [runner de AnsibleForms](../rte/runner/), un pod por trabajo; `false`, el runner de Node |

Sin token de unión, el Runner pide unirse y espera a que un administrador lo apruebe en **Conexiones > Runners**. Una vez aprobado, inicia sesión con su propio `RTE_TOKEN`, guardado en el Secret `<release>-keys`: conserva ese Secret junto con la release. El [instalador](installer.html#kubernetes) también instala este modo runner, cuando eliges el rol Runner y Kubernetes.

**Un pod por trabajo.** De forma predeterminada el pod ejecuta el runner de AnsibleForms (`containers.rte.podPerJob.image`), como hace el pod del servidor: cada trabajo se ejecuta en un pod propio a partir de `containers.rte.image`, y el pod del Runner solo conserva su cola y su caché de los archivos de los trabajos. Los trabajos no montan ningún volumen salvo que `containers.rte.podPerJob.mounts` liste uno, y los ubica `containers.rte.podPerJob`, no `containers.server` (consulta [Ubicar los pods de los trabajos](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` ejecuta en su lugar el runner de Node, cada trabajo en su pod. Viniendo del runner de Node, los archivos de sus playbooks requieren el mismo cuidado que para [el runner del pod del servidor](#4-choose-the-rte-image). Consulta [El runner en Kubernetes](../rte/runner/kubernetes.html#with-helm) para el Role y el resto.

---

## Un Builder en Kubernetes

Con `builder.enabled`, el chart instala solo el [builder RTE](../rte/builder.html), que construye las imágenes RTE que define un AnsibleForms instalado en otro sitio, desde la 7.9.0, y las sube a su registro. Llama a la aplicación como lo hace un Runner y mantiene abierto un WebSocket, así que no necesita base de datos, ni clave de cifrado, ni puerto de entrada, solo su salida hacia la aplicación y los registros. Su pod necesita un namespace con el nivel de Pod Security **privileged** (consulta [Pod Security](#pod-security) más abajo):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valor | Qué hace |
|---|---|
| `builder.enabled` | Instala solo el builder: sin aplicación, sin MySQL, sin runner, sin Service, sin Ingress |
| `builder.appUrl` | La dirección de la aplicación tal como la abren los usuarios, con su `BASE_URL` si lo hay (`CONTROLLER_URL`). Obligatorio |
| `builder.name` | El nombre de builder con el que se une (`RTE_NAME`). Vacío: el nombre de la release |
| `builder.joinToken` | Un [token de unión](../runners/list.html#join-tokens) creado con la API de la aplicación, que se lee en el primer arranque para aprobar el builder al momento |
| `builder.appTlsVerify` | `false` acepta el certificado autofirmado de la aplicación (`CONTROLLER_TLS_VERIFY=0`), solo dentro de una red de confianza |
| `builder.token`, `builder.existingTokenSecret` | Su propio token, de 16 caracteres o más, o un Secret que lo contiene. Vacío: se genera una vez y se guarda en `<release>-keys` |
| `builder.buildkitHost` | Otro BuildKit con el que construir (`BUILDKIT_HOST`). Vacío: su propio buildkitd rootless |
| `builder.image` | La imagen del builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: mantenla en la versión de la aplicación |
| `builder.resources` | Su CPU y su memoria: 500m y 1Gi solicitados, 4 CPU y 8Gi como máximo, ya que las compilaciones se ejecutan dentro de él |
| `builder.storage` | Su volumen para su cola, los archivos de sus compilaciones y la caché de buildkitd: 50Gi, la clase predeterminada, `ReadWriteOnce` |
| `builder.env` | Su entorno, como `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` o `LOG_LEVEL` |

Renderiza un Deployment, `<release>-builder`, con una réplica, su volumen y el Secret `<release>-keys`. Con `helm template`, Argo CD o Flux, define `builder.token` o `builder.existingTokenSecret`: ahí el chart no puede volver a leer un token generado. `runner.enabled` y `builder.enabled` juntos se rechazan: instala un Runner y un builder como dos releases. La [referencia de valores](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) lista el resto.

Sin token de unión, el builder pide unirse y espera a que un administrador lo apruebe en **Conexiones > Builders**. Una vez aprobado, inicia sesión con su propio `RTE_TOKEN`: conserva el Secret `<release>-keys` junto con la release. El [instalador](installer.html#kubernetes) también instala este modo builder, cuando eliges el rol Builder y Kubernetes.

Para comprobarlo, `kubectl logs deploy/<release>-builder` dice `dialing the controller at ...`, y el pod pasa a Ready cuando la aplicación lo ha recibido. `helm test` comprueba que la aplicación en `builder.appUrl` responde desde el namespace del builder.

### Pod Security

El builder construye con un buildkitd rootless propio, que crea namespaces de usuario. Su pod se ejecuta con el uid 1000, nunca como root y nunca privilegiado, pero con estos ajustes:

| Ajuste | Por qué |
|---|---|
| `seccompProfile: Unconfined` | El perfil predeterminado rechaza el namespace de usuario que crea buildkitd |
| `appArmorProfile: Unconfined` | El perfil AppArmor del runtime rechaza sus montajes, en los nodos con AppArmor. Necesita Kubernetes 1.30 o posterior |
| `allowPrivilegeEscalation: true` | newuidmap y newgidmap solo obtienen sus capacidades de archivo con él |
| `capabilities: drop ALL, add SETUID SETGID` | Las dos capacidades de esas capacidades de archivo, ninguna otra |

Incumplen los Pod Security Standards **baseline** y **restricted**, así que solo un namespace en **privileged** admite el pod; en otro caso su ReplicaSet informa `violates PodSecurity` y no arranca ningún pod. Los nodos con Ubuntu 23.10 o posterior también restringen los namespaces de usuario sin privilegios mediante AppArmor: define `kernel.apparmor_restrict_unprivileged_userns=0` en los nodos que ejecutan el builder. Con `builder.buildkitHost` apuntando a un BuildKit al que llega, el builder no arranca ningún buildkitd, y su pod se ejecuta como pide **restricted**.

---

## Desinstalación

`helm uninstall` elimina la release pero conserva sus datos, para que la misma release instalada de nuevo los encuentre:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Deja cada PersistentVolumeClaim que creó el chart, el Secret `<release>-keys` y el Secret `<release>-secrets` cuando lo generó el chart (`secrets.generate`). Instalar de nuevo la misma release en el mismo namespace los recupera tal como están: la misma base de datos, la misma clave de cifrado y, para un Runner o un builder, el mismo `RTE_TOKEN` con el que la aplicación lo aprobó. Es `keepOnUninstall`, activado de forma predeterminada; ponlo en `false` antes de instalar y `helm uninstall` los elimina con el resto.

Para eliminar lo que se ha conservado, cuando estés seguro de que los datos pueden desaparecer:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Eliminar el namespace también se lleva todo lo que contiene. Un volumen cuya StorageClass tiene la política de reclamación `Retain` se queda como PersistentVolume cuando su claim desaparece: elimínalo con `kubectl delete pv` si es lo que quieres.

---

## Siguientes pasos

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart cubre el resto de la configuración:

* **Tu propia base de datos** : pon `mysql.enabled: false` y apunta AnsibleForms a un servidor MySQL existente
* **Formularios desde ConfigMaps** : proporciona la configuración base y los archivos de formulario mediante ConfigMaps
* **HTTPS detrás de un ingress**, recursos, ubicación en nodos y registros privados
* **El runner junto a la aplicación** : su token, un entorno de ejecución propio, o ninguno

Para pasar a una release más reciente, consulta [Actualizar en Kubernetes](../upgrading/kubernetes.html).
