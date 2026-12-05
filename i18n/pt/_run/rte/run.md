---
layout: default
title: O runner Node
parent: Runner AnsibleForms
nav_order: 7
translated_from: 09d7d9e2404cf1f24fd7a8d4ca61ba71a7ad3260
---

# O runner Node
{: .no_toc }

O runner em Node.js: obsoleto, removido na 8.0 com o modo base de dados
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o runner Node corre durante toda a 7.x, mas um runner novo é o [Runner](runner/) em Go, cada tarefa num contentor.

---

## O que é

O runner Node é o controlador arrancado com `AF_ROLE=rte`, ao lado de python e ansible, sem interface web. É o primeiro runner do AnsibleForms 7, e o único que fala o modo base de dados obsoleto. A sua imagem é o próprio ambiente de execução: uma das [imagens publicadas](images.html), `ansibleforms-rte-base`, `-core` ou `-full`, ou uma construída sobre elas, e cada playbook corre dentro do seu contentor como processo filho. Está obsoleto, e é removido na 8.0 juntamente com o modo base de dados.

---

## Como corre uma tarefa

O runner Node é um contentor que corre você mesmo, ao lado do controlador ou noutra rede: o AnsibleForms nunca cria nenhum. Isto percorre o que partilha com o controlador, e o que acontece dentro dele desde o momento em que um formulário é lançado até o processo do playbook desaparecer:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 500" role="img" aria-labelledby="afr-title afr-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afr-title">Como o runner Node corre um playbook</title>
<desc id="afr-desc">Num host de contentores ou num cluster Kubernetes, ambos geridos pelo operador, o contentor do controlador e um ou mais contentores de runner Node mantêm cada um um WebSocket entre eles, aberto pelo controlador (entrada) ou pelo runner (saída). Só o controlador fala com a base de dados. 1: o navegador lança um formulário no controlador. 2: o controlador guarda a tarefa na base de dados, escolhe o runner e sela para ele os segredos da tarefa. 3: o controlador envia a tarefa pelo socket. 4: o runner reclama-a e obtém os ficheiros da tarefa, da sua cache ou do controlador. 5: o runner arranca o ansible-playbook como processo filho, um por tarefa, até RTE_MAX_JOBS. 6: o playbook chega aos hosts geridos. 7: o runner escreve a saída, os eventos e o fim no seu spool e envia-os pelo socket; o controlador guarda-os na base de dados e confirma a sua receção. 8: o navegador acompanha a tarefa através do controlador. O volume do controlador só é montado no runner com RTE_FILES=local.</desc>
<style>
.afr-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afr-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afr-solid{fill:var(--body-background-color)}
.afr-back{stroke-opacity:.45}
.afr-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afr-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afr-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afr-opt{stroke-dasharray:5 4}
.afr-t{fill:currentColor;font-size:13px;font-weight:600}
.afr-p{fill:currentColor;font-size:12px;font-weight:600}
.afr-s{fill:var(--af-muted);font-size:11px}
.afr-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afr-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afr-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afr-n{fill:var(--link-color)}
.afr-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afr-zone" x="165" y="20" width="425" height="380" rx="14"/>
<text class="afr-h" x="181" y="44">Host de contentores ou cluster Kubernetes</text>
<text class="afr-s" x="181" y="61">gerido por si; um runner de saída pode estar noutra rede</text>
<rect class="afr-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afr-t" x="71" y="133" text-anchor="middle">Navegador</text>
<text class="afr-s" x="71" y="151" text-anchor="middle">formulários, tarefa</text>
<rect class="afr-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afr-h" x="260" y="114" text-anchor="middle">Controlador</text>
<text class="afr-s" x="260" y="131" text-anchor="middle">web, API, worker</text>
<rect class="afr-inner" x="202" y="142" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="161" text-anchor="middle">Runners</text>
<text class="afr-s" x="260" y="177" text-anchor="middle">selam os segredos</text>
<rect class="afr-inner" x="202" y="296" width="116" height="44" rx="8"/>
<text class="afr-t" x="260" y="315" text-anchor="middle">Hub de runners</text>
<text class="afr-s" x="260" y="331" text-anchor="middle">guarda e confirma</text>
<rect class="afr-main afr-solid afr-back" x="411" y="74" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid afr-back" x="403" y="82" width="165" height="278" rx="12"/>
<rect class="afr-main afr-solid" x="395" y="90" width="165" height="278" rx="12"/>
<text class="afr-h" x="477" y="114" text-anchor="middle">Runner Node</text>
<text class="afr-s" x="477" y="131" text-anchor="middle">AF_ROLE=rte, uid 1000</text>
<rect class="afr-inner" x="407" y="142" width="141" height="38" rx="8"/>
<text class="afr-t" x="469" y="160" text-anchor="middle">Ficheiros da tarefa</text>
<text class="afr-s" x="469" y="174" text-anchor="middle">em cache por hash</text>
<rect class="afr-proc" x="407" y="206" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="224" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc" x="407" y="242" width="141" height="28" rx="6"/>
<text class="afr-p" x="477" y="260" text-anchor="middle">ansible-playbook</text>
<rect class="afr-proc afr-opt" x="407" y="278" width="141" height="28" rx="6"/>
<text class="afr-s" x="477" y="296" text-anchor="middle">até RTE_MAX_JOBS</text>
<rect class="afr-inner" x="407" y="318" width="141" height="40" rx="8"/>
<text class="afr-t" x="477" y="336" text-anchor="middle">Spool</text>
<text class="afr-s" x="477" y="351" text-anchor="middle">até à confirmação</text>
<text class="afr-p" x="362" y="245" text-anchor="middle">um</text>
<text class="afr-p" x="362" y="260" text-anchor="middle">Web-</text>
<text class="afr-p" x="362" y="275" text-anchor="middle">Socket</text>
<rect class="afr-box" x="616" y="190" width="136" height="60" rx="10"/>
<text class="afr-t" x="684" y="215" text-anchor="middle">Hosts geridos</text>
<text class="afr-s" x="684" y="233" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afr-box afr-opt" x="616" y="276" width="136" height="74" rx="10"/>
<text class="afr-t" x="684" y="300" text-anchor="middle">Volume da app</text>
<text class="afr-s" x="684" y="318" text-anchor="middle">playbooks, inventários</text>
<text class="afr-s" x="684" y="334" text-anchor="middle">só RTE_FILES=local</text>
<rect class="afr-box" x="190" y="430" width="140" height="60" rx="10"/>
<text class="afr-t" x="260" y="455" text-anchor="middle">MySQL / MariaDB</text>
<text class="afr-s" x="260" y="473" text-anchor="middle">só do controlador</text>
<line class="afr-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="330" y1="161" x2="393" y2="161" marker-end="url(#afr-arrow)"/>
<line class="afr-ws" x1="393" y1="338" x2="332" y2="338" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="440" y1="180" x2="440" y2="204" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="576" y1="220" x2="614" y2="220" marker-end="url(#afr-arrow)"/>
<line class="afr-line afr-opt" x1="576" y1="313" x2="614" y2="313" marker-start="url(#afr-arrow)" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="225" y1="352" x2="225" y2="428" marker-end="url(#afr-arrow)"/>
<line class="afr-line" x1="295" y1="352" x2="295" y2="428" marker-end="url(#afr-arrow)"/>
<circle class="afr-n" cx="148" cy="124" r="9"/><text class="afr-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afr-n" cx="225" cy="405" r="9"/><text class="afr-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afr-n" cx="361" cy="161" r="9"/><text class="afr-nt" x="361" y="165" text-anchor="middle">3</text>
<circle class="afr-n" cx="532" cy="161" r="9"/><text class="afr-nt" x="532" y="165" text-anchor="middle">4</text>
<circle class="afr-n" cx="461" cy="192" r="9"/><text class="afr-nt" x="461" y="196" text-anchor="middle">5</text>
<circle class="afr-n" cx="595" cy="220" r="9"/><text class="afr-nt" x="595" y="224" text-anchor="middle">6</text>
<circle class="afr-n" cx="361" cy="338" r="9"/><text class="afr-nt" x="361" y="342" text-anchor="middle">7</text>
<circle class="afr-n" cx="295" cy="405" r="9"/><text class="afr-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afr-n" cx="148" cy="152" r="9"/><text class="afr-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

O diagrama mostra um socket por runner, seja qual for o lado que o abriu: o controlador liga-se a um runner de entrada, um runner de saída liga-se ao controlador (consulte [Modos](modes.html)). As mesmas mensagens circulam nos dois sentidos depois de aberto, e só o controlador lê e escreve na base de dados.

**O que tem dentro.** Um contentor, com o necessário para correr um playbook e nada mais:

* **O servidor** : o mesmo servidor Node.js que o controlador, arrancado com `AF_ROLE=rte` (definido na imagem) sob `tini`
* **O que fica de fora** : a interface web, o início de sessão, o agendador, o worker e todos os módulos de base de dados, que esta função não carrega
* **Onde está à escuta** : a sua `PORT` (`8000`): `/live` e `/ready` para as sondas e `/metrics` para o Prometheus, e, em modo de entrada, o socket a que o controlador se liga, `/rte/v1/socket`. Um runner de saída não aceita nenhuma ligação do controlador
* **Python e ansible** : trazidos pela camada de imagem que escolher (consulte [As imagens RTE](images.html#the-rte-images))
* **O utilizador** : o servidor e todos os playbooks correm como `node` (uid 1000), nunca como root

**O que partilha com o controlador.** O seu token, e com `RTE_FILES=local` os ficheiros do controlador. Com `RTE_FILES=transfer`, a predefinição, os playbooks e os inventários chegam com cada tarefa, e o runner não precisa de disco partilhado:

| Partilhado com o controlador | O que o runner faz com isso |
|---|---|
| `RTE_TOKEN` | Apresenta-o quando se liga ao controlador (saída), ou verifica-o quando o controlador se liga a ele (entrada). O controlador tem o mesmo valor na credencial AnsibleForms do runner, e os segredos da tarefa são selados com ele |
| O volume persistente, `/app/dist/persistent`, só com `RTE_FILES=local` | A pasta dos playbooks ([`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH)), ou o repositório de playbooks que o worker clonou em [`REPO_PATH`](../customization/paths.html#env_REPO_PATH), os inventários ([`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) e os repositórios de inventário) e os ficheiros carregados. O runner escreve os ficheiros de extravars da tarefa na pasta do playbook, por isso monte-a em leitura e escrita |
| A pasta ssh, `/home/node/.ssh` | A chave privada e o `known_hosts` que as ligações ssh do playbook usam: monte a do controlador, gerida nas suas páginas de definições, ou dê ao runner a sua própria |

O runner não clona nada: um repositório chega-lhe nos ficheiros de uma tarefa, ou no volume que partilha com o controlador. As collections, os roles e o `ansible.cfg` vêm da imagem, das pastas `/etc/ansible/collections`, `/etc/ansible/roles` e `/etc/ansible/ansible.cfg` quando os monta aí (o projeto Docker Compose fá-lo), ou de um `ansible.cfg` ao lado dos playbooks.

**A vida de uma tarefa.** Os números abaixo são os números do diagrama, para um formulário de playbook lançado a partir do navegador ou da API:

1. **Lançamento** : o controlador verifica o formulário e os seus valores, constrói os extravars e guarda a tarefa com o estado `running`. Um formulário com uma [aprovação](../forms/approval.html) para aqui até um aprovador a aceitar, e não chega a nenhum runner antes disso
2. **Escolher o runner** : o controlador fica com o runner que o formulário nomeia com `runner: <name>`, senão com o runner AnsibleForms predefinido, e guarda o seu nome na tarefa. Resolve as credenciais da tarefa a partir da base de dados ou de um [cofre de segredos](../secret-stores/), o seu acesso ansible e a sua palavra-passe de vault, e sela-os com AES-256-GCM sob uma chave derivada do token desse runner e do id da tarefa
3. **Entrega** : o nó do controlador que tem o socket do runner envia-lhe a tarefa: os extravars, as opções do formulário, os segredos selados e os hashes dos ficheiros da tarefa. Qualquer nó do controlador pode lançar a tarefa; o que tem o socket envia-a em dois segundos. Um runner cheio, ou um que não está ligado, faz a tarefa esperar, até [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)
4. **Reclamação** : o runner responde `claimed`, ou `refused` quando está cheio, a parar, não consegue abrir os segredos, ou a tarefa chega com outro [contrato](images.html#the-contract) que não o seu. Com `RTE_FILES=transfer` vai buscar os playbooks e os inventários à sua cache pelo seu hash, pede ao controlador um hash que não tem, e desempacota-os numa pasta própria da tarefa
5. **Arranque** : na pasta do playbook (mais o `playbookSubPath` do formulário, que tem de existir) escreve dois ficheiros: `extravars_<id>.json` com os valores do formulário e as credenciais, e um oculto com o acesso ansible. Depois arranca `ansible-playbook` como seu próprio processo filho, sem shell, num grupo de processos próprio, com `-e @` esses ficheiros, um `-i` por inventário, e as tags, o limit, o check, o diff e a verbosidade do formulário. A palavra-passe de vault entra por stdin, nunca num ficheiro nem na linha de comandos, e o processo corre como `node` com um ambiente filtrado (ver abaixo)
6. **Execução** : o playbook liga-se aos hosts geridos a partir do contentor do runner, por ssh com a chave e o `known_hosts` de `/home/node/.ssh`, com `sshpass` para um acesso por palavra-passe, ou pelas APIs que os seus módulos chamam. É o runner, não o controlador, que precisa de chegar a eles
7. **Saída e fim** : o runner agrupa o stdout e o stderr a cada meio segundo ou 64 KB, com as credenciais mascaradas, e numera cada lote. Escreve cada item no spool da tarefa no seu disco antes de o enviar: a saída, os eventos, o registo da tarefa de `.joblogs/job_log_<id>.log` (a cada 2 segundos), o início e o fim com o estado final (`success`, `failed` ou `aborted`). O controlador guarda cada item uma vez e confirma a sua receção, e o runner descarta o spool quando o fim fica guardado. Para além de [`PROCESS_MAX_BUFFER`](../customization/server.html#env_PROCESS_MAX_BUFFER) bytes num fluxo (50 MB por predefinição) não envia mais, e o playbook continua. O controlador envia depois as [notificações](../forms/notifications.html) do formulário
8. **Acompanhamento** : o navegador nunca fala com o runner: a página do formulário volta a ler a tarefa através do controlador a cada 2 segundos, e a página Tarefas acompanha-a em direto à medida que o controlador guarda cada item

**Um socket que cai.** O playbook continua. O runner volta a ligar-se (saída), ou um nó do controlador liga-se de novo a ele (entrada), e reenvia o que o controlador ainda não tinha confirmado: o controlador salta o que já guardou, por isso nenhuma linha se perde nem é guardada duas vezes. Isto vale enquanto o socket voltar dentro de [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES), 60 por predefinição: o controlador só escreve o heartbeat do runner enquanto o seu socket está aberto, e quando esse heartbeat é mais antigo do que isso o worker termina as tarefas em execução do runner como abandonadas, mesmo que os seus playbooks continuem a correr, e pausa as que guardaram [pontos de controlo](../jobs/pausing.html#resuming-after-a-runner-restart). Mantenha o spool ([`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH)) num volume, para que um runner reiniciado continue a enviar o que tinha guardado. Um playbook que estava a correr quando o seu runner reiniciou não pode continuar: o controlador termina a sua tarefa como abandonada quando o runner volta sem ela.

**Abortar.** Abortar marca a tarefa como abortada, e o nó do controlador que tem o socket do runner envia `cancel` em dois segundos. O runner envia `SIGTERM` ao grupo de processos do playbook, por isso o `ansible-playbook` e todos os forks que arrancou param juntos, e a tarefa termina `aborted`. Um cancel que chega antes da sua tarefa é guardado durante um minuto, e a tarefa arranca então já abortada.

**Limpeza.** Assim que o processo termina, seja qual for o resultado, o runner remove os dois ficheiros de extravars (um formulário com `keepExtravars` mantém o visível, nunca o oculto), o ficheiro de artefactos em `/tmp`, o ficheiro de registo da tarefa e a pasta de ficheiros da própria tarefa. O fim é guardado uma vez: um segundo escritor, como o controlador a falhar uma tarefa que o runner já terminou, não altera nada.

**Um processo por tarefa, não um contentor por tarefa.** O AWX e o AAP arrancam um pod ou contentor novo a partir de uma imagem de execution environment para cada tarefa. O runner Node não arranca nada: o seu contentor já está a correr, e cada tarefa é um processo filho dentro dele. Uma tarefa arranca sem descarregar uma imagem nem agendar um pod, e o AnsibleForms não precisa de direitos no seu motor de contentores nem no seu cluster. Em troca, os playbooks que correm num runner Node partilham o seu CPU, a sua memória, `/tmp`, a pasta pessoal e o python: dê ao contentor recursos suficientes para `RTE_MAX_JOBS` playbooks com os seus forks. Para mudar o que um playbook pode usar, mude a imagem, não a tarefa.

---

## Definições

O que um runner precisa depende do seu modo (consulte [Modos](modes.html)). Todos os runners leem estas:

| Variável | Significado |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | Desde a 7.3.0: `outbound` (liga-se ao controlador), `inbound` (o controlador liga-se a ele) ou `database` (obsoleto, a predefinição em toda a 7.x) |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | O token entre o controlador e o runner, com pelo menos 16 caracteres; o runner recusa-se a arrancar sem ele |
| [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Quantos playbooks corre ao mesmo tempo, `10` por predefinição (`0` significa sem limite). Uma tarefa para um runner cheio espera até um playbook terminar |
| [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Ao parar, quanto tempo espera pelos seus playbooks em execução, `25` por predefinição; os que ainda estiverem a correr terminam então como abandonados |
| [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) | Lida pelos nós do controlador e pelo worker, não pelo runner: quanto tempo uma tarefa espera por um runner cheio ou a parar, `60` por predefinição |
| [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH), `PROCESS_MAX_BUFFER` | A pasta dos playbooks e o limite de saída: lidas pelo runner, por isso defina-as no seu ambiente |
| `LISTEN_HOST` | Desde a 7.3.0: o endereço onde os seus listeners escutam, todas as interfaces por predefinição; `127.0.0.1` quando nada se liga a ele de fora (um runner de saída) |

Um runner num modo socket, `outbound` ou `inbound`, lê também estas, e nenhuma `DB_*` nem `ENCRYPTION_SECRET`:

| Variável | Significado |
|---|---|
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | O endereço do controlador tal como as pessoas o abrem, como `https://forms.example.com`. Saída: o endereço a que se liga. Entrada: o endereço da sua única chamada de registo |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `1` (predefinição): o certificado do controlador tem de ser válido. `0` aceita qualquer um, só dentro de uma rede de confiança |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | O nome do seu runner, que os formulários nomeiam com `runner:`. Não definida: o seu id de nó, `rte-<hostname>-<port>`, que muda com o contentor: defina-a em produção |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Opcional, só da primeira vez: um join token, criado através da API, que aprova o seu runner de imediato em vez de esperar por um admin (consulte [Join tokens](../runners/list.html#join-tokens)) |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | Entrada, quando pede para aderir: o endereço a que o controlador se liga, como `http://rte-dmz.example.com:8000` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (predefinição): o controlador envia os playbooks e os inventários com a tarefa. `local`: corre a partir das suas próprias pastas montadas |
| [`RTE_SPOOL_PATH`](../customization/server.html#env_RTE_SPOOL_PATH) | Onde a saída, os eventos e o fim de cada tarefa esperam até o controlador os guardar, `<persistent>/rte-spool` por predefinição: mantenha-o num volume |
| [`RTE_CACHE_PATH`](../customization/server.html#env_RTE_CACHE_PATH) | Com `transfer`: onde se guardam as pastas que o controlador enviou, `<persistent>/rte-files` por predefinição |
| [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Com `transfer`: quanto podem ocupar essas pastas, `1024` por predefinição; as usadas há mais tempo saem primeiro, e `0` não guarda nenhuma |
| [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) | Lida pelo controlador, não pelo runner: a maior pasta que envia com `transfer`, `512` por predefinição |

`CONTROLLER_URL` e `CONTROLLER_TLS_VERIFY` são novas na 7.8.0: um runner de uma versão anterior lê `APP_URL` e `APP_TLS_VERIFY`. Os nomes antigos estão obsoletos desde a 7.8.0 e são removidos na 8.0. Um runner ainda lê um deles quando o seu nome novo não está definido, com um aviso no arranque, e o nome novo prevalece quando ambos estão definidos.

Num runner em modo socket, `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `RTE_FILES` e `RTE_CACHE_MB` também podem ser definidas na sua página de runner, no separador Definições: um valor aí prevalece sobre a variável, que então só preenche um campo deixado vazio (consulte [O separador Definições](../runners/runner-page.html#the-settings-tab)). Um valor fora do intervalo é levado ao seu limite, e o runner indica-o quando arranca.

Um runner em modo base de dados (obsoleto) lê em vez disso as definições da base de dados, e regista-se a si próprio:

| Variável | Significado |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Os próprios valores do controlador: o runner lê as suas tarefas da base de dados e escreve lá a sua saída |
| [`RTE_URL`](../customization/server.html#env_RTE_URL) | O endereço em que o controlador chama o runner, como `http://rte:8000`. O runner recebe o nome do seu host (`rte`), por isso os formulários podem usar `runner: rte` |
| [`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER) | Obsoleta na 7.3.0, com o modo base de dados: um runner em modo socket adere com um join token em vez disso. `1` (predefinição): o runner adiciona-se a si próprio em **Ligações > Runners** no seu arranque, e o primeiro torna-se o runner predefinido. `0`: adicione-o lá você mesmo, ou no [config seed](../seed/) |
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | O próprio valor do controlador, necessário só para se registar (o token do runner é guardado cifrado); deixe-a de fora com `RTE_REGISTER=0` |

Em modo base de dados, sem `RTE_URL` o runner regista o seu endereço IP e a sua porta com o nome `rte-<hostname>-<port>`, que mudam quando o contentor é recriado: defina `RTE_URL` em produção. O worker remove um runner que se registou a si próprio 10 minutos depois do seu último heartbeat.

---

## Arrancá-lo

O runner corre os playbooks, por isso precisa da sua pasta ssh, com a chave privada e o `known_hosts` que os playbooks usam, e de uma pasta persistente para o seu spool e para os ficheiros que o controlador envia. Escolha o modo:

<div class="af-tabs" data-tab-group="rtemode">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="outbound" aria-selected="true">Saída</button>
<button type="button" role="tab" class="af-tab" data-tab="inbound" aria-selected="false">Entrada</button>
<button type="button" role="tab" class="af-tab" data-tab="database" aria-selected="false">Base de dados (obsoleto)</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="outbound" markdown="1">

Arranque o runner em qualquer host que chegue ao controlador, com o seu próprio token e o nome com que fica listado:

```bash
docker run -d --name rte-dmz --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=outbound -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=rte-dmz -e RTE_TOKEN=<at least 16 characters> -e HTTPS=0 \
  -v /srv/apps/rte/persistent:/app/dist/persistent \
  -v /srv/apps/rte/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Liga-se ao controlador e pede para aderir: **Ligações > Runners** mostra o runner `rte-dmz` como a aguardar aprovação, e o seu registo mostra a impressão digital do seu token. Verifique que a sua revisão mostra a mesma impressão digital, e depois clique em **Aprovar** (consulte [Aprovar um runner](../runners/list.html#approving-a-runner)): passa a receber tarefas, iniciando sessão com o seu próprio `RTE_TOKEN`. Para um arranque sem intervenção, adicione `-e RTE_JOIN_TOKEN=<a join token, afj_...>`, que o aprova de imediato. Nada precisa de chegar a este host: não publique nenhuma porta. Só `/live`, `/ready` e `/metrics` escutam na sua `PORT`, para as sondas.

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="inbound" markdown="1" hidden>

Arranque o runner onde o controlador chega a ele. Este corre ao lado do controlador e corre os playbooks a partir das pastas dele (`RTE_FILES=local`):

```bash
docker run -d --name rte --network ansibleforms --restart unless-stopped --stop-timeout 40 \
  -e RTE_MODE=inbound -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_FILES=local -e PORT=8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Depois dê ao controlador o seu runner: no [config seed](../seed/), uma credencial AnsibleForms e um runner de entrada que inicia sessão com ela:

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      description: The RTE_TOKEN of the rte container, and its address
      url: http://rte:8000          # where the controller dials it
      password: ${RTE_TOKEN}        # its RTE_TOKEN, from the controller's environment
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true              # playbook forms that name no runner run here
```

Ou adicione os mesmos dois à mão: a credencial em **Ligações > Credenciais**, tipo AnsibleForms, e o runner em **Ligações > Runners**, tipo AnsibleForms, modo **Entrada**, com essa credencial. Para deixar antes o runner pedir para aderir, arranque-o com `CONTROLLER_URL` e `RTE_URL`, e aprove-o em **Ligações > Runners** (consulte [Entrada](modes.html#inbound)).

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="database" markdown="1" hidden>

Obsoleto desde a 7.3.0 e removido na 8.0.0. O runner corre os playbooks a partir do seu próprio disco, por isso monte nele também o volume persistente do controlador (playbooks, repositórios, ficheiros carregados) e a sua pasta ssh. Um exemplo Docker, com o controlador acessível como `ansibleforms` na mesma rede:

```bash
docker run -d --name rte --network ansibleforms \
  -e DB_HOST=192.168.0.1 -e DB_PORT=3306 -e DB_USER=ansibleforms -e DB_PASSWORD=<password> \
  -e ENCRYPTION_SECRET=<the controller's> -e RTE_TOKEN=<at least 16 characters> \
  -e RTE_URL=http://rte:8000 -e HTTPS=0 \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

Mantenha um runner de entrada fora da rede pública: o seu socket responde a qualquer chamador que tenha o token. `docker stop` só espera 10 segundos antes de matar um contentor, por isso dê ao runner um tempo de paragem mais longo (`--stop-timeout`, ou `stop_grace_period` no compose) ou baixe `RTE_DRAIN_SECONDS`. O Kubernetes espera 30 segundos por predefinição.

O [instalador](../installation/installer.html) configura um runner num servidor próprio, o [Runner](runner/) com Docker ou Podman, ou um runner Node [sem contentores](../installation/native.html), e mostra a impressão digital para o aprovar. Para configurar um runner noutro centro de dados à mão, siga [Outro centro de dados](another-datacenter.html).

---

## Modo base de dados (obsoleto)

O runner Node da 7.0 à 7.2, sem `RTE_MODE`, corre durante toda a 7.x e é removido na 8.0.0. Difere dos passos acima em quatro aspetos:

* **Tem acesso à base de dados** : as suas definições `DB_*`, e `ENCRYPTION_SECRET` quando se regista a si próprio ([`RTE_REGISTER`](../customization/server.html#env_RTE_REGISTER))
* **A entrega é uma chamada HTTP** : o controlador chama `POST <address>/rte/v1/jobs` com o token e os segredos selados, e o runner reclama a tarefa escrevendo nela o seu nome na base de dados (passos 3 e 4)
* **Escreve ele próprio a saída** : na base de dados, em lotes, sem spool (passo 7). Um abortar chega-lhe pela marca de abortar da tarefa, que lê a cada 2 segundos, e por uma chamada `/cancel`
* **Lê os ficheiros do volume do controlador** : precisa do mesmo disco que o controlador, como com `RTE_FILES=local`

A sua página não tem nenhum dos campos do [separador Definições](../runners/runner-page.html#the-settings-tab): lê as suas próprias variáveis. Para o passar para um modo socket, consulte [Modos](modes.html#database-deprecated).
