---
layout: default
title: Como funciona
nav_order: 2
translated_from: 5ee77cccddbf3298e6520c784fd776d01685cef3
---

# Como funciona
{: .no_toc }

As partes de uma instalação, o que acontece num lançamento, e onde os dados são guardados
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Arquitetura

O controlador é um servidor Node.js que serve a aplicação web e uma API REST, apoiado por uma base de dados MySQL. Lê os formulários de ficheiros YAML e não executa nada por si: entrega cada tarefa a um [runner](runners.html). Um playbook vai para um [runner AnsibleForms](rte/runner/), que executa `ansible-playbook` num contentor próprio para cada tarefa, a partir da imagem de um [ambiente de execução](runtime-environments.html), e um template ou job vai para o AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Arquitetura do AnsibleForms</title>
<desc id="afd-desc">O navegador e um cliente MCP opcional comunicam com o controlador. O controlador guarda os seus dados no MySQL e na pasta persistente, e liga-se a fontes de dados, cofres de segredos, repositórios git, fornecedores de início de sessão, canais de notificação, servidores syslog e um fornecedor de modelos opcional. Entrega cada tarefa a um runner: um playbook a um de um ou mais runners AnsibleForms, cada um através de um WebSocket, que executam o ansible-playbook num contentor por tarefa e devolvem a saída, o contentor a partir da imagem de um ambiente de execução, e um template ou job ao AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:13px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:11px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="94" text-anchor="middle">Navegador</text>
<text class="afd-s" x="105" y="112" text-anchor="middle">formulários, designer,</text>
<text class="afd-s" x="105" y="127" text-anchor="middle">tarefas, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Cliente MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">opcional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controlador</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Aplicação web e API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formulários, expressões</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, agendamentos</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Servidor MCP (opcional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Fontes de dados</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">BD, APIs REST, ficheiros</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Cofres de segredos</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repositórios git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formulários, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Fornecedores de login</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notificações</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">email, Slack, Teams, webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Servidores syslog</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">o registo, a auditoria</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Fornecedor de modelos</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">opcional, assistente de chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Pasta persistente</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">config, formulários, playbooks</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="441" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="458" text-anchor="middle">tarefas, utilizadores,</text>
<text class="afd-s" x="285" y="472" text-anchor="middle">credenciais</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="416" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="422" width="150" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="395" y="428" width="150" height="60" rx="8"/>
<text class="afd-t" x="470" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="470" y="471" text-anchor="middle">um ou mais</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Contentor da tarefa</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">de uma imagem RTE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">um contentor por tarefa</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">tarefas, saída</text>
<text class="afd-s" x="448" y="364">playbooks por WebSocket</text>
</svg>
</div>

Os componentes do diagrama têm cada um a sua função:

| Componente | Função |
|---|---|
| **Navegador** | A aplicação web em Vue: os formulários, o [Designer](gui/designer-and-git.html), o histórico de tarefas e as definições |
| **Controlador** | Avalia os formulários, regista as tarefas, executa os workflows e os agendamentos, entrega cada tarefa ao seu runner e acompanha-a, e serve a [API REST](api/) |
| **Runners** | Onde as tarefas são executadas, adicionados em **Ligações > Runners**: um formulário indica um com `runner: <name>`, ou usa o runner predefinido do seu tipo (consulte [Runners](runners.html)) |
| **Runner AnsibleForms** | Um ou mais [runners AnsibleForms](rte/runner/): cada um executa os [formulários ansible](forms/ansible.html) num contentor por tarefa, a partir da imagem de um [ambiente de execução](runtime-environments.html) com as suas bibliotecas python e coleções, e devolve a saída e o estado final ao controlador através de um WebSocket, sem credenciais da base de dados (consulte [Como corre uma tarefa](run/)) |
| **AWX / AAP / Ascender, Semaphore, Rundeck, Jenkins** | Runners para templates e jobs: os [formulários AWX](forms/awx.html) lançam um job template ou um workflow template, os formulários [Semaphore](forms/semaphore.html), [Rundeck](forms/rundeck.html) e [Jenkins](forms/jenkins.html) lançam um dos seus jobs, e o controlador acompanha a sua saída |
| **MySQL / MariaDB** | Contém as tarefas e a sua saída, os utilizadores, as credenciais e as ligações; só o controlador a lê e escreve |
| **Pasta persistente** | Contém as funções, as categorias e as constantes que nenhum repositório contém, os ficheiros de formulários, os playbooks, os registos e as cópias de segurança |
| **Fontes de dados** | Preenchem os campos: [consultas a bases de dados](formfields/enum.html), [APIs REST](expressions/rest-apis.html), ficheiros e [outras funções](expressions/remote.html) |
| **Cofres de segredos** | Fornecem o utilizador e a palavra-passe de uma credencial no momento da utilização, consulte [Cofres de segredos](secret-stores/) |
| **Repositórios git** | Mantêm os formulários, os playbooks e as definições da aplicação sob controlo de versões |
| **Fornecedores de login** | Iniciam a sessão dos utilizadores: [LDAP, Entra ID e OIDC](authentication/), ao lado dos utilizadores locais |
| **Canais de notificação** | Transportam as [notificações](forms/notifications.html) e os pedidos de aprovação: [email, Slack, Microsoft Teams, Telegram ou um webhook](notification-channels.html) |
| **Servidores syslog** | Recebem o registo e o registo de auditoria à medida que são escritos, consulte [Syslog](production/logs.html#syslog) |
| **Cliente MCP, chat** | Opcionais, ambos desligados por predefinição: o [servidor MCP](mcp/) e o [assistente de chat](chat/), que precisa de um fornecedor de modelos |

Por predefinição, um contentor executa o controlador, com a aplicação web e o trabalho em segundo plano, ao lado de um runner AnsibleForms. Para vários nós da aplicação por trás de um balanceador de carga e um worker que executa o trabalho em segundo plano, consulte [Escalar](production/scaling.html), e para mais runners [Vários runners](rte/several.html).

### Construído com

Cada parte assenta nestes componentes:

| Parte | Tecnologia |
|---|---|
| **Controlador** | Node.js e Express |
| **Base de dados** | MySQL ou MariaDB |
| **Interface web** | Vue 3, com Bootstrap 5 e Font Awesome |
| **Runner AnsibleForms** | Go, que executa cada tarefa com Docker, Podman ou Kubernetes |

---

## O que acontece quando lança um formulário

Um lançamento passa pelos mesmos passos, venha do navegador ou da [API REST](api/jobs.html):

1. **Carregar** : o controlador envia apenas os formulários que as [funções](repositories/roles.html) do utilizador permitem, e avalia as expressões do servidor
2. **Submeter** : o navegador transforma os valores dos campos em extravars e envia-os para `POST /api/v2/job`
3. **Verificar** : o controlador volta a carregar o formulário para as funções do utilizador e, com a [validação do lançamento](launch-validation/) ativa, verifica os valores
4. **Registar** : a tarefa é guardada com o estado `running`, e o que o AnsibleForms diz ao playbook sobre a tarefa (o seu ID, o formulário, o utilizador, a versão) é adicionado às extravars como `__ansibleforms__`
5. **Aprovar** : um formulário com um ponto de [`approval`](forms/approval.html) espera até que um aprovador aceite a tarefa
6. **Credenciais** : para um playbook, o controlador (nunca o runner) lê as credenciais do formulário a partir da base de dados ou de um [cofre de segredos](secret-stores/)
7. **Executar** : a tarefa vai para o seu runner, aquele que o formulário indica com `runner:` ou o predefinido do seu tipo. Para um playbook, o controlador envia a tarefa ao seu runner AnsibleForms através do WebSocket do runner, com as credenciais seladas para ele, e o runner executa `ansible-playbook` num contentor novo (consulte [Como corre uma tarefa](run/)), e o AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins executa um template ou um job. Um [workflow](workflows/) executa os seus nós, cada um como uma tarefa própria no seu próprio runner
8. **Acompanhar** : o controlador guarda a saída na base de dados à medida que chega, enviada pelo runner através do seu socket no caso de um playbook, ou lida a partir dos outros runners. A página do formulário volta a ler a tarefa a cada dois segundos, e a página Tarefas acompanha-a em direto à medida que o controlador anuncia cada alteração
9. **Terminar** : a tarefa recebe o seu estado final, e as suas [`notifications`](forms/notifications.html) são enviadas por email e para os seus [canais de notificação](notification-channels.html) quando o formulário as pede

---

## Onde as coisas são guardadas

O AnsibleForms guarda o seu estado em dois sítios: a base de dados MySQL e a pasta persistente. Faça cópias de segurança de ambos.

### Na base de dados
{: .no_toc }

A base de dados, `AnsibleForms`, é criada no primeiro arranque (a menos que `ALLOW_SCHEMA_CREATION` seja `0`) e contém:

* as tarefas, as suas extravars e a sua saída, os agendamentos e as tarefas guardadas
* os utilizadores locais, os grupos e os tokens de API
* as credenciais, cifradas com `ENCRYPTION_SECRET`, e as ligações aos cofres de segredos
* os runners, os canais de notificação (incluindo o email), os servidores syslog, e as definições de LDAP, SSO, repositórios e do assistente de chat
* o registo de auditoria

### Na pasta persistente
{: .no_toc }

É `/app/dist/persistent` na imagem e `server/persistent` a partir do código-fonte; cada caminho tem a sua própria [variável](customization/paths.html):

| Caminho predefinido | Variável | Conteúdo |
|---|---|---|
| Configuração base | [`CONFIG_PATH`](customization/paths.html#env_CONFIG_PATH) | As funções que nenhum repositório contém (ver [Funções](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/#env_CATEGORIES_PATH) | As categorias que nenhum repositório contém (ver [Categorias](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/#env_CONSTANTS_PATH) | As constantes que nenhum repositório contém (ver [Constantes](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Os ficheiros de formulários, `.yaml` ou `.yml`, em subpastas se quiser |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Os playbooks dos formulários `ansible`, e o seu diretório de trabalho |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Os clones dos repositórios git |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | As cópias que o Designer faz antes de guardar |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | As cópias de segurança da base de dados |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Os ficheiros carregados através de campos `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | `ansibleforms.log` e `ansibleforms.errors.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | O certificado e a chave, quando `HTTPS` é `1` |
| `.env` | | As variáveis de ambiente guardadas a partir das páginas de definições (a menos que `ALLOW_ENV_EDIT` seja `0`) |

A chave SSH gerada fica em [`HOME_PATH`](customization/paths.html#env_HOME_PATH), fora da pasta persistente por predefinição.
