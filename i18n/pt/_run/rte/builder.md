---
layout: default
title: Builder
parent: Ambientes de execução
nav_order: 3
translated_from: 6bd1f25c91c0152b5b1d050675436461d19aa43a
---

# O builder RTE
{: .no_toc }

Executar o builder que constrói os ambientes de execução do Designer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## O que é

O builder RTE é um pequeno produto próprio, [ansibleforms/builder](https://github.com/ansibleforms/builder), lançado com cada release do AnsibleForms na mesma versão. Adiciona-se como um runner, em **Definições > Ligações > Builders**, e liga-se ao controlador com o seu nome e o seu token. Quando alguém constrói um ambiente de execução, o controlador escreve o seu Dockerfile e entrega a construção a um builder ligado, com o acesso ao registo e a chave de assinatura selados para esse builder. O builder constrói a imagem com o BuildKit, envia-a, assina-a se lho pedirem, e devolve o log da construção como uma tarefa na página **Tarefas**.

Envia a imagem para o registo que o ambiente de execução indica, um dos de [Ligações > Registos](../registries.html), com o endereço desse registo e o acesso da sua credencial. Com a **Verificação TLS** do registo desligada, envia e assina sem verificar o certificado do registo, para um certificado autoassinado.

Um builder precisa de um controlador com ambientes de execução, AnsibleForms 7.9.0 ou posterior. Nunca lê a base de dados do controlador nem os seus repositórios, e não executa nenhum playbook.

---

## Instalá-lo

Um builder liga-se ao controlador e aos registos para onde envia; nada precisa de chegar até ele. Instale-o de uma de três formas:

| Como | Onde está descrito |
|---|---|
| O instalador | [Um Builder](../installation/installer.html#a-builder): `--role builder`, em Docker, Podman, Kubernetes ou diretamente no servidor, com o BuildKit como serviço de root |
| O chart de Helm | [Um Builder em Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): o modo builder do chart, `builder.enabled` |
| À mão | [Docker](#docker), [Docker Compose](#docker-compose) ou [Podman](#podman) abaixo |

O instalador e o chart dão ao builder um token próprio e deixam-no pedir para aderir, ou aderir com um join token: consulte [Aderir ao controlador](#joining-the-controller).

---

## Aderir ao controlador

O controlador aceita um builder de uma de três formas, como faz com um [Runner](../runners/list.html#asking-to-join).

| Forma | Como |
|---|---|
| Adicionado primeiro | Abra **Definições > Ligações > Builders** e clique em **Novo**: dê-lhe um nome e uma credencial de token RTE (**Adicionar credencial** por baixo da lista cria uma, com um token de pelo menos 16 caracteres). Arranque o builder com esse nome como `RTE_NAME` e o token da credencial como `RTE_TOKEN`: liga-se de imediato |
| Aprovado por um admin | Arrancado com um nome e um token próprios, o builder pede para aderir e espera. Um admin aprova-o no aviso acima da lista em **Builders**, depois de verificar que a impressão digital mostrada é a que o instalador imprimiu |
| Com um join token | Um [join token](../runners/list.html#join-tokens), criado com `POST /api/v2/runner/jointoken` (`maxUses: 1` para um builder), dado como `RTE_JOIN_TOKEN`: aprova o builder da primeira vez. Depois entra com o seu próprio `RTE_TOKEN` |

Uma vez aprovado, o builder entra com o seu próprio `RTE_TOKEN`, que o controlador guarda na sua credencial: guarde esse token com o builder.

---

## Docker

O builder corre o seu próprio BuildKit sem root, que precisa de duas opções de segurança para criar os seus user namespaces.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Para um builder que pede para aderir, dê-lhe um token próprio de pelo menos 16 caracteres como `RTE_TOKEN`, e `RTE_JOIN_TOKEN` para ser aprovado de imediato. O [README](https://github.com/ansibleforms/builder#readme) do builder tem o mesmo comando.

---

## Docker Compose

O mesmo como serviço, com a sua pasta de trabalho num volume para que a cache do BuildKit sobreviva a um reinício.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

O Podman como root corre o builder com o mesmo comando que o Docker, `podman run` em vez de `docker run`. O Podman sem root precisa de mais duas opções: `--user 0` e `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Um contentor sem root já vive num user namespace, onde o rootlesskit não consegue voltar a mapear os ids subordinados da imagem. Por isso o builder corre como o root do contentor e arranca o seu buildkitd diretamente. Esse root é o id sem privilégios do próprio utilizador do host, e `--privileged` só concede capacidades dentro do namespace desse utilizador: o contentor não recebe no host mais do que o utilizador que o corre já tem. O seu buildkitd usa então o snapshotter `overlayfs` no volume de trabalho; `BUILDKIT_SNAPSHOTTER` indica outro (`native` funciona em qualquer lado mas é lento, `fuse-overlayfs` precisa de `--device /dev/fuse`). O [instalador](../installation/installer.html#a-builder) escreve estas opções por si com o Podman sem root.

---

## amd64 e arm64

O `arch` de um ambiente de execução diz para que é construído: `all` (a predefinição) cria uma imagem para amd64 e arm64. O builder constrói nativamente a arquitetura do seu host; a outra é emulada com QEMU, que o host precisa de registar uma vez:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Execute-o de novo depois de o host reiniciar, ou arranque-o com o host. As construções emuladas são mais lentas, muitas vezes várias vezes, quando o pip compila um pacote sem wheel para essa arquitetura. Sem QEMU, uma construção que precisa dele para e indica-o: defina o `arch` do ambiente de execução para a do host, ou registe o QEMU. Em Kubernetes, registe-o nos nós onde o builder corre. Um [Builder nativo](../installation/installer.html#a-native-builder) não precisa de nada disto: o seu BuildKit traz os seus próprios emuladores QEMU.

---

## Kubernetes

O modo builder do chart de Helm corre um builder por release: consulte [Um Builder em Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). O seu pod precisa de um namespace no nível **privileged** do Pod Security, para os seus user namespaces. Onde isso não é permitido, corra o BuildKit como serviço próprio (o chart de Helm ou os manifestos do projeto BuildKit) e aponte o builder para ele com `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): o builder deixa então de precisar de qualquer opção especial, e o seu pod corre como o nível **restricted** exige.

---

## Definições

Cada definição é uma variável de ambiente do contentor do builder; só as três primeiras são obrigatórias.

| Variável | O que define |
|---|---|
| `CONTROLLER_URL` | O endereço do controlador, tal como as pessoas o abrem |
| `RTE_NAME` | O seu nome em **Builders** (predefinição `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | O token da sua credencial, com pelo menos 16 caracteres |
| `RTE_JOIN_TOKEN` | Só para um builder não adicionado em **Novo**: um join token que o aprova da primeira vez |
| `CONTROLLER_TLS_VERIFY` | `0` aceita o certificado autoassinado do controlador, só dentro de uma rede de confiança |
| `BUILDKIT_HOST` | Outro BuildKit com que construir; vazio, o seu próprio sem root |
| `BUILDKIT_SNAPSHOTTER` | Só com o Podman sem root: o snapshotter do seu buildkitd (`overlayfs`), `native` ou `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | O seu spool, os ficheiros das suas construções e a cache do BuildKit (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | O proxy através do qual se liga ao controlador |
| `PORT` | O seu `/live` e `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinição), `warning` ou `error` |

---

## Resolução de problemas

O log do builder diz porque não consegue arrancar ou aderir; os erros de uma construção estão no log da sua tarefa.

| O que vê | O que verificar |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Corra-o com as duas opções de segurança, ou defina `BUILDKIT_HOST`. Com o Podman sem root, acrescente `--user 0 --privileged` |
| `violates PodSecurity`, nenhum pod arranca | O seu namespace não está no nível **privileged**: etiquete-o, ou defina `builder.buildkitHost` |
| Uma ligação recusada com 401 | O seu `RTE_NAME` ou `RTE_TOKEN` não é o nome do builder e o token da sua credencial, ou o join token está esgotado, expirado ou revogado |
| Uma ligação recusada com 409 | Um runner, e não um builder, tem o seu nome: defina outro `RTE_NAME` |
| `waiting for an admin to approve it` | Aprove-o em **Definições > Ligações > Builders** |
| Um envio diz `unauthorized` | O utilizador, a palavra-passe ou o token da credencial do registo: **Testar ligação** no registo verifica-os |
| Um envio diz `x509: certificate signed by unknown authority` | O registo tem um certificado autoassinado: desligue a sua **Verificação TLS** |
| `server gave HTTP response to HTTPS client` | O registo responde em http simples: um registo só é contactado por https |
| **Compilar** diz `The registry '<name>' is disabled` | O registo está desligado: ligue-o em **Ligações > Registos** |
| A assinatura falha com `decrypt` | A palavra-passe da credencial de chave de assinatura não é a da chave; a imagem é enviada, sem assinatura |
