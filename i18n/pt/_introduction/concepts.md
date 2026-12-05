---
layout: default
title: Conceitos
nav_order: 4
translated_from: c26a34732c013100ca19a6f009ead19630bce9c8
---

# Conceitos
{: .no_toc }

Os termos usados ao longo desta documentação, cada um com ligação para a sua página
{: .fs-6 .fw-300 }

---

## Glossário

Os termos usados ao longo desta documentação:

| Termo | Significado |
|---|---|
| **[Formulário](forms/)** | Uma definição YAML que recolhe dados e executa um playbook, um template ou um workflow |
| **[Campo de formulário](formfields/)** | Uma entrada de um formulário, como `text`, `enum` ou `checkbox`; o seu valor torna-se uma extravar |
| **[Categoria](repositories/categories.html)** | Um grupo na árvore de formulários mostrada na página Formulários, guardado em `controller_categories:` |
| **[Função](repositories/roles.html)** | Um conjunto de utilizadores e grupos; um formulário lista as funções que o podem ver e executar, `default` para toda a gente |
| **[Expressão](expressions/)** | JavaScript que calcula o valor de um campo, no navegador (`runLocal: true`) ou no servidor |
| **[Extravars](formfields/)** | As variáveis enviadas ao playbook ou ao template, construídas a partir dos valores dos campos |
| **[Credencial](expressions/credentials.html)** | Um início de sessão guardado, cifrado com `ENCRYPTION_SECRET`: um utilizador e uma palavra-passe (e host, porta, base de dados), ou desde a 7.3.0 o endereço e os segredos de um diretório LDAP, de um fornecedor de SSO, de um runner ou de um HashiCorp Vault |
| **[Cofre de segredos](secret-stores/)** | Uma ligação ao HashiCorp Vault ou ao CyberArk que fornece o utilizador e a palavra-passe de uma credencial |
| **[Tarefa](gui/forms-and-jobs.html)** | Uma execução de um formulário, com o seu estado, extravars e saída, guardada no histórico de tarefas |
| **[Runner](runners.html)** | Onde uma tarefa é executada, adicionado em **Ligações > Runners**: um runner AnsibleForms (tipo `rte`) para playbooks, `awx` (AWX, ou as variantes `aap` ou `ascender`), `semaphore`, `rundeck` ou `jenkins` para templates e jobs. Um formulário escolhe um com `runner:`, ou é executado no runner predefinido do seu tipo |
| **[Runner AnsibleForms](rte/runner/)** | O runner próprio do AnsibleForms, do tipo `rte` (**AnsibleForms** na aplicação): o Runner, um programa em Go que executa cada tarefa num contentor ou pod próprio |
| **[Runner Node](rte/run.html)** | O primeiro runner AnsibleForms, o servidor iniciado com `AF_ROLE=rte`, que executa cada playbook no seu próprio contentor; obsoleto, removido na 8.0 |
| **[Ambiente de execução](runtime-environments.html)** | RTE, abreviado: a imagem em que uma tarefa corre, com python, ansible-core e as coleções (`ansibleforms-rte-full` ou uma sua) |
| **[Ponto de aprovação](forms/approval.html)** | Uma pausa numa tarefa até que um utilizador com uma função de aprovação a aprove ou rejeite |
| **[Workflow](workflows/)** | Um grafo de playbooks, aprovações e outros workflows ligados em caso de sucesso, de falha ou sempre, com a sintaxe do AWX |
| **[Formulário multistep](forms/multistep.html)** | Descontinuado desde a 7: um formulário que executa vários playbooks ou templates em sequência; um workflow substitui-o |
| **[Canal de notificação](notification-channels.html)** | Um servidor de email, um webhook do Slack ou do Teams, um chat do Telegram ou um webhook para onde vão as notificações e os pedidos de aprovação |
| **[Designer](designer/)** | O editor no navegador para formulários, playbooks, inventários e workflows, usado por uma pessoa de cada vez |
| **[Subform](forms/subform.html)** | Um conjunto reutilizável de campos que descreve as linhas de um campo `list` ou o objeto de um campo `yaml` |
| **[Constante](repositories/constants.html)** | Um valor que qualquer formulário pode indicar num placeholder, `$(NAME)`, guardado em `controller_constants:` |
| **[Configuração em git](repositories/config-as-code.html)** | As definições, as funções, as categorias e as constantes guardadas num repositório git, lidas e escritas nos dois sentidos |
| **[Config seed](seed/)** | Um ficheiro YAML (`CONFIG_SEED_PATH`) que declara os objetos de administração, como runners e credenciais |
| **[Pasta persistente](customization/paths.html)** | A pasta que contém os ficheiros que o AnsibleForms tem de manter entre reinícios e atualizações |
