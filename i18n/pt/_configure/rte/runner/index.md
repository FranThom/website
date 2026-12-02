---
layout: default
title: RTE Runner
parent: RTE
nav_order: 7
has_children: true
has_toc: false
permalink: /rte/runner/
translated_from: 7352f5bbafd12ad47ca9a215ba06cc5fe77b7bc3
---

# O RTE Runner em Go
{: .no_toc }

Um Runner em Go que executa cada tarefa num contentor próprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que é o RTE Runner, em que difere do RTE em Node, e onde executá-lo.

| Página | O que abrange |
|---|---|
| [Docker e Podman](docker.html) | Executá-lo num host de contentores, a partir da sua imagem ou como binário estático |
| [Kubernetes](kubernetes.html) | Executá-lo num cluster, cada tarefa num pod próprio, e a Role de que precisa |
| [Definições](settings.html) | Cada variável de ambiente que lê, e a sua predefinição |

---

## O que é

O RTE Runner é um produto próprio, [ansibleforms/runner](https://github.com/ansibleforms/runner): o RTE portado para Go.

Adere ao controlador como um RTE e executa os playbooks e workflows que o controlador lhe entrega. Ao contrário do RTE em Node, não
executa nenhum playbook no seu próprio contentor: cada tarefa corre num contentor novo e próprio, em Docker, Podman ou Kubernetes,
removido quando a tarefa termina.

Só fala os modos socket: `outbound` e `inbound` (consulte [Modos](../modes.html)). O modo base de dados, obsoleto, fica no RTE em
Node até à 8.0. Um RTE ainda em modo base de dados passa primeiro para um modo socket, como mostra [Base de dados (obsoleto)](../modes.html#database-deprecated).

---

## Como funciona

O controlador entrega cada tarefa a um dos seus Runners, com os ficheiros do playbook e as credenciais da tarefa selados para ele.

1. **O contentor da tarefa** : o Runner arranca um contentor de [`RTE_IMAGE`](settings.html) para a tarefa, e escreve a tarefa no seu
   stdin: os seus ficheiros, extra vars e segredos
2. **A execução** : nesse contentor o próprio binário do Runner executa o playbook com o ansible-core da imagem, com o seu inventário,
   credenciais, limite e extra vars
3. **A saída** : a saída, os eventos e o fim da tarefa voltam como linhas numeradas, que o Runner lê como os logs do contentor e
   envia ao controlador, com os segredos mascarados
4. **O fim** : o contentor é removido quando a tarefa termina. Uma interrupção para o contentor

Nada é partilhado na rede nem num disco entre o Runner e as suas tarefas. Um Runner reiniciado encontra os contentores das suas tarefas e
continua a ler onde parou, e o que o controlador ainda não guardou é enviado de novo depois de uma religação.

---

## Pausa e retoma

A partir do Runner 7.10.0 uma tarefa de playbook pode ser pausada e retomada em Docker, Podman e Kubernetes, como no RTE em Node.

Uma pausa deixa o playbook terminar a task que está a executar e retém-no antes da seguinte, com o processo vivo, até uma retoma o deixar continuar.
O Runner mantém as suas pausas através de um reinício, e um playbook cujo contentor um reinício perdeu retoma na sua primeira task por terminar.

Uma pausa não chega a todas as tarefas:

- Em Kubernetes, uma tarefa iniciada antes da atualização do Runner para a 7.10.0 não pode ser pausada
- Uma pausa que não consegue chegar a uma tarefa fica no log do Runner, e a tarefa continua

---

## Modos e motores

Duas definições moldam um Runner: como se encontra com o controlador, e o que executa os contentores das suas tarefas.

| `RTE_MODE` | Como adere |
|---|---|
| `outbound` (predefinição) | Liga-se ao controlador e mantém um socket aberto: nenhuma porta a abrir do lado do Runner |
| `inbound` | O controlador liga-se a ele: para um Runner a que o controlador chega, mas não o contrário |

| `RTE_ENGINE` | O que o Runner precisa |
|---|---|
| `docker` | O socket do Docker montado (`RTE_ENGINE_SOCKET` ou `DOCKER_HOST` quando está noutro sítio) |
| `podman` | O socket do Podman montado (`RTE_ENGINE_SOCKET` ou `CONTAINER_HOST` quando está noutro sítio) |
| `kubernetes` | Um pod cuja service account tem a [Role](kubernetes.html#the-role) de que precisa |

Sem `RTE_ENGINE` escolhe `kubernetes` quando corre num pod, senão `docker`.

Um Runner adere como um RTE: pede para aderir e espera pela aprovação de um admin, ou um [join token](../../runners/registration.html#join-tokens)
aprova-o de imediato (consulte [Registo](../../runners/registration.html)).

---

## A imagem das tarefas

Uma tarefa corre na imagem que `RTE_IMAGE` indica, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por predefinição, salvo se o seu formulário indicar outra.

A imagem traz o python e o ansible-core, e as coleções e bibliotecas que os playbooks usam. O próprio Runner não traz nenhum deles: é
um pequeno binário, sem Node.js nem Python. Outra das [imagens RTE](../images.html), ou uma sua com python e ansible-core, também
funciona: construa-a como mostra [Construir o seu próprio RTE](../images.html#build-your-own-rte).

---

## Uma imagem por tarefa

A partir da 7.9.0 uma tarefa pode correr noutra imagem, que o controlador envia com a tarefa e o Runner obtém antes de a iniciar.

A imagem é a que o seu formulário indica com `executionEnvironment`, senão a **Imagem predefinida** do runner na
[sua página](../../runners/runner-page.html#an-rtes-settings), senão `RTE_IMAGE`. O controlador só oferece as suas imagens permitidas: um
formulário indica `rte-full`, `rte-core` ou um ambiente de execução do Designer com uma construção bem-sucedida (consulte
[O seu ambiente de execução](../../forms/ansible.html#its-runtime-environment)).

Duas definições do Runner escolhem e limitam as imagens em que as suas tarefas correm:

| Variável | O que faz |
|---|---|
| `RTE_IMAGE` | A imagem de uma tarefa que não indica nenhuma (a **Imagem predefinida** da página do runner prevalece sobre ela) |
| `RTE_IMAGES_ALLOWED` | Padrões das imagens que uma tarefa pode indicar, separados por vírgulas, `*` para qualquer texto (`ghcr.io/myteam/*`); vazio: qualquer |

O Runner confia no controlador quanto aos playbooks que executa, por isso por predefinição aceita qualquer imagem que o controlador envie.
`RTE_IMAGES_ALLOWED` acrescenta uma verificação do lado do Runner, para um controlador partilhado ou menos fiável: um padrão corresponde à
imagem inteira, barras incluídas, e o Runner recusa uma tarefa cuja imagem não corresponda a nenhum padrão, indicando a imagem.

Uma imagem privada é obtida com o acesso do seu [registo](../../registries.html), enviado selado com a tarefa, usado só para essa
obtenção e nunca dado à tarefa. Em Kubernetes os pods das tarefas obtêm-na antes com os segredos que `RTE_IMAGE_PULL_SECRETS` indica.

---

## Ao lado do RTE em Node

Ambos são runners do tipo RTE para o controlador, e um controlador pode ter alguns de cada.

| | RTE em Node | RTE Runner |
|---|---|---|
| Escrito em | Node.js, o servidor AnsibleForms com `AF_ROLE=rte` | Go, um binário estático |
| Modos | `outbound`, `inbound` e `database` (obsoleto) | `outbound` e `inbound` |
| Onde corre um playbook | No próprio contentor do RTE, como processo filho | Num contentor novo por tarefa, de `RTE_IMAGE` |
| O que precisa | python e ansible na sua própria imagem | Um socket do Docker ou do Podman, ou uma Role em Kubernetes |
| Pausa e retoma | Sim | Sim, a partir da 7.10.0, em Docker, Podman e Kubernetes |
| Imagem | `ansibleforms-rte-base`, `-core` ou `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

---

## Releases

A versão do Runner segue a do AnsibleForms: cada release da aplicação tem um Runner da mesma versão, a partir da 7.8.0.

Cada release publica a imagem `ghcr.io/ansibleforms/ansibleforms-rte-runner` para amd64 e arm64, e binários Linux estáticos para
amd64 e arm64 com os seus `SHA256SUMS`, nas [releases](https://github.com/ansibleforms/runner/releases) de ansibleforms/runner.
As suas alterações estão no seu [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Um Runner funciona com qualquer controlador do mesmo contrato de socket, seja qual for a sua release.
