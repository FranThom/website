---
layout: default
title: Kubernetes
parent: Runner AnsibleForms
nav_order: 4
translated_from: cd41b4abef471ab8cc9cb8c767a4417e3c4b1d89
---

# O runner em Kubernetes
{: .no_toc }

Executar o Runner num cluster, cada tarefa num pod próprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Como corre

Em Kubernetes cada tarefa é um pod no namespace do Runner, ou no que `RTE_NAMESPACE` indica. O Runner cria o pod da tarefa através da API do Kubernetes, escreve a tarefa no stdin do pod, e lê as linhas da tarefa a partir do seu log. Um init container copia o binário do Runner da sua própria imagem (`RTE_RUNNER_IMAGE`, por predefinição a imagem do Runner da sua própria versão), e o contentor da tarefa, de `RTE_IMAGE`, executa-o. Num pod o Runner escolhe o motor `kubernetes` sem `RTE_ENGINE`.

A partir do Runner 7.10.0, uma pausa ou uma retoma também passa pelo stdin do pod, que o pod mantém aberto; não é precisa nenhuma permissão nova. Uma tarefa iniciada por um Runner anterior fechou o stdin do seu pod, por isso não pode ser pausada depois da atualização: continua, e a pausa fica no log.

A partir do Runner 7.9.0, os pods das tarefas cumprem o Pod Security Standard restricted: correm com uid e gid 1000, sem root, com o perfil seccomp `RuntimeDefault`, sem escalada de privilégios e com todas as capacidades removidas. Um namespace que o impõe aceita-os.

---

## Com Helm

O chart do AnsibleForms corre o Runner por predefinição, como o runner do pod do servidor e no seu [modo runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valor | O que faz |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (a predefinição) corre o Runner, cada tarefa num pod próprio; `false` o runner Node |
| `containers.rte.podPerJob.image` | A imagem do Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, na versão da aplicação |
| `containers.rte.podPerJob.mounts` | Caminhos dos volumes do Runner no pod de cada tarefa: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
| `containers.rte.podPerJob.nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | Onde correm os pods das tarefas, como explica [Colocar os pods das tarefas](#placing-the-jobs-pods) (`RTE_JOB_NODE_SELECTOR`, `RTE_JOB_TOLERATIONS`, `RTE_JOB_AFFINITY`, `RTE_JOB_PRIORITY_CLASS_NAME`) |
| `containers.rte.podPerJob.resources` | Os requests e limits do contentor da tarefa e do seu init container `agent` (`RTE_JOB_RESOURCES`) |
| `containers.rte.podPerJob.attachRetrySeconds`, `attachBackoffSeconds` | Durante quanto tempo o attach do pod de uma tarefa é tentado de novo, e a espera mais longa entre duas tentativas, como explica [Uma tarefa num nó recém-adicionado](#a-job-on-a-node-just-added) (`RTE_JOB_ATTACH_RETRY_SECONDS`, `RTE_JOB_ATTACH_BACKOFF_SECONDS`) |
| `containers.rte.image` | A imagem que os pods das tarefas correm, o `RTE_IMAGE` do Runner |

Uma instalação completa, a aplicação com o seu MySQL, corre o Runner ao lado da aplicação no pod do servidor, sem mais nada a definir:

```bash
helm install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms --create-namespace \
  --values my_values.yaml
```

O modo runner instala só o Runner, que se liga a uma aplicação instalada noutro sítio e adere a ela:

```bash
helm install runner1 ansibleforms/ansibleforms \
  --namespace runners --create-namespace \
  --set runner.enabled=true \
  --set runner.appUrl=https://forms.example.com \
  --set runner.joinToken=afj_...
```

Cada entrada de `mounts` é uma de `RTE_JOB_MOUNTS`, como explica [Os volumes do Runner nas tarefas](#the-runners-volumes-in-the-jobs):

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /home/node/.ssh              # in the Runner's container
          mountPath: /home/node/.ssh         # in each job's pod
```

O chart acrescenta uma ServiceAccount, `<release>-rte`, salvo se `containers.server.serviceAccountName` indicar uma, com [a Role](#the-role) abaixo e o seu RoleBinding. No pod do servidor só o contentor do Runner recebe o token da service account, nunca a aplicação. Os pods das tarefas usam os `imagePullSecrets` da release. O [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) do chart tem o resto.

**O que dá.** Cada tarefa começa a partir de um contentor limpo, e a partir da 7.9.0 um formulário pode indicar a imagem em que as suas tarefas correm (`executionEnvironment`). O pod de uma tarefa não monta nenhum volume salvo se `mounts` o listar: o seu playbook vê os ficheiros que a tarefa traz e o que a sua imagem contém. A chave SSH ou os ficheiros de vars de um volume chegam-lhe através de `mounts`, ou vivem na imagem ou nas credenciais do formulário.

**Atualizar a partir do runner Node.** Um chart até à 7.8.0 corria o runner Node, cada tarefa no seu contentor sobre o volume da aplicação. Um playbook que lia ficheiros desse volume fora do seu repositório precisa deles no seu repositório ou na sua imagem, ou listados em `mounts`. Defina `containers.rte.podPerJob.enabled: false` antes de atualizar para manter o runner Node.

---

## A Role

Sem Helm, aplique a Role você mesmo: a service account do Runner precisa dela sobre os pods do namespace das suas tarefas.

| Recurso | Verbos | Para quê |
|---|---|---|
| `pods` | create, get, list, patch, delete | Criar o pod de uma tarefa, acompanhá-lo, pará-lo (baixando o seu prazo), removê-lo |
| `pods/log` | get | Ler as linhas da tarefa |
| `pods/attach` | create, get | Escrever a tarefa, e as suas pausas e retomas, no stdin do pod |
| `persistentvolumeclaims` | get | Ler os modos de acesso de um claim, para `RTE_JOB_MOUNTS` (o seu próprio pod é lido com `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) cria a service account `af-runner`, essa Role e o seu binding. Aplique-o no namespace do Runner e dos pods das suas tarefas:

```bash
kubectl apply -n <namespace> \
  -f https://raw.githubusercontent.com/ansibleforms/runner/main/deploy/kubernetes-rbac.yaml
```

---

## O pod do Runner

Sem Helm, corra o pod do Runner com `serviceAccountName: af-runner`, o seu token num secret e o seu estado num volume.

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

O claim `af-runner` é você quem o cria. O volume guarda o seu spool e a sua cache de ficheiros, para que um Runner reiniciado encontre os pods das suas tarefas e continue onde parou. As imagens privadas usam `RTE_IMAGE_PULL_SECRETS`, os nomes dos image pull secrets das tarefas separados por vírgulas.

---

## Os volumes do Runner nas tarefas

A partir da 7.9.0, `RTE_JOB_MOUNTS` dá ao pod de cada tarefa caminhos dos volumes do próprio Runner, como dá pastas do host em [Docker](docker.html#host-folders-in-the-jobs). Aceita as mesmas entradas `runner:job[:ro|rw]`, o primeiro caminho num dos volumes do pod do Runner. O pod de cada tarefa monta esse volume no segundo caminho, com um subPath para uma pasta abaixo da montagem do Runner, só de leitura salvo `rw`. Dê também ao Runner o nome do seu pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

O Runner lê o seu próprio pod (`POD_NAME`, senão o seu nome de host) e os claims dos seus volumes uma vez, na primeira tarefa. O volume pode ser um persistentVolumeClaim, um secret ou um configMap, e o que o pod de cada tarefa recebe depende disso:

| Volume | O que o pod da tarefa recebe |
|---|---|
| Um claim só `ReadWriteOnce` | O claim, com o pod fixado ao nó do Runner por uma node affinity obrigatória |
| Um claim `ReadWriteMany` ou `ReadOnlyMany` | O claim, em qualquer nó |
| Um secret ou um configMap | O mesmo secret ou configMap, tal como o pod do Runner o tem |

O `fsGroup` do Runner passa com eles para os pods das tarefas, para que os seus ficheiros se leiam como para o Runner. Um pod só monta volumes do seu próprio namespace, por isso com `RTE_JOB_MOUNTS` os pods das tarefas ficam no do Runner: um Runner cujo `RTE_NAMESPACE` indica outro não arranca.

Um claim `ReadWriteOncePod`, um emptyDir, um hostPath ou uma montagem com subPathExpr não podem ser partilhados, e a tarefa falha, indicando porquê.

---

## Colocar os pods das tarefas

A partir do Runner 7.10.0, cinco variáveis colocam os pods das tarefas e dimensionam os seus contentores, como o fazem os próprios `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` e `resources` de um pod. A priority class é um simples nome, as outras contêm o campo do Kubernetes que indicam, em JSON, e cada uma fica fora do pod quando não está definida:

| Variável | O campo do pod |
|---|---|
| `RTE_JOB_NODE_SELECTOR` | `nodeSelector`, um objeto JSON de strings |
| `RTE_JOB_TOLERATIONS` | `tolerations`, um array JSON de objetos |
| `RTE_JOB_AFFINITY` | `affinity`, um objeto JSON |
| `RTE_JOB_PRIORITY_CLASS_NAME` | `priorityClassName`, um nome simples |
| `RTE_JOB_RESOURCES` | `resources` do contentor da tarefa e do seu init container `agent`, um objeto JSON de `requests` e `limits` |

```yaml
env:
  - name: RTE_JOB_NODE_SELECTOR
    value: '{"workload":"jobs"}'
  - name: RTE_JOB_TOLERATIONS
    value: '[{"key":"workload","operator":"Equal","value":"jobs","effect":"NoSchedule"}]'
  - name: RTE_JOB_RESOURCES
    value: '{"requests":{"cpu":"250m","memory":"512Mi"},"limits":{"cpu":"2","memory":"2Gi"}}'
```

Um valor que não seja JSON da sua forma, ou uma quantidade de `RTE_JOB_RESOURCES` que não o seja (`2 GB`), para o Runner no arranque, indicando a variável. Um campo que o Kubernetes recuse faz falhar a tarefa, com a mensagem da API. `RTE_JOB_RESOURCES` vai também para o init container `agent`, para que um namespace cuja ResourceQuota exige requests ou limits aceite o pod; sem ela os contentores de uma tarefa não pedem nada, e uma LimitRange do namespace dá-lhes as suas predefinições.

Um claim ReadWriteOnce de `RTE_JOB_MOUNTS` continua a fixar os pods das tarefas ao nó do Runner: o nó é acrescentado a cada termo de nó obrigatório de `RTE_JOB_AFFINITY`. O nó do Runner tem então de corresponder ao node selector e à affinity, e os seus taints têm de ser tolerados: caso contrário, os pods das tarefas ficam em Pending, e cada tarefa falha ao fim de 10 minutos com `it did not start in 10m0s`, seguido do motivo do scheduler (`Unschedulable: 0/3 nodes are available: …`). As pod affinities e os termos de nó preferidos da affinity ficam como estão.

Com Helm, os mesmos valores ficam em `containers.rte.podPerJob`, e o chart escreve as variáveis. Um valor de `nodeSelector` é uma string: coloque um número ou um booleano entre aspas, como `zone: '01'`:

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

`containers.server` continua a colocar o pod do próprio Runner, e `containers.rte.resources` dimensiona o contentor do Runner, não os das tarefas.

---

## Uma tarefa num nó recém-adicionado

O Runner escreve a tarefa no stdin do seu pod através do attach da API, que a API passa ao kubelet do nó. Num cluster cujos kubelets pedem à API o seu certificado de serviço, como os do EKS, um nó recém-adicionado (pelo Karpenter ou por um cluster autoscaler) está Ready, e aceita pods, antes de esse certificado ser aprovado: até lá, a API responde a esse attach com um 500, e a tarefa falhava com `expected handshake response status code 101 but got 500`. No EKS é o próprio control plane que aprova estes certificados, muitas vezes entre 30 s e um minuto depois de o nó os pedir.

A partir do Runner 7.11.0, um attach a que a API responde 5xx é tentado de novo, durante `RTE_JOB_ATTACH_RETRY_SECONDS` no máximo (120 por predefinição): a espera entre duas tentativas começa num segundo e duplica, até `RTE_JOB_ATTACH_BACKOFF_SECONDS` (2 por predefinição), e a última tentativa é feita no fim desse tempo. Cada nova tentativa envia a tarefa inteira. O Runner lê o pod entre duas tentativas, e desiste quando o contentor da tarefa ou o seu pod terminou, dizendo como; abortar para as tentativas de imediato, e a tarefa termina `aborted`. Depois de uma resposta abaixo de 500 (um 404, o pod já não existe), ou de nenhuma resposta (um erro de TLS ou de rede entre o Runner e a API), o attach não é tentado de novo, e a tarefa falha com esse erro, como antes. Uma pausa ou uma retoma, escritas no mesmo stdin, são tentadas de novo da mesma forma.

Passado `RTE_JOB_ATTACH_RETRY_SECONDS`, a tarefa falha com a mensagem da API e quantas tentativas foram precisas, e o seu pod é removido. O Runner regista um aviso na primeira nova tentativa, e outro quando um attach abre após várias tentativas, com quanto tempo demorou, para afinar a definição. Onde os certificados demoram mais, aumente ambos:

```yaml
env:
  - name: RTE_JOB_ATTACH_RETRY_SECONDS
    value: "300"
  - name: RTE_JOB_ATTACH_BACKOFF_SECONDS
    value: "5"
```

Cada uma é um número inteiro de segundos, `RTE_JOB_ATTACH_RETRY_SECONDS` de 0 a 3600 (0 para não tentar de novo) e `RTE_JOB_ATTACH_BACKOFF_SECONDS` de 1 a 60: outro valor para o Runner no arranque, indicando a variável; com Helm, o chart recusa-o. No chart, são `containers.rte.podPerJob.attachRetrySeconds` e `attachBackoffSeconds`; um valor deixado vazio não é escrito, e aplica-se a predefinição do Runner:

```yaml
containers:
  rte:
    podPerJob:
      attachRetrySeconds: 300
      attachBackoffSeconds: 5
```
