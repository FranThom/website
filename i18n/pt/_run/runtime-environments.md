---
layout: default
title: Ambientes de execução
nav_order: 4
has_children: true
has_toc: false
permalink: /runtime-environments.html
translated_from: bfd4c28e6c0250418a4209ac60312993f59b5454
---

# Ambientes de execução
{: .no_toc }

As imagens onde correm as tarefas: python, ansible-core e as collections
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores e autores de formulários: o que contém a imagem de uma tarefa, como fazer uma sua, e onde é guardada.

---

## Nesta secção

Cada página cobre uma parte da vida de um ambiente de execução, do que contém à tarefa que corre nele:

| Página | O que abrange |
|---|---|
| [O que contém](rte/images.html) | As três imagens publicadas, construir uma sua, e o contrato que um runner fala |
| [No Designer](rte/designer.html) | Definir um ambiente de execução no Designer, mantido no git, e compilá-lo |
| [Builder](rte/builder.html) | O builder que compila, envia e assina os ambientes de execução do Designer |
| [Registos](registries.html) | Os registos de contentores para onde as imagens são enviadas e de onde são obtidas |
| [Uma imagem por tarefa](rte/job-image.html) | Em que imagem corre uma tarefa, as imagens que um runner permite, e imagens privadas |

---

## Como funciona

Um ambiente de execução é apenas o que está dentro da imagem em que uma tarefa corre, nunca o runner que a corre.

| Passo | O que acontece |
|---|---|
| Definido | Publicado pelo AnsibleForms (`rte-base`, `rte-core`, `rte-full`), construído por si, ou descrito no Designer |
| Compilado | Um [builder](rte/builder.html) compila um ambiente de execução do Designer, envia-o para um [registo](registries.html) e assina-o |
| Indicado | Um formulário indica um com `executionEnvironment`, ou aplica-se a **Imagem predefinida** do seu runner ou `RTE_IMAGE` |
| Obtido | O [Runner](rte/runner/) obtém a imagem para a tarefa e corre a tarefa num contentor dela, removido no fim |

O runner Node, obsoleto, não tem imagem por tarefa: a sua própria imagem é o ambiente de execução de cada tarefa que corre.
