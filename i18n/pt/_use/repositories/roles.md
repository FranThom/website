---
layout: default
title: Funções
parent: Repositórios git
nav_order: 6
redirect_from:
  - /config/roles.html
translated_from: d8f1e94b5f472de55673a33593062db118cf8d52
---

# Funções
{: .no_toc }

Mapear utilizadores e grupos para funções, sob controller_roles: em git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: as funções dizem quem pode iniciar sessão, que formulários cada utilizador vê e executa, e o que mais pode fazer na aplicação.

---

## As funções num repositório

As funções são uma lista sob `controller_roles:`, lida do repositório com o tipo de utilização **Funções**, um repositório no máximo.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

O tipo de utilização **Funções** está em **Acesso** no passo **Utilização** de um repositório (ver [Os tipos de utilização](config-as-code.html#the-usage-types)). Qualquer ficheiro YAML do repositório, com qualquer nome e em qualquer pasta, que dê `controller_roles:` no nível de topo contém funções: um ficheiro pode contê-las todas, ou podem estar repartidas por vários, servidas pela ordem dos seus ficheiros. Uma função é encontrada pelo seu nome, por isso é dada uma só vez, num só ficheiro.

Cada função é verificada por si: uma que não é válida é recusada sozinha, servindo-se entretanto a última versão lida, e as outras são servidas. Uma função que nomeia um grupo ou utilizador local, um runner ou um cofre de segredos que não existe é servida tal como está, e o nome é indicado na página do repositório e na saída do seu pull, para que um erro de escrita não passe despercebido. As funções `admin` e `default` existem sempre: a que um pull deixa de dar mantém a sua última versão, senão `admin` contém `local/admins` e `default` nada mais do que as predefinições da aplicação.

Sem um repositório para elas, as funções são as da configuração base: a sua cópia na base de dados, ou o ficheiro em [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) (ver [De onde é lida a configuração base](../customization/configuration.html#where-the-base-configuration-is-read-from)). Ligar **Funções** num repositório escreve-as nele, à espera do seu **Push** (ver [Ligar ou desligar uma utilização](config-as-code.html#turning-a-usage-on-or-off)).

---

## Campos de uma função

Cada entrada de `controller_roles:` tem estes campos; uma função nomeia pelo menos um grupo ou um utilizador, à exceção da função `default`.

| Campo | O que contém |
|---|---|
| `name` | O nome da função, único entre as funções; um formulário lista-o nas suas `roles` |
| `description` | Para que serve a função, mostrado na lista de funções |
| `groups` | Os grupos cujos membros recebem a função, cada um com o seu prefixo: `local/operators`, `ldap/Domain Admins` |
| `users` | Os utilizadores que recebem a função, cada um com o seu prefixo: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | O que os utilizadores da função podem fazer, ver [Opções de função](#role-options) |
| `credentials` | As credenciais que os utilizadores da função podem usar, como expressões regulares que abrangem o nome inteiro (a partir da 7.0.0) |
| `secretStores` | Os cofres de segredos que os utilizadores da função podem ler diretamente, pelo nome (a partir da 7.0.0) |
| `runners` | Os runners em que as tarefas da função podem correr, pelo nome (a partir da 7.0.0) |

Um utilizador em que nenhuma das funções lista `credentials` pode usar todas as credenciais. Assim que uma das suas funções as lista, pode usar o que qualquer das funções que as listam permite, e a função `admin` nunca é limitada; `__self__` é a própria base de dados do AnsibleForms. Um lançamento que precisa de uma credencial que as funções não permitem é recusado antes de a tarefa ser criada. `secretStores` e `runners` combinam-se entre funções da mesma forma: `runners` limita o `runner` do formulário, ou o runner predefinido quando não nomeia nenhum.

---

## Quem recebe uma função

Uma função nomeia os seus membros pela sua origem e pelo seu nome, e um utilizador recebe todas as funções que o nomeiam a ele ou a um dos seus grupos.

| Prefixo | Nomeia | Mapeamento |
|---|---|---|
| `local/` | Um utilizador ou grupo local | [Contas locais](../authentication/local.html#mapping-to-roles) |
| `ldap/` | Um utilizador LDAP pelo seu nome de utilizador, um grupo pelo seu CN, ambos sensíveis a maiúsculas e minúsculas | [LDAP](../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Um utilizador do Microsoft Entra ID pelo seu UPN, um grupo pelo seu object id (preferível) ou nome de apresentação | [Microsoft Entra ID](../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Um utilizador OIDC pelo seu `preferred_username`, um grupo tal como o dá a claim de grupos do fornecedor | [OpenID Connect](../authentication/oidc.html#mapping-to-roles) |

`azuread/`, o prefixo do Entra ID de antes da 7.3, continua a funcionar como `entraid/`, obsoleto e removido na 8.0; a aplicação escreve `entraid/`. Um token bearer [JWT](../authentication/jwt.html) corresponde como um início de sessão OIDC. Como um início de sessão encontra os grupos de um utilizador está descrito em [Do utilizador às funções](../authentication/#from-user-to-roles), e as vistas [Conta](../profile/account.html) e [Permissões](../profile/permissions.html) do perfil mostram a cada utilizador o que recebeu.

---

## As funções admin e default

Cada conjunto de funções tem uma função `admin` e uma função `default`, e a página de funções mostra ambas como **Obrigatório**: uma gravação sem uma delas é recusada. Os membros de `admin` são administradores: todos os formulários, o designer, as definições e os utilizadores. Uma função com outro nome também torna os seus membros administradores com a [opção `admin`](#role-options), assim uma equipa mantém a sua própria nomenclatura (`platformAdmins`, `infra_admins`). Quando as funções não podem ser lidas de todo, os membros de `local/admins` continuam a receber a função `admin`, para poderem iniciar sessão e corrigi-las.

Todos os utilizadores com sessão iniciada têm a função `default`, por isso um formulário com `roles: [default]` está aberto a todos os que podem iniciar sessão. Não há acesso anónimo: ninguém recebe esta função sem iniciar sessão. Não nomeia grupos nem utilizadores, já que se aplica a todos, e as suas `options` são as predefinições de todos, tal como descrito em [Opções de função](#role-options).

`default` chamava-se `public` antes da 7.0.0, e o nome antigo continua a funcionar:

- **Num formulário**, `roles: [public]` continua a corresponder a todos os utilizadores, sem alterações nos repositórios.
- **Na configuração base**, uma função chamada `public` é renomeada `default` ao carregar, com cópia prévia.
- **Num template ytt**, a função só é renomeada no que ele produz, com um aviso; a 8.0 recusa aí `public`.

Um conjunto de funções com uma função `default` e uma função `public` é recusado, porque são a mesma função.

---

## Editar as funções na aplicação

As funções também se editam em **Definições > Acesso > Funções**, e uma gravação escreve-as de volta onde são lidas. **Adicionar função** abre o assistente **Nova função**, em quatro passos desde a 7.8.0:

| Passo | O que pede |
|---|---|
| **Detalhes** | O nome, único entre as funções, e a descrição. **Seguinte** espera por um nome que nenhuma outra função tenha |
| **Permissões** | As [opções de função](#role-options), nos seus quatro grupos, a partir das predefinições de todos |
| **Utilizadores** | Os utilizadores que a função nomeia, cada um escolhido com **Adicionar utilizador** |
| **Grupos** | Os grupos que a função nomeia, cada um escolhido com **Adicionar grupo** |

**Guardar**, no último passo, adiciona a função e guarda as funções; quando a gravação é recusada, o assistente fica aberto e nada é adicionado. Uma linha da lista abre a página da função, com os separadores **Detalhes** (nome, descrição e permissões), **Utilizadores**, **Grupos** e **Formulários**. **Adicionar função** fica desativado enquanto as funções não puderem ser guardadas a partir da página, por exemplo quando vêm de um template ytt.

Um utilizador com acesso às definições altera as funções, mas só um administrador altera quem a função `admin` torna administrador, e nenhuma gravação pode tirar a administração ao administrador que a faz. Uma gravação é recusada enquanto alguém detém o [bloqueio do designer](../designer/lock.html).

Com um repositório para as funções, uma gravação escreve só as funções que alterou, cada uma no seu próprio ficheiro, mantendo os comentários e as outras entradas, e a alteração espera pelo **Push** do repositório. É recusada enquanto o repositório não está clonado, enquanto as suas funções são um template ytt, ou enquanto o git contém uma função que a aplicação recusa: corrija-a primeiro no git.

---

## Opções de função

As `options` de uma função ligam ou desligam funcionalidades para os seus membros. A página da função mostra-as em quatro grupos, cada opção com um (i) que diz o que concede, o mesmo texto que a vista **Permissões** do perfil mostra:

| Opção | Permite ao utilizador | Predefinição |
|---|---|---|
| **Definições** | | |
| `showSettings` | Ver e alterar todas as páginas de definições; o registo do servidor e as cópias de segurança têm as suas próprias opções | Só admins |
| `showAppearanceSettings` | Alterar as definições de aparência, sem as outras definições (a partir da 7.3.0) | Desligado |
| `showConnectionsSettings` | Gerir as definições de ligações (credenciais, runners e mais), sem as outras definições (a partir da 7.3.0) | Desligado |
| `showLogs` | Ver o registo do servidor | Só admins |
| `showAuditLog` | Ver o registo de auditoria, sem as outras definições (a partir da 7.3.0) | Só admins |
| `allowBackupOps` | Fazer cópias de segurança e restaurar a base de dados | Só admins |
| **Designer** | | |
| `showDesigner` | Ver e usar o designer | Só admins |
| `allowFormDesign` | Editar os formulários, as categorias e as constantes no designer. Sem ela, só leitura (a partir da 7.3.0) | Ligado |
| `designAllForms` | Ver e editar todos os formulários no designer. Sem ela, só os formulários das funções do utilizador (a partir da 7.5.0) | Ligado |
| `allowPlaybookDesign` | Editar os playbooks no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `designAllPlaybooks` | Ver e editar todos os playbooks no designer. Sem ela, só os que os formulários do utilizador usam ou que nenhum formulário usa ainda (a partir da 7.5.0) | Ligado |
| `allowWorkflowDesign` | Editar os workflows no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `designAllWorkflows` | Ver e editar todos os workflows no designer. Sem ela, só os que os formulários do utilizador usam ou que nenhum formulário usa ainda (a partir da 7.5.0) | Ligado |
| `allowInventoryDesign` | Editar os inventários no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `allowVarsFileDesign` | Editar os ficheiros de variáveis no designer: guardá-los, criá-los, removê-los e enviá-los (push). Sem ela, só leitura | Ligado |
| `allowRteDesign` | Editar os [ambientes de execução](../rte/designer.html) no designer. Sem ela, só leitura (a partir da 7.8.0) | Ligado |
| `allowRteBuild` | Construir os ambientes de execução num [builder](../rte/builder.html) (a partir da 7.8.0) | Só admins |
| `manageBuilders` | Adicionar, aprovar, rejeitar e remover os builders (a partir da 7.8.0) | Só admins |
| **Tarefas** | | |
| `showJobs` | Ver a página de tarefas | Ligado |
| `showAllJobLogs` | Ver as tarefas de todos os utilizadores, não só as suas | Só admins |
| `manageAllJobs` | Abortar, eliminar e relançar as tarefas de todos os utilizadores; eliminar e relançar também precisam das duas opções abaixo (a partir da 7.3.0) | Só admins |
| `showExtravars` | Ver os extravars de um formulário e de uma tarefa | Ligado |
| `showDebugButtons` | Ver os botões de depuração num formulário | Ligado |
| `showArtifacts` | Ver os artefactos de uma tarefa: o que uma tarefa do AWX devolve, ou o que um playbook recolheu com `set_stats` | Ligado |
| `allowVerboseMode` | Executar tarefas em modo verboso | Ligado |
| `allowJobRelaunch` | Relançar uma tarefa com os dados do formulário de uma execução anterior | Só admins |
| `allowJobDeletion` | Eliminar tarefas: as próprias, ou as de todos os utilizadores com `manageAllJobs`. Sem ela, o histórico de tarefas fica completo (a partir da 7.3.0) | Ligado |
| `allowScheduledJobs` | Criar e gerir agendamentos recorrentes e únicos, na página **Agendamentos** (consulte o aviso abaixo) | Só admins |
| `allowPlannedJobs` | Planear uma tarefa para correr uma vez a uma hora definida (**Executar mais tarde**) | Ligado |
| `allowStoredJobs` | Guardar os dados de um formulário e voltar a carregá-los mais tarde | Ligado |
| `allowStoredJobsShare` | Partilhar uma [tarefa guardada](../jobs/stored-jobs.html) com outros utilizadores, que a carregam a partir do formulário; continua a ser sua (a partir da 7.5.0) | Só admins |
| `allowStoredJobsViewAll` | Ver e carregar as tarefas guardadas que outros utilizadores partilharam (a partir da 7.5.0) | Só admins |
| `allowFileUploads` | Carregar ficheiros pelos campos de ficheiro de um formulário (a partir da 7.3.0) | Ligado |
| **Acesso e integrações** | | |
| `admin` | Ser administrador, como os membros da função `admin`: todos os formulários, o designer, as definições e os utilizadores (a partir da 7.6.0) | Desligado; sempre ligado para `admin`, nunca para `default` |
| `allowLogin` | Iniciar sessão no AnsibleForms | Ligado |
| `allowChat` | Usar o [assistente de chat](../chat/), quando está ativado | Ligado |
| `allowMcp` | Usar o [servidor MCP](../mcp/) a partir de um agente de IA, quando está ativado | O `allowChat` da função |
| `allowApiTokens` | Criar [tokens de API](../profile/api-token.html) para scripts, até à duração máxima que a instância permite (a partir da 7.3.0) | Só admins |
| `extendedTokenExpiration` | Criar também tokens de API que nunca expiram; precisa de `allowApiTokens` | Desligado |

Algumas opções incluem outras, e a página da função mostra as incluídas ligadas e a cinzento:

- **`showSettings`** concede também `showAppearanceSettings`, `showConnectionsSettings` e `showAuditLog`.
- **`manageAllJobs`** concede também `showAllJobLogs`, já que atuar sobre as tarefas de todos implica vê-las.
- **As opções de design** só contam com `showDesigner`, e `extendedTokenExpiration` só com `allowApiTokens`.

Até à 7.2.0, `showAllJobLogs` também deixava um utilizador abortar e eliminar as tarefas que mostrava; a partir da 7.3.0 isso requer `manageAllJobs`. Uma função de antes da 7.3.0 com `extendedTokenExpiration` e sem `allowApiTokens` recebe `allowApiTokens`, para manter os seus tokens.

`designAllForms`, `designAllPlaybooks` e `designAllWorkflows` estão sempre ligadas para os admins, e o que o designer mostra a um utilizador sem elas é descrito em [Designers limitados](../designer/#limited-designers).

`admin` torna administradores os utilizadores de uma função, seja qual for o seu nome: recebem a função `admin` ao iniciar sessão, com as suas predefinições. Só um administrador a liga numa função que tem membros, ou adiciona membros a uma função assim, e é recusada uma gravação das funções que tiraria a administração ao administrador que as guarda.

**Só admins** significa ligado para os utilizadores que têm a função `admin`, e desligado para todos os outros. Quando um utilizador corresponde a várias funções, as opções combinam-se assim:

- **Entre as funções do utilizador**, uma opção só fica ligada quando todas as que a definem concordam: um `false` explícito ganha.
- **A função `default`** preenche as opções que nenhuma das outras funções do utilizador define, como predefinições para todos.
- **As opções não definidas em lado nenhum** recebem a predefinição da tabela.

`showExtraVars`, com V maiúsculo, é aceite como outra grafia de `showExtravars`; quando qualquer das grafias é `false`, a opção fica desligada.

{: .warning }
> Trate `allowScheduledJobs` como uma opção de nível de admin. Os agendamentos não pertencem ao utilizador que os criou: todos os utilizadores com a opção veem e podem alterar todos os agendamentos. Um agendamento também corre com direitos de admin, para qualquer formulário, seja qual for o acesso do seu criador. Conceda-a só a funções em que confiaria como admins.

{: .warning }
> `allowLogin: false` na função `default` bloqueia todos os utilizadores cujas outras funções não definam `allowLogin: true`, incluindo os admins. Volte a concedê-la nas funções que têm de iniciar sessão antes de guardar.
