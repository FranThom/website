---
layout: default
title: Designer
nav_order: 1
has_children: true
has_toc: false
permalink: /designer/
translated_from: 15ee9e7ed707905ec0b9c4004cd241952e1afcb9
---

# Designer
{: .no_toc }

Editar formulários, playbooks, inventários e workflows no navegador
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para autores de formulários: as secções do designer, e o que mostra cada um dos seus separadores.

O designer precisa da [opção de função](../config/roles.html#role-options) `showDesigner`. Edita um item de cada vez, um
formulário, um playbook ou um ficheiro de workflow, com as suas secções no menu da esquerda. Cada tipo de ficheiro precisa também da sua própria opção, todas
ligadas por predefinição: `allowPlaybookDesign` para os **Playbooks**, `allowWorkflowDesign` para os **Fluxos de trabalho**,
`allowInventoryDesign` para os **Inventários** e `allowVarsFileDesign` para os **Ficheiros de variáveis**. Sem uma delas, a sua secção fica
só de leitura e o servidor recusa-se a guardar, criar, remover ou enviar (push) os seus ficheiros; os formulários e os workflows continuam a poder escolhê-los. Os
**Formulários**, as **Categorias** e as **Constantes** precisam de `allowFormDesign` da mesma forma: sem ela ficam só de leitura, e o servidor
recusa-se a guardá-los, a fazer pull ou a enviá-los. Só uma pessoa edita de cada vez: ver [O bloqueio do designer](lock.html).
Uma função também pode esconder os formulários, playbooks e workflows de outras equipas: ver [Designers limitados](#limited-designers).

---

## As suas secções

Cada secção edita um tipo de ficheiro, guardado localmente ou num [repositório](../repositories/):

| Secção | O que edita |
|---|---|
| **Formulários** | Os ficheiros de formulários |
| **Categorias** | As categorias, num ficheiro ou repartidas por vários (consulte [Funções, categorias e constantes](../repositories/config-as-code.html#roles-categories-and-constants)) |
| **Constantes** | As constantes, num ficheiro ou repartidas por vários, como as categorias |
| **Ficheiros de variáveis** | Os ficheiros de variáveis que os formulários carregam |
| **Playbooks** | Os playbooks que os formulários e os workflows executam: os do primeiro repositório de playbooks, e depois cada um dos outros numa pasta com o seu nome |
| **Inventários** | Os inventários: `inventory.yaml`, `group_vars` e `host_vars` |
| **Fluxos de trabalho** | Os ficheiros de [workflow](../workflows/) |
| **Ambientes de execução** | Os [ambientes de execução](../rte/images.html#build-it-in-the-designer) que um builder compila, a partir da 7.9.0 |

Cada secção lista os seus ficheiros num explorador de ficheiros ao lado do seu editor e abre o primeiro; uma secção ainda sem ficheiros indica-o.

---

## Os exploradores de ficheiros

A partir da 7.9.0 o explorador de ficheiros de cada secção funciona da mesma forma, com os mesmos botões no seu cabeçalho.

| Botão | O que faz |
|---|---|
| **>** | Esconde o explorador, para dar espaço ao editor; o mesmo botão traz-o de volta |
| **Recolher tudo** | Recolhe todas as pastas, e volta a expandi-las todas quando já estão todas recolhidas |
| **Pesquisar** | A lupa abre uma caixa que filtra os ficheiros pelo nome |
| **Nova pasta**, **Novo ficheiro** | Uma pasta ou um ficheiro no caminho que escrever. Nos Formulários, Categorias, Constantes, Playbooks, Ficheiros de variáveis e Fluxos de trabalho |

O ficheiro clicado é o que o editor abre, e um ficheiro elimina-se com o **×** vermelho na sua linha, depois de uma pergunta que o nomeia. Uma
pasta mantém-se depois de um ficheiro ser guardado nela. Os Inventários listam cada inventário com os seus ficheiros `group_vars` e `host_vars`, e os
Ambientes de execução cada definição, com **Novo ambiente de execução** no cabeçalho.

A caixa de pesquisa na linha do título encontra um texto no YAML que está aberto: marca todos os sítios onde aparece. Funciona no
separador **YAML**, depois de o bloqueio do designer ser seu.

---

## Os seus separadores

Todas as secções têm os mesmos três separadores, todos sobre o mesmo YAML: uma edição num aparece nos outros, e **Guardar** guarda-a.

- **YAML** é o ficheiro tal como está escrito.
- **Visual** edita-o com campos. Só mudam as chaves em que uma edição toca, pelo que os comentários e o resto ficam como estavam escritos.
- **Pré-visualização** mostra o que faz, e não edita nada.

O que mostram os separadores Visual e Pré-visualização, secção a secção:

| Secção | Visual | Pré-visualização |
|---|---|---|
| **Formulários** | As definições do formulário e os seus campos, com listas dos playbooks (e do seu repositório), inventários e workflows do designer | O formulário tal como está agora, incluindo as edições não guardadas; o seu envio não executa nada |
| **Categorias** | As categorias como tabela, editadas | O menu da página Formulários, construído a partir delas |
| **Constantes** | As constantes como estrutura em árvore, editadas (uma chave move-se com as teclas de seta) | Cada constante com a sua referência, `$(NAME)`, para copiar, e os formulários que a usam |
| **Ficheiros de variáveis** | As variáveis, editadas | Cada variável com a sua referência num playbook, {% raw %}`{{ name }}`{% endraw %}, para copiar, e os formulários que carregam o ficheiro |
| **Playbooks** | Os plays: o nome, os hosts, **Become**, **Recolher facts** e as roles de cada play, e as suas tarefas, cada uma com o seu módulo e argumentos | A estrutura do playbook: os seus plays, com os seus hosts, roles e tarefas, e os playbooks que importa |
| **Inventários** | Os grupos, os seus grupos filhos, os seus hosts e as variáveis que cada um define | O inventário como árvore, com os seus `group_vars` e `host_vars` |
| **Fluxos de trabalho** | O grafo do workflow, para o [editar](../workflows/designer.html) | Um [ensaio](../workflows/designer.html#trying-it-out): clique num nó para o fazer falhar |

Quando o YAML não pode ser lido, os separadores Visual e Pré-visualização dizem porquê, com **Ver em YAML** para abrir o YAML na linha.

---

## A barra de ferramentas

A partir da 7.9.0 todas as secções têm a mesma barra de ferramentas: a mesma ação tem o mesmo ícone, no mesmo sítio, em todas as secções.

Um botão que uma secção tem é sempre mostrado, e fica a cinzento enquanto não pode agir, como o **Push** antes de haver algo para enviar.

| Botão | O que faz |
|---|---|
| **Novo ficheiro** | O primeiro de todas as barras: um novo ficheiro de formulários, de categorias ou de constantes, um playbook, um ficheiro de variáveis. Nos Inventários é **Novo inventário**, nos Fluxos de trabalho **Novo workflow**, nos Ambientes de execução **Novo ambiente de execução** |
| **Importar** | Traz conteúdo de um ficheiro do seu computador, consulte [Importar](#import) |
| **Validar** | Verifica o que está aberto. Nos Formulários, Categorias e Constantes toda a configuração, como antes; em todos os ficheiros YAML (playbooks, ficheiros de variáveis, inventários, workflows, ambientes de execução) o seu YAML: `The YAML is valid.`, ou porque não |
| **Guardar** | Escreve as edições; **Guardar (local)** numa secção com um repositório |
| **Push** | Faz commit e push do repositório, laranja enquanto há alterações guardadas à espera dele. Conteúdo ainda em nenhum repositório pergunta para onde vai, consulte [Enviar conteúdo local](../repositories/designer.html#pushing-local-content) |
| **Restaurar** | Repõe uma versão anterior, consulte [Restaurar uma versão anterior](#restore-an-earlier-version) |
| **Adicionar** | No separador Visual: um campo, uma categoria, uma constante, ou uma variável do ficheiro de variáveis aberto |
| **Recarregar** | Um em todas as secções. Os Formulários, as Categorias e as Constantes fazem primeiro pull dos seus repositórios quando os há (**Carregar (repositório)**), senão são lidos de novo; as outras secções leem os seus ficheiros de novo |
| **Reverter** | Volta ao ficheiro como foi guardado da última vez |

O separador YAML acrescenta os botões do editor de texto em todas as secções, incluindo os Ambientes de execução: anular, refazer, cortar, copiar, colar,
formatar, localizar e substituir, as alterações desde a última gravação, e **Transferir YAML**.

---

## Importar

A partir da 7.9.0 todas as secções têm um **Importar**, a cinzento enquanto a secção não pode escrever.

| Secção | O que importa |
|---|---|
| **Formulários** | Os formulários de um ficheiro YAML, marcados numa lista, para o ficheiro de formulários escolhido; um nome já usado é importado com um novo |
| **Categorias**, **Constantes**, **Ambientes de execução** | As entradas de um ficheiro YAML, marcadas numa lista. As categorias e as constantes vão para o ficheiro aberto, um ambiente de execução é guardado como novo; um nome já existente é marcado **já existe** e ignorado |
| **Playbooks**, **Ficheiros de variáveis**, **Fluxos de trabalho** | Um ficheiro do seu computador como novo ficheiro, no caminho que indicar, verificado à medida que escreve. Um ficheiro de variáveis ou de workflow tem de ser YAML |
| **Inventários** | Um ficheiro YAML ou INI como novo [inventário local](#local-inventories): o seu `inventory.yaml` ou `inventory.ini`, com o nome que indicar, verificado como o verifica **Novo inventário** |

---

## Restaurar uma versão anterior

A partir da 7.9.0 todas as secções podem repor uma versão anterior do que está aberto, numa só caixa de diálogo.

| Secção | As versões listadas |
|---|---|
| **Playbooks**, **Ficheiros de variáveis**, **Inventários**, **Fluxos de trabalho** | Um ficheiro num repositório: o seu histórico git, os últimos 30 commits, seguindo as mudanças de nome. Um ficheiro local: um snapshot de cada gravação, o texto que a gravação substituiu, os últimos 10 por ficheiro |
| **Ambientes de execução** | O histórico git do ficheiro com a definição, cada versão mostrando a entrada dessa definição |
| **Formulários**, **Categorias**, **Constantes** | As cópias de segurança da configuração, como antes (só sem um repositório de formulários, ou com a configuração na base de dados) |

**Restaurar uma versão anterior** lista as versões, a mais recente primeiro. Uma versão escolhida mostra como difere do texto aberto, sob
**O que Restaurar muda**; **Restaurar** põe-na no editor, por guardar, pelo que **Guardar** a mantém e **Reverter** a descarta. Uma versão do
ficheiro de um ambiente de execução sem a sua entrada mostra o ficheiro todo, e não pode ser restaurada. Os snapshots locais são guardados numa
pasta escondida de [`FORMS_BACKUP_PATH`](../customization/paths.html#env_FORMS_BACKUP_PATH).

---

## Inventários locais

A partir da 7.9.0 **Novo inventário** cria o inventário primeiro na pasta de inventários locais, pelo que não é preciso nenhum repositório para começar um.

Pede primeiro o nome do inventário, verificado à medida que escreve: letras, dígitos, pontos, hífens e sublinhados, e nenhum inventário com esse
nome ainda. O inventário é então uma pasta de [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) com o seu
`inventory.yaml` e `group_vars/all.yaml`, e um formulário nomeia-o com `inventory:` como qualquer outro.

O seu **Push**, laranja depois de guardado, guarda-o no git: cada repositório de inventários é um inventário, pelo que vai sempre para um novo
repositório. Abre-se a caixa **Novo** dos repositórios, com o nome do inventário e a utilização **Inventários** marcada; depois de o
repositório ser clonado, o inventário move-se para ele e é enviado com push. Isto precisa de `allowInventoryDesign` e de acesso a
**Definições > Repositórios**.

---

## Designers limitados

A partir da 7.5.0, três opções de função limitam que formulários, playbooks e workflows o designer mostra, para que cada equipa desenhe os seus.
As três estão ligadas por predefinição e sempre ligadas para os admins:

| Opção | Desligada, o designer mostra só |
|---|---|
| `designAllForms` (**Editar Todos os Formulários**) | Os formulários cujos `roles` contêm uma das funções do utilizador, e os subformulários que nenhum formulário escondido usa |
| `designAllPlaybooks` (**Editar Todos os Playbooks**) | Os playbooks que os formulários do utilizador executam, e os que nenhum formulário usa ainda |
| `designAllWorkflows` (**Editar Todos os Fluxos de trabalho**) | Os ficheiros de workflow que os formulários do utilizador executam, aninhados incluídos, e os que nenhum formulário usa ainda |

Um formulário executa um playbook através do seu `playbook`, dos seus passos ansible e dos workflows que executa, contado
com o repositório que indica (`playbookRepository`, desde 7.8.0, sendo `__self__` aquele em que está o formulário): `playbooks/site.yml` de um repositório não é `site.yml` de
outro. Ver [Um repositório na estrutura própria do Ansible](../repositories/ansible-layout.html). O que um designer limitado
não pode fazer:

- **Ver um ficheiro escondido.** Nunca é listado nem nomeado: abrir um responde como um ficheiro que não existe, e um ficheiro novo com o seu
  nome como um ficheiro que já existe.
- **Apontar para um.** Um formulário que nomeia um formulário escondido como subformulário não mostra nada dele, e um formulário ou ficheiro de
  workflow que nomeia um playbook ou workflow escondido é recusado.
- **Alterar um subformulário partilhado.** Um subformulário que um formulário escondido também usa fica só de leitura, e um formulário guardado
  tem de manter uma das funções do utilizador.
- **Mexer nos formulários escondidos de um ficheiro.** Um ficheiro com vários formulários mantém os escondidos como estão ao guardar, e a
  restauração de uma cópia de segurança dos formulários é recusada.
- **Acrescentar código que o servidor executa.** Um formulário guardado não pode ganhar uma expressão nem uma consulta que o servidor execute, e
  a pré-visualização de um formulário ainda não guardado não executa nenhuma expressão própria.
- **Ler nomes de ficheiros na saída do git.** A saída de um pull ou de um push omite as linhas que nomeiam ficheiros.

`allowFormDesign`, `allowPlaybookDesign` e `allowWorkflowDesign` continuam a decidir se os ficheiros mostrados podem ser alterados.
Os inventários, ficheiros de variáveis, categorias e constantes continuam visíveis para todos os designers. Um utilizador com só uma parte das
definições vê só os seus próprios formulários e ficheiros de workflow nos separadores **Formulários** das páginas de definições e no separador
**Usado por** de uma credencial.
