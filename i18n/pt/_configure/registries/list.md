---
layout: default
title: A página de registos
parent: Registos
nav_order: 1
translated_from: 9c00fbb1c2be8ea5d0ad622b2d27a39d0f7d792d
---

# A página de registos
{: .no_toc }

A lista de registos, as suas colunas, e como adicionar um
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A lista

A página em **Ligações > Registos** lista todos os registos com estas colunas:

| Coluna | Significado |
|---|---|
| Ativado | Se as construções e as tarefas o podem usar, consulte [Desativar um registo](../registries.html#turning-a-registry-off) |
| Nome | Como um ambiente de execução se refere a ele, com `registry: { name: <name> }` |
| Endereço | O seu host, com a sua porta e caminho, se os tiver |
| Descrição | Para que serve |

**Colunas** acrescenta **Usado por**, desligada por predefinição: quantos ambientes de execução o nomeiam (consulte [Usado por](registry-page.html#used-by)).
Nenhuma coluna mostra um utilizador nem uma palavra-passe: o acesso é o da sua credencial, em **Ligações > Credenciais**.

---

## Adicionar um registo

**Adicionar registo** abre uma caixa de diálogo em três passos, como a de um runner.

| Passo | Campos |
|---|---|
| Registo | **Nome** e **Descrição**. O nome é obrigatório, e único |
| Ligação | **Endereço**, obrigatório: `registry.example.com`, `ghcr.io/myorg`. **Verificação TLS**, ligada: desligue-a para um certificado autoassinado |
| Credenciais | **Credencial**, opcional: uma credencial do tipo **Registo de contentores**. Só essas são propostas; nenhuma para um registo público |

No passo **Credenciais**, **Adicionar credencial** abre a caixa de diálogo de uma nova credencial do tipo **Registo de contentores** (consulte
[A página de credenciais](../credentials/list.html)) e escolhe-a depois de guardada, para que um registo e o seu acesso possam ser adicionados de uma vez.
Essa credencial pede um utilizador e a sua **Palavra-passe ou token**, sem endereço.

---

## O menu da linha

Uma linha abre a página própria do registo, e o seu menu oferece:

| Ação | O que faz |
|---|---|
| Editar | Abre a sua página |
| Testar ligação | Inicia sessão na API v2 do registo com o acesso da sua credencial, e diz se funcionou |
| Ativar ou Desativar | Liga-o ou desliga-o de imediato, conforme o caso |
| Eliminar | Elimina o registo, depois de uma confirmação. Recusado enquanto um ambiente de execução o nomear; a sua credencial mantém-se |
