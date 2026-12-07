---
layout: default
title: Uma imagem por tarefa
parent: Ambientes de execução
nav_order: 5
translated_from: 57c946cf945157e90fbc1d207409845adeaef0c0
---

# Uma imagem por tarefa
{: .no_toc }

Em que imagem corre uma tarefa, as imagens permitidas, imagens privadas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: a partir da 7.9.0 o [Runner](runner/) corre cada tarefa na imagem de um ambiente de execução, escolhida por tarefa.

---

## A imagem das tarefas

Uma tarefa corre na imagem que `RTE_IMAGE` indica, `ghcr.io/ansibleforms/ansibleforms-rte-core:7` por predefinição, salvo se o seu formulário indicar outra. A imagem traz o python e o ansible-core, e as coleções e bibliotecas que os playbooks usam. O próprio runner não traz nenhum deles: é um pequeno binário, sem Node.js nem Python. Outra das [imagens publicadas](images.html), ou uma sua com python e ansible-core, também funciona: construa-a como mostra [Construir o seu próprio RTE](images.html#build-your-own-rte), ou no [Designer](designer.html).

---

## Que imagem

A partir da 7.9.0 uma tarefa pode correr noutra imagem, que o controlador envia com a tarefa e o runner obtém antes de a iniciar. A imagem é a que o seu formulário indica com `executionEnvironment`, senão a **Imagem predefinida** do runner na [sua página](../runners/runner-page.html#the-settings-tab), senão `RTE_IMAGE`. O controlador só oferece as suas imagens permitidas: um formulário indica `rte-full`, `rte-core` ou um ambiente de execução do Designer com uma compilação bem-sucedida (consulte [O seu ambiente de execução](../forms/ansible.html#its-execution-environment)).

Um runner Node corre cada tarefa na sua própria imagem, por isso uma tarefa que indica uma imagem falha nele, e diz porquê.

---

## Imagens permitidas

Duas definições do runner escolhem e limitam as imagens em que as suas tarefas correm:

| Variável | O que faz |
|---|---|
| `RTE_IMAGE` | A imagem de uma tarefa que não indica nenhuma (a **Imagem predefinida** da página do runner prevalece sobre ela) |
| `RTE_IMAGES_ALLOWED` | Padrões das imagens que uma tarefa pode indicar, separados por vírgulas, `*` para qualquer texto (`ghcr.io/myteam/*`); vazio: qualquer |

O runner confia no controlador quanto aos playbooks que executa, por isso por predefinição aceita qualquer imagem que o controlador envie. `RTE_IMAGES_ALLOWED` acrescenta uma verificação do lado do runner, para um controlador partilhado ou menos fiável: um padrão corresponde à imagem inteira, barras incluídas, e o runner recusa uma tarefa cuja imagem não corresponda a nenhum padrão, indicando a imagem.

---

## Imagens privadas

Uma imagem privada é obtida com o acesso do seu [registo](../registries.html), enviado selado com a tarefa. Esse acesso é usado só para essa obtenção e nunca é dado à tarefa. Em Kubernetes os pods das tarefas obtêm-na antes com os segredos que `RTE_IMAGE_PULL_SECRETS` indica (consulte [Kubernetes](runner/kubernetes.html)).
