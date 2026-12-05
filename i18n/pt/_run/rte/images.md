---
layout: default
title: O que contém
parent: Ambientes de execução
nav_order: 1
translated_from: e97e3358714823dd97ac7e547031469986014fe8
---

# O que contém um ambiente de execução
{: .no_toc }

As três imagens publicadas, a sua, e o contrato que um runner fala
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## As imagens RTE

Um ambiente de execução é a imagem em que uma tarefa corre: python, ansible-core, e as collections e bibliotecas que os playbooks usam. São publicados três em camadas, cada uma construída sobre a anterior, com as mesmas tags que o controlador (consulte [Tags das imagens](../installation/#image-tags)):

| Imagem | O que contém | Use-a |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js e o controlador (o [runner Node](run.html)), git, ssh e sshpass. Sem python e sem ansible, por isso não corre nenhum playbook sozinha | Para construir uma imagem com as suas próprias versões de python e ansible |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | A base, mais python 3.14, ansible-core e algumas bibliotecas comuns (`jmespath`, `netaddr`, `requests`, `paramiko`). Sem collections | Para construir uma imagem mais pequena só com as collections e bibliotecas que os seus playbooks usam |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | A core, mais o pacote `ansible` sobre o mesmo ansible-core, e o que a imagem do AnsibleForms 6.5 tinha: as collections da NetApp, da AWS e da comunidade, `pandas`, `pyvmomi`, `boto3`, o cliente mariadb, ytt e algumas ferramentas do sistema operativo | Corra-a tal como está: os playbooks da 6.5 encontram o que usavam |

O [Runner](runner/) corre cada tarefa num contentor de uma delas, `rte-core` salvo indicação em contrário, e o runner Node corre ele próprio numa delas. Todas as camadas correm como o utilizador `node` (uid 1000), e os playbooks também correm como esse utilizador.

A partir da 7.6.0, todas as camadas são publicadas para `linux/amd64` e `linux/arm64` com a mesma tag. Uma imagem que construa sobre uma é construída para a arquitetura da máquina que a constrói: para hosts arm64, construa-a num deles, ou com `docker buildx build --platform linux/arm64`.

---

## Construir o seu próprio RTE

Construa sobre `ansibleforms-rte-core` e adicione as collections e bibliotecas python dos seus playbooks, como este Dockerfile da NetApp:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

O ambiente python e a pasta das collections pertencem a `node`, por isso estas instalações não precisam de root. Uma camada que instala pacotes do sistema operativo muda para `USER root` para eles e volta a `USER node` no fim. Para trazer o seu próprio python e ansible, construa sobre `ansibleforms-rte-base`, que não tem nenhum dos dois.

Mantenha a imagem na versão do controlador: `:7` acompanha o `:7` do controlador. As collections e os roles também podem ser montados em vez de incluídos na imagem, em `/etc/ansible/collections` e `/etc/ansible/roles`. Assim não é preciso reconstruir a cada alteração, mas o que corre depende desse volume; as bibliotecas python vão sempre para a imagem. Incluir tudo na imagem é reprodutível e arranca depressa, o que faz disso o caminho para produção.

O Designer também pode definir uma imagem assim e construí-la por si: consulte [No Designer](designer.html).

---

## O contrato

O que o controlador e um runner AnsibleForms têm de partilhar é o seu contrato, um número que ambos indicam. Um runner de uma versão anterior continua a funcionar com um controlador mais recente desde que ambos falem o mesmo contrato; quando uma versão o altera, as suas notas de versão dizem que os runners têm de ser atualizados. Cada modo tem o seu:

| Modo | Contrato | Numa incompatibilidade |
|---|---|---|
| Saída, Entrada | 3, novo na 7.3.0 | O controlador fecha o socket do runner com o código `4409` e regista *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. Um runner de saída regista *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. Uma tarefa enviada com outro contrato é recusada |
| Base de dados (obsoleto) | 2, desde a 7.0.0 | O runner recusa as tarefas do controlador |

**Testar ligação** no runner diz que contrato fala e qual o controlador precisa (consulte [Testar ligação](../runners/runner-page.html#test-connection)), e a linha **Runners** da página **Estado** faz a mesma verificação.
