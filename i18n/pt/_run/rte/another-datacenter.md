---
layout: default
title: Outro centro de dados
parent: Runner AnsibleForms
nav_order: 6
translated_from: d2c4215cb6760d001cbda0e4ffb5417fe7df82c5
---

# Um runner noutro centro de dados
{: .no_toc }

Runbook: de um host vazio num segundo centro de dados à primeira tarefa
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Para administradores: quando os hosts geridos de um segundo centro de dados devem ser alcançados a partir de um runner nesse centro de dados, e não a partir do primeiro.

{: .note }
> **O caminho fácil.** O [instalador](../installation/installer.html#a-runner) faz todos os passos abaixo no host do runner num só comando:
>
> ```bash
> curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner
> ```
>
> Acrescente `--join afj_...` para que seja aprovado de imediato. Este runbook faz o mesmo à mão com Docker ou Podman, para que possa ver cada parte e adaptá-la ao seu centro de dados.

---

## Com o que fica

O controlador, o seu worker e a sua base de dados ficam onde estão, no centro de dados 1. O centro de dados 2 recebe um host que corre o [runner AnsibleForms](runner/) em modo de saída (`RTE_MODE=outbound`, consulte [Modos](modes.html#outbound)): liga-se ao controlador por HTTPS, mantém um WebSocket aberto, adere como runner próprio, e corre cada tarefa dos formulários que o nomeiam num contentor novo só seu, contra os hosts geridos do centro de dados 2.

| Onde | O que corre lá | Fala com |
|---|---|---|
| Centro de dados 1 | Os nós do controlador, o worker, a base de dados (como hoje) | Nada de novo: recebe o socket do runner no seu endereço HTTPS habitual |
| Centro de dados 2, o host do runner | Docker ou Podman, e o contentor do runner | O controlador em `CONTROLLER_URL` por HTTPS, e o socket do motor neste host |
| Centro de dados 2, o contentor de uma tarefa | Um por tarefa, a partir da imagem de um [ambiente de execução](../runtime-environments.html), removido no fim | Os hosts geridos do centro de dados 2 |

O runner não tem credenciais da base de dados nem `ENCRYPTION_SECRET`, só um token próprio. Nada se liga a ele, por isso não precisa de nenhuma porta aberta, nenhum nome DNS nem nenhum certificado. O controlador envia os playbooks, os inventários e as credenciais da tarefa, seladas, com cada tarefa (`RTE_FILES=transfer`, a predefinição), por isso o host não precisa de uma cópia deles nem de disco partilhado.

Todos os comandos abaixo correm no host do runner como um utilizador com `sudo`, salvo indicação em contrário. Demora cerca de 20 minutos.

---

## 0. Antes de começar

Reúna o seguinte:

| O quê | De onde vem |
|---|---|
| O endereço do controlador | `CONTROLLER_URL`: o endereço que as pessoas abrem num navegador, como `https://forms.example.com`, com o seu caminho base se tiver um |
| O certificado do controlador | Assinado por uma CA pública, por uma CA privada (precisa do certificado dela, passo 5), ou autoassinado |
| Um proxy | O `HTTPS_PROXY` que este centro de dados usa para chegar ao centro de dados 1, se houver |
| O nome do runner | O seu nome em **Ligações > Runners**, que os formulários nomeiam com `runner:`, como `rte-dc2`: letras, dígitos e `_ . : @ -` |
| Um join token | Opcional: um [join token](../runners/list.html#join-tokens) (`afj_...`) aprova o runner de imediato. Sem ele, um admin aprova-o (passo 8) |
| O acesso ssh | Uma credencial SSH em **Ligações > Credenciais** com a chave com que os playbooks iniciam sessão (passo 3) |
| As imagens | De onde este host as obtém: `ghcr.io`, um registo seu, ou ficheiros trazidos (passo 4) |

Use um controlador na 7.9.0 ou posterior: a partir dessa versão escolhe a imagem de cada tarefa (consulte [Uma imagem por tarefa](job-image.html)). Para criar um join token para este runner, um admin chama a API uma vez (consulte [Join tokens](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. Preparar o host

O runner arranca um contentor por tarefa através do socket do motor, por isso o host precisa de um motor de contentores e de nada mais.

| Necessidade | Porquê |
|---|---|
| Linux em **x86_64** (amd64) ou **aarch64** (arm64) | A imagem do runner e as imagens do RTE são publicadas para ambas |
| 2 CPU e 4 GB de memória, ou mais | Até [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) tarefas (10) correm ao mesmo tempo, cada uma um contentor com os seus forks: dimensione-o para elas |
| 20 GB de disco livre | A imagem `-rte-full` tem cerca de 3,3 GB, mais uma nova durante as atualizações, os ficheiros das tarefas que o controlador envia e os contentores das tarefas |
| Docker, ou Podman com o seu socket | O runner arranca através dele os contentores das tarefas |
| A hora definida por NTP | As horas das tarefas são comparadas com as do controlador |

O Python e o ansible não são precisos no host: estão na imagem do ambiente de execução, e o runner é um só binário Go.

**Docker**, em Ubuntu ou Debian (outras distribuições: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, em RHEL, Rocky ou Alma Linux, com o socket com que o runner fala:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd podman.socket
sudo podman run --rm quay.io/podman/hello
```

Com Podman, escreva `sudo podman` em vez de `docker` e `sudo podman-compose` em vez de `docker compose` em todos os comandos abaixo: o runner usa o Podman do root através de `/run/podman/podman.sock`, e portanto as imagens que o Podman do root tem. O passo 6 mostra o que mais muda.

---

## 2. Rede e firewall

O runner e as suas tarefas abrem eles próprios todas as ligações. Nada chega ao host de fora:

| De | Para | Porta | Porquê |
|---|---|---|---|
| O contentor do runner | O controlador, em `CONTROLLER_URL` (através de `HTTPS_PROXY` se estiver definido) | A porta do controlador, `443` atrás da maioria dos proxies | O socket por onde passam as tarefas, os seus ficheiros e a sua saída |
| Os contentores das tarefas, através do host | Os hosts geridos do centro de dados 2 | ssh (`22`), WinRM, as suas APIs | Os playbooks correm a partir daqui |
| Docker ou Podman no host | `ghcr.io`, ou o seu próprio registo | `443` | Para descarregar as imagens, a menos que venham de um ficheiro (passo 4) |

Não abra nenhuma porta de entrada para o runner. A sua `PORT` (`8000`) serve só `/live` e `/ready`, para as sondas neste host. Os pulls são do motor, não do runner: um proxy para eles define-se no Docker ou no Podman, não nas definições do runner.

O runner liga-se a `CONTROLLER_URL` com `/api/v2/rte/socket` acrescentado, como WebSocket. Um reverse proxy à frente do controlador tem de deixar passar o upgrade nesse caminho (consulte [WebSockets dos runners](../production/reverse-proxy.html#runner-websockets)). Verifique a partir daqui que o controlador responde:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Pastas

Tudo fica em `/opt/af-rte`. O runner corre como o utilizador `node` (uid 1000), por isso os seus dados pertencem a esse uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections}
```

| Pasta | No runner | Contém |
|---|---|---|
| `data/` | `/app/dist/persistent` | O spool (`rte-spool`: a saída e o fim de cada tarefa até o controlador os guardar), os ficheiros das tarefas que o controlador enviou (`rte-files`), uma CA privada |
| `data/ssh/` | `/home/node/.ssh` em cada tarefa | O `known_hosts` dos playbooks, e um ficheiro de chave se usarem um |
| `data/ansible/` | `/etc/ansible/roles` e `/etc/ansible/collections` em cada tarefa | Roles e collections seus, montados em vez de incluídos na imagem |

Mantenha `data/` no host: um runner reiniciado continua a enviar o que o controlador ainda não tinha guardado, e mantém a sua cache de ficheiros das tarefas. As tarefas recebem as pastas `ssh` e `ansible` através de [`RTE_JOB_MOUNTS`](runner/docker.html#host-folders-in-the-jobs), definida no passo 5.

**Chave ssh.** O contentor de uma tarefa arranca vazio, por isso a chave vem com a tarefa: uma credencial SSH que inicia sessão com uma **Chave privada**, nomeada nas `ansibleCredentials` do formulário, chega só ao playbook dessa tarefa (consulte [A chave privada de uma credencial SSH](../credentials/types.html#an-ssh-credentials-private-key)). Dê a sua metade pública aos hosts geridos, e guarde aqui as chaves de host deles, para que o ssh confie neles:

```bash
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Uma chave guardada como ficheiro, como a tinha um runner Node, também vai para `data/ssh/`, e cada tarefa encontra-a em `~/.ssh`:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
```

Depois dê tudo ao uid 1000, com a chave legível só pelo seu dono:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_* 2>/dev/null
```

---

## 4. As imagens

O host precisa de duas imagens: a do próprio runner, e o ambiente de execução em que correm as suas tarefas.

| Imagem | O que é |
|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-runner:7` | O runner: um só binário Go em Alpine, sem python nem ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-full:7` | Um ambiente de execução: python, ansible-core e as collections que os playbooks usam (consulte [O que contém](images.html)) |

Antes de cada tarefa o runner faz o motor descarregar a imagem da tarefa, só quando o host não a tem: uma imagem que já está no host usa-se tal como está. A imagem de uma tarefa é a que o seu formulário nomeia, senão a **Imagem predefinida** da página do seu runner, senão o `RTE_IMAGE` do runner (passo 5).

### Opção A: as imagens publicadas
{: .no_toc }

Ambas estão no GitHub Container Registry, públicas, sem necessidade de início de sessão. Use o mesmo ambiente de execução que no centro de dados 1. `:7` acompanha a última versão 7, tal como o `:7` do controlador:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Um host sem acesso à internet obtém ambas a partir de um que as tenha, num só ficheiro:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-runner:7 \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > af-runner-7.tar.gz
# copy the file to the runner host, then there
docker load < af-runner-7.tar.gz
```

Carregue também todas as imagens que os formulários do centro de dados 2 nomeiam: o `rte-core` de um formulário é `ghcr.io/ansibleforms/ansibleforms-rte-core:7`, e uma tarefa cuja imagem falta ao host falha quando o motor não a consegue descarregar. Ou envie as imagens uma vez para o seu próprio registo com `docker tag` e `docker push`, e use esses nomes nos passos seguintes.

### Opção B: o seu próprio ambiente de execução
{: .no_toc }

Quando os playbooks do centro de dados 2 precisam de collections ou bibliotecas python que as imagens publicadas não têm (as da VMware para o vCenter deste centro de dados, por exemplo), construa um ambiente de execução e envie-o para um registo que este host alcance. Há duas formas:

| Forma | Como | Como uma tarefa o obtém |
|---|---|---|
| No Designer | Descreva-o em **Ambientes de execução**; um [builder](builder.html) constrói-o e envia-o para um [registo](../registries.html) | Um formulário nomeia-o com `executionEnvironment`, ou a **Imagem predefinida** da página do runner. O runner descarrega-o com o início de sessão do registo, enviado selado com a tarefa |
| Um Dockerfile | Construa sobre `ansibleforms-rte-core:7`, como abaixo, e envie-o para o seu próprio registo | O seu nome como `RTE_IMAGE` (passo 5), para cada tarefa deste runner cujo formulário não nomeia nenhuma imagem |

Um Dockerfile com as collections e as bibliotecas python deste centro de dados:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t registry.dc2.example.com/af/rte-dc2:7 /opt/af-rte/build
docker push registry.dc2.example.com/af/rte-dc2:7
```

O runner descarrega o `RTE_IMAGE` sem início de sessão próprio: de um registo privado, faça `docker login` e `docker pull` neste host uma vez, e de novo após cada reconstrução. Sem ligação, faça `docker save` e `docker load` como na opção A. Consulte [No Designer](designer.html) e [Imagens privadas](job-image.html#private-images) para o resto.

---

## 5. Definições

Um novo [`RTE_TOKEN`](runner/settings.html#the-controller) próprio, com pelo menos 16 caracteres. É a palavra-passe deste runner: o controlador guarda-o na credencial AnsibleForms do runner, e sela com ele os segredos de cada tarefa.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/runner.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
# the image of a job that names none (option B : your own)
RTE_IMAGE=ghcr.io/ansibleforms/ansibleforms-rte-full:7
# the images a job may name, * for any text (add your own registry for option B)
RTE_IMAGES_ALLOWED=ghcr.io/ansibleforms/*
# the folders of step 3, in every job
RTE_JOB_MOUNTS=/app/dist/persistent/ssh:/home/node/.ssh:rw,/app/dist/persistent/ansible/roles:/etc/ansible/roles,/app/dist/persistent/ansible/collections:/etc/ansible/collections
EOF
sudo chmod 600 /opt/af-rte/runner.env
```

| Variável | Significado |
|---|---|
| `RTE_MODE` | `outbound`, a predefinição: o runner liga-se ao controlador |
| `CONTROLLER_URL` | O endereço do controlador, `http://` ou `https://`, com o seu caminho base se houver |
| `RTE_NAME` | O nome do seu runner. Não definida: `rte-<hostname>-<port>`, que muda com o contentor |
| `RTE_TOKEN` | O seu próprio token, com pelo menos 16 caracteres. Guarde-o: o runner inicia sessão com ele a partir de agora |
| `RTE_JOIN_TOKEN` | Opcional: um join token, usado só enquanto o seu runner ainda não existe ou aguarda aprovação |
| `RTE_IMAGE` | A imagem de uma tarefa cujo formulário e cuja página de runner não nomeiam nenhuma. Não definida: `ghcr.io/ansibleforms/ansibleforms-rte-core:7` |
| `RTE_IMAGES_ALLOWED` | Padrões das imagens que uma tarefa pode nomear, separados por vírgulas. Vazia: qualquer imagem que o controlador envie |
| `RTE_JOB_MOUNTS` | Pastas que cada tarefa recebe, `runner path:job path`, só de leitura salvo com `:rw`. O runner encontra a pasta do host por trás do seu próprio caminho |

Adicione estas quando a rede precisar delas:

| Variável | Quando |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | O runner chega ao controlador através de um proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Um host listado em `NO_PROXY` (separados por vírgulas, `.example.com` para um domínio) é contactado diretamente |
| `NODE_EXTRA_CA_CERTS` | O certificado do controlador vem de uma CA privada: coloque o certificado da CA em `/opt/af-rte/data/certificates/ca.pem` e defina `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` |
| `CONTROLLER_TLS_VERIFY` | `0` aceita qualquer certificado do controlador, um autoassinado incluído. Só dentro de uma rede de confiança: prefira `NODE_EXTRA_CA_CERTS` |
| `LOG_LEVEL` | `notice` por predefinição, `debug` enquanto procura um problema, `warning` ou `error` para menos |

Todas as definições que o runner lê estão em [Definições](runner/settings.html). `RTE_MAX_JOBS`, `RTE_CACHE_MB` e `RTE_FILES` também podem ser definidas mais tarde na página do seu runner, tal como a sua **Imagem predefinida**: um valor aí prevalece sobre a variável (consulte [O separador Definições](../runners/runner-page.html#the-settings-tab)).

---

## 6. Arrancá-lo

Um ficheiro compose mantém toda a definição ao lado das definições. O runner recebe o socket do Docker, e o grupo dele para o abrir:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" | sudo tee /opt/af-rte/.env
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  runner:
    image: ghcr.io/ansibleforms/ansibleforms-rte-runner:7
    container_name: af-runner-dc2
    # a fixed host name : a new container of the runner finds the jobs' containers of the one before
    hostname: af-runner-dc2
    restart: unless-stopped
    env_file: runner.env
    group_add:
      - "${DOCKER_GID}"
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/dist/persistent
EOF
cd /opt/af-rte && docker compose up -d
```

O Docker volta a arrancá-lo depois de um reinício (`unless-stopped`), e a imagem verifica-se a si própria com `ansibleforms-rte-runner health`. O socket dá ao runner os direitos do Docker neste host: trate o contentor do runner com o mesmo cuidado que o do controlador.

Com Podman, o mesmo ficheiro com estas alterações (consulte [Podman](runner/docker.html#podman)):

- `RTE_ENGINE=podman` no `runner.env`
- `/run/podman/podman.sock:/run/podman/podman.sock` em vez do socket do Docker
- `DOCKER_GID` a partir de `stat -c %g /run/podman/podman.sock`
- `sudo systemctl enable --now podman-restart`: o Podman não tem nenhum daemon que o arranque depois de um reinício
- Com SELinux em modo enforcing: `:Z` em `./data`, e `security_opt: [label=disable]` para o socket

Sem compose, o mesmo contentor num só comando:

```bash
docker run -d --name af-runner-dc2 --hostname af-runner-dc2 --restart unless-stopped \
  --env-file /opt/af-rte/runner.env -p 127.0.0.1:8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v /opt/af-rte/data:/app/dist/persistent \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

---

## 7. Verificá-lo no host

O estado do contentor, o seu registo e a sua prontidão dizem se o runner chegou ao controlador:

```bash
docker ps --filter name=af-runner-dc2     # STATUS ends in (healthy): the process listens
docker logs -f af-runner-dc2              # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

O registo mostra o runner a arrancar, a ligar-se ao controlador e a ficar ligado, cada linha depois da sua hora:

```
notice: Runner 'rte-dc2': its jobs run in containers of ghcr.io/ansibleforms/ansibleforms-rte-full:7, on docker (/var/run/docker.sock)
notice: Runner 'rte-dc2' 7.9.0 starting, outbound
notice: Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
notice: Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Sem join token, mais uma linha diz que está à espera, com a impressão digital do seu token. Anote essa impressão digital: `warning: Runner 'rte-dc2': waiting for an admin to approve it in Connections > Runners (token abcd-ef12)`.

`/ready` responde `503` com `not connected to the controller` até o socket estar aberto. O healthcheck só diz que o processo está à escuta.

---

## 8. Aprová-lo

Sem join token, o runner pediu para aderir: **Ligações > Runners** mostra um aviso laranja acima da lista, **1 Runner aguarda aprovação**. Abra-o, verifique que a **Impressão digital** é a do registo do runner e que **Modo** diz Saída, e depois clique em **Aprovar** (consulte [Aprovar um runner](../runners/list.html#approving-a-runner)). Um pedido que ninguém trate em 24 horas é removido, e o runner volta a pedir da próxima vez que se ligar ao controlador.

Com um join token, o runner é aprovado de imediato e a sua descrição nomeia o join token. Em ambos os casos, o controlador guarda o token do runner numa nova credencial AnsibleForms, `rte-dc2-rte`, e o runner inicia sessão com o seu próprio `RTE_TOKEN` a partir daí: `RTE_JOIN_TOKEN` deixa de ser usado, e pode removê-lo do `runner.env`.

---

## 9. Verificá-lo no AnsibleForms

A entrada do runner em **Ligações > Runners** mostra se está ligado e em que imagens correm as suas tarefas:

1. **Ligações > Runners** lista o runner `rte-dc2`, tipo AnsibleForms. Ligue **Colunas > Ligação** para ver **Ligado** na lista
2. Abra-o. O seu separador **Definições** mostra **Modo** Saída e o distintivo **Ligação** **Ligado**; ao passar o ponteiro nomeia o nó do controlador que tem o socket, a versão do runner e quantas das suas tarefas estão a correr
3. No mesmo separador, **Imagem predefinida** fica em **A sua própria imagem (RTE_IMAGE)**, ou nomeia outra imagem para as tarefas deste runner
4. Clique em **Testar ligação**: diz **A ligação ao runner está OK**. Não chama nada: lê que nó do controlador tem o socket do runner (`runner_leases`) e verifica o contrato que o runner falou quando se ligou
5. Dê-lhe uma descrição, como *Centro de dados 2*
6. Deixe **Predefinido** no runner do centro de dados 1, a menos que todos os formulários de playbook sem `runner:` devam correr no centro de dados 2

A página **Estado** lista o novo runner com a sua versão, ao lado dos outros.

---

## 10. Uma primeira tarefa

Prove todo o caminho com um playbook que não altera nada. Adicione `ping-dc2.yaml` aos playbooks do controlador, como no centro de dados 1:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Depois adicione no designer um formulário que nomeie o novo runner, e a credencial SSH do passo 3:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
ansibleCredentials: <the SSH credential of the managed hosts>
roles:
  - admin
categories:
  - Default
fields: []
```

Lance-o. A saída começa por `ok: [Running on runner rte-dc2 (outbound)]`, mostra `pong` para cada host, e a tarefa termina com sucesso; a sua página mostra a **Imagem** em que correu. Enquanto corre, `docker ps --filter label=ansibleforms.job` no host lista o contentor da tarefa, e o runner remove esse contentor quando a tarefa termina.

O controlador envia a pasta dos playbooks e o inventário com a tarefa, e o runner guarda-os pelo seu hash, por isso uma pasta inalterada nunca é enviada duas vezes. Uma pasta maior do que [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (512 por predefinição) não é enviada: a tarefa falha e indica-o.

---

## 11. Enviar-lhe os formulários

Um formulário corre no runner que nomeia, por isso acrescente a mesma linha a todos os formulários do centro de dados 2, e o seu ambiente de execução se precisar de um:

```yaml
runner: rte-dc2
executionEnvironment: rte-vmware     # optional: an execution environment of the Designer (step 4, option B)
```

Consulte [Runners](../runners.html) para o runner predefinido e os outros tipos de runner.

---

## Quando algo falha

O runner escreve em `docker logs` a partir de `notice`, incluindo uma ligação falhada, com a sua causa, repetida a cada 5 minutos enquanto durar. Para ver mais, defina `LOG_LEVEL=debug` no `runner.env` e volte a correr `docker compose up -d`.

| O que vê | Onde | O que fazer |
|---|---|---|
| `Runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` falta ou é demasiado curto no `runner.env` |
| `Runner: set CONTROLLER_URL, the controller's address it dials ; refusing to start` | `docker logs` | Defina `CONTROLLER_URL` no `runner.env` |
| `Runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` tem de começar por `https://` (ou `http://`) |
| `Runner: RTE_JOB_MOUNTS entry "..." needs two absolute paths ; refusing to start` | `docker logs` | Cada entrada de `RTE_JOB_MOUNTS` é `runner path:job path`, com um `:ro` ou `:rw` opcional |
| `cannot reach the controller at wss://...: the name ... does not resolve`, `nothing listens at ...`, `the network did not get through ...` | `docker logs` | A rede do passo 2: faça `curl` ao controlador a partir deste host, o seu nome DNS, o proxy (`HTTPS_PROXY`, `NO_PROXY`) |
| `cannot reach the controller at wss://...: the controller's certificate is not trusted ...` | `docker logs` | Indique a CA privada com `NODE_EXTRA_CA_CERTS` (passo 5) |
| `no runner socket at this address (HTTP 404 ...)`, ou `the socket was not let through (HTTP 400 ...)` | `docker logs` | Um reverse proxy não deixa passar o WebSocket em `/api/v2/rte/socket`, ou falta a `CONTROLLER_URL` o caminho base do controlador |
| `the proxy wants credentials (HTTP 407 ...)` | `docker logs` | Indique-as em `HTTPS_PROXY`: `http://user:password@proxy:port` |
| `the controller refused this runner's token (HTTP 401: ...)` | `docker logs` | Existe um runner `rte-dc2` com outro token: dê ao runner esse token (a palavra-passe da sua credencial), ou elimine o runner para que ele peça para aderir. Ou o join token é desconhecido, revogado, expirado ou esgotado: crie um novo, ou remova `RTE_JOIN_TOKEN` e aprove o runner (passo 8) |
| `the controller refused this runner (HTTP 409: ...)` | `docker logs` | O runner `rte-dc2` existe e está aprovado, e um join token não lhe pode dar um token novo: use o token da sua credencial, ou peça a um admin que o altere |
| `the controller refused this runner (4401): dialing again in 10 minute(s), or restart it once an admin acted` | `docker logs` | Segue-se a uma recusa. Corrija a sua causa, e depois faça `docker restart af-runner-dc2` em vez de esperar |
| `waiting for an admin to approve it in Connections > Runners` | `docker logs` | Aprove-o (passo 8). Está ligado, mas não recebe tarefas até lá |
| `the controller speaks another contract than 3 (an upgrade in progress?)` | `docker logs` | O controlador e o runner correm versões de outro [contrato](images.html#the-contract): atualize o runner para a versão do controlador (consulte Atualizá-lo) |
| **Não ligado**, ou **Testar ligação** diz *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | O controlador | Nenhum nó do controlador tem o seu socket: o runner está parado, ou não chega ao controlador. Leia os seus `docker logs` |
| Uma tarefa espera e depois falha com *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | A saída da tarefa | O runner não estava ligado enquanto a tarefa esperava |
| `[ERROR]: the job's container could not start: ... permission denied` | A saída da tarefa | O runner não consegue abrir o socket do motor: dê-lhe o grupo do socket (`DOCKER_GID`, passo 6) |
| `[ERROR]: the job's container could not start: the image ... cannot be pulled: ...` | A saída da tarefa | O motor não chega ao registo: carregue a imagem no host (passo 4), defina o proxy do motor, ou inicie sessão no registo |
| `the image ... is not one this runner runs its jobs in (RTE_IMAGES_ALLOWED)` | A saída da tarefa | Acrescente um padrão para essa imagem a `RTE_IMAGES_ALLOWED`, ou nomeie uma imagem que ele permita |
| `[ERROR]: Failed to get ansible credentials` | A saída da tarefa | As `ansibleCredentials` do formulário nomeiam uma credencial que não existe, ou que o utilizador não pode usar |
| `UNREACHABLE` nos hosts geridos | A saída da tarefa | O ssh a partir deste host: a chave da credencial nos hosts, o `known_hosts` em `data/ssh` (passo 3), a firewall em direção aos hosts |

Do lado do controlador, um runner recusado aparece no registo do controlador como `Refused a runner socket from <address>: <why>`.

---

## Atualizá-lo

Quando o controlador passa para uma versão nova, acompanhe-o também neste host. Um runner do mesmo contrato continua a funcionar entretanto; quando uma versão altera o contrato, as suas notas de versão indicam-no (consulte [O contrato](images.html#the-contract)). Com `:7` no `compose.yml` e no `RTE_IMAGE`:

```bash
cd /opt/af-rte
docker compose pull                                         # the runner's image
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7    # the jobs' image: never pulled again while the host has it
docker compose up -d
docker image prune -f                                       # removes the images it no longer uses
```

Uma tarefa em curso continua entretanto no seu contentor: o novo contentor do runner, com o mesmo nome de host, encontra-a e volta a segui-la (`job <n>'s container is still there: following it again`). Sem ligação, faça `docker load` das imagens novas (passo 4) antes de `docker compose up -d`. Reconstrua também a cada versão um ambiente de execução seu: **Recompilá-los** no Designer, ou de novo `docker build` e `docker push`.

---

## Reverter

Pare o runner, e remova os contentores que as suas tarefas deixaram, se houver:

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af-runner-dc2
docker ps -aq --filter label=ansibleforms.job | xargs -r docker rm -f
```

O socket fecha, e o runner mostra **Não ligado** de imediato: nenhum nó do controlador tem já o seu socket (`runner_leases`). Um host que desaparece sem o fechar mostra **Não ligado** em cerca de um minuto, quando o nó do controlador deixa de ouvir algo no socket. O runner fica: um runner que aderiu por um socket nunca é removido sozinho. Elimine-o em **Ligações > Runners**, e a sua credencial `rte-dc2-rte` em **Ligações > Credenciais**. Remova primeiro a linha `runner:` dos formulários que o nomeavam: até lá as suas tarefas esperam pelo runner, até `RTE_QUEUE_MINUTES`, e falham.

---

## Mais capacidade no centro de dados 2

Repita os passos 1 a 9 em mais hosts do centro de dados 2, cada um com o seu próprio `RTE_NAME` e `RTE_TOKEN`, como `rte-dc2-b`: cada um adere como runner próprio e corre até [`RTE_MAX_JOBS`](runner/settings.html#the-jobs) tarefas no seu próprio motor. Um formulário escolhe um com `runner:`. Dois runners com o mesmo `RTE_NAME` não partilham o trabalho: o segundo fica com o socket do primeiro (consulte [Vários runners](several.html#several-runners)).

---

## Ainda no runner Node

Antes do runner AnsibleForms, este runbook configurava um runner Node: a própria imagem `ansibleforms-rte-full:7`, arrancada com `rte.env`, com os seus playbooks a correr dentro desse contentor. Funciona em toda a 7.x e é removido na 8.0: [O runner Node](run.html) descreve-o.

Para migrar um host destes, espere até nenhum playbook correr nele, pare-o com `docker compose down` em `/opt/af-rte`, e depois siga os passos 4 a 7 na mesma pasta, com o `RTE_NAME` e o `RTE_TOKEN` do seu `rte.env`: o runner mantém a sua entrada e não precisa de nova aprovação. Um runner Node ainda em modo base de dados passa primeiro para saída, como mostra [Base de dados (obsoleto)](modes.html#database-deprecated).
