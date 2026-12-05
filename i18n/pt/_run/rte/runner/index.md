---
layout: default
title: Runner AnsibleForms
nav_order: 3
has_children: true
has_toc: false
permalink: /rte/runner/
redirect_from:
  - /rte/
translated_from: 0ec7872c548b19cd38db4087727e5922b6a8023f
---

# O runner AnsibleForms
{: .no_toc }

O runner próprio do AnsibleForms, em Go: cada tarefa num contentor próprio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que é o runner próprio do AnsibleForms, onde corre, e em que pode tocar.

| Página | O que abrange |
|---|---|
| [Modos](../modes.html) | Saída, entrada ou base de dados: quem abre a ligação, o spool, os ficheiros da tarefa |
| [Definições](settings.html) | Cada variável de ambiente que lê, e a sua predefinição |
| [Docker e Podman](docker.html) | Executá-lo num host de contentores, a partir da sua imagem ou como binário estático |
| [Kubernetes](kubernetes.html) | Executá-lo num cluster, cada tarefa num pod próprio, e a Role de que precisa |
| [Vários runners](../several.html) | Capacidade, vários runners, e o que acontece quando um para ou morre |
| [Outro centro de dados](../another-datacenter.html) | Um runbook: adicionar um runner num segundo centro de dados, de um host vazio até à sua primeira tarefa |
| [O runner Node](../run.html) | O primeiro runner, escrito em Node.js: obsoleto, e removido na 8.0 |

---

## O que é

O AnsibleForms não corre nenhum playbook no contentor do controlador: a tarefa de um formulário `ansible` ou de um workflow vai para um [runner](../../runners.html) do tipo AnsibleForms. Esse runner é o Runner, um produto próprio, [ansibleforms/runner](https://github.com/ansibleforms/runner), escrito em Go. Adere ao controlador e executa os playbooks e workflows que o controlador lhe entrega, cada um num contentor novo e próprio, em Docker, Podman ou Kubernetes, removido quando a tarefa termina. O contentor executa a imagem de um [ambiente de execução](../../runtime-environments.html).

Fala com o controlador por um WebSocket e não tem credenciais da base de dados ([`RTE_MODE`](settings.html#the-controller) `outbound` ou `inbound`, consulte [Modos](../modes.html)). O modo base de dados, obsoleto, fica no [runner Node](../run.html) até à 8.0: um runner ainda em modo base de dados passa primeiro para um modo socket, como mostra [Base de dados (obsoleto)](../modes.html#database-deprecated).

---

## Quem o arranca

O runner é um contentor ou serviço de longa duração que corre você mesmo, ao lado do controlador ou noutra rede.

| Como corre o AnsibleForms | Quem arranca o runner |
|---|---|
| [Docker Compose](../../installation/docker-compose.html) | O serviço `rte` do `docker-compose.yml`, ao lado de `app` e `mysqldb`. O seu config seed declara-o como o runner predefinido `rte`, de entrada, em `http://rte:8000` |
| [Helm chart](../../installation/kubernetes.html) | O Kubernetes, no pod do controlador (`containers.rte`). O controlador liga-se a ele em `127.0.0.1`, de entrada, e o seed do chart declara-o como o runner predefinido (consulte [Kubernetes](kubernetes.html#with-helm)) |
| [O instalador](../../installation/installer.html) | O Docker Compose ou o Helm chart como acima, ou um runner próprio num servidor, que pede para aderir e espera pela aprovação de um admin |
| `docker run` ou `podman run` | Você, como mostra [Docker e Podman](docker.html), em qualquer host que chegue ao controlador, ou a que o controlador chegue |

O motor de contentores é seu: Docker ou Podman no host, ou o seu cluster Kubernetes, instalado e mantido atualizado por si. O controlador nunca fala com ele: só o runner o faz, pelo socket do motor ou pela API do Kubernetes, para arrancar os contentores das suas tarefas.

---

## Como funciona

O controlador entrega cada tarefa a um dos seus runners, com os ficheiros do playbook e as credenciais da tarefa selados para ele.

1. **O contentor da tarefa** : o runner arranca um contentor da imagem da tarefa (consulte [Uma imagem por tarefa](#an-image-per-job)), e escreve a tarefa no seu stdin: os seus ficheiros, extra vars e segredos
2. **A execução** : nesse contentor o próprio binário do runner executa o playbook com o ansible-core da imagem, com o seu inventário, credenciais, limite e extra vars
3. **A saída** : a saída, os eventos e o fim da tarefa voltam como linhas numeradas, que o runner lê como os logs do contentor e envia ao controlador, com os segredos mascarados
4. **O fim** : o contentor é removido quando a tarefa termina. Uma interrupção para o contentor

Nada é partilhado na rede nem num disco entre o runner e as suas tarefas. Um runner reiniciado encontra os contentores das suas tarefas e continua a ler onde parou, e o que o controlador ainda não guardou é enviado de novo depois de uma religação.

---

## Pausa e retoma

A partir do Runner 7.10.0 uma tarefa de playbook pode ser pausada e retomada em Docker, Podman e Kubernetes, como no runner Node. Uma pausa deixa o playbook terminar a task que está a executar e retém-no antes da seguinte, com o processo vivo, até uma retoma o deixar continuar. O runner mantém as suas pausas através de um reinício, e um playbook cujo contentor um reinício perdeu retoma na sua primeira task por terminar.

Uma pausa não chega a todas as tarefas:

- Em Kubernetes, uma tarefa iniciada antes da atualização do runner para a 7.10.0 não pode ser pausada
- Uma pausa que não consegue chegar a uma tarefa fica no log do runner, e a tarefa continua

Quem pode pausar uma tarefa, e o que uma pausa faz a um workflow, está descrito em [Pausar tarefas](../../jobs/pausing.html).

---

## Modos e motores

Duas definições moldam um runner: como se encontra com o controlador, e o que executa os contentores das suas tarefas.

| `RTE_MODE` | Como adere |
|---|---|
| `outbound` (predefinição) | Liga-se ao controlador e mantém um socket aberto: nenhuma porta a abrir do lado do runner |
| `inbound` | O controlador liga-se a ele: para um runner a que o controlador chega, mas não o contrário |

| `RTE_ENGINE` | O que o runner precisa |
|---|---|
| `docker` | O socket do Docker montado (`RTE_ENGINE_SOCKET` ou `DOCKER_HOST` quando está noutro sítio) |
| `podman` | O socket do Podman montado (`RTE_ENGINE_SOCKET` ou `CONTAINER_HOST` quando está noutro sítio) |
| `kubernetes` | Um pod cuja service account tem a [Role](kubernetes.html#the-role) de que precisa |

Sem `RTE_ENGINE` escolhe `kubernetes` quando corre num pod, senão `docker`.

Um runner pede para aderir e espera pela aprovação de um admin, ou um [join token](../../runners/list.html#join-tokens) aprova-o de imediato (consulte [Pedir para aderir](../../runners/list.html#asking-to-join)).

---

## Uma imagem por tarefa

Uma tarefa corre na imagem de um ambiente de execução, `RTE_IMAGE` salvo se o seu formulário ou a página do runner indicar outra. A imagem traz o python, o ansible-core e as coleções; o próprio runner é um pequeno binário, sem Node.js nem Python. [Uma imagem por tarefa](../job-image.html) descreve como a imagem é escolhida, como `RTE_IMAGES_ALLOWED` limita as imagens que um runner aceita, e como uma imagem privada é obtida.

---

## A fronteira de segurança

O runner corre código escrito pelos autores dos formulários, por isso foi construído para conter o mínimo possível:

* **Só o seu token** : o runner não tem credenciais da base de dados nem `ENCRYPTION_SECRET`. Não aceita nenhuma chamada além do socket do controlador, com o seu token, e não tem utilizadores, nem início de sessão, nem páginas web. Pelo socket só pode correr as tarefas que o controlador lhe envia, informar sobre elas e pedir os seus ficheiros: não pode criar uma tarefa, ler outra tarefa nem distribuir credenciais
* **Segredos selados** : o runner nunca lê a tabela de credenciais nem um cofre de segredos. Recebe os segredos das tarefas que corre, selados só para o seu token e para esse id de tarefa, por isso um pacote destinado a outro runner ou a outra tarefa não abre, e um byte alterado é recusado
* **Uma ligação verificada** : em modo de saída, o runner verifica o certificado do controlador. Em modo de entrada por HTTPS, o controlador fixa o próprio certificado do runner quando este adere, e só se liga a ele quando apresenta esse certificado (consulte [Modos](../modes.html#inbound)). Um runner de entrada por HTTP simples deve estar numa rede privada, como a do projeto Docker Compose
* **Nenhum template dos utilizadores** : {% raw %}um valor de formulário que contenha `{{`, `{%` ou `{#` chega ao playbook como uma string unsafe{% endraw %} que o ansible nunca processa como template, a menos que o formulário defina `allowJinjaInExtravars`, e nenhuma shell corre alguma vez a linha de comandos
* **Não é root** : o runner e as suas tarefas correm como uid 1000, por isso um playbook pode fazer o que esse utilizador pode no seu contentor, e nada mais

Trate o seu contentor, o socket do motor que tem, as suas imagens e o seu ambiente com o mesmo cuidado que os do controlador.

---

## Ao lado do runner Node

Ambos são runners do tipo AnsibleForms para o controlador, e um controlador pode ter alguns de cada.

| | Runner Node | Runner |
|---|---|---|
| Escrito em | Node.js, o controlador com `AF_ROLE=rte` | Go, um binário estático |
| Modos | `outbound`, `inbound` e `database` (obsoleto) | `outbound` e `inbound` |
| Onde corre um playbook | No próprio contentor do runner, como processo filho | Num contentor novo por tarefa, da imagem da tarefa |
| O que precisa | python e ansible na sua própria imagem | Um socket do Docker ou do Podman, ou uma Role em Kubernetes |
| Pausa e retoma | Sim | Sim, a partir da 7.10.0, em Docker, Podman e Kubernetes |
| Imagem | `ansibleforms-rte-base`, `-core` ou `-full` | `ghcr.io/ansibleforms/ansibleforms-rte-runner` |

O runner Node está obsoleto, e é removido na 8.0 com o modo base de dados: [O runner Node](../run.html) descreve-o até lá.

---

## Releases

A versão do runner segue a do AnsibleForms: cada release da aplicação tem um runner da mesma versão, a partir da 7.8.0. Cada release publica a imagem `ghcr.io/ansibleforms/ansibleforms-rte-runner` para amd64 e arm64, e binários Linux estáticos para amd64 e arm64 com os seus `SHA256SUMS`, nas [releases](https://github.com/ansibleforms/runner/releases) de ansibleforms/runner. As suas alterações estão no seu [changelog](https://github.com/ansibleforms/runner/blob/main/CHANGELOG.md).

Um runner funciona com qualquer controlador do mesmo contrato de socket, seja qual for a sua release.
