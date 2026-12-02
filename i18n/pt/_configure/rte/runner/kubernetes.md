---
layout: default
title: Kubernetes
parent: RTE Runner
grand_parent: RTE
nav_order: 2
translated_from: 46714cc51511fd7feeb17f2890608fc3215b9342
---

# O RTE Runner em Kubernetes
{: .no_toc }

Executar o Runner num cluster, cada tarefa num pod próprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Como corre

Em Kubernetes cada tarefa é um pod no namespace do Runner, ou no que `RTE_NAMESPACE` indica.

O Runner cria o pod da tarefa através da API do Kubernetes, escreve a tarefa no stdin do pod, e lê as linhas da tarefa a partir do seu log.
Um init container copia o binário do Runner da sua própria imagem (`RTE_RUNNER_IMAGE`, por predefinição a imagem do Runner da sua própria
versão), e o contentor da tarefa, de `RTE_IMAGE`, executa-o. Num pod o Runner escolhe o motor `kubernetes` sem `RTE_ENGINE`.

A partir do Runner 7.10.0, uma pausa ou uma retoma também passa pelo stdin do pod, que o pod mantém aberto; não é precisa nenhuma permissão nova.
Uma tarefa iniciada por um Runner anterior fechou o stdin do seu pod, por isso não pode ser pausada depois da atualização: continua, e a pausa fica no log.

A partir do Runner 7.9.0, os pods das tarefas cumprem o Pod Security Standard restricted: correm com uid e gid 1000, sem root, com o
perfil seccomp `RuntimeDefault`, sem escalada de privilégios e com todas as capacidades removidas. Um namespace que o impõe aceita-os.

---

## Com Helm

O chart do AnsibleForms corre o Runner por predefinição, como o RTE do pod do servidor e no seu [modo runner](../../installation/kubernetes.html#a-runner-on-kubernetes).

| Valor | O que faz |
|---|---|
| `containers.rte.podPerJob.enabled` | `true` (a predefinição) corre o RTE Runner, cada tarefa num pod próprio; `false` o RTE em Node |
| `containers.rte.podPerJob.image` | A imagem do Runner, `ghcr.io/ansibleforms/ansibleforms-rte-runner`, na versão da aplicação |
| `containers.rte.podPerJob.mounts` | Caminhos dos volumes do Runner no pod de cada tarefa: `path`, `mountPath`, `readWrite` (`RTE_JOB_MOUNTS`) |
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

O chart acrescenta uma ServiceAccount, `<release>-rte`, salvo se `containers.server.serviceAccountName` indicar uma, com [a Role](#the-role)
abaixo e o seu RoleBinding. No pod do servidor só o contentor do Runner recebe o token da service account, nunca a aplicação. Os pods das
tarefas usam os `imagePullSecrets` da release. O [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms#a-pod-per-job) do chart tem o resto.

**O que dá.** Cada tarefa começa a partir de um contentor limpo, e a partir da 7.9.0 um formulário pode indicar a imagem em que as suas tarefas
correm (`executionEnvironment`). O pod de uma tarefa não monta nenhum volume salvo se `mounts` o listar: o seu playbook vê os ficheiros que a
tarefa traz e o que a sua imagem contém. A chave SSH ou os ficheiros de vars de um volume chegam-lhe através de `mounts`, ou vivem na imagem ou nas credenciais do formulário.

**Atualizar a partir do RTE em Node.** Um chart até à 7.8.0 corria o RTE em Node, cada tarefa no seu contentor sobre o volume da aplicação.
Um playbook que lia ficheiros desse volume fora do seu repositório precisa deles no seu repositório ou na sua imagem, ou listados em `mounts`.
Defina `containers.rte.podPerJob.enabled: false` antes de atualizar para manter o RTE em Node.

---

## A Role

Sem Helm, aplique a Role você mesmo: a service account do Runner precisa dela sobre os pods do namespace das suas tarefas.

| Recurso | Verbos | Para quê |
|---|---|---|
| `pods` | create, get, list, patch, delete | Criar o pod de uma tarefa, acompanhá-lo, pará-lo (baixando o seu prazo), removê-lo |
| `pods/log` | get | Ler as linhas da tarefa |
| `pods/attach` | create, get | Escrever a tarefa, e as suas pausas e retomas, no stdin do pod |
| `persistentvolumeclaims` | get | Ler os modos de acesso de um claim, para `RTE_JOB_MOUNTS` (o seu próprio pod é lido com `pods` get) |

[deploy/kubernetes-rbac.yaml](https://github.com/ansibleforms/runner/blob/main/deploy/kubernetes-rbac.yaml) cria a service account
`af-runner`, essa Role e o seu binding. Aplique-o no namespace do Runner e dos pods das suas tarefas:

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

O claim `af-runner` é você quem o cria. O volume guarda o seu spool e a sua cache de ficheiros, para que um Runner reiniciado encontre os pods
das suas tarefas e continue onde parou. As imagens privadas usam `RTE_IMAGE_PULL_SECRETS`, os nomes dos image pull secrets das tarefas separados por vírgulas.

---

## Os volumes do Runner nas tarefas

A partir da 7.9.0, `RTE_JOB_MOUNTS` dá ao pod de cada tarefa caminhos dos volumes do próprio Runner, como dá pastas do host em [Docker](docker.html#host-folders-in-the-jobs).

Aceita as mesmas entradas `runner:job[:ro|rw]`, o primeiro caminho num dos volumes do pod do Runner. O pod de cada tarefa monta esse volume
no segundo caminho, com um subPath para uma pasta abaixo da montagem do Runner, só de leitura salvo `rw`. Dê também ao Runner o nome do seu pod:

```yaml
env:
  - name: RTE_JOB_MOUNTS
    value: /app/dist/persistent/ssh:/home/node/.ssh,/app/dist/persistent/vars:/vars
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
```

O Runner lê o seu próprio pod (`POD_NAME`, senão o seu nome de host) e os claims dos seus volumes uma vez, na primeira tarefa. O volume pode
ser um persistentVolumeClaim, um secret ou um configMap, e o que o pod de cada tarefa recebe depende disso:

| Volume | O que o pod da tarefa recebe |
|---|---|
| Um claim só `ReadWriteOnce` | O claim, com o pod fixado ao nó do Runner por uma node affinity obrigatória |
| Um claim `ReadWriteMany` ou `ReadOnlyMany` | O claim, em qualquer nó |
| Um secret ou um configMap | O mesmo secret ou configMap, tal como o pod do Runner o tem |

O `fsGroup` do Runner passa com eles para os pods das tarefas, para que os seus ficheiros se leiam como para o Runner. Um pod só monta volumes
do seu próprio namespace, por isso com `RTE_JOB_MOUNTS` os pods das tarefas ficam no do Runner: um Runner cujo `RTE_NAMESPACE` indica outro não arranca.

Um claim `ReadWriteOncePod`, um emptyDir, um hostPath ou uma montagem com subPathExpr não podem ser partilhados, e a tarefa falha, indicando porquê.
