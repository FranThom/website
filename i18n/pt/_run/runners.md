---
layout: default
title: Runners
nav_order: 2
has_children: true
has_toc: false
permalink: /runners.html
translated_from: b0acd9139ce587c4e85cdbf9b9b04b01cf7b8e60
---

# Runners
{: .no_toc }

Onde correm as tarefas: o runner AnsibleForms, AWX, AAP, Ascender e outros
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: adicione os runners onde as suas tarefas correm, escolha o predefinido de cada tipo, aprove os runners que pedem para aderir, e teste-os.

---

## Nesta secção

| Página | O que abrange |
|---|---|
| [Tipos de runner](runners/types.html) | Os produtos que um runner pode ser, o seu endereço e o seu acesso |
| [Adicionar um runner](runners/list.html) | Quem pode adicionar um, a lista, o predefinido de cada tipo, e aprovar um runner que pede para aderir |
| [Definições de um runner](runners/runner-page.html) | Os separadores de um runner, as definições do runner do AnsibleForms, e Testar ligação |

---

## Como funciona

Desde a versão 7, a aplicação não corre nada ela própria: cada tarefa corre num **runner**, adicionado em **Ligações > Runners**. O tipo de um formulário decide de que tipo de runner precisa:

| Tipo de formulário | Corre num runner do tipo | O que corre |
|---|---|---|
| `ansible` | AnsibleForms | Um playbook, num contentor de um ambiente de execução |
| `awx`, `aap`, `ascender` | AWX (as variantes AWX, AAP e Ascender) | Um job template ou workflow template |
| `semaphore` | Semaphore | Um template do Semaphore UI |
| `rundeck` | Rundeck | Um job do Rundeck |
| `jenkins` | Jenkins | Um job do Jenkins |

Um formulário `workflow` ou `subform` não tem runner próprio: cada nó de um [workflow](workflows/) escolhe o seu. Um nó com um `runner:` corre nesse runner (o do AnsibleForms, ou um template ou job no AWX, Semaphore, Rundeck ou Jenkins), qualquer outro no runner AnsibleForms predefinido, por isso os nós de uma tarefa podem correr em runners diferentes. O formulário `multistep`, obsoleto desde a 7 e substituído pelos workflows, funciona da mesma forma: cada um dos seus passos corre no runner de que o seu próprio tipo precisa.

Um formulário escolhe o seu runner de uma de duas formas:

- **Pelo nome**: `runner: <name>` no formulário, num nó de workflow, ou num passo de um multistep obsoleto (também nas definições do formulário no designer). O runner tem de ser do tipo de que o formulário precisa, ou a tarefa falha. O antigo `awx: <name>` continua a funcionar, regista um aviso de obsolescência, e desaparece na 8.
- **Como predefinido**: um formulário que não nomeia nenhum runner corre no runner predefinido do seu tipo. Sem nenhum, a tarefa falha com uma mensagem que diz que tipo de runner adicionar.

Um runner desativado em **Ligações > Runners** não recebe nenhuma tarefa, nem pelo nome nem como predefinido: a tarefa falha e diz para o ativar ou para nomear outro runner (consulte [Predefinido e Ativado](runners/list.html#default-and-enabled)).

