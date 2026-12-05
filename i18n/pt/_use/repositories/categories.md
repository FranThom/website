---
layout: default
title: Categorias
parent: Repositórios git
nav_order: 7
redirect_from:
  - /config/categories.html
translated_from: 8495a7b5c12b07482c40efdc04185e7147fbd5d6
---

# Categorias
{: .no_toc }

Agrupar os formulários na página Formulários, sob controller_categories:
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores e designers: as categorias formam a árvore do menu da página Formulários, cada uma com o seu ícone, e um formulário nomeia aquelas a que pertence.

---

## As categorias num repositório

As categorias são uma lista sob `controller_categories:`, lida do repositório com o tipo de utilização **Categorias**, um repositório no máximo.

```yaml
# categories/categories.yaml
controller_categories:
  - name: Default          # obrigatória, exatamente assim
    icon: bars
  - name: Provisioning
    icon: pencil-alt
  - name: Decommissioning
    icon: trash-alt
    items:                 # subcategorias
      - name: Linux
        icon: star
      - name: Windows
        icon: bullseye
```

O tipo de utilização **Categorias** está em **Designer** no passo **Utilização** de um repositório (ver [Os tipos de utilização](config-as-code.html#the-usage-types)). Qualquer ficheiro YAML do repositório, com qualquer nome e em qualquer pasta, que dê `controller_categories:` no nível de topo contém categorias: um ficheiro pode contê-las todas, ou podem estar repartidas por vários, cada categoria dada uma só vez. Um repositório que ainda não contém nenhuma recebe as primeiras em `categories/categories.yaml`.

Sem um repositório para elas, as categorias são ficheiros da pasta local [`CATEGORIES_PATH`](../customization/#env_CATEGORIES_PATH) a partir da 7.9.0, no mesmo formato, e um **Push** no Designer move-as para um repositório (ver [Enviar conteúdo local](designer.html#pushing-local-content)).

---

## Campos de uma categoria

Cada entrada de `controller_categories:`, e dos `items` de uma categoria, tem estes campos:

| Campo | O que contém |
|---|---|
| `name` | O nome da categoria, de 2 a 50 caracteres sem `/`, único entre as categorias do mesmo nível. Obrigatório |
| `icon` | Um ícone gratuito do [Font Awesome 6](https://fontawesome.com/search?ic=free), pelo seu nome: `bars`, `database`, `server`. Obrigatório |
| `items` | As subcategorias, cada uma uma categoria com os mesmos campos (a partir da 3.1.0) |

A categoria `Default` é obrigatória, no nível de topo e exatamente como `name: Default` com `icon: bars`: não pode ser renomeada, receber outro ícone, ser movida nem receber `items`, senão todas as gravações falham. Contém os formulários que não nomeiam nenhuma categoria.

---

## Como os formulários as usam

Um formulário lista as suas categorias nas suas `categories`, cada uma pelo seu caminho: uma subcategoria é o nome da categoria-mãe, uma `/`, e depois o seu próprio nome.

```yaml
name: Delete virtual machine
categories:
  - Decommissioning/Linux
  - Decommissioning/Windows
```

Um formulário aparece em cada categoria que nomeia, e sempre em **Todos os formulários**. Um formulário sem `categories` aparece em **Default**. Mover ou renomear uma categoria muda o seu caminho e os caminhos das suas subcategorias: os formulários que ainda nomeiam o caminho antigo deixam de aparecer nele, e o Designer avisa, indicando esses caminhos.

---

## Editá-las no Designer

A secção **Categorias** do Designer edita as categorias, com a [opção de função](roles.html#role-options) `allowFormDesign`; sem ela ficam só de leitura. O seu explorador de ficheiros lista os ficheiros que dão `controller_categories:`, onde **Nova pasta** e **Novo ficheiro** acrescentam um e o × vermelho de uma linha elimina um. O ficheiro aberto mostra-se em três separadores:

| Separador | O que mostra |
|---|---|
| **Visual** | As categorias como tabela: **Adicionar categoria**, **Adicionar subcategoria**, subir ou descer, pôr sob a categoria de cima ou tirar da sua categoria-mãe |
| **YAML** | O ficheiro tal como está, com os seus comentários, com apenas a chave de topo `controller_categories:` |
| **Pré-visualização** | O menu da página Formulários, construído a partir delas |

**Guardar** escreve o ficheiro, e com um repositório a alteração espera pelo seu **Push**, como todas as gravações do Designer (ver [Designer e push](designer.html)). Há mais sobre as secções, as suas barras de ferramentas e os seus exploradores em [O designer](../designer/).
