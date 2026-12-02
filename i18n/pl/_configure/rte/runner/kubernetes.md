---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# RTE Runner na Kubernetesie
{: .no_toc }

Uruchom Runnera w klastrze, każde zadanie we własnym podzie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Jak działa

Na Kubernetesie każde zadanie jest podem w przestrzeni nazw Runnera albo w tej, którą wskazuje `RTE_NAMESPACE`.

Runner tworzy pod zadania przez API Kubernetesa, zapisuje zadanie na stdin poda i czyta linie zadania z jego logu.
Kontener init kopiuje binarkę Runnera z jego własnego obrazu (`RTE_RUNNER_IMAGE`, domyślnie obraz Runnera w jego własnej wersji),
a kontener zadania, z `RTE_IMAGE`, ją uruchamia. W podzie Runner wybiera silnik `kubernetes` bez `RTE_ENGINE`.

Od Runnera 7.10.0 wstrzymanie lub wznowienie też trafia na stdin poda, który pod trzyma otwarty; nie potrzeba żadnego nowego uprawnienia.
Zadanie uruchomione przez wcześniejszego Runnera zamknęło stdin swojego poda, więc po aktualizacji nie można go wstrzymać: działa dalej, a wstrzymanie trafia do logu.

Od Runnera 7.9.0 pody zadań spełniają standard Pod Security restricted: działają jako uid i gid 1000, nie jako root, z profilem seccomp
`RuntimeDefault`, bez eskalacji uprawnień i z odrzuconymi wszystkimi capabilities. Przestrzeń nazw, która go wymusza, je przyjmuje.

---

## Z Helmem

Chart AnsibleForms domyślnie uruchamia Runnera, jako RTE poda serwera i w swoim [trybie runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Wartość | Co robi |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (domyślnie) uruchamia RTE Runnera, każde zadanie we własnym podzie; `false` Node RTE |
| `containers.rte.podPerJob.image` | Obraz Runnera, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, w wersji aplikacji |
| `containers.rte.podPerJob.mounts` | Ścieżki wolumenów Runnera w podzie każdego zadania: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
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

Chart dodaje ServiceAccount, `<release>-rte`, chyba że `containers.server.serviceAccountName` wskazuje jakiś, z [Role](#the-role)
poniżej i jej RoleBinding. W podzie serwera token konta usługi dostaje tylko kontener Runnera, nigdy aplikacja. Pody
zadań biorą `imagePullSecrets` wydania. [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) chartu zawiera resztę.

**Co to daje.** Każde zadanie startuje z czystego kontenera, a od 7.9.0 formularz może wskazać obraz, w którym działają jego zadania
(`executionEnvironment`). Pod zadania nie montuje żadnego wolumenu, chyba że wymienia go `mounts`: jego playbook widzi pliki, które przynosi
zadanie, i to, co zawiera jego obraz. Klucz SSH lub pliki vars z wolumenu docierają do niego przez `mounts` albo są w obrazie lub poświadczeniach formularza.

**Aktualizacja z Node RTE.** Chart do 7.8.0 uruchamiał Node RTE, każde zadanie w jego kontenerze na wolumenie aplikacji. Playbook, który
czytał pliki z tego wolumenu spoza swojego repozytorium, potrzebuje ich w swoim repozytorium lub obrazie albo wymienionych w `mounts`. Ustaw
`containers.rte.podPerJob.enabled: false` przed aktualizacją, aby zachować Node RTE.

---

## Role

Bez Helma zastosuj Role samodzielnie: konto usługi Runnera potrzebuje jej na podach przestrzeni nazw swoich zadań.

| Zasób | Czasowniki | Po co |
|---|---|---|
| `pods` | create, get, list, patch, delete | Utworzyć pod zadania, śledzić go, zatrzymać (obniżając jego termin), usunąć |
| `pods/log` | get | Czytać linie zadania |
| `pods/attach` | create, get | Zapisywać zadanie oraz jego wstrzymania i wznowienia na stdin poda |
| `persistentvolumeclaims` | get | Czytać tryby dostępu claimu, dla `RTE_JOB_MOUNTS` (własny pod czyta przez `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) tworzy konto usługi
`af-runner`, tę Role i jej powiązanie. Zastosuj go w przestrzeni nazw Runnera i podów jego zadań:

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

Claim `af-runner` tworzysz sam. Wolumen przechowuje spool i pamięć podręczną plików, więc zrestartowany Runner odnajduje pody swoich zadań i czyta dalej.
Prywatne obrazy biorą `RTE_IMAGE_PULL_SECRETS`, nazwy sekretów pobierania obrazów zadań oddzielone przecinkami.

---

## Wolumeny Runnera w zadaniach

Od 7.9.0 `RTE_JOB_MOUNTS` daje podowi każdego zadania ścieżki własnych wolumenów Runnera, tak jak daje foldery hosta na [Dockerze](docker.html#host-folders-in-the-jobs).

Przyjmuje te same wpisy `runner:job[:ro|rw]`, z pierwszą ścieżką na jednym z wolumenów poda Runnera. Pod każdego zadania montuje ten wolumen pod
drugą ścieżką, z subPath dla folderu poniżej montowania Runnera, tylko do odczytu, chyba że `rw`. Podaj Runnerowi też nazwę jego poda:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

Runner czyta swój pod (`POD_NAME`, w przeciwnym razie nazwę hosta) i claimy swoich wolumenów raz, przy pierwszym zadaniu. Wolumen może być
persistentVolumeClaim, sekretem lub configMapą, a od niego zależy, co dostaje pod każdego zadania:

| Wolumen | Co dostaje pod zadania |
|---|---|
| Claim tylko `ReadWriteOnce` | Claim, z podem przypiętym do węzła Runnera przez wymaganą node affinity |
| Claim `ReadWriteMany` lub `ReadOnlyMany` | Claim, na dowolnym węźle |
| Sekret lub configMapa | Ten sam sekret lub configMapę, tak jak ma je pod Runnera |

`fsGroup` Runnera trafia razem z nimi do podów zadań, więc ich pliki czytają się tak jak dla Runnera. Pod montuje tylko wolumeny swojej
przestrzeni nazw, więc z `RTE_JOB_MOUNTS` pody zadań zostają w przestrzeni Runnera: Runner, którego `RTE_NAMESPACE` wskazuje inną, nie startuje.

Claimu `ReadWriteOncePod`, emptyDir, hostPath ani montowania z subPathExpr nie można współdzielić, a zadanie kończy się błędem i mówi dlaczego.
