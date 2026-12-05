---
layout: default
title: Designer e push
parent: Repositórios git
nav_order: 4
translated_from: 13e22a4a1089dcf2c81788749b175343b8c4b932
---

# Designer e push
{: .no_toc }

Editar formulários no designer e enviá-los (push) para o repositório
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Editar e enviar a partir do designer

Com um repositório usado para formulários, o designer edita os ficheiros da sua cópia de trabalho e envia-os de volta para o remoto.

| Botão | O que faz |
|---|---|
| **Guardar (local)** | Escreve os formulários, as categorias e as constantes nas cópias de trabalho, sem fazer commit |
| **Guardar (repositório)** | Faz commit e push das alterações guardadas; ativo quando há alterações por enviar |
| **Carregar (repositório)** | Faz pull dos repositórios de formulários e recarrega o designer, depois de uma confirmação se houver edições por guardar |

Os formulários ficam no seu repositório; os novos esperam, já utilizáveis, em [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) até fazer push. Um formulário guardado numa subpasta mantém o seu caminho relativo: `team/deploy.yaml` é enviado para `team/deploy.yaml` dentro da pasta de formulários do repositório. Um formulário novo cujo caminho já existe lá não é substituído; fica na preparação, por isso mude-lhe o nome. Com vários repositórios de formulários, **Guardar (repositório)** e **Carregar (repositório)** perguntam qual, sendo predefinido o que contém o ficheiro de configuração combinado de antes, senão o primeiro; a partir da 7.9.0 o push pergunta na caixa de [Enviar conteúdo local](#pushing-local-content), com **Push de todos** ao lado de **Enviar**.

Um push prepara todas as alterações, faz commit delas como `AnsibleForms` com a mensagem `Forms sync by <user>`, e depois faz fetch, rebase sobre o remoto e push, tentando até cinco vezes. Um conflito de rebase é abortado e os ficheiros em conflito são listados; corrija-os no remoto, ou use **Repor** na página Repositórios. **Push** na página Repositórios faz o mesmo.

Quando um único repositório de formulários é clonado vazio, o AnsibleForms copia a configuração base e os formulários para a sua cópia de trabalho, para que um push (**Guardar (repositório)**, ou **Push** na página Repositórios) os publique. Há mais sobre o designer em [Designer e git](../gui/designer-and-git.html).

---

## Enviar conteúdo local

A partir da 7.9.0 o conteúdo que ainda não está em nenhum repositório também tem um **Push**, que pergunta para onde vai, na mesma caixa de diálogo em todas as secções. O conteúdo local é um formulário em modo local (sem repositório de formulários), as categorias ou as constantes que nenhum repositório contém, um playbook, ficheiro de variáveis ou ficheiro de workflow das pastas locais, e um [inventário local](../designer/#local-inventories). Depois de guardado, o seu **Push**, com o título **Enviar para um repositório**, fica laranja. Abre uma só caixa de diálogo: os repositórios da secção num dropdown, e **Novo repositório** na sua própria linha por baixo, que abre a caixa **Novo** dos repositórios com a utilização da secção marcada e escolhe o novo depois de clonado. **Enviar** move então o conteúdo para o repositório escolhido e faz push:

| Secção | O que faz o Push |
|---|---|
| **Formulários** | Um novo repositório de formulários recebe os formulários locais no seu primeiro clone; é depois feito commit e push do repositório de formulários |
| **Categorias**, **Constantes** | Os seus ficheiros locais movem-se para o repositório, nos mesmos ficheiros, e depois é feito push dele |
| **Playbooks**, **Ficheiros de variáveis** | Cada ficheiro local move-se para o mesmo caminho no repositório, e depois é feito push dele |
| **Fluxos de trabalho** | O ficheiro aberto move-se para o mesmo caminho no repositório, e depois é feito push dele |
| **Inventários** | Só um novo repositório: cada repositório de inventários é um inventário. Tem o nome do inventário, que se move para ele depois de clonado, e é enviado de imediato |

Um ficheiro mantém o seu caminho no repositório. Quando o repositório já tem um ficheiro num caminho movido, a mudança é recusada e nada se move.

**Novo repositório** precisa de acesso a **Definições > Repositórios**; sem ele, o dropdown oferece os repositórios que existem, e sem nenhum a caixa diz `No repository yet: an admin adds one in Settings > Repositories.` O conteúdo que já está num repositório mantém o seu **Push** de um clique, que não pergunta nada.
