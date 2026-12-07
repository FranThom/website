---
layout: default
title: Kubernetes
parent: Instalação
nav_order: 6
translated_from: 9021133fa0432edeb77e0ccc22926c327a4492a9
---

# Kubernetes
{: .no_toc }

Instale o AnsibleForms e a sua base de dados MySQL com o chart de Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

O chart de Helm implementa o AnsibleForms com o MySQL e o runner que executa os seus playbooks (consulte a [referência de valores](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md)). O [instalador](installer.html) também instala o chart, a partir de algumas perguntas, e atualiza uma release que não instalou. O mesmo chart também instala um Runner ou um Builder sozinho, para um AnsibleForms que corre noutro sítio (consulte [Um Runner em Kubernetes](#a-runner-on-kubernetes) e [Um Builder em Kubernetes](#a-builder-on-kubernetes)).

---

## Pré-requisitos

Antes de começar, precisa de:

* **Cluster Kubernetes** : com o `kubectl` configurado para lhe chegar
* **Helm 3** : para instalar e atualizar o chart
* **Armazenamento** : uma StorageClass para aprovisionamento dinâmico, ou PersistentVolumes criados previamente
* **Ingress controller** : apenas se quiser expor o AnsibleForms através de um ingress

---

## 1. Obtenha os valores do chart

Obtenha os valores predefinidos do chart para um ficheiro seu, a partir do repositório de charts ou do registo OCI:

<div class="af-tabs" data-tab-group="helmsource">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="repo" aria-selected="true">Repositório de charts</button>
<button type="button" role="tab" class="af-tab" data-tab="oci" aria-selected="false">Registo OCI</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="repo" markdown="1">

```bash
helm repo add ansibleforms https://ansibleforms.com/helm-charts/
helm repo update
helm show values ansibleforms/ansibleforms > my_values.yaml
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="oci" markdown="1" hidden>

Não há repositório a adicionar: o chart é obtido do GitHub Container Registry.

```bash
helm show values oci://ghcr.io/ansibleforms/charts/ansibleforms > my_values.yaml
```

</div>
</div>

---

## 2. Configure o armazenamento

Tanto o AnsibleForms como o MySQL guardam os seus dados num volume persistente. Defina a StorageClass e o tamanho de cada um:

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

Um `className` vazio usa a StorageClass predefinida do cluster. O modo de acesso é por predefinição `ReadWriteMany`, que muitas classes de armazenamento não oferecem; `ReadWriteOnce` serve bem com uma única réplica. Para PersistentVolumes criados previamente, consulte o [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) do chart.

---

## 3. Defina as credenciais

O AnsibleForms precisa de uma conta de administrador, de uma palavra-passe da base de dados e de um `ENCRYPTION_SECRET`, a chave que cifra as credenciais guardadas no AnsibleForms. Para alterar essa chave mais tarde, defina [`ENCRYPTION_SECRET_PREVIOUS`](../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) com a antiga durante um arranque: todos os segredos guardados são então cifrados de novo com a nova chave. Forneça-os de uma de três formas:

<div class="af-tabs" data-tab-group="helmcreds">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="values" aria-selected="true">No ficheiro de valores</button>
<button type="button" role="tab" class="af-tab" data-tab="generate" aria-selected="false">Gerados pelo chart</button>
<button type="button" role="tab" class="af-tab" data-tab="existing" aria-selected="false">Secret existente</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="values" markdown="1">

Defina-os em `my_values.yaml`. O chart guarda-os num Secret chamado `<release>-secrets`:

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

Deixe o chart gerar tudo o que não fornecer, na primeira instalação. Depois mantém os mesmos valores em todas as atualizações:

```bash
--set secrets.generate=true
```

Isto não funciona com o Argo CD nem com o Flux, que renderizam o chart sem acesso ao cluster. O Secret gerado sobrevive a `helm uninstall`; faça uma cópia de segurança dele, porque o `ENCRYPTION_SECRET` não pode ser recuperado.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="existing" markdown="1" hidden>

Aponte o chart para um Secret gerido por si, por exemplo com External Secrets, Sealed Secrets ou SOPS. O chart não cria então nenhum:

```yaml
secrets:
  existingSecret: ansibleforms-credentials
```

O Secret tem de conter `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET`, `ADMIN_USERNAME` e `ADMIN_PASSWORD`.

</div>
</div>

---

## 4. Escolha a imagem do RTE

O AnsibleForms 7 não executa nenhum playbook por si: quem o faz é um runner (consulte [Como corre uma tarefa](../run/)). O chart executa um como um segundo contentor no pod do servidor (`containers.rte`) e regista-o como o runner predefinido `rte`, para que os formulários de playbook funcionem sem qualquer configuração. Desde a 7.3.0 a aplicação liga-se a ele em `127.0.0.1` e mantém um WebSocket aberto (`RTE_MODE=inbound`, consulte [Modos](../rte/modes.html)): o runner não recebe definições da base de dados nem a chave de cifragem. O config seed do chart declara uma credencial do tipo AnsibleForms com o token e esse endereço, e o runner, em modo inbound, que inicia sessão com ela. Esse runner é o [runner AnsibleForms](../rte/runner/), escrito em Go, que executa cada tarefa num pod próprio, no namespace da release e a partir da imagem de um ambiente de execução, `containers.rte.image`, removido quando a tarefa termina. A aplicação envia os ficheiros da tarefa pelo socket, por isso cada tarefa começa num contentor limpo e não precisa de nenhum volume partilhado. O chart adiciona a ServiceAccount, a Role e o RoleBinding de que o Runner precisa (consulte [O runner no Kubernetes](../rte/runner/kubernetes.html#with-helm)), e só o contentor do runner recebe o seu token, nunca a aplicação.

A imagem predefinida, `ghcr.io/ansibleforms/ansibleforms-rte-full`, contém o ansible com as suas coleções e as bibliotecas Python que a imagem 6.5 tinha. Para mais, ou para menos, construa a sua própria sobre uma das três camadas do RTE (`ansibleforms-rte-base`, `-rte-core` ou `-rte-full`, consulte [As imagens do RTE](../rte/images.html)) e aponte o chart para ela:

```yaml
containers:
  rte:
    image: registry.example.com/my-rte:7       # a imagem que os pods das tarefas executam
    podPerJob:
      enabled: true                             # false: o runner Node, cada tarefa no seu contentor
      image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
      mounts: []
applications:
  rte:
    env:
      ANSIBLE_PATH: /app/dist/persistent/playbooks
```

**Os volumes nas tarefas.** O pod de uma tarefa não monta nenhum volume, a menos que `containers.rte.podPerJob.mounts` indique um: o seu playbook vê os ficheiros que a tarefa traz (o playbook, o seu repositório, o seu inventário) e o que a sua imagem contém. Cada entrada dá ao pod de cada tarefa um caminho do contentor do runner, só de leitura a menos que tenha `readWrite`:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # no contentor do runner
          mountPath: /home/node/.ssh         # no pod de cada tarefa
        - path: /app/dist/persistent/vars
          mountPath: /vars
          readWrite: true
```

O caminho está num dos volumes do contentor do runner: o da aplicação, em `/app/dist/persistent` e `/home/node/.ssh`, ou um Secret ou ConfigMap de `extraVolumes` montado com `containers.rte.extraVolumeMounts`. Um claim que seja apenas `ReadWriteOnce` fixa o pod de cada tarefa no nó do pod do runner; `ReadWriteMany` deixa-os correr em qualquer nó.

**Colocar as tarefas.** A partir do Runner 7.10.0, `containers.rte.podPerJob` aceita `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` e `resources` para os pods das tarefas, tal como `containers.server` os aceita para o pod do servidor, onde `resources` dimensiona o contentor da aplicação (o do runner é `containers.rte.resources`). Os `resources` das tarefas vão para os dois contentores de uma tarefa, o da tarefa e o seu init container `agent`; sem eles não pedem nada, e uma LimitRange do namespace dá-lhes as suas predefinições. Um valor de `nodeSelector` é uma string: coloque um número ou um booleano entre aspas, como `zone: '01'`:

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

Um claim `ReadWriteOnce` em `mounts` continua a fixar as tarefas no nó do runner, que então também tem de corresponder a estes (consulte [Colocar os pods das tarefas](../rte/runner/kubernetes.html#placing-the-jobs-pods)).

**O runner Node.** `containers.rte.podPerJob.enabled: false` executa o [runner Node](../rte/run.html) a partir do próprio `containers.rte.image`, exatamente como antes: cada tarefa corre no seu próprio contentor, no volume da aplicação, e o chart não renderiza nenhuma ServiceAccount, Role nem RoleBinding.

**Atualizar a partir do runner Node.** Um chart até à 7.8.0 executava o runner Node. As tarefas correm agora em pods próprios em vez de no contentor do runner no volume da aplicação. Um playbook que lia ficheiros desse volume fora do seu repositório, como a chave SSH em `/home/node/.ssh` ou ficheiros de vars em `/app/dist/persistent`, precisa deles no seu repositório ou na sua imagem, como credenciais do formulário, ou indicados em `mounts`. Para manter o runner Node, defina `containers.rte.podPerJob.enabled: false` antes de atualizar.

O token entre a aplicação e o runner, e a chave que assina as sessões, são gerados na primeira instalação no Secret `<release>-keys` e mantidos em todas as atualizações. Com um config seed seu, adicione-lhe essa credencial e esse runner: as notas que o Helm imprime depois da instalação mostram como (consulte o [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) do chart).

---

## 5. Instale o chart

Instale o chart no seu próprio namespace com os seus valores:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

Com o registo OCI, use `oci://ghcr.io/ansibleforms/charts/ansibleforms` como chart. Em tudo o que corra sem intervenção, fixe a versão do chart com `--version`, para que uma nova versão nunca seja instalada sozinha.

---

## 6. Verifique a instalação

O chart inclui um teste que verifica tanto o servidor web como a ligação à base de dados:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

O teste termina com `OK` quando o AnsibleForms responde e a sua base de dados aceita ligações.

---

## 7. Abra o AnsibleForms

A forma de chegar ao AnsibleForms depende de como o servidor está exposto:

<div class="af-tabs" data-tab-group="helmaccess">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="portforward" aria-selected="true">Port forward</button>
<button type="button" role="tab" class="af-tab" data-tab="loadbalancer" aria-selected="false">LoadBalancer</button>
<button type="button" role="tab" class="af-tab" data-tab="ingress" aria-selected="false">Ingress</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="portforward" markdown="1">

Com o serviço `ClusterIP` predefinido e sem ingress, nada fica exposto fora do cluster. Reencaminhe uma porta local para dar uma vista de olhos:

```bash
kubectl -n ansibleforms port-forward svc/ansibleforms-server 8080:80
```

Depois abra `http://127.0.0.1:8080/`.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="loadbalancer" markdown="1" hidden>

Defina `services.server.type: LoadBalancer` (opcionalmente com um endereço fixo em `services.server.loadbalancer.ip`) e depois espere que o serviço obtenha o seu endereço:

```bash
kubectl -n ansibleforms get svc ansibleforms-server -w
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ingress" markdown="1" hidden>

Ative o ingress e defina o nome de anfitrião que encaminha para o seu ingress controller:

```yaml
ingress:
  enabled: true
  className: nginx
  hostname: ansibleforms.example.com
  tls:
    enabled: true
```

O [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) do chart trata do TLS por trás de um ingress, incluindo a definição de backend de que o HTTPS no servidor precisa.

</div>
</div>

---

## 8. Inicie sessão

Inicie sessão como o utilizador administrador, `admin` por predefinição. Para ler a palavra-passe do Secret:

```bash
kubectl -n ansibleforms get secret ansibleforms-secrets \
  -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 -d
```

Com `secrets.existingSecret`, leia-a antes do seu próprio Secret.

---

## Um Runner em Kubernetes

Com `runner.enabled`, o chart instala apenas um runner: um Runner para um AnsibleForms instalado noutro sítio, noutro namespace, noutro cluster ou numa VM. Liga-se à aplicação e mantém um WebSocket aberto (`RTE_MODE=outbound`, consulte [Modos](../rte/modes.html)), por isso não precisa de base de dados, de chave de cifragem nem de porta de entrada. Não renderiza aplicação, MySQL, Service nem Ingress:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.name=zone-a \
  --set runner.joinToken=afj_...
```

| Valor | O que faz |
|---|---|
| `runner.enabled` | Instala apenas o Runner: sem aplicação, sem MySQL, sem Service, sem Ingress |
| `runner.appUrl` | O endereço da aplicação tal como as pessoas o abrem, com o seu `BASE_URL`, se existir. Obrigatório |
| `runner.name` | O nome de runner com que adere (`RTE_NAME`). Vazio: o nome da release |
| `runner.joinToken` | Um [token de adesão](../runners/list.html#join-tokens) criado com a API da aplicação, lido no primeiro arranque para aprovar o Runner de imediato |
| `runner.appTlsVerify` | `false` aceita o certificado autoassinado da aplicação (`APP_TLS_VERIFY=0`), apenas dentro de uma rede de confiança |
| `containers.rte.podPerJob.enabled` | `true` (a predefinição) executa o [runner AnsibleForms](../rte/runner/), um pod por tarefa; `false` o runner Node |

Sem um token de adesão, o Runner pede para aderir e espera até que um administrador o aprove em **Ligações > Runners**. Depois de aprovado, inicia sessão com o seu próprio `RTE_TOKEN`, guardado no Secret `<release>-keys`: mantenha esse Secret com a release. O [instalador](installer.html#kubernetes) também instala este modo runner, quando escolhe a função Runner e Kubernetes.

**Um pod por tarefa.** Por predefinição o pod executa o runner AnsibleForms (`containers.rte.podPerJob.image`), tal como o pod do servidor: cada tarefa corre num pod próprio a partir de `containers.rte.image`, e o pod do próprio Runner guarda apenas o seu spool e a sua cache dos ficheiros das tarefas. As tarefas não montam nenhum volume, a menos que `containers.rte.podPerJob.mounts` indique um, e são colocadas por `containers.rte.podPerJob`, não por `containers.server` (consulte [Colocar os pods das tarefas](../rte/runner/kubernetes.html#placing-the-jobs-pods)). `containers.rte.podPerJob.enabled: false` executa antes o runner Node, cada tarefa no seu pod. Vindo do runner Node, os ficheiros dos seus playbooks precisam do mesmo cuidado que para [o runner do pod do servidor](#4-choose-the-rte-image). Consulte [O runner no Kubernetes](../rte/runner/kubernetes.html#with-helm) para a Role e o resto.

---

## Um Builder em Kubernetes

Com `builder.enabled`, o chart instala apenas o [builder RTE](../rte/builder.html), que constrói as imagens RTE que um AnsibleForms instalado noutro sítio define, a partir da 7.9.0, e as envia para o seu registo. Liga-se à aplicação como um Runner e mantém um WebSocket aberto, por isso não precisa de base de dados, de chave de cifragem nem de porta de entrada, apenas da sua saída para a aplicação e para os registos. O seu pod precisa de um namespace no nível **privileged** do Pod Security (consulte [Pod Security](#pod-security) mais abaixo):

```bash
kubectl create namespace builders
kubectl label namespace builders pod-security.kubernetes.io/enforce=privileged
helm install builder1 ansibleforms/ansibleforms \
  --namespace builders \
  --set builder.enabled=true \
  --set builder.appUrl=https://forms.example.com \
  --set builder.joinToken=afj_...
```

| Valor | O que faz |
|---|---|
| `builder.enabled` | Instala apenas o builder: sem aplicação, sem MySQL, sem runner, sem Service, sem Ingress |
| `builder.appUrl` | O endereço da aplicação tal como as pessoas o abrem, com o seu `BASE_URL`, se existir (`CONTROLLER_URL`). Obrigatório |
| `builder.name` | O nome de builder com que adere (`RTE_NAME`). Vazio: o nome da release |
| `builder.joinToken` | Um [token de adesão](../runners/list.html#join-tokens) criado com a API da aplicação, lido no primeiro arranque para aprovar o builder de imediato |
| `builder.appTlsVerify` | `false` aceita o certificado autoassinado da aplicação (`CONTROLLER_TLS_VERIFY=0`), apenas dentro de uma rede de confiança |
| `builder.token`, `builder.existingTokenSecret` | O seu próprio token, com 16 caracteres ou mais, ou um Secret que o contém. Vazio: gerado uma vez e guardado em `<release>-keys` |
| `builder.buildkitHost` | Outro BuildKit com o qual construir (`BUILDKIT_HOST`). Vazio: o seu próprio buildkitd rootless |
| `builder.image` | A imagem do builder, `ghcr.io/ansibleforms/ansibleforms-rte-builder`: mantenha-a na versão da aplicação |
| `builder.resources` | O seu CPU e memória: 500m e 1Gi pedidos, 4 CPUs e 8Gi no máximo, pois as construções correm dentro dele |
| `builder.storage` | O seu volume para o spool, os ficheiros das construções e a cache do buildkitd: 50Gi, a classe predefinida, `ReadWriteOnce` |
| `builder.env` | O seu ambiente, como `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` ou `LOG_LEVEL` |

Renderiza um Deployment, `<release>-builder`, com uma réplica, o seu volume e o Secret `<release>-keys`. Com `helm template`, Argo CD ou Flux, defina `builder.token` ou `builder.existingTokenSecret`: aí o chart não consegue ler de volta um token gerado. `runner.enabled` e `builder.enabled` são recusados em conjunto: instale um Runner e um builder como duas releases. A [referência de valores](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/VALUES.md) lista o resto.

Sem um token de adesão, o builder pede para aderir e espera até que um administrador o aprove em **Ligações > Builders**. Depois de aprovado, inicia sessão com o seu próprio `RTE_TOKEN`: mantenha o Secret `<release>-keys` com a release. O [instalador](installer.html#kubernetes) também instala este modo builder, quando escolhe a função Builder e Kubernetes.

Para o verificar, `kubectl logs deploy/<release>-builder` diz `dialing the controller at ...`, e o pod fica Ready assim que a aplicação o acolhe. `helm test` verifica que a aplicação em `builder.appUrl` responde a partir do namespace do builder.

### Pod Security

O builder constrói com um buildkitd rootless próprio, que cria user namespaces. O seu pod corre como uid 1000, nunca como root e nunca privilegiado, mas com estas definições:

| Definição | Porquê |
|---|---|
| `seccompProfile: Unconfined` | O perfil predefinido recusa o user namespace que o buildkitd cria |
| `appArmorProfile: Unconfined` | O perfil AppArmor do runtime recusa as suas montagens, em nós com AppArmor. Requer Kubernetes 1.30 ou posterior |
| `allowPrivilegeEscalation: true` | O newuidmap e o newgidmap só obtêm as suas file capabilities com ela |
| `capabilities: drop ALL, add SETUID SETGID` | As duas capabilities dessas file capabilities, nenhuma outra |

Violam os Pod Security Standards **baseline** e **restricted**, por isso só um namespace no nível **privileged** admite o pod; noutros, o seu ReplicaSet indica `violates PodSecurity` e nenhum pod arranca. Os nós com Ubuntu 23.10 ou posterior também restringem os user namespaces sem privilégios através do AppArmor: defina `kernel.apparmor_restrict_unprivileged_userns=0` nos nós que executam o builder. Com `builder.buildkitHost` a indicar um BuildKit que ele alcança, o builder não inicia nenhum buildkitd, e o seu pod corre como **restricted** exige.

---

## Desinstalar

`helm uninstall` remove a release mas mantém os seus dados, para que a mesma release, instalada de novo, os encontre:

```bash
helm uninstall ansibleforms --namespace ansibleforms
```

Deixa cada PersistentVolumeClaim que o chart criou, o Secret `<release>-keys` e o Secret `<release>-secrets` quando o chart o gerou (`secrets.generate`). Instalar de novo a mesma release no mesmo namespace retoma-os tal como estão: a mesma base de dados, a mesma chave de cifragem e, para um Runner ou um builder, o mesmo `RTE_TOKEN` com que a aplicação o aprovou. É o `keepOnUninstall`, ativo por predefinição; defina-o como `false` antes de instalar e `helm uninstall` apaga-os com o resto.

Para apagar o que foi mantido, quando tiver a certeza de que os dados podem ir:

```bash
kubectl delete pvc,secret -l app.kubernetes.io/instance=<release> -n <namespace>
```

Apagar o namespace também leva tudo o que contém. Um volume cuja StorageClass tem a política de recuperação `Retain` fica como PersistentVolume depois de o seu claim desaparecer: apague-o com `kubectl delete pv` se for essa a sua intenção.

---

## Próximos passos

O [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) do chart trata do resto da configuração:

* **A sua própria base de dados** : defina `mysql.enabled: false` e aponte o AnsibleForms para um servidor MySQL existente
* **Formulários a partir de ConfigMaps** : forneça a configuração base e os ficheiros de formulário através de ConfigMaps
* **HTTPS por trás de um ingress**, recursos, colocação nos nós e registos privados
* **O runner ao lado da aplicação** : o seu token, um ambiente de execução próprio, ou nenhum

Para passar para uma versão mais recente, consulte [Atualizar em Kubernetes](../upgrading/kubernetes.html).
