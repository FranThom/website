---
layout: default
title: Kubernetes
parent: Instalacja
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Zainstaluj AnsibleForms i jego bazę danych MySQL za pomocą chartu Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Chart Helm wdraża AnsibleForms z MySQL i runnerem, który uruchamia jego playbooki (zobacz [opis wartości](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). [Instalator](installer.html) również instaluje chart, na podstawie kilku pytań, i aktualizuje wydanie, którego sam nie zainstalował. Ten sam chart instaluje też samodzielny Runner lub Builder, dla AnsibleForms działającego gdzie indziej (zobacz [Runner na Kubernetes](#a-runner-on-kubernetes) i [Builder na Kubernetes](#a-builder-on-kubernetes)).

---

## Wymagania wstępne

Zanim zaczniesz, potrzebujesz:

* **Klastra Kubernetes** : ze skonfigurowanym `kubectl`, który ma do niego dostęp
* **Helm 3** : do instalowania i aktualizowania chartu
* **Pamięci masowej** : StorageClass do dynamicznego przydzielania lub wcześniej utworzonych PersistentVolumes
* **Kontrolera ingress** : tylko jeśli chcesz udostępnić AnsibleForms przez ingress

---

## 1. Pobranie wartości chartu

Pobierz domyślne wartości chartu do własnego pliku, z repozytorium chartów lub z rejestru OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repozytorium chartów</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Rejestr OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

Nie trzeba dodawać repozytorium: chart jest pobierany z GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Konfiguracja pamięci masowej

Zarówno AnsibleForms, jak i MySQL przechowują dane na wolumenie trwałym. Ustaw StorageClass i rozmiar każdego z nich:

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

Pusty `className` używa domyślnej StorageClass klastra. Tryb dostępu ma domyślnie wartość `ReadWriteMany`, której wiele klas pamięci masowej nie oferuje; `ReadWriteOnce` wystarcza przy jednej replice. W przypadku wcześniej utworzonych PersistentVolumes zobacz [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) chartu.

---

## 3. Ustawienie poświadczeń

AnsibleForms potrzebuje konta administratora, hasła do bazy danych i `ENCRYPTION_SECRET`, klucza, który szyfruje poświadczenia przechowywane w AnsibleForms. Aby później zmienić ten klucz, ustaw [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) na stary klucz na czas jednego uruchomienia: każdy zapisany sekret zostanie wtedy ponownie zaszyfrowany nowym kluczem. Podaj je na jeden z trzech sposobów:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">W pliku wartości</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Generowane przez chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Istniejący Secret</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Ustaw je w `my_values.yaml`. Chart przechowuje je w Secrecie o nazwie `<release>-secrets`:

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

Pozwól chartowi wygenerować przy pierwszej instalacji wszystko, czego nie podasz. Zachowuje te same wartości przy każdej kolejnej aktualizacji:

```bash
--set secrets.generate=true
```

Nie działa to z Argo CD ani Flux, które renderują chart bez dostępu do klastra. Wygenerowany Secret przetrwa `helm uninstall`; zrób jego kopię zapasową, bo `ENCRYPTION_SECRET` nie da się odzyskać.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Wskaż chartowi Secret, którym zarządzasz, na przykład za pomocą External Secrets, Sealed Secrets lub SOPS. Chart nie tworzy wtedy żadnego:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

Secret musi zawierać `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` i `ADMIN_PASSWORD`.

</div>
</div>

---

## 4. Wybór obrazu RTE

AnsibleForms 7 sam nie uruchamia żadnego playbooka: robi to runner (zobacz [Jak przebiega zadanie](../run/)). Chart uruchamia jeden jako drugi kontener w podzie serwera (`containers.rte`) i rejestruje go jako domyślny runner `rte`, więc formularze playbooków działają bez żadnej konfiguracji. Od wersji 7.3.0 aplikacja łączy się z nim pod `127.0.0.1` i utrzymuje otwarty jeden WebSocket (`RTE_MODE=inbound`, zobacz [Tryby](../rte/modes.html)): runner nie dostaje ustawień bazy danych ani klucza szyfrowania. Config seed chartu deklaruje poświadczenie typu AnsibleForms z tokenem i tym adresem oraz runner, w trybie inbound, który się nim loguje. Tym runnerem jest [runner AnsibleForms](../rte/runner/), napisany w Go, który uruchamia każde zadanie we własnym podzie, w przestrzeni nazw wydania i z obrazu środowiska uruchomieniowego, `containers.rte.image`, usuwanym po zakończeniu zadania. Aplikacja wysyła pliki zadania przez socket, więc każde zadanie startuje w czystym kontenerze i nie potrzebuje współdzielonego wolumenu. Chart dodaje ServiceAccount, Role i RoleBinding, których potrzebuje Runner (zobacz [Runner na Kubernetesie](../rte/runner/kubernetes.html#with-helm)), a ich token dostaje tylko kontener runnera, nigdy aplikacja.

Domyślny obraz, `ghcr.io/ansibleforms/ansibleforms-rte-full`, zawiera ansible z jego kolekcjami i biblioteki Pythona, które miał obraz 6.5. Jeśli potrzebujesz więcej lub mniej, zbuduj własny na jednej z trzech warstw RTE (`ansibleforms-rte-base`, `-rte-core` lub `-rte-full`, zobacz [Obrazy RTE](../rte/images.html)) i wskaż go chartowi:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # obraz, z którego działają pody zadań
    podPerJob:
      enabled: true                             # false: runner Node, każde zadanie w jego kontenerze
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Wolumeny w zadaniach.** Pod zadania nie montuje żadnego wolumenu, chyba że `containers.rte.podPerJob.mounts` jakiś wymienia: jego playbook widzi pliki, które zadanie przynosi (playbook, jego repozytorium, jego inwentarz), oraz to, co zawiera jego obraz. Każdy wpis daje podowi każdego zadania ścieżkę z kontenera runnera, tylko do odczytu, chyba że ma `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # w kontenerze runnera
          mountPath: /home/node/.ssh         # w podzie każdego zadania
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

Ścieżka leży na jednym z wolumenów kontenera runnera: wolumenie aplikacji, pod `/app/dist/persistent` i `/home/node/.ssh`, albo na Secrecie lub ConfigMap z `extraVolumes` zamontowanym przez `containers.rte.extraVolumeMounts`. Claim, który jest tylko `ReadWriteOnce`, przypina pod każdego zadania do węzła poda runnera; `ReadWriteMany` pozwala im działać na dowolnym węźle.

**Rozmieszczanie zadań.** Od Runnera 7.10.0 `containers.rte.podPerJob` przyjmuje `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` i `resources` dla podów zadań, tak jak `containers.server` przyjmuje je dla poda serwera, gdzie `resources` określa rozmiar kontenera aplikacji (kontenera runnera dotyczy `containers.rte.resources`). `resources` zadań trafiają do obu kontenerów zadania, kontenera zadania i jego kontenera init `agent`; bez nich o nic nie proszą, a domyślne wartości daje im LimitRange przestrzeni nazw. Wartość `nodeSelector` to ciąg znaków: liczbę lub wartość logiczną ujmij w cudzysłów, jak `zone: '01'`:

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

Claim `ReadWriteOnce` w `mounts` nadal przypina zadania do węzła runnera, który musi wtedy spełniać też te ustawienia (zobacz [Rozmieszczanie podów zadań](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**Runner Node.** `containers.rte.podPerJob.enabled: false` uruchamia [runner Node](../rte/run.html) z samego `containers.rte.image`, dokładnie jak wcześniej: każde zadanie działa we własnym kontenerze runnera, na wolumenie aplikacji, a chart nie renderuje ServiceAccount, Role ani RoleBinding.

**Aktualizacja z runnera Node.** Chart do wersji 7.8.0 uruchamiał runner Node. Zadania działają teraz we własnych podach zamiast w kontenerze runnera na wolumenie aplikacji. Playbook, który czytał pliki z tego wolumenu spoza swojego repozytorium, na przykład klucz SSH w `/home/node/.ssh` lub pliki vars w `/app/dist/persistent`, potrzebuje ich w swoim repozytorium lub obrazie, jako poświadczeń formularza albo wymienionych w `mounts`. Aby zachować runner Node, ustaw `containers.rte.podPerJob.enabled: false` przed aktualizacją.

Token między aplikacją a runnerem oraz klucz podpisujący sesje są generowane przy pierwszej instalacji do Secretu `<release>-keys` i zachowywane przy każdej aktualizacji. Przy własnym config seed dodaj do niego to poświadczenie i runner: uwagi, które Helm wypisuje po instalacji, pokazują, jak to zrobić (zobacz [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) chartu).

---

## 5. Instalacja chartu

Zainstaluj chart we własnej przestrzeni nazw ze swoimi wartościami:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

W przypadku rejestru OCI użyj `oci://ghcr.io/ansibleforms/charts/ansibleforms` jako chartu. We wszystkim, co działa bez nadzoru, przypnij wersję chartu przez `--version`, aby nowe wydanie nigdy nie zainstalowało się samo.

---

## 6. Sprawdzenie instalacji

Chart zawiera test, który sprawdza zarówno serwer webowy, jak i połączenie z bazą danych:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

Test kończy się wynikiem `OK`, gdy AnsibleForms odpowiada, a jego baza danych przyjmuje połączenia.

---

## 7. Otwarcie AnsibleForms

Sposób dostępu do AnsibleForms zależy od tego, jak udostępniony jest serwer:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Przy domyślnej usłudze `ClusterIP` i bez ingress nic nie jest udostępniane poza klastrem. Przekieruj lokalny port, aby się rozejrzeć:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Następnie otwórz `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Ustaw `services.server.type: LoadBalancer` (opcjonalnie ze stałym adresem w `services.server.loadbalancer.ip`), a potem poczekaj, aż usługa otrzyma adres:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Włącz ingress i ustaw nazwę hosta, która kieruje do Twojego kontrolera ingress:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

[README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) chartu opisuje TLS za ingress, łącznie z ustawieniem backendu, którego wymaga HTTPS na serwerze.

</div>
</div>

---

## 8. Logowanie

Zaloguj się jako użytkownik administrator, domyślnie `admin`. Aby odczytać hasło z Secretu:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Przy `secrets.existingSecret` odczytaj je zamiast tego z własnego Secretu.

---

## Runner na Kubernetes

Przy `runner.enabled` chart instaluje tylko runner: Runner dla AnsibleForms zainstalowanego gdzie indziej, w innej przestrzeni nazw, innym klastrze lub na maszynie wirtualnej. Łączy się on z aplikacją i utrzymuje otwarty jeden WebSocket (`RTE_MODE=outbound`, zobacz [Tryby](../rte/modes.html)), więc nie potrzebuje bazy danych, klucza szyfrowania ani portu przychodzącego. Nie renderuje aplikacji, MySQL, Service ani Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Wartość | Co robi |
|---|---|
| `runner.enabled` | Instaluje tylko Runner: bez aplikacji, MySQL, Service i Ingress |
| `runner.appUrl` | Adres aplikacji, pod którym otwierają ją ludzie, z jej `BASE_URL`, jeśli jest. Wymagane |
| `runner.name` | Nazwa runnera, pod którą dołącza (`RTE_NAME`). Puste: nazwa wydania |
| `runner.joinToken` | [Token dołączenia](../runners/list.html#join-tokens) utworzony przez API aplikacji, odczytywany przy pierwszym uruchomieniu, aby od razu zatwierdzić Runner |
| `runner.appTlsVerify` | `false` akceptuje certyfikat samopodpisany aplikacji (`APP_TLS_VERIFY=0`), tylko wewnątrz jednej zaufanej sieci |
| `containers.rte.podPerJob.enabled` | `true` (domyślnie) uruchamia [runner AnsibleForms](../rte/runner/), pod na zadanie; `false` runner Node |

Bez tokenu dołączenia Runner prosi o dołączenie i czeka, aż administrator go zatwierdzi w **Połączenia > Runnery**. Po zatwierdzeniu loguje się własnym `RTE_TOKEN`, przechowywanym w Secrecie `<release>-keys`: zachowaj ten Secret razem z wydaniem. [Instalator](installer.html#kubernetes) również instaluje ten tryb runnera, gdy wybierzesz rolę Runner i Kubernetes.

**Pod na zadanie.** Domyślnie pod uruchamia runner AnsibleForms (`containers.rte.podPerJob.image`), tak jak pod serwera: każde zadanie działa we własnym podzie z `containers.rte.image`, a własny pod Runnera przechowuje tylko swoją kolejkę i cache plików zadań. Zadania nie montują żadnego wolumenu, chyba że `containers.rte.podPerJob.mounts` jakiś wymienia, i są rozmieszczane przez `containers.rte.podPerJob`, nie `containers.server` (zobacz [Rozmieszczanie podów zadań](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` uruchamia zamiast tego runner Node, każde zadanie w jego podzie. Przy przejściu z runnera Node pliki jego playbooków wymagają tej samej uwagi co w przypadku [runnera poda serwera](#4-choose-the-rte-image). Zobacz [Runner na Kubernetesie](../rte/runner/kubernetes.html#with-helm), aby poznać Role i resztę.

---

## Builder na Kubernetes

Przy `builder.enabled` chart instaluje tylko [builder RTE](../rte/builder.html), który buduje obrazy RTE zdefiniowane przez AnsibleForms zainstalowane gdzie indziej, od 7.9.0, i wypycha je do ich rejestru. Łączy się z aplikacją tak jak Runner i utrzymuje otwarty jeden WebSocket, więc nie potrzebuje bazy danych, klucza szyfrowania ani portu przychodzącego, tylko drogi wyjścia do aplikacji i do rejestrów. Jego pod wymaga przestrzeni nazw na poziomie Pod Security **privileged** (zobacz [Pod Security](#pod-security) poniżej):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Wartość | Co robi |
|---|---|
| `builder.enabled` | Instaluje tylko builder: bez aplikacji, MySQL, runnera, Service i Ingress |
| `builder.appUrl` | Adres aplikacji, pod którym otwierają ją ludzie, z jej `BASE_URL`, jeśli jest (`CONTROLLER_URL`). Wymagane |
| `builder.name` | Nazwa buildera, pod którą dołącza (`RTE_NAME`). Puste: nazwa wydania |
| `builder.joinToken` | [Token dołączenia](../runners/list.html#join-tokens) utworzony przez API aplikacji, odczytywany przy pierwszym uruchomieniu, aby od razu zatwierdzić builder |
| `builder.appTlsVerify` | `false` akceptuje certyfikat samopodpisany aplikacji (`CONTROLLER_TLS_VERIFY=0`), tylko wewnątrz jednej zaufanej sieci |
| `builder.token`, `builder.existingTokenSecret` | Jego własny token, co najmniej 16 znaków, lub Secret, który go zawiera. Puste: generowany raz i przechowywany w `<release>-keys` |
| `builder.buildkitHost` | Inny BuildKit do budowania (`BUILDKIT_HOST`). Puste: własny buildkitd bez roota |
| `builder.image` | Obraz buildera, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: trzymaj go w tym samym wydaniu co aplikacja |
| `builder.resources` | Jego CPU i pamięć: żądane 500m i 1Gi, maksymalnie 4 CPU i 8Gi, bo budowania działają w nim |
| `builder.storage` | Jego wolumin na kolejkę, pliki budowań i cache buildkitd: 50Gi, domyślna klasa, `ReadWriteOnce` |
| `builder.env` | Jego środowisko, na przykład `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` lub `LOG_LEVEL` |

Renderuje jeden Deployment, `<release>-builder`, z jedną repliką, jego woluminem i Secretem `<release>-keys`. Przy `helm template`, Argo CD lub Flux ustaw `builder.token` lub `builder.existingTokenSecret`: chart nie może tam odczytać wygenerowanego tokenu. `runner.enabled` i `builder.enabled` razem są odrzucane: zainstaluj Runner i builder jako dwa wydania. [Opis wartości](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) wymienia resztę.

Bez tokenu dołączenia builder prosi o dołączenie i czeka, aż administrator go zatwierdzi w **Połączenia > Buildery**. Po zatwierdzeniu loguje się własnym `RTE_TOKEN`: zachowaj Secret `<release>-keys` razem z wydaniem. [Instalator](installer.html#kubernetes) również instaluje ten tryb buildera, gdy wybierzesz rolę Builder i Kubernetes.

Aby go sprawdzić: `kubectl logs deploy/<release>-builder` wypisuje `dialing the controller at ...`, a pod staje się Ready, gdy aplikacja go przyjmie. `helm test` sprawdza, czy aplikacja pod `builder.appUrl` odpowiada z przestrzeni nazw buildera.

### Pod Security

Builder buduje własnym buildkitd bez roota, który tworzy przestrzenie nazw użytkownika. Jego pod działa jako uid 1000, nigdy jako root i nigdy w trybie uprzywilejowanym, ale z tymi ustawieniami:

| Ustawienie | Dlaczego |
|---|---|
| `seccompProfile: Unconfined` | Domyślny profil odrzuca przestrzeń nazw użytkownika, którą tworzy buildkitd |
| `appArmorProfile: Unconfined` | Profil AppArmor środowiska uruchomieniowego odrzuca jego montowania, na węzłach z AppArmor. Wymaga Kubernetes 1.30 lub nowszego |
| `allowPrivilegeEscalation: true` | newuidmap i newgidmap otrzymują swoje file capabilities tylko z nim |
| `capabilities: drop ALL, add SETUID SETGID` | Dwa uprawnienia z tych file capabilities, żadne inne |

Naruszają one standardy Pod Security **baseline** i **restricted**, więc pod jest dopuszczany tylko w przestrzeni nazw na poziomie **privileged**; gdzie indziej jego ReplicaSet zgłasza `violates PodSecurity` i żaden pod nie startuje. Węzły z Ubuntu 23.10 lub nowszym ograniczają też nieuprzywilejowane przestrzenie nazw użytkownika przez AppArmor: ustaw `kernel.apparmor_restrict_unprivileged_userns=0` na węzłach, na których działa builder. Gdy `builder.buildkitHost` wskazuje osiągalny dla niego BuildKit, builder nie uruchamia buildkitd, a jego pod działa tak, jak wymaga **restricted**.

---

## Odinstalowanie

`helm uninstall` usuwa wydanie, ale zachowuje jego dane, aby to samo wydanie zainstalowane ponownie je odnalazło:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Pozostawia każdy PersistentVolumeClaim utworzony przez chart, Secret `<release>-keys` oraz Secret `<release>-secrets`, gdy chart go wygenerował (`secrets.generate`). Ponowna instalacja tego samego wydania w tej samej przestrzeni nazw przejmuje je w obecnym stanie: tę samą bazę danych, ten sam klucz szyfrowania, a dla Runnera lub buildera ten sam `RTE_TOKEN`, z którym aplikacja go zatwierdziła. To jest `keepOnUninstall`, domyślnie włączone; ustaw je na `false` przed instalacją, a `helm uninstall` usunie je razem z resztą.

Aby usunąć to, co zostało zachowane, gdy masz pewność, że dane mogą zniknąć:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Usunięcie przestrzeni nazw również usuwa wszystko, co się w niej znajduje. Wolumen, którego StorageClass ma politykę odzyskiwania `Retain`, pozostaje jako PersistentVolume po usunięciu jego claimu: usuń go przez `kubectl delete pv`, jeśli taki jest Twój zamiar.

---

## Następne kroki

[README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) chartu opisuje resztę konfiguracji:

* **Własna baza danych** : ustaw `mysql.enabled: false` i wskaż AnsibleForms istniejący serwer MySQL
* **Formularze z ConfigMap** : dostarcz konfigurację bazową i pliki formularzy przez ConfigMap
* **HTTPS za ingress**, zasoby, rozmieszczenie na węzłach i prywatne rejestry
* **Runner obok aplikacji** : jego token, własne środowisko uruchomieniowe lub całkowity jego brak

Aby przejść na nowsze wydanie, zobacz [Aktualizacja na Kubernetes](../upgrading/kubernetes.html).
