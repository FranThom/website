---
layout: default
title: Kubernetes
parent: Runner AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# Runner na Kubernetesie
{: .no_toc }

Uruchom Runnera w klastrze, każde zadanie we własnym podzie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Jak działa

Na Kubernetesie każde zadanie jest podem w przestrzeni nazw Runnera albo w tej, którą wskazuje `RTE_NAMESPACE`. Runner tworzy pod zadania przez API Kubernetesa, zapisuje zadanie na stdin poda i czyta linie zadania z jego logu. Kontener init kopiuje binarkę Runnera z jego własnego obrazu (`RTE_RUNNER_IMAGE`, domyślnie obraz Runnera w jego własnej wersji), a kontener zadania, z `RTE_IMAGE`, ją uruchamia. W podzie Runner wybiera silnik `kubernetes` bez `RTE_ENGINE`.

Od Runnera 7.10.0 wstrzymanie lub wznowienie też trafia na stdin poda, który pod trzyma otwarty; nie potrzeba żadnego nowego uprawnienia. Zadanie uruchomione przez wcześniejszego Runnera zamknęło stdin swojego poda, więc po aktualizacji nie można go wstrzymać: działa dalej, a wstrzymanie trafia do logu.

Od Runnera 7.9.0 pody zadań spełniają standard Pod Security restricted: działają jako uid i gid 1000, nie jako root, z profilem seccomp `RuntimeDefault`, bez eskalacji uprawnień i z odrzuconymi wszystkimi capabilities. Przestrzeń nazw, która go wymusza, je przyjmuje.

---

## Z Helmem

Chart AnsibleForms domyślnie uruchamia Runnera, jako runner poda serwera i w swoim [trybie runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Wartość | Co robi |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (domyślnie) uruchamia Runnera, każde zadanie we własnym podzie; `false` runner Node |
| `containers.rte.podPerJob.image` | Obraz Runnera, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, w wersji aplikacji |
| `containers.rte.podPerJob.mounts` | Ścieżki wolumenów Runnera w podzie każdego zadania: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Gdzie działają pody zadań, jak wyjaśnia [Rozmieszczanie podów zadań](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Requests i limits kontenera zadania i jego kontenera init `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Jak długo attach poda zadania jest ponawiany i najdłuższe oczekiwanie między dwiema próbami, jak wyjaśnia [Zadanie na świeżo dodanym węźle](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | Obraz, który uruchamiają pody zadań, `RTE_IMAGE` Runnera |

Pełna instalacja, aplikacja z jej MySQL, uruchamia Runnera obok aplikacji w podzie serwera, bez dodatkowych ustawień:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Tryb runner instaluje tylko Runnera, który łączy się z aplikacją zainstalowaną gdzie indziej i do niej dołącza:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Każdy wpis `mounts` to jeden wpis `RTE_JOB_MOUNTS`, jak wyjaśnia [Wolumeny Runnera w zadaniach](#the-runners-volumes-in-the-jobs):

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

Chart dodaje ServiceAccount, `<release>-rte`, chyba że `containers.server.serviceAccountName` wskazuje jakiś, z [Role](#the-role) poniżej i jej RoleBinding. W podzie serwera token konta usługi dostaje tylko kontener Runnera, nigdy aplikacja. Pody zadań biorą `imagePullSecrets` wydania. [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) chartu zawiera resztę.

**Co to daje.** Każde zadanie startuje z czystego kontenera, a od 7.9.0 formularz może wskazać obraz, w którym działają jego zadania (`executionEnvironment`). Pod zadania nie montuje żadnego wolumenu, chyba że wymienia go `mounts`: jego playbook widzi pliki, które przynosi zadanie, i to, co zawiera jego obraz. Klucz SSH lub pliki vars z wolumenu docierają do niego przez `mounts` albo są w obrazie lub poświadczeniach formularza.

**Aktualizacja z runnera Node.** Chart do 7.8.0 uruchamiał runner Node, każde zadanie w jego kontenerze na wolumenie aplikacji. Playbook, który czytał pliki z tego wolumenu spoza swojego repozytorium, potrzebuje ich w swoim repozytorium lub obrazie albo wymienionych w `mounts`. Ustaw `containers.rte.podPerJob.enabled: false` przed aktualizacją, aby zachować runner Node.

---

## Role

Bez Helma zastosuj Role samodzielnie: konto usługi Runnera potrzebuje jej na podach przestrzeni nazw swoich zadań.

| Zasób | Czasowniki | Po co |
|---|---|---|
| `pods` | create, get, list, patch, delete | Utworzyć pod zadania, śledzić go, zatrzymać (obniżając jego termin), usunąć |
| `pods/log` | get | Czytać linie zadania |
| `pods/attach` | create, get | Zapisywać zadanie oraz jego wstrzymania i wznowienia na stdin poda |
| `persistentvolumeclaims` | get | Czytać tryby dostępu claimu, dla `RTE_JOB_MOUNTS` (własny pod czyta przez `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) tworzy konto usługi `af-runner`, tę Role i jej powiązanie. Zastosuj go w przestrzeni nazw Runnera i podów jego zadań:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## Pod Runnera

Bez Helma uruchom pod Runnera z `serviceAccountName: af-runner`, jego tokenem w sekrecie i stanem na wolumenie.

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

Claim `af-runner` tworzysz sam. Wolumen przechowuje spool i pamięć podręczną plików, więc zrestartowany Runner odnajduje pody swoich zadań i czyta dalej. Prywatne obrazy biorą `RTE_IMAGE_PULL_SECRETS`, nazwy sekretów pobierania obrazów zadań oddzielone przecinkami.

---

## Wolumeny Runnera w zadaniach

Od 7.9.0 `RTE_JOB_MOUNTS` daje podowi każdego zadania ścieżki własnych wolumenów Runnera, tak jak daje foldery hosta na [Dockerze](docker.html#host-folders-in-the-jobs). Przyjmuje te same wpisy `runner:job[:ro|rw]`, z pierwszą ścieżką na jednym z wolumenów poda Runnera. Pod każdego zadania montuje ten wolumen pod drugą ścieżką, z subPath dla folderu poniżej montowania Runnera, tylko do odczytu, chyba że `rw`. Podaj Runnerowi też nazwę jego poda:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner czyta swój pod (`POD_NAME`, w przeciwnym razie nazwę hosta) i claimy swoich wolumenów raz, przy pierwszym zadaniu. Wolumen może być persistentVolumeClaim, sekretem lub configMapą, a od niego zależy, co dostaje pod każdego zadania:

| Wolumen | Co dostaje pod zadania |
|---|---|
| Claim tylko `ReadWriteOnce` | Claim, z podem przypiętym do węzła Runnera przez wymaganą node affinity |
| Claim `ReadWriteMany` lub `ReadOnlyMany` | Claim, na dowolnym węźle |
| Sekret lub configMapa | Ten sam sekret lub configMapę, tak jak ma je pod Runnera |

`fsGroup` Runnera trafia razem z nimi do podów zadań, więc ich pliki czytają się tak jak dla Runnera. Pod montuje tylko wolumeny swojej przestrzeni nazw, więc z `RTE_JOB_MOUNTS` pody zadań zostają w przestrzeni Runnera: Runner, którego `RTE_NAMESPACE` wskazuje inną, nie startuje.

Claimu `ReadWriteOncePod`, emptyDir, hostPath ani montowania z subPathExpr nie można współdzielić, a zadanie kończy się błędem i mówi dlaczego.

---

## Rozmieszczanie podów zadań

Od Runnera 7.10.0 pięć zmiennych rozmieszcza pody zadań i określa rozmiar ich kontenerów, tak jak robią to własne `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` i `resources` poda. Klasa priorytetu to zwykła nazwa, pozostałe zawierają pole Kubernetesa, które nazywają, jako JSON, i każda jest pomijana w podzie, gdy nie jest ustawiona:

| Zmienna | Pole poda |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, obiekt JSON z ciągami znaków |
| `RTE_JOB_TOLERATIONS` | `tolerations`, tablica JSON obiektów |
| `RTE_JOB_AFFINITY` | `affinity`, obiekt JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, zwykła nazwa |
| `RTE_JOB_RESOURCES` | `resources` kontenera zadania i jego kontenera init `agent`, obiekt JSON z `requests` i `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Wartość, która nie jest JSON-em o odpowiednim kształcie, lub ilość w `RTE_JOB_RESOURCES`, która nie jest poprawną ilością (`2 GB`), zatrzymuje Runnera przy starcie, z nazwą zmiennej. Pole, które Kubernetes odrzuca, kończy zadanie błędem, z komunikatem API. `RTE_JOB_RESOURCES` trafia też do kontenera init `agent`, by przestrzeń nazw, której ResourceQuota wymaga requests lub limits, przyjęła poda; bez niej kontenery zadania o nic nie proszą, a domyślne wartości daje im LimitRange przestrzeni nazw.

Claim ReadWriteOnce z `RTE_JOB_MOUNTS` nadal przypina pody zadań do węzła Runnera: węzeł jest dodawany do każdego wymaganego warunku węzła w `RTE_JOB_AFFINITY`. Węzeł Runnera musi wtedy spełniać node selector i affinity, a jego taints muszą być tolerowane: w przeciwnym razie pody zadań pozostają w stanie Pending, a każde zadanie kończy się błędem po 10 minutach z `it did not start in 10m0s`, a po nim z powodem podanym przez scheduler (`Unschedulable: 0/3 nodes are available: …`). Pod affinities i preferowane warunki węzła tej affinity pozostają bez zmian.

Z Helmem te same wartości znajdują się pod `containers.rte.podPerJob`, a chart zapisuje zmienne. Wartość `nodeSelector` to ciąg znaków: liczbę lub wartość logiczną ujmij w cudzysłów, jak `zone: '01'`:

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

`containers.server` nadal rozmieszcza własny pod Runnera, a `containers.rte.resources` określa rozmiar kontenera Runnera, nie zadań.

---

## Zadanie na świeżo dodanym węźle

Runner zapisuje zadanie na stdin jego poda przez attach API, który API przekazuje do kubeleta węzła. W klastrze, którego kubelety proszą API o swój certyfikat serwujący, jak na EKS, świeżo dodany węzeł (przez Karpentera lub cluster autoscaler) jest Ready i przyjmuje pody, zanim ten certyfikat zostanie zatwierdzony: do tego czasu API odpowiada na ten attach błędem 500, a zadanie kończyło się błędem `expected handshake response status code 101 but got 500`. Na EKS te certyfikaty zatwierdza sama płaszczyzna sterowania, często od 30 s do minuty po tym, jak węzeł o nie poprosi.

Od Runnera 7.11.0 attach, na który API odpowiada 5xx, jest ponawiany, najwyżej przez `RTE_JOB_ATTACH_RETRY_SECONDS` (domyślnie 120): oczekiwanie między dwiema próbami zaczyna się od sekundy i podwaja się, do `RTE_JOB_ATTACH_BACKOFF_SECONDS` (domyślnie 2), a ostatnia próba odbywa się na końcu tego czasu. Każda ponowna próba wysyła całe zadanie. Między dwiema próbami Runner czyta pod i rezygnuje, gdy kontener zadania lub jego pod się zakończył, podając jak; przerwanie od razu kończy ponawianie, a zadanie kończy się jako `aborted`. Po odpowiedzi poniżej 500 (404, poda już nie ma) lub braku odpowiedzi (błąd TLS lub sieci między Runnerem a API) attach nie jest ponawiany, a zadanie kończy się tym błędem, jak wcześniej. Wstrzymanie lub wznowienie, zapisywane na ten sam stdin, jest ponawiane w ten sam sposób.

Po upływie `RTE_JOB_ATTACH_RETRY_SECONDS` zadanie kończy się błędem z komunikatem API i liczbą prób, a jego pod jest usuwany. Runner zapisuje w logu komunikat przy pierwszej ponownej próbie oraz gdy attach otworzy się po kilku próbach, z czasem, jaki to zajęło, by według niego dostroić ustawienie. Tam, gdzie zatwierdzenie certyfikatów trwa dłużej, zwiększ obie wartości:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Każda z nich to całkowita liczba sekund, `RTE_JOB_ATTACH_RETRY_SECONDS` od 0 do 3600 (0 oznacza brak ponawiania), a `RTE_JOB_ATTACH_BACKOFF_SECONDS` od 1 do 60: inna wartość zatrzymuje Runnera przy starcie, z nazwą zmiennej; z Helmem odrzuca ją chart. W charcie są to `containers.rte.podPerJob.attachRetrySeconds` i `attachBackoffSeconds`; wartość pozostawiona pusta nie jest zapisywana i obowiązuje wartość domyślna Runnera:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
