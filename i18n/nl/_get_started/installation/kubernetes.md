---
layout: default
title: Kubernetes
parent: Installatie
nav_order: 6
translated_from: ce2e5a366666b32b258ed5077149245586731727
---

# Kubernetes
{: .no_toc }

Installeer AnsibleForms en de bijbehorende MySQL-database met de Helm-chart
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

De Helm-chart deployt AnsibleForms met MySQL en de runner die zijn playbooks uitvoert (zie de [referentie van de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). Het [installatieprogramma](installer.html) installeert de chart ook, op basis van een paar vragen, en upgradet een release die het niet zelf heeft geïnstalleerd. Dezelfde chart installeert ook een losse Runner of Builder, voor een AnsibleForms dat elders draait (zie [Een Runner op Kubernetes](#a-runner-on-kubernetes) en [Een Builder op Kubernetes](#a-builder-on-kubernetes)).

---

## Vereisten

Voordat je begint, heb je nodig:

* **Kubernetes-cluster** : met `kubectl` zo geconfigureerd dat het het cluster bereikt
* **Helm 3** : om de chart te installeren en te upgraden
* **Opslag** : een StorageClass voor dynamische provisioning, of vooraf aangemaakte PersistentVolumes
* **Ingress-controller** : alleen als je AnsibleForms via een ingress wilt aanbieden

---

## 1. Haal de chartwaarden op

Haal de standaardwaarden van de chart op in een eigen bestand, uit de chartrepository of uit de OCI-registry:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Chartrepository</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">OCI-registry</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

Geen repository om toe te voegen: de chart wordt uit de GitHub Container Registry gehaald.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Configureer de opslag

Zowel AnsibleForms als MySQL slaan hun gegevens op een persistent volume op. Stel voor elk de StorageClass en de grootte in:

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

Een lege `className` gebruikt de standaard-StorageClass van het cluster. De toegangsmodus is standaard `ReadWriteMany`, wat veel storage-klassen niet bieden; `ReadWriteOnce` is prima met één replica. Voor vooraf aangemaakte PersistentVolumes, zie de [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) van de chart.

---

## 3. Stel de inloggegevens in

AnsibleForms heeft een beheerdersaccount nodig, een databasewachtwoord en een `ENCRYPTION_SECRET`, de sleutel die de referenties versleutelt die in AnsibleForms zijn opgeslagen. Om die sleutel later te wijzigen, zet je [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) voor één start op de oude: elk opgeslagen secret wordt dan opnieuw versleuteld met de nieuwe sleutel. Lever ze op een van drie manieren aan:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">In het valuesbestand</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Gegenereerd door de chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Bestaande Secret</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Zet ze in `my_values.yaml`. De chart bewaart ze in een Secret met de naam `<release>-secrets`:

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

Laat de chart bij de eerste installatie genereren wat je niet aanlevert. Hij behoudt daarna bij elke upgrade dezelfde waarden:

```bash
--set secrets.generate=true
```

Dit werkt niet met Argo CD of Flux, die de chart renderen zonder toegang tot het cluster. De gegenereerde Secret overleeft `helm uninstall`; maak er een back-up van, want `ENCRYPTION_SECRET` is niet te herstellen.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Laat de chart wijzen naar een Secret die je zelf beheert, bijvoorbeeld met External Secrets, Sealed Secrets of SOPS. De chart maakt er dan geen aan:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

De Secret moet `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` en `ADMIN_PASSWORD` bevatten.

</div>
</div>

---

## 4. Kies de EE-image

AnsibleForms 7 voert zelf geen playbook uit: dat doet een runner (zie [Hoe een job draait](../run/)). De chart draait er een als tweede container in de serverpod (`containers.rte`) en registreert hem als de standaardrunner `rte`, zodat playbookformulieren zonder enige instelling werken. Sinds 7.3.0 belt de app hem aan op `127.0.0.1` en houdt één WebSocket open (`RTE_MODE=inbound`, zie [Modi](../rte/modes.html)): de runner krijgt dus geen database-instellingen en ook geen versleutelingssleutel. De config seed van de chart declareert een referentie van het type AnsibleForms met het token en dat adres, en de runner, modus inbound, die zich daarmee bij de app aanmeldt. Die runner is de [AnsibleForms-runner](../rte/runner/), geschreven in Go, die elke job in een eigen pod draait, in de namespace van de release en vanuit de image van een uitvoeringsomgeving, `containers.rte.image`, en die pod verwijdert zodra de job klaar is. De app stuurt de bestanden van de job over de socket, dus elke job start in een schone container en heeft geen gedeeld volume nodig. De chart voegt de ServiceAccount, Role en RoleBinding toe die de Runner nodig heeft (zie [De runner op Kubernetes](../rte/runner/kubernetes.html#with-helm)), en alleen de container van de runner krijgt hun token, nooit de app.

De standaardimage, `ghcr.io/ansibleforms/ansibleforms-rte-full`, bevat ansible met de bijbehorende collections en de Python-bibliotheken die de 6.5-image had. Wil je meer, of minder, bouw dan je eigen image op een van de drie RTE-lagen (`ansibleforms-rte-base`, `-rte-core` of `-rte-full`, zie [De EE-images](../rte/images.html)) en laat de chart ernaar wijzen:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # de image die de pods van de jobs draaien
    podPerJob:
      enabled: true                             # false: de Node-runner, elke job in zijn container
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**De volumes in de jobs.** De pod van een job koppelt geen volume, tenzij `containers.rte.podPerJob.mounts` er een noemt: zijn playbook ziet de bestanden die de job meebrengt (het playbook, zijn repository, zijn inventory) en wat zijn image bevat. Elke regel geeft de pod van elke job een pad van de container van de runner, alleen-lezen tenzij `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in de container van de runner
          mountPath: /home/node/.ssh         # in de pod van elke job
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

Het pad ligt op een van de volumes van de container van de runner: dat van de app, op `/app/dist/persistent` en `/home/node/.ssh`, of een Secret of ConfigMap van `extraVolumes` gekoppeld met `containers.rte.extraVolumeMounts`. Een claim die alleen `ReadWriteOnce` is, pint de pod van elke job vast op de node van de pod van de runner; met `ReadWriteMany` kunnen ze op elke node draaien.

**De jobs plaatsen.** Vanaf Runner 7.10.0 neemt `containers.rte.podPerJob` `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` en `resources` voor de pods van de jobs, zoals `containers.server` ze neemt voor de serverpod, waar `resources` de grootte van de container van de app bepaalt (die van de runner is `containers.rte.resources`). De `resources` van de jobs gelden voor beide containers van een job, die van de job en zijn init container `agent`; zonder ze vragen ze niets, en een LimitRange van de namespace geeft ze zijn standaardwaarden. Een waarde van `nodeSelector` is een string: zet een getal of een boolean tussen aanhalingstekens, zoals `zone: '01'`:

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

Een claim `ReadWriteOnce` in `mounts` pint de jobs nog steeds vast op de node van de runner, die dan ook hieraan moet voldoen (zie [De pods van de jobs plaatsen](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**De Node-runner.** `containers.rte.podPerJob.enabled: false` draait de [Node-runner](../rte/run.html) vanuit `containers.rte.image` zelf, precies zoals voorheen: elke job draait in zijn eigen container, op het volume van de app, en de chart rendert geen ServiceAccount, Role of RoleBinding.

**Upgraden vanaf de Node-runner.** Een chart tot en met 7.8.0 draaide nog de Node-runner. De jobs draaien nu in een eigen pod in plaats van in de container van de runner op het volume van de app. Een playbook dat bestanden van dat volume las buiten zijn repository, zoals de SSH-sleutel in `/home/node/.ssh` of varsbestanden onder `/app/dist/persistent`, heeft die bestanden nodig in zijn repository of zijn image, als de referenties van het formulier, of vermeld in `mounts`. Om de Node-runner te houden, zet je `containers.rte.podPerJob.enabled: false` voordat je naar deze release upgradet.

Het token tussen de app en de runner, en de sleutel die de sessies ondertekent, worden bij de eerste installatie gegenereerd in de Secret `<release>-keys` en bij elke upgrade behouden. Met een eigen config seed voeg je die referentie en runner daaraan toe: de notes die Helm na de installatie toont laten zien hoe (zie de [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) van de chart).

---

## 5. Installeer de chart

Installeer de chart in een eigen namespace met je waarden:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Met de OCI-registry gebruik je `oci://ghcr.io/ansibleforms/charts/ansibleforms` als chart. In alles wat zonder toezicht draait, pin je de chartversie met `--version`, zodat er nooit vanzelf een nieuwe release wordt geïnstalleerd.

---

## 6. Controleer de installatie

De chart bevat een test die zowel de webserver als de databaseverbinding controleert:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

De test eindigt met `OK` als AnsibleForms antwoordt en de database verbindingen accepteert.

---

## 7. Open AnsibleForms

Hoe je AnsibleForms bereikt, hangt af van hoe de server wordt aangeboden:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Met de standaardservice `ClusterIP` en zonder ingress wordt niets buiten het cluster aangeboden. Forward een lokale poort om even te kijken:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Open daarna `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Zet `services.server.type: LoadBalancer` (eventueel met een vast adres in `services.server.loadbalancer.ip`), en wacht tot de service zijn adres krijgt:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Schakel de ingress in en stel de hostnaam in die naar je ingress-controller routeert:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

De [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) van de chart behandelt TLS achter een ingress, inclusief de backend-instelling die HTTPS op de server nodig heeft.

</div>
</div>

---

## 8. Meld je aan

Meld je aan als de beheerder, standaard `admin`. Zo lees je het wachtwoord uit de Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Met `secrets.existingSecret` lees je het in plaats daarvan uit je eigen Secret.

---

## Een Runner op Kubernetes

Met `runner.enabled` installeert de chart alleen een runner: een Runner voor een AnsibleForms dat elders is geïnstalleerd, in een andere namespace, een ander cluster of op een VM. Hij belt de app aan en houdt één WebSocket open (`RTE_MODE=outbound`, zie [Modi](../rte/modes.html)), dus hij heeft geen database, geen versleutelingssleutel en geen inkomende poort nodig. Hij rendert geen app, geen MySQL, geen Service en geen Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Waarde | Wat het doet |
|---|---|
| `runner.enabled` | Installeert alleen de Runner: geen app, geen MySQL, geen Service, geen Ingress |
| `runner.appUrl` | Het adres van de app zoals mensen het openen, met de eventuele `BASE_URL`. Verplicht |
| `runner.name` | De runnernaam waarmee hij aansluit (`RTE_NAME`). Leeg: de naam van de release |
| `runner.joinToken` | Een [jointoken](../runners/list.html#join-tokens) gemaakt met de API van de app, gelezen bij de eerste start om de Runner meteen goed te keuren |
| `runner.appTlsVerify` | `false` accepteert het zelfondertekende certificaat van de app (`APP_TLS_VERIFY=0`), alleen binnen één vertrouwd netwerk |
| `containers.rte.podPerJob.enabled` | `true` (de standaard) voert de [AnsibleForms-runner](../rte/runner/) uit, een pod per job; `false` de Node-runner |

Zonder jointoken vraagt de Runner om aan te sluiten en wacht hij tot een beheerder hem goedkeurt onder **Verbindingen > Runners**. Eenmaal goedgekeurd meldt hij zich aan met zijn eigen `RTE_TOKEN`, bewaard in de Secret `<release>-keys`: bewaar die Secret samen met de release. Het [installatieprogramma](installer.html#kubernetes) installeert deze runnermodus ook, als je de rol Runner en Kubernetes kiest.

**Een pod per job.** Standaard voert de pod de AnsibleForms-runner uit (`containers.rte.podPerJob.image`), zoals de serverpod: elke job draait in een eigen pod uit `containers.rte.image`, en de eigen pod van de Runner houdt alleen zijn spool en zijn cache van de bestanden van de jobs. De jobs koppelen geen volume, tenzij `containers.rte.podPerJob.mounts` er een noemt, en worden geplaatst door `containers.rte.podPerJob`, niet door `containers.server` (zie [De pods van de jobs plaatsen](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` draait in plaats daarvan de Node-runner, elke job in zijn pod. Kom je van de Node-runner, dan vragen de bestanden van zijn playbooks dezelfde zorg als bij [de runner van de serverpod](#4-choose-the-ee-image). Zie [De runner op Kubernetes](../rte/runner/kubernetes.html#with-helm) voor de Role en de rest.

---

## Een Builder op Kubernetes

Met `builder.enabled` installeert de chart alleen de [RTE-builder](../rte/builder.html), die de EE-images bouwt die een AnsibleForms dat elders is geïnstalleerd definieert, vanaf 7.9.0, en ze naar hun registry pusht. Hij belt de app aan zoals een Runner en houdt één WebSocket open, dus hij heeft geen database, geen versleutelingssleutel en geen inkomende poort nodig, alleen zijn weg naar buiten naar de app en de registries. Zijn pod heeft een namespace op het Pod Security-niveau **privileged** nodig (zie [Pod Security](#pod-security) hieronder):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Waarde | Wat het doet |
|---|---|
| `builder.enabled` | Installeert alleen de builder: geen app, geen MySQL, geen runner, geen Service, geen Ingress |
| `builder.appUrl` | Het adres van de app zoals mensen het openen, met de eventuele `BASE_URL` (`CONTROLLER_URL`). Verplicht |
| `builder.name` | De buildernaam waarmee hij aansluit (`RTE_NAME`). Leeg: de naam van de release |
| `builder.joinToken` | Een [jointoken](../runners/list.html#join-tokens) gemaakt met de API van de app, gelezen bij de eerste start om de builder meteen goed te keuren |
| `builder.appTlsVerify` | `false` accepteert het zelfondertekende certificaat van de app (`CONTROLLER_TLS_VERIFY=0`), alleen binnen één vertrouwd netwerk |
| `builder.token`, `builder.existingTokenSecret` | Zijn eigen token, 16 tekens of meer, of een Secret die het bevat. Leeg: één keer gegenereerd en bewaard in `<release>-keys` |
| `builder.buildkitHost` | Een andere BuildKit om mee te bouwen (`BUILDKIT_HOST`). Leeg: zijn eigen rootless buildkitd |
| `builder.image` | De image van de builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: houd hem op de release van de app |
| `builder.resources` | Zijn CPU en geheugen: 500m en 1Gi gevraagd, hoogstens 4 CPU's en 8Gi, omdat de builds erin draaien |
| `builder.storage` | Zijn volume voor zijn spool, de bestanden van zijn builds en de cache van buildkitd: 50Gi, de standaardklasse, `ReadWriteOnce` |
| `builder.env` | Zijn omgeving, zoals `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` of `LOG_LEVEL` |

Hij rendert één Deployment, `<release>-builder`, met één replica, zijn volume en de Secret `<release>-keys`. Zet onder `helm template`, Argo CD of Flux `builder.token` of `builder.existingTokenSecret`: de chart kan daar een gegenereerd token niet teruglezen. `runner.enabled` en `builder.enabled` worden samen geweigerd: installeer een Runner en een builder als twee releases. De [referentie van de values](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) noemt de rest.

Zonder jointoken vraagt de builder om aan te sluiten en wacht hij tot een beheerder hem goedkeurt onder **Verbindingen > Builders**. Eenmaal goedgekeurd meldt hij zich aan met zijn eigen `RTE_TOKEN`: bewaar de Secret `<release>-keys` samen met de release. Het [installatieprogramma](installer.html#kubernetes) installeert deze buildermodus ook, als je de rol Builder en Kubernetes kiest.

Om hem te controleren zegt `kubectl logs deploy/<release>-builder` `dialing the controller at ...`, en de pod wordt Ready zodra de app hem verwelkomd heeft. `helm test` controleert dat de app op `builder.appUrl` antwoordt vanuit de namespace van de builder.

### Pod Security

De builder bouwt met een eigen rootless buildkitd, die user namespaces maakt. Zijn pod draait als uid 1000, nooit als root en nooit privileged, maar met deze instellingen:

| Instelling | Waarom |
|---|---|
| `seccompProfile: Unconfined` | Het standaardprofiel weigert de user namespace die buildkitd maakt |
| `appArmorProfile: Unconfined` | Het AppArmor-profiel van de runtime weigert zijn mounts, op nodes met AppArmor. Vereist Kubernetes 1.30 of later |
| `allowPrivilegeEscalation: true` | newuidmap en newgidmap krijgen hun file capabilities alleen hiermee |
| `capabilities: drop ALL, add SETUID SETGID` | De twee capabilities van die file capabilities, geen andere |

Ze breken de Pod Security Standards **baseline** en **restricted**, dus alleen een namespace op **privileged** laat de pod toe; elders meldt zijn ReplicaSet `violates PodSecurity` en start er geen pod. Nodes op Ubuntu 23.10 of later beperken ook unprivileged user namespaces via AppArmor: zet `kernel.apparmor_restrict_unprivileged_userns=0` op de nodes die de builder draaien. Als `builder.buildkitHost` in plaats daarvan een BuildKit noemt die hij bereikt, start de builder geen buildkitd, en draait zijn pod zoals **restricted** vraagt.

---

## Deïnstalleren

`helm uninstall` verwijdert de release maar behoudt zijn gegevens, zodat dezelfde release ze terugvindt als je hem opnieuw installeert:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Hij laat elke PersistentVolumeClaim staan die de chart heeft gemaakt, de Secret `<release>-keys`, en de Secret `<release>-secrets` als de chart die heeft gegenereerd (`secrets.generate`). Installeer je dezelfde release opnieuw in dezelfde namespace, dan neemt hij ze terug precies zoals ze waren: dezelfde database, dezelfde versleutelingssleutel, en voor een Runner of een builder hetzelfde `RTE_TOKEN` waarmee de app hem heeft goedgekeurd. Dit is `keepOnUninstall`, standaard aan; zet het op `false` voordat je installeert, en `helm uninstall` verwijdert ze dan samen met de rest van de release.

Om te verwijderen wat bewaard is, zodra je zeker weet dat de gegevens weg mogen:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Wie de namespace verwijdert, verwijdert ook alles erin. Een volume waarvan de StorageClass de reclaim policy `Retain` heeft, blijft als PersistentVolume bestaan nadat zijn claim weg is: verwijder het met `kubectl delete pv` als je dat wilt.

---

## Volgende stappen

De [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) van de chart behandelt de rest van de configuratie:

* **Je eigen database** : zet `mysql.enabled: false` en laat AnsibleForms naar een bestaande MySQL-server wijzen
* **Formulieren uit ConfigMaps** : lever de basisconfiguratie en de formulierbestanden aan via ConfigMaps
* **HTTPS achter een ingress**, resources, plaatsing op nodes en private registries
* **De runner naast de app** : het token, een eigen uitvoeringsomgeving, of helemaal geen

Om naar een nieuwere release te gaan, zie [Upgraden op Kubernetes](../upgrading/kubernetes.html).
