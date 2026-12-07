---
layout: default
title: Kubernetes
parent: Instal·lació
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Instal·la AnsibleForms i la seva base de dades MySQL amb el chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

El chart de Helm desplega AnsibleForms amb MySQL i el runner que executa els seus playbooks (consulta la [referència de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). L'[instal·lador](installer.html) també instal·la el chart, a partir d'unes quantes preguntes, i actualitza una release que no ha instal·lat ell. El mateix chart també instal·la un Runner o un Builder independent, per a un AnsibleForms que s'executa en un altre lloc (consulta [Un Runner a Kubernetes](#a-runner-on-kubernetes) i [Un Builder a Kubernetes](#a-builder-on-kubernetes)).

---

## Requisits previs

Abans de començar, necessites:

* **Un clúster de Kubernetes** : amb `kubectl` configurat per arribar-hi
* **Helm 3** : per instal·lar i actualitzar el chart
* **Emmagatzematge** : una StorageClass per a l'aprovisionament dinàmic, o PersistentVolumes creats prèviament
* **Un controlador d'ingress** : només si vols exposar AnsibleForms a través d'un ingress

---

## 1. Obtén els values del chart

Obtén els values predeterminats del chart en un fitxer propi, des del repositori del chart o des del registre OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repositori de charts</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Registre OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

No cal afegir cap repositori: el chart es baixa del GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Configura l'emmagatzematge

Tant AnsibleForms com MySQL desen les seves dades en un volum persistent. Defineix la StorageClass i la mida de cadascun:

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

Un `className` buit fa servir la StorageClass predeterminada del clúster. El mode d'accés per defecte és `ReadWriteMany`, que moltes classes d'emmagatzematge no ofereixen; `ReadWriteOnce` va bé amb una sola rèplica. Per a PersistentVolumes creats prèviament, consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart.

---

## 3. Defineix les credencials

AnsibleForms necessita un compte d'administrador, una contrasenya de la base de dades i un `ENCRYPTION_SECRET`, la clau que xifra les credencials desades a AnsibleForms. Per canviar aquesta clau més endavant, posa a [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) l'antiga durant un inici: aleshores cada secret desat es torna a xifrar amb la clau nova. Proporciona-les d'una d'aquestes tres maneres:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">Al fitxer de values</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Generades pel chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret existent</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Defineix-les a `my_values.yaml`. El chart les desa en un Secret anomenat `<release>-secrets`:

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

Deixa que el chart generi el que no proporcionis, en la primera instal·lació. Després conserva els mateixos valors a cada actualització:

```bash
--set secrets.generate=true
```

Això no funciona amb Argo CD ni amb Flux, que renderitzen el chart sense accés al clúster. El Secret generat sobreviu a `helm uninstall`; fes-ne una còpia de seguretat, perquè `ENCRYPTION_SECRET` no es pot recuperar.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Fes que el chart apunti a un Secret que gestiones tu, per exemple amb External Secrets, Sealed Secrets o SOPS. Aleshores el chart no en crea cap:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

El Secret ha de contenir `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` i `ADMIN_PASSWORD`.

</div>
</div>

---

## 4. Tria la imatge de l'RTE

AnsibleForms 7 no executa cap playbook per si mateix: ho fa un runner (consulta [Com s'executa una tasca](../run/)). El chart n'executa un com un segon contenidor al pod del servidor (`containers.rte`) i el registra com a runner predeterminat `rte`, així que els formularis de playbook funcionen sense cap configuració. Des de la 7.3.0 l'aplicació el truca a `127.0.0.1` i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)): el runner no rep cap configuració de la base de dades ni cap clau de xifratge. El config seed del chart declara una credencial de tipus AnsibleForms amb el token i aquesta adreça, i el runner, en mode inbound, que s'hi autentica. Aquest runner és el [runner d'AnsibleForms](../rte/runner/), escrit en Go, que executa cada tasca en un pod propi, al namespace de la release i a partir de la imatge d'un entorn d'execució, `containers.rte.image`, i l'elimina quan la tasca acaba. L'aplicació envia els fitxers de la tasca pel socket, així que cada tasca comença en un contenidor net i no necessita cap volum compartit. El chart afegeix el ServiceAccount, el Role i el RoleBinding que necessita el Runner (consulta [El runner a Kubernetes](../rte/runner/kubernetes.html#with-helm)), i només el contenidor del runner rep el seu token, mai l'aplicació.

La imatge predeterminada, `ghcr.io/ansibleforms/ansibleforms-rte-full`, conté ansible amb les seves col·leccions i les biblioteques de Python que tenia la imatge de la 6.5. Per tenir-ne més, o menys, construeix-ne una de pròpia sobre una de les tres capes de l'RTE (`ansibleforms-rte-base`, `-rte-core` o `-rte-full`, consulta [Les imatges de l'RTE](../rte/images.html)) i fes que el chart hi apunti:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # la imatge que executen els pods de les tasques
    podPerJob:
      enabled: true                             # false: el runner de Node, cada tasca al seu contenidor
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Els volums a les tasques.** El pod d'una tasca no munta cap volum tret que `containers.rte.podPerJob.mounts` n'indiqui un: el seu playbook veu els fitxers que porta la tasca (el playbook, el seu repositori, el seu inventari) i el que conté la seva imatge. Cada entrada dona al pod de cada tasca un camí del contenidor del runner, només de lectura tret que porti `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # al contenidor del runner
          mountPath: /home/node/.ssh         # al pod de cada tasca
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

El camí és en un dels volums del contenidor del runner: el de l'aplicació, a `/app/dist/persistent` i `/home/node/.ssh`, o un Secret o un ConfigMap d'`extraVolumes` muntat amb `containers.rte.extraVolumeMounts`. Un claim que només és `ReadWriteOnce` fixa el pod de cada tasca al node del pod del runner; amb `ReadWriteMany` es poden executar a qualsevol node.

**Ubicar les tasques.** A partir del Runner 7.10.0, `containers.rte.podPerJob` accepta `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` i `resources` per als pods de les tasques, com `containers.server` els accepta per al pod del servidor, on `resources` dimensiona el contenidor de l'aplicació (el del runner és `containers.rte.resources`). Els `resources` de les tasques van als dos contenidors d'una tasca, el de la tasca i el seu init container `agent`; sense ells no demanen res, i un LimitRange de l'espai de noms els dona els seus valors per defecte. Un valor de `nodeSelector` és una cadena: posa un nombre o un booleà entre cometes, com `zone: '01'`:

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

Un claim `ReadWriteOnce` a `mounts` encara fixa les tasques al node del runner, que llavors també ha de complir aquests valors (consulta [Ubicar els pods de les tasques](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**El runner de Node.** `containers.rte.podPerJob.enabled: false` executa el [runner de Node](../rte/run.html) des de la mateixa imatge `containers.rte.image`, exactament com abans: cada tasca s'executa al seu propi contenidor, sobre el volum de l'aplicació, i el chart no renderitza cap ServiceAccount, Role ni RoleBinding.

**Actualitzar des del runner de Node.** Un chart fins a la 7.8.0 executava el runner de Node. Ara les tasques s'executen en pods propis en lloc de fer-ho al contenidor del runner sobre el volum de l'aplicació. Un playbook que llegia fitxers d'aquest volum fora del seu repositori, com la clau SSH a `/home/node/.ssh` o fitxers de vars sota `/app/dist/persistent`, necessita aquests fitxers al seu repositori o a la seva imatge, com a credencials del formulari, o llistats a `mounts`. Per conservar el runner de Node, defineix `containers.rte.podPerJob.enabled: false` abans d'actualitzar a aquesta versió.

El token entre l'aplicació i el runner, i la clau que signa les sessions, es generen en la primera instal·lació al Secret `<release>-keys` i es conserven a cada actualització. Amb un config seed propi, afegeix-hi aquesta credencial i aquest runner: les notes que mostra Helm després de la instal·lació expliquen com fer-ho (consulta el [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart).

---

## 5. Instal·la el chart

Instal·la el chart al seu propi namespace amb els teus values:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Amb el registre OCI, fes servir `oci://ghcr.io/ansibleforms/charts/ansibleforms` com a chart. En qualsevol cosa que s'executi de manera desatesa, fixa la versió del chart amb `--version`, perquè mai no s'instal·li una versió nova tota sola.

---

## 6. Comprova la instal·lació

El chart inclou una prova que comprova tant el servidor web com la connexió a la base de dades:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

La prova acaba amb `OK` quan AnsibleForms respon i la seva base de dades accepta connexions.

---

## 7. Obre AnsibleForms

Com arribes a AnsibleForms depèn de com s'exposa el servidor:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Amb el servei `ClusterIP` predeterminat i sense ingress, no s'exposa res fora del clúster. Redirigeix un port local per fer-hi un cop d'ull:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Després obre `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Defineix `services.server.type: LoadBalancer` (opcionalment amb una adreça fixa a `services.server.loadbalancer.ip`), i després espera que el servei obtingui la seva adreça:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Activa l'ingress i defineix el nom d'amfitrió que encamina cap al teu controlador d'ingress:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart explica el TLS darrere d'un ingress, inclòs el paràmetre del backend que necessita HTTPS al servidor.

</div>
</div>

---

## 8. Inicia sessió

Inicia sessió amb l'usuari administrador, `admin` per defecte. Per llegir la contrasenya del Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Amb `secrets.existingSecret`, llegeix-la del teu propi Secret.

---

## Un Runner a Kubernetes

Amb `runner.enabled`, el chart només instal·la un runner: un Runner per a un AnsibleForms instal·lat en un altre lloc, en un altre namespace, un altre clúster o en una VM. Truca a l'aplicació i hi manté un WebSocket obert (`RTE_MODE=outbound`, consulta [Modes](../rte/modes.html)), així que no necessita cap base de dades, cap clau de xifratge ni cap port entrant. No renderitza ni aplicació, ni MySQL, ni Service, ni Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valor | Què fa |
|---|---|
| `runner.enabled` | Instal·la només el Runner: sense aplicació, sense MySQL, sense Service, sense Ingress |
| `runner.appUrl` | L'adreça de l'aplicació tal com l'obre la gent, amb el seu `BASE_URL` si n'hi ha. Obligatori |
| `runner.name` | El nom de runner amb què s'uneix (`RTE_NAME`). Buit: el nom de la release |
| `runner.joinToken` | Un [token d'unió](../runners/list.html#join-tokens) creat amb l'API de l'aplicació, que es llegeix en el primer inici per aprovar el Runner a l'instant |
| `runner.appTlsVerify` | `false` accepta el certificat autosignat de l'aplicació (`APP_TLS_VERIFY=0`), només dins d'una xarxa de confiança |
| `containers.rte.podPerJob.enabled` | `true` (el predeterminat) executa el [runner d'AnsibleForms](../rte/runner/), un pod per tasca; `false`, el runner de Node |

Sense token d'unió, el Runner demana unir-se i espera fins que un administrador l'aprova a **Connexions > Runners**. Un cop aprovat, s'autentica amb el seu propi `RTE_TOKEN`, desat al Secret `<release>-keys`: conserva aquest Secret amb la release. L' [instal·lador](installer.html#kubernetes) també instal·la aquest mode runner, quan tries el rol Runner i Kubernetes.

**Un pod per tasca.** Per defecte el pod executa el runner d'AnsibleForms (`containers.rte.podPerJob.image`), com fa el pod del servidor: cada tasca s'executa en un pod propi a partir de `containers.rte.image`, i el pod del Runner només conserva la seva cua i la seva memòria cau dels fitxers de les tasques. Les tasques no munten cap volum tret que `containers.rte.podPerJob.mounts` n'indiqui un, i les ubica `containers.rte.podPerJob`, no `containers.server` (consulta [Ubicar els pods de les tasques](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` executa en canvi el runner de Node, cada tasca al seu pod. Si véns del runner de Node, els fitxers dels seus playbooks necessiten la mateixa cura que per al [runner del pod del servidor](#4-choose-the-rte-image). Consulta [El runner a Kubernetes](../rte/runner/kubernetes.html#with-helm) per al Role i la resta.

---

## Un Builder a Kubernetes

Amb `builder.enabled`, el chart només instal·la el [builder RTE](../rte/builder.html), que construeix les imatges RTE que defineix un AnsibleForms instal·lat en un altre lloc, des de la 7.9.0, i les puja al seu registre. Truca a l'aplicació com ho fa un Runner i hi manté un WebSocket obert, així que no necessita cap base de dades, cap clau de xifratge ni cap port entrant, només la seva sortida cap a l'aplicació i cap als registres. El seu pod necessita un namespace al nivell **privileged** de Pod Security (consulta [Pod Security](#pod-security) més avall):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valor | Què fa |
|---|---|
| `builder.enabled` | Instal·la només el builder: sense aplicació, sense MySQL, sense runner, sense Service, sense Ingress |
| `builder.appUrl` | L'adreça de l'aplicació tal com l'obre la gent, amb el seu `BASE_URL` si n'hi ha (`CONTROLLER_URL`). Obligatori |
| `builder.name` | El nom de builder amb què s'uneix (`RTE_NAME`). Buit: el nom de la release |
| `builder.joinToken` | Un [token d'unió](../runners/list.html#join-tokens) creat amb l'API de l'aplicació, que es llegeix en el primer inici per aprovar el builder a l'instant |
| `builder.appTlsVerify` | `false` accepta el certificat autosignat de l'aplicació (`CONTROLLER_TLS_VERIFY=0`), només dins d'una xarxa de confiança |
| `builder.token`, `builder.existingTokenSecret` | El seu propi token, de 16 caràcters o més, o un Secret que el conté. Buit: generat una vegada i desat a `<release>-keys` |
| `builder.buildkitHost` | Un altre BuildKit amb què construir (`BUILDKIT_HOST`). Buit: el seu propi buildkitd rootless |
| `builder.image` | La imatge del builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: mantén-la a la versió de l'aplicació |
| `builder.resources` | La seva CPU i memòria: 500m i 1Gi sol·licitats, 4 CPU i 8Gi com a màxim, ja que les construccions s'executen a dins |
| `builder.storage` | El seu volum per a la seva cua, els fitxers de les seves construccions i la memòria cau de buildkitd: 50Gi, la classe predeterminada, `ReadWriteOnce` |
| `builder.env` | El seu entorn, com ara `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` o `LOG_LEVEL` |

Renderitza un Deployment, `<release>-builder`, amb una rèplica, el seu volum i el Secret `<release>-keys`. Amb `helm template`, Argo CD o Flux, defineix `builder.token` o `builder.existingTokenSecret`: allà el chart no pot tornar a llegir un token generat. `runner.enabled` i `builder.enabled` junts es rebutgen: instal·la un Runner i un builder com a dues releases. La [referència de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) llista la resta.

Sense token d'unió, el builder demana unir-se i espera fins que un administrador l'aprova a **Connexions > Builders**. Un cop aprovat, s'autentica amb el seu propi `RTE_TOKEN`: conserva el Secret `<release>-keys` amb la release. L'[instal·lador](installer.html#kubernetes) també instal·la aquest mode builder, quan tries el rol Builder i Kubernetes.

Per comprovar-lo, `kubectl logs deploy/<release>-builder` diu `dialing the controller at ...`, i el pod passa a Ready un cop l'aplicació l'ha acollit. `helm test` comprova que l'aplicació a `builder.appUrl` respon des del namespace del builder.

### Pod Security

El builder construeix amb un buildkitd rootless propi, que crea espais de noms d'usuari. El seu pod s'executa com a uid 1000, mai com a root i mai privilegiat, però amb aquests paràmetres:

| Paràmetre | Per què |
|---|---|
| `seccompProfile: Unconfined` | El perfil predeterminat rebutja l'espai de noms d'usuari que crea buildkitd |
| `appArmorProfile: Unconfined` | El perfil d'AppArmor del runtime rebutja els seus muntatges, als nodes amb AppArmor. Necessita Kubernetes 1.30 o posterior |
| `allowPrivilegeEscalation: true` | newuidmap i newgidmap només obtenen les seves capacitats de fitxer amb això |
| `capabilities: drop ALL, add SETUID SETGID` | Les dues capacitats d'aquestes capacitats de fitxer, cap altra |

Incompleixen els Pod Security Standards **baseline** i **restricted**, així que només un namespace a **privileged** admet el pod; en qualsevol altre, el seu ReplicaSet informa de `violates PodSecurity` i no s'inicia cap pod. Els nodes amb Ubuntu 23.10 o posterior també restringeixen els espais de noms d'usuari sense privilegis a través d'AppArmor: defineix `kernel.apparmor_restrict_unprivileged_userns=0` als nodes que executen el builder. Amb un `builder.buildkitHost` que indiqui un BuildKit on arriba, el builder no inicia cap buildkitd, i el seu pod s'executa tal com demana **restricted**.

---

## Desinstal·lació

`helm uninstall` elimina la release però en conserva les dades, perquè la mateixa release, instal·lada de nou, les torni a trobar:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Deixa tots els PersistentVolumeClaim que ha creat el chart, el Secret `<release>-keys` i el Secret `<release>-secrets` quan l'ha generat el chart (`secrets.generate`). Tornar a instal·lar la mateixa release al mateix namespace els recupera tal com són: la mateixa base de dades, la mateixa clau de xifratge i, per a un Runner o un builder, el mateix `RTE_TOKEN` amb què l'aplicació l'ha aprovat. Això és `keepOnUninstall`, activat per defecte; defineix-lo a `false` abans d'instal·lar i `helm uninstall` els elimina amb la resta.

Per eliminar el que s'ha conservat, quan estiguis segur que les dades poden desaparèixer:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Eliminar el namespace també elimina tot el que conté. Un volum amb una StorageClass de política de reclamació `Retain` es manté com a PersistentVolume després que el seu claim desaparegui: elimina'l amb `kubectl delete pv` si és el que vols.

---

## Passos següents

El [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) del chart explica la resta de la configuració:

* **La teva pròpia base de dades** : defineix `mysql.enabled: false` i fes que AnsibleForms apunti a un servidor MySQL existent
* **Formularis des de ConfigMaps** : proporciona la configuració base i els fitxers de formularis mitjançant ConfigMaps
* **HTTPS darrere d'un ingress**, recursos, ubicació als nodes i registres privats
* **El runner al costat de l'aplicació** : el seu token, un entorn d'execució propi, o cap

Per passar a una versió més nova, consulta [Actualitzar a Kubernetes](../upgrading/kubernetes.html).
