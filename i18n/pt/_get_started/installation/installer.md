---
layout: default
title: Instalador
parent: Instalação
nav_order: 1
translated_from: b83825e1a173e98b511e23772388e4f7039d5af0
---

# O instalador
{: .no_toc }

Instale, atualize e cuide do AnsibleForms num servidor Linux, com um único comando
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o caminho mais rápido para uma instância a funcionar, ou para um Runner ou um Builder de um AnsibleForms instalado noutro sítio. Desde a 7.3.0.

---

## O que instala

O instalador faz algumas perguntas num assistente em ecrã inteiro, mostra todas as respostas para revisão e só então altera o servidor. Instala uma de três funções, num de quatro motores:

| Função | O que é |
|---|---|
| Controlador | A aplicação completa: a interface web, a sua base de dados e o seu próprio runner. Escolha esta opção numa primeira instalação |
| Runner | Um runner que executa os playbooks de um AnsibleForms instalado noutro sítio, por exemplo noutra rede, numa DMZ ou noutro centro de dados. Comunica com o AnsibleForms através de um único WebSocket e não guarda credenciais da base de dados |
| Builder | O [builder RTE](../rte/builder.html), que constrói as imagens RTE que um AnsibleForms noutro sítio define e as envia para o seu registo. Também comunica com o AnsibleForms através de um único WebSocket. Diretamente no servidor, o BuildKit corre ao seu lado como serviço de root |

Os motores em que as instala:

| Motor | Como é executado |
|---|---|
| Docker | O [projeto Docker Compose](docker-compose.html), no Docker Engine com o seu plugin de compose. Os contentores reiniciam juntamente com o Docker |
| Podman | O mesmo projeto no Podman, rootless ou como root, com podman-compose ou o socket do Podman. Uma unidade systemd inicia os contentores no arranque |
| Kubernetes | O [chart de Helm](kubernetes.html), no cluster a que o `kubectl` chega. Um controlador é servido por trás de um ingress; um Runner e um Builder usam os modos runner e builder do chart |
| Diretamente neste servidor | Sem contentores: Node.js, MariaDB e Ansible no servidor, e o AnsibleForms como serviços systemd (um Builder: o seu binário e o BuildKit). Consulte [Instalação nativa](native.html) |

Em Docker, Podman e Kubernetes, o runner de um controlador ou de um Runner é o [runner AnsibleForms](../rte/runner/), que arranca cada tarefa num contentor ou pod próprio a partir da imagem de um ambiente de execução, `ansibleforms-rte-full` por predefinição. Diretamente no servidor é o [runner Node](../rte/run.html), que executa cada playbook dentro do seu próprio serviço (consulte [Como corre uma tarefa](../run/)).

Depois da instalação, o mesmo programa atualiza a instalação, faz cópias de segurança, mostra o seu estado e remove-a. Também assume um AnsibleForms que não instalou, como um configurado à mão a partir do projeto Docker Compose (consulte [Uma instalação existente](#an-existing-installation)).

---

## Execute-o

O script de instalação descarrega o instalador para este servidor e inicia-o:

```bash
curl -fsSL https://ansibleforms.com/install | sh
```

As variantes habituais: como root, para instalar o Docker ou o Podman, para instalar diretamente no servidor ou em `/opt`; com um comando ou flags (consulte [Flags](#flags)); e um instalador de uma versão concreta em vez da mais recente:

```bash
curl -fsSL https://ansibleforms.com/install | sudo sh
curl -fsSL https://ansibleforms.com/install | sh -s -- --lang es
curl -fsSL https://ansibleforms.com/install | AF_INSTALLER_VERSION=7.3.0 sh
```

O script:

1. Verifica que o servidor corre Linux em amd64 ou arm64, e encontra `curl` ou `wget` e `sha256sum`
2. Descarrega `ansibleforms-installer_linux_<arch>` da versão mais recente de [ansibleforms/installer](https://github.com/ansibleforms/installer/releases), ou da versão indicada em `AF_INSTALLER_VERSION`
3. Verifica-o contra o `checksums.txt` da versão, e não usa nenhuma transferência cujo checksum seja diferente
4. Guarda-o como `ansibleforms-installer`, em `/usr/local/bin` para o root e em `~/.local/bin` caso contrário, para as atualizações e cópias de segurança posteriores. Através do sudo, execute-o pelo caminho completo: o `secure_path` do sudo, como nos sistemas Red Hat, muitas vezes não inclui `/usr/local/bin`
5. Inicia-o com as flags indicadas, lendo o teclado a partir do terminal, mesmo que o script tenha chegado através de um pipe

Sem um terminal, como numa tarefa de CI, o instalador corre sem intervenção (consulte [Sem intervenção](#unattended)).

---

## O assistente

O assistente faz uma pergunta de cada vez, com os passos listados à esquerda. **Esc** volta ao passo anterior, mantendo a sua resposta:

| Passo | O que pergunta |
|---|---|
| Idioma | O idioma do instalador, por predefinição o da locale deste servidor: catalão, alemão, inglês, espanhol, francês, italiano, japonês, neerlandês, polaco, português ou chinês. É perguntado primeiro, antes de o instalador dizer algo sobre uma instalação que tenha encontrado |
| Notas | O que há de novo na versão que instala, com as alterações incompatíveis, as remoções e as descontinuações primeiro |
| Função | Controlador, Runner ou Builder |
| Motor | Docker, Podman, Kubernetes ou diretamente neste servidor |
| Pasta | A pasta de instalação e o nome da instância |
| Adesão, Aplicação, Modo | Num Runner ou num Builder: consulte [Um Runner](#a-runner) e [Um Builder](#a-builder). O modo não é perguntado num Builder nem em Kubernetes |
| Rede | A porta da interface web, ou do Runner. Não num Builder nem em Kubernetes |
| HTTPS | Como os navegadores se ligam a um controlador |
| Admin | A palavra-passe do primeiro administrador, escrita duas vezes |
| Cluster, Ingress, Armazenamento | Apenas em Kubernetes: o namespace e a release, o ingress (num controlador), a classe de armazenamento |
| Revisão | Todas as respostas: **Instalar**, ou **Alterar respostas** |

**Motor.** A lista mostra o que este servidor tem. Um motor que falte é oferecido como *Docker (não instalado: o instalador instala-o)* ou o mesmo para o Podman: depois de confirmar, o instalador instala o Docker com o script do próprio Docker (`get.docker.com`, com o plugin de compose incluído) ou o Podman com o podman-compose a partir dos pacotes da distribuição. Isso exige root. O Kubernetes é oferecido quando o `kubectl` e o `helm` estão instalados e chegam a um cluster. *Diretamente neste servidor* exige root e um Linux suportado, e diz porquê quando aparece desativado. Um Builder também se instala assim, com o BuildKit como serviço de root (consulte [Um Builder nativo](#a-native-builder)).

**Compose no Podman.** `podman compose` pode escolher o plugin de compose do Docker, que só funciona enquanto o socket da API do Podman corre. O instalador executa o compose através do podman-compose quando está instalado, mantendo um `PODMAN_COMPOSE_PROVIDER` que tenha definido. Caso contrário, inicia o socket, `systemctl --user enable --now podman.socket` (como root, `systemctl enable --now podman.socket`); quando isso falha, como root, oferece-se para instalar o podman-compose. Quando nada disto funciona, para antes de alterar seja o que for, e a sua mensagem indica as duas soluções.

**Pasta.** As predefinições:

| | Controlador | Runner | Builder |
|---|---|---|---|
| Pasta, como root | `/opt/ansibleforms` | `/opt/ansibleforms-runner` | `/opt/ansibleforms-builder` |
| Pasta, como outro utilizador | `~/ansibleforms` | `~/ansibleforms-runner` | `~/ansibleforms-builder` |
| Nome da instância, Docker ou Podman | `af` | `runner` | `af-builder` |
| Nome da instância, nativa | `ansibleforms` | `ansibleforms-runner` | `ansibleforms-builder` |

Com Docker ou Podman, a pasta contém o ficheiro de compose e o seu `.env` com os segredos, e todos os dados: base de dados, formulários, playbooks e registos. Tem de estar vazia. O nome da instância, com letras minúsculas, dígitos e `-`, serve de prefixo aos contentores (`af_app`, `af_db`, `af_rte`), para que várias instâncias possam partilhar um servidor. O nome da instância de um Runner é também o nome do seu runner em **Ligações > Runners** (`RTE_NAME`). O de um Builder é o nome do seu único contentor, e o seu nome em **Ligações > Builders**.

**Rede.** A interface web de um controlador escuta na `443`, ou na porta livre seguinte. **HTTPS** oferece então:

| Opção | O que faz |
|---|---|
| HTTPS com um certificado autoassinado criado para este servidor | Um certificado para os nomes deste servidor, válido durante dez anos. Os navegadores pedem-lhe que o aceite uma vez |
| HTTPS com o meu próprio certificado e chave | O seu próprio certificado e chave, em formato PEM, da sua CA ou do Let's Encrypt |
| HTTP, com o HTTPS tratado por um reverse proxy à frente | HTTP simples na porta, para nginx, Traefik ou um balanceador de carga que trate do HTTPS |

**Admin.** A palavra-passe do utilizador `admin`, escrita duas vezes para que um erro de digitação não o deixe de fora. Se ficar vazia, o instalador gera uma forte.

**O fim.** O instalador gera a palavra-passe da base de dados e os segredos, inicia o AnsibleForms e espera até que responda. Depois mostra o endereço a abrir, o utilizador e a palavra-passe, e a pasta. Os Runners instalados para ele pedem para aderir, e um administrador aprova-os em **Ligações > Runners** (consulte [Um Runner](#a-runner)).

---

## Um Runner

Um Runner é um runner para um AnsibleForms que corre noutro sítio, na versão 7.3.0 ou posterior. Não guarda credenciais da base de dados: inicia sessão com um token próprio, que o AnsibleForms guarda numa credencial do tipo AnsibleForms (consulte [Modos](../rte/modes.html)). Depois da pasta, o assistente pergunta mais três coisas:

| Passo | O que pergunta |
|---|---|
| Aplicação | O endereço do AnsibleForms para o qual este Runner trabalha, o que as pessoas abrem num navegador |
| Modo | **Saída: o Runner liga-se ao AnsibleForms** (a predefinição), ou **Entrada: o AnsibleForms liga-se ao Runner** |
| Rede | A porta do Runner, `8000` por predefinição. Em saída, só as verificações de saúde escutam nela, acessíveis apenas a partir deste servidor. Em entrada, também o endereço deste servidor tal como o AnsibleForms o alcança |

`--role runner` salta a pergunta da função, por isso este comando, executado no servidor do Runner, começa com as perguntas de um Runner:

```bash
curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
```

O instalador liga-se então ao AnsibleForms. Um certificado autoassinado, ou de uma CA privada, pergunta **Confiar neste certificado?**: sim define [`APP_TLS_VERIFY=0`](../customization/server.html#env_APP_TLS_VERIFY) no Runner. Lê a versão que o AnsibleForms executa, recusa uma anterior à 7.3.0 e instala o Runner com essa mesma versão, seja qual for a versão que o próprio instalador instalaria.

Escolha saída para uma DMZ, NAT ou uma zona que não permite ligações de entrada: apenas tráfego deste servidor para o AnsibleForms, na sua porta. Escolha entrada para redes em que o lado central abre todas as ligações.

A revisão mostra **Registo: pede aprovação**, ou **sozinho, com um token de adesão** quando `--join` indicou um. No fim, o instalador mostra o nome do Runner, o seu modo, a aplicação e, em entrada, o seu endereço, e depois diz que pediu para aderir ao AnsibleForms: aprove-o em **Ligações > Runners**, depois de verificar que a impressão digital mostrada aí é a que ele imprime:

```
Fingerprint: abcd-ef12
```

A impressão digital são os primeiros 8 dígitos hexadecimais do SHA-256 do token do Runner, `RTE_TOKEN`, que fica guardado no ficheiro `.env` da pasta (`rte.env` numa [instalação nativa](native.html)). Consulte [Aprovar um runner](../runners/list.html#approving-a-runner). Com `--join`, o Runner é aprovado de imediato: registou-se a si próprio e aparece como ligado em **Ligações > Runners**.

Um Runner de entrada serve o seu socket por HTTPS. O instalador cria um certificado autoassinado para o endereço em que o AnsibleForms o alcança, válido durante dez anos, em `data/certificates` da pasta, e define `RTE_URL` como `https://<address>:<port>`. O Runner envia o certificado quando pede para aderir, e o AnsibleForms fixa-o: só se liga a esse Runner quando ele apresenta esse mesmo certificado, por isso não é necessária nenhuma CA. O instalador imprime a impressão digital do certificado por baixo da do token:

```
Fingerprint: abcd-ef12
Certificate fingerprint: 3f9c-07a1
```

São os primeiros 8 dígitos hexadecimais do SHA-256 dos bytes DER do certificado, como `xxxx-xxxx`. Antes de aprovar o Runner, verifique que a janela de aprovação mostra a mesma impressão digital do certificado. Um Runner registado com `--join` também a imprime.

Em Docker ou Podman, um Runner é o [runner AnsibleForms](../rte/runner/docker.html): arranca cada tarefa num contentor próprio através do socket do motor (`ENGINE_SOCKET` no `.env`), o que lhe dá todos os direitos desse motor no servidor. Cada tarefa recebe o ansible.cfg, as roles, as coleções, a chave SSH, as definições do git, as bibliotecas Python, os ficheiros de vars e os carregamentos da pasta (`RTE_JOB_MOUNTS`). Instalado diretamente no servidor, um Runner é o [runner Node](../rte/run.html), o serviço `<name>-rte`.

Em Kubernetes, um Runner é o modo runner do chart de Helm, e é sempre de saída: o assistente não pergunta o modo nem a rede, pois nada o alcança a partir de fora (consulte [Kubernetes](#kubernetes)).

---

## Um Builder

Um Builder é o [builder RTE](../rte/builder.html) para um AnsibleForms que corre noutro sítio, na versão 7.9.0 ou posterior: constrói as imagens RTE que esse AnsibleForms define e envia-as para o seu registo. Tal como um Runner, liga-se ao AnsibleForms através de um WebSocket e não guarda credenciais da base de dados; nada o alcança a partir de fora, por isso não tem porta no host. O assistente pergunta duas coisas próprias:

| Passo | O que pergunta |
|---|---|
| Pasta | O nome da instância, `af-builder` por predefinição (`ansibleforms-builder` em nativo): o nome do seu contentor ou do seu serviço, e o seu nome em **Ligações > Builders** |
| Aplicação | O endereço do AnsibleForms para o qual constrói, o que as pessoas abrem num navegador |

`--role builder` salta a pergunta da função, por isso este comando, executado no servidor do Builder, começa com as perguntas de um Builder:

```bash
curl -fsSL https://ansibleforms.com/install | sh -s -- install --role builder
```

O instalador liga-se então ao AnsibleForms tal como num Runner: **Confiar neste certificado?** perante um autoassinado define `CONTROLLER_TLS_VERIFY=0` no Builder, e o Builder é instalado com a versão que o AnsibleForms executa. A pasta contém `docker-compose.yml` e o seu `.env` (`builder.env` num [Builder nativo](#a-native-builder)):

| No `.env` | O que contém |
|---|---|
| `CONTROLLER_URL` | O endereço da aplicação |
| `RTE_NAME` | O seu nome em **Ligações > Builders** |
| `RTE_TOKEN` | O seu próprio token, gerado: o AnsibleForms guarda-o assim que o Builder adere |
| `RTE_JOIN_TOKEN` | O token de adesão indicado em `--join`, se existir |
| `CONTROLLER_TLS_VERIFY` | `0` quando confiou no certificado da aplicação |

O ficheiro de compose executa o builder com seccomp e AppArmor sem restrições (unconfined), de que o seu BuildKit rootless precisa para criar os seus user namespaces, e com um volume próprio, `work`, para o seu spool, os ficheiros das suas construções e a cache do BuildKit. Não há pasta de dados: um Builder não tem dados para copiar.

**Podman rootless.** Um contentor rootless já vive num user namespace, onde o BuildKit não consegue voltar a mapear os seus ids. Aí, o ficheiro de compose executa o builder como o root do contentor (`user: "0:0"`), em modo privilegiado. Esse root é o próprio id do utilizador do servidor, e o modo privilegiado só concede capabilities no namespace desse utilizador: o contentor não obtém nada no host que o utilizador já não tenha. O Docker e o Podman como root executam-no como o próprio utilizador da imagem.

No fim, o instalador mostra o nome do Builder e a aplicação. Com `--join`, registou-se a si próprio e aparece como ligado em **Ligações > Builders**. Sem ele, pediu para aderir: aprove-o aí, depois de verificar que a impressão digital mostrada é a que ele imprime (consulte [Aderir ao controlador](../rte/builder.html#joining-the-controller)).

Em Kubernetes, um Builder é o modo builder do chart de Helm (consulte [Kubernetes](#kubernetes)). Para executar o builder à mão, consulte [O builder RTE](../rte/builder.html#docker).

### Um Builder nativo

Como root, *Diretamente neste servidor* (`--mode native`) instala um Builder sem Docker nem Podman, em `/opt/ansibleforms-builder`:

| O quê | Como corre |
|---|---|
| O builder | O seu binário estático da [release do builder](https://github.com/ansibleforms/builder/releases) na versão da aplicação, verificado com o seu `SHA256SUMS`. Corre como o serviço `ansibleforms-builder`, com um utilizador de sistema do mesmo nome |
| BuildKit | A release do [moby/buildkit](https://github.com/moby/buildkit) que o instalador fixa, `v0.35.1`, verificada com o SHA-256 que o instalador também fixa. Corre como o serviço de root `ansibleforms-buildkitd`, que o serviço do builder exige |

O `builder.env` contém as chaves do `.env` de um Builder, mais `BUILDER_WORK_PATH`, a `data/` da pasta, e `BUILDKIT_HOST`, o socket do BuildKit `unix:///run/buildkit/buildkitd.sock`, que só o grupo do builder pode abrir. Os passos das builds partilham a rede do servidor.

Sem root, o instalador recusa-o e diz para o executar com `sudo`, ou para instalar o Builder em Docker, Podman ou Kubernetes. Precisa de uma release do builder com binários: uma versão anterior di-lo. A atualização, a reversão, a desinstalação e a tomada de controlo funcionam como num Runner nativo (consulte [Instalação nativa](native.html)): uma atualização leva o builder à nova versão e o BuildKit à versão que o instalador fixa. Um servidor aceita um só Builder nativo, porque o serviço e o socket do BuildKit têm nomes fixos.

**O BuildKit corre como root.** É um daemon de root no servidor, e executa lá os passos `RUN` de cada build, a partir dos Dockerfiles dos ambientes de execução do Designer. Reserve o servidor para as builds, e os ambientes de execução para pessoas de confiança, ou instale o Builder em Docker, Podman ou Kubernetes, onde o seu BuildKit corre sem root.

---

## Kubernetes

Para um controlador em Kubernetes, o instalador instala o [chart de Helm](kubernetes.html) no cluster a que o `kubectl` chega:

| Pergunta | Predefinição |
|---|---|
| Namespace | `ansibleforms` |
| Nome da release Helm | `ansibleforms` |
| Nome de anfitrião servido pelo ingress | Nenhum: obrigatório, como `ansibleforms.example.com` |
| Classe de ingress | Uma das do cluster, `nginx` por predefinição |
| Servir por HTTPS (com o certificado do ingress)? | Sim |
| Classe de armazenamento para os volumes | A predefinida do cluster |

A palavra-passe de administrador está no Secret `<release>-secrets` desse namespace, na chave `ADMIN_PASSWORD`. O instalador guarda os valores do chart num ficheiro ao lado do seu ficheiro de estado, `<release>-values.yaml`, e volta a aplicá-lo nas atualizações. O chart de uma versão é publicado pouco depois dela.

**Valores seus.** `--values <file>` acrescenta um ficheiro de valores seu, por exemplo para uma base de dados externa, recursos ou o tamanho de um volume. O instalador guarda o seu caminho e volta a aplicá-lo em cada atualização, e o `--values` de uma atualização toma o seu lugar. Na versão instalada, `upgrade --values <file>` volta a aplicar um ficheiro alterado, sem passar a outra versão.

**Outro chart.** `AF_CHART` indica o chart a partir do qual instalar em vez do publicado: uma pasta de chart ou um `.tgz`, como uma compilação de teste ou uma cópia para um cluster isolado, ou o endereço de um espelho. Usam-no tanto as instalações como as atualizações; o Helm ignora a versão para uma pasta ou um ficheiro:

```bash
AF_CHART=./ansibleforms-<version>.tgz ansibleforms-installer upgrade
```

Para um Runner, o instalador instala o mesmo chart no seu [modo runner](kubernetes.html#a-runner-on-kubernetes) (`runner.enabled`): o runner AnsibleForms sozinho, sem aplicação, sem base de dados e sem ingress, que se liga ao AnsibleForms (saída). Depois do endereço da aplicação, o assistente pergunta:

| Pergunta | Predefinição |
|---|---|
| Namespace | `ansibleforms` |
| Nome da release Helm | `ansibleforms-runner`, que é também o nome do seu runner em **Ligações > Runners** |
| Classe de armazenamento para os volumes | A predefinida do cluster |

O instalador cria o token do Runner e define o endereço da aplicação, o nome do runner e, quando confia no certificado da aplicação, `runner.appTlsVerify: false`. Com `--join`, o token de adesão aprova o Runner de imediato; sem ele, o Runner pede para aderir, e o instalador imprime a sua impressão digital para a verificar antes de o aprovar em **Ligações > Runners**.

Para um Builder, o instalador instala o chart no seu [modo builder](kubernetes.html#a-builder-on-kubernetes) (`builder.enabled`): o builder sozinho, que se liga ao AnsibleForms. Faz as mesmas três perguntas, com `ansibleforms-builder` como nome da release, que é também o seu nome em **Ligações > Builders**. Cria o token do Builder (`builder.token`), define o endereço da aplicação, o seu nome e, quando confia no certificado da aplicação, `builder.appTlsVerify: false`, e coloca o seu volume na classe de armazenamento escolhida. O pod do builder precisa de um namespace que admita pods **privileged** (consulte [Pod Security](kubernetes.html#pod-security)): o instalador cria o namespace quando falta e etiqueta-o com `pod-security.kubernetes.io/enforce=privileged`, também audit e warn. Quando não pode, para e mostra os comandos que um administrador do cluster executa.

---

## Comandos

O instalador aceita um comando, antes ou depois das suas flags. Sem nenhum, instala:

| Comando | O que faz |
|---|---|
| `install` | Instala o AnsibleForms, como controlador (a predefinição), como Runner ou como Builder. Num servidor que já tem uma instalação, própria ou que encontre, oferece-se para a atualizar |
| `upgrade` | Atualiza para uma versão mais recente, mostrando primeiro as suas notas de versão (consulte [Atualizar](#upgrade)) |
| `status` | Mostra a instalação (a sua função, motor e versão) e os seus contentores, pods ou serviços, e se responde. Depois lista qualquer outro AnsibleForms que encontre no servidor |
| `backup` | Faz agora uma cópia de segurança da base de dados, para `installer-backups` na pasta de instalação (em Kubernetes, `backups` ao lado do ficheiro de estado do instalador). Um Runner ou um Builder não tem dados para copiar |
| `release-notes` | Mostra as notas de versão de uma versão, `--version` ou a deste instalador, com as alterações incompatíveis primeiro |
| `uninstall` | Remove a instalação, e com `--purge` os seus dados |
| `version` | Imprime a versão do instalador |

O instalador lembra-se da instalação em `/etc/ansibleforms/installer.json` para o root, ou em `~/.config/ansibleforms/installer.json` para outro utilizador, por isso os comandos depois de `install` não precisam de flags e encontram a instalação sozinhos. Essa pasta não contém nenhum binário, e só existe depois de o instalador ter instalado ou assumido um AnsibleForms:

```bash
sudo /usr/local/bin/ansibleforms-installer status
sudo /usr/local/bin/ansibleforms-installer backup
sudo /usr/local/bin/ansibleforms-installer upgrade
```

`uninstall` pergunta **Eliminar também os dados (BD, formulários, playbooks, registos)?**. Para os eliminar, escreva o nome da instância (a release de Helm em Kubernetes); caso contrário, remove os contentores, pods ou serviços e mantém os dados.

---

## Flags

Cada flag responde a uma pergunta, que o assistente depois salta. `ansibleforms-installer --help` lista-as:

| Flag | O que responde |
|---|---|
| `--lang <code>` | O idioma: `ca`, `de`, `en`, `es`, `fr`, `it`, `ja`, `nl`, `pl`, `pt` ou `zh` |
| `--version <version>` | A versão do AnsibleForms a instalar ou para a qual atualizar; por predefinição a deste instalador |
| `--role <role>` | `controller`, `runner` ou `builder` |
| `--mode <mode>` | `compose`, `kubernetes` ou `native` |
| `--runtime <runtime>` | `docker` ou `podman` (compose) |
| `--install-runtime` | Instala o Docker ou o Podman quando faltam, sem perguntar |
| `--dir <folder>` | A pasta de instalação (compose) |
| `--name <name>` | O nome da instância, o prefixo dos seus contentores (compose, `af` por predefinição); o nome de um Builder em **Ligações > Builders** |
| `--port <port>` | A porta no host: a interface web num controlador, o runner num Runner |
| `--tls <choice>` | `self`, `own` ou `off` (um controlador compose) |
| `--cert <file>`, `--key <file>` | Os ficheiros do certificado e da chave, com `--tls own` |
| `--admin-password <password>` | A palavra-passe do primeiro administrador; gerada por predefinição |
| `--join <token>` | Um token de adesão (`afj_...`), criado através da API, que aprova o Runner ou o Builder de imediato (sem intervenção; consulte [Tokens de adesão](../runners/list.html#join-tokens)) |
| `--app-url <address>` | O endereço da aplicação, como `https://forms.example.com` (um Runner ou um Builder) |
| `--runner-mode <mode>` | `outbound` (o runner liga-se à aplicação) ou `inbound` (a aplicação liga-se ao runner) (um Runner) |
| `--host <address>` | O endereço deste servidor, ao qual a aplicação se liga (um Runner de entrada) |
| `--namespace <namespace>` | O namespace de Kubernetes, `ansibleforms` por predefinição |
| `--release <release>` | A release de Helm, `ansibleforms` por predefinição |
| `--hostname <name>` | O nome de anfitrião do ingress (kubernetes) |
| `--ingress-class <class>` | A classe de ingress (kubernetes) |
| `--storage-class <class>` | A classe de armazenamento (kubernetes) |
| `--values <file>` | Um ficheiro de valores de Helm adicional (kubernetes) |
| `--purge` | Com `uninstall`: elimina também os dados |
| `--source <folder>` | Uma cópia local do repositório [ansibleforms/docker](https://github.com/ansibleforms/docker) a partir da qual instalar (air-gapped) |
| `--bundle <file>` | Um pacote de versão, `ansibleforms-<version>-linux-<arch>.tar.gz`, a partir do qual instalar de forma nativa (consulte [Instalação nativa](native.html#air-gapped)) |
| `--yes` | Responde a todas as perguntas com a predefinição (sem intervenção) |
| `--verbose` | Mostra todos os comandos que executa |

---

## Sem intervenção

Com `--yes`, ou sem um terminal, o instalador não pergunta nada: as flags respondem às suas perguntas e as predefinições respondem ao resto. Salta o idioma, as notas de versão, a palavra-passe de administrador (gerada, a menos que `--admin-password` indique uma) e a revisão, e imprime em vez disso a ligação para as notas de versão. Só instala um Docker ou Podman em falta com `--install-runtime` ou `--yes`, e um Runner ou um Builder precisa de `--app-url`. Sem `--join`, pede para aderir e espera pela aprovação de um administrador; com ele, é aprovado de imediato. Um controlador em Docker, instalando o Docker quando falta:

```bash
curl -fsSL https://ansibleforms.com/install | sudo sh -s -- install --yes \
  --role controller --runtime docker --install-runtime --tls self --admin-password '<password>'
```

Um Runner de entrada em Podman, ao qual a aplicação se liga em `rte-dmz.example.com:8000`:

```bash
curl -fsSL https://ansibleforms.com/install | sudo sh -s -- install --yes \
  --role runner --runtime podman --install-runtime --app-url https://forms.example.com --join afj_<...> \
  --runner-mode inbound --host rte-dmz.example.com --port 8000
```

Um Builder em Docker, aprovado de imediato com um token de adesão:

```bash
curl -fsSL https://ansibleforms.com/install | sudo sh -s -- install --yes \
  --role builder --runtime docker --app-url https://forms.example.com --join afj_<...>
```

---

## Uma instalação existente

O instalador lembra-se do que instalou em `installer.json`. Sem esse ficheiro, `install`, `upgrade` e `status` procuram primeiro um AnsibleForms que já esteja no servidor, seja o que for que o tenha instalado:

| Encontrado | Como é encontrado | Assumido quando |
|---|---|---|
| Docker ou Podman | Contentores da imagem da aplicação ou da de um runner, agrupados por projeto compose | A pasta contém o ficheiro de compose e o `.env` do repositório [ansibleforms/docker](https://github.com/ansibleforms/docker): os serviços `mysqldb`, `app` e `rte`, nos contentores `<name>_db`, `<name>_app` e `<name>_rte` |
| Um Builder | A imagem do builder RTE sozinha no seu projeto compose | A sua pasta contém os ficheiros de Builder do instalador: o único serviço `builder`, com o nome da instância, e um `.env` com `CONTROLLER_URL` e `RTE_TOKEN` |
| Um Runner 7.2 | Um runner sozinho no seu projeto compose, com os `DB_*` da aplicação e sem `RTE_MODE` (modo base de dados) | O seu ficheiro de compose é legível. A sua atualização passa-o para um modo socket (consulte [Um Runner 7.2](#a-72-runner)) |
| Kubernetes | Releases de Helm do chart `ansibleforms`, e Deployments e StatefulSets das suas imagens | É uma release do chart: os seus valores atuais tornam-se o seu ficheiro de valores |
| Nativa | Serviços systemd que executam o AnsibleForms com Node.js, ou o builder e o BuildKit de um Builder | Seguem a estrutura do instalador: `releases/`, `current`, `app.env` e `rte.env`, ou `builder.env` (consulte [Instalação nativa](native.html#the-folder)) |
| Sem motor | A aplicação ou um runner Node a responder numa porta habitual: 443, 3000, 3001, 8000, 8001, 8010 ou 8443 | Nunca: é executado a partir do código-fonte ou à mão. O instalador apenas o comunica |

Só contam as imagens da aplicação e dos runners: um contentor MySQL com o nome do AnsibleForms não é uma instalação. O instalador lista o que encontrou, uma linha por cada, com o motivo e o que fazer à mão para uma que não consegue assumir: o seu ficheiro de compose não é o do repositório, a sua base de dados está fora do seu projeto compose, corre em Kubernetes sem o chart de Helm, é gerida pelo Argo CD (atualize-a aí, alterando a versão do chart da Application), ou não é possível ler a sua versão.

Para uma instalação que consegue assumir, `install` oferece três opções:

| Opção | O que faz |
|---|---|
| Assumir e atualizar | Mostra o que vai memorizar, depois escreve `installer.json` assim que confirmar, e continua com a [atualização](#upgrade) |
| Instalar mesmo assim um novo AnsibleForms ao lado | Uma segunda instalação, com a sua própria pasta, portas e base de dados, depois de uma confirmação própria |
| Parar | Nada é alterado |

Para uma instalação que já executa a versão que o instalador instalaria, a primeira opção passa a ser **Assumir**: o instalador memoriza onde está e como é executada, para as suas cópias de segurança, estado e próximas atualizações, e nada é alterado agora.

`upgrade` oferece o mesmo sem a segunda opção, e para quando não há nada para assumir. Sem intervenção, `install` para com uma mensagem, e `upgrade --yes` só assume uma instalação quando encontra exatamente uma que consiga assumir. Os valores atuais de uma release de Kubernetes são guardados ao lado de `installer.json`, e as atualizações voltam a aplicá-los com o chart da nova versão.

---

## Atualizar

`ansibleforms-installer upgrade` passa a instalação para uma versão mais recente da mesma versão principal. Lista as versões mais recentes, a mais nova primeiro (sem intervenção, escolhe a mais nova), e mostra as notas de versão de todas as versões que ultrapassa, com as alterações incompatíveis e as remoções primeiro. Quando contêm alterações incompatíveis, pede-lhe que confirme que as leu; sem intervenção, só `--yes` continua. O instalador faz uma cópia de segurança da base de dados antes de alterar seja o que for. Quando a nova versão não responde, oferece-se para reverter: a versão anterior volta, e a sua base de dados é restaurada a partir dessa cópia de segurança. Não faz downgrade, e não atravessa uma versão principal: siga o [guia de atualização](../upgrade-7.html) para isso, por exemplo da 6.x para a 7.x, com o que fazer na 6.5 antes de atualizar.

Em Docker ou Podman, a atualização de um controlador também atualiza os seus ficheiros para a nova versão do repositório docker:

| Ficheiro | O que a atualização faz |
|---|---|
| `docker-compose.yml` | Substituído pelo da nova versão, depois de guardar uma cópia em `installer-backups` |
| `.env` | Todas as linhas existentes são mantidas, e são adicionadas as chaves de que a nova versão precisa, com segredos criados tal como numa instalação nova. É guardada primeiro uma cópia |
| `data/seed.yaml` | Substituído quando é um seed fornecido pelo repositório docker, sem alterações. Um alterado à mão é mantido, e o novo é guardado ao lado |
| `data/` | São adicionados os ficheiros novos que a versão traz, como um novo playbook. Todos os ficheiros existentes são mantidos |

Uma definição da base de dados em falta (`MYSQLDB_USER` ou uma palavra-passe) não pode ser inventada para uma base de dados que já existe, por isso a atualização para antes de qualquer alteração. Uma reversão repõe o ficheiro de compose, o `.env` e o seed tal como estavam.

Um Runner executa a mesma versão que o seu AnsibleForms: atualize primeiro o AnsibleForms e depois os seus Runners. A atualização de um Runner reescreve o seu ficheiro de compose para as imagens da nova versão, a do runner e a do ambiente de execução das suas tarefas, e mantém o seu `.env` e os seus dados como estão. O mesmo vale para um Builder: atualize primeiro o AnsibleForms, depois os seus Builders, cuja atualização reescreve `docker-compose.yml` para a nova imagem e mantém o `.env` e o volume `work`. A atualização de um Builder nativo leva o builder à nova versão e o BuildKit à versão que o instalador fixa, e mantém o `builder.env`.

---

## Um Runner 7.2

Um Runner da 7.2 corre em modo base de dados, obsoleto desde a 7.3.0: o seu runner Node guarda as definições da base de dados do AnsibleForms. O instalador encontra-o (consulte [Uma instalação existente](#an-existing-installation)), e a sua atualização passa-o para um modo socket sob o mesmo runner:

1. Lê o nome do runner (`RTE_NAME`) e o token (`RTE_TOKEN`) do contentor antigo. Quando o runner antigo não se registou a si próprio (`RTE_REGISTER=0`), escreve o nome que o seu runner tem em **Ligações > Runners**
2. Pergunta o endereço da aplicação e o modo, **saída** por predefinição ou entrada, e em entrada a porta e o endereço deste servidor
3. Mostra o plano e depois faz uma cópia de segurança do ficheiro de compose antigo e do `.env` para `installer-backups`
4. Escreve a estrutura de Runner do instalador sem as definições `DB_*`. Mantém as definições que não escreve ele próprio, como `RTE_MAX_JOBS`, `RTE_DRAIN_SECONDS`, `PROCESS_MAX_BUFFER`, os proxies e o fuso horário
5. Inicia o novo runner, o runner AnsibleForms, ao lado do antigo. O novo runner inicia sessão com o token do próprio runner, e o AnsibleForms passa o runner para o novo modo sozinho, **sem aprovação**: as suas tarefas e os formulários que o indicam não mudam
6. Assim que o novo runner estiver ligado, o contentor antigo é parado e removido

Um Runner de entrada serve HTTPS com um certificado fixado, tal como um novo (consulte [Um Runner](#a-runner)), e o instalador imprime a impressão digital do seu certificado. Quando o runner antigo ocupa a porta de que o novo precisa, é parado primeiro, por isso o Runner fica offline até o novo se ligar. Em saída, o novo runner usa uma porta livre em `127.0.0.1` e corre ao lado do antigo sem interrupção.

Quando o instalador não consegue ler um token do contentor antigo, escolhe como o novo runner inicia sessão:

| Opção | O que se segue |
|---|---|
| Escrever o token do runner | A palavra-passe da credencial do runner em **Ligações > Credenciais**. O runner mantém o seu nome e as suas tarefas |
| Aderir como runner novo com um token de adesão | Um [token de adesão](../runners/list.html#join-tokens) adiciona um novo runner com outro nome. Retire o runner antigo à mão |

Quando o novo runner não se liga, o instalador oferece-se para repor os ficheiros antigos e voltar a iniciar o contentor antigo; se o AnsibleForms já tinha passado o runner para o novo modo, volte a colocar o seu modo em base de dados em **Ligações > Runners**. Assim que o novo runner estiver ligado, não há volta atrás: os ficheiros antigos ficam em `installer-backups`.

Quando o AnsibleForms não conhece nenhum runner com esse nome, o novo runner pede antes para aderir e espera por uma aprovação. Rejeite esse pedido em **Ligações > Runners** e depois execute novamente a atualização com o nome que o runner tem lá.

---

## Versões

A versão do instalador acompanha a da aplicação: cada versão do AnsibleForms vem com um instalador da mesma versão, lançado com ela, e esse instalador instala essa versão por predefinição. `--version` instala outra. Cada versão na [página de Releases do instalador](https://github.com/ansibleforms/installer/releases) tem binários para Linux em amd64 e arm64, com os seus checksums.
