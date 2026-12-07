---
layout: default
title: No Designer
parent: Ambientes de execução
nav_order: 2
translated_from: dbace3ce2f026d5421777ee6fbe8e26b66cbadbc
---

# Ambientes de execução no Designer
{: .no_toc }

Definir um ambiente de execução no Designer, mantê-lo no git, compilá-lo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para autores de formulários e administradores: descreva a imagem de que os seus playbooks precisam, e deixe um builder compilá-la, desde a 7.9.0.

---

## Construí-lo no Designer

A partir de 7.9.0 descreve um ambiente de execução no Designer; um [builder](builder.html) constrói a sua imagem, envia-a e assina-a.

1. Dê a um repositório o uso **Ambientes de execução** (Definições > Repositórios); guarda as definições.
2. Abra **Ambientes de execução** no Designer, clique em **Novo ambiente de execução**, e preencha-o em **Visual** ou **YAML**.
3. **Guardar**, depois **Push** para fazer commit no repositório, e **Compilar**: a compilação é uma tarefa na página **Tarefas**, com o seu log em direto.

Cada ambiente de execução é construído a partir de `ansibleforms-rte-base` da versão da app, por isso um com a etiqueta `app` cuja imagem foi construída para uma versão anterior aparece como tal na página **Ambientes de execução**, com **Recompilá-los**.

Um formulário executa as suas tarefas num ambiente de execução com uma compilação bem-sucedida ao nomeá-lo, `executionEnvironment: rte-netapp`, num runner que executa cada tarefa num contentor próprio (consulte [O seu ambiente de execução](../forms/ansible.html#its-execution-environment)).

---

## A definição

Cada ambiente de execução é uma pasta própria no repositório, com o seu nome, que guarda apenas a sua definição:

```text
rte-netapp/
  rte.yaml
```

O seu `rte.yaml` lista o que entra na imagem, em `runner_execution_environments:`:

```yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    arch: all
    python: "3.15"
    ansible_core: "2.22"
    ansible_collections:
      - name: netapp.ontap
        version: 23.1.0
    python_packages:
      - netapp-lib
    os_packages:
      - sshpass
    registry:
      name: ghcr
      path: af/rte-netapp
      tag: app
    sbom: true
    sign:
      credential: cosign-key
```

Todas as chaves exceto o nome podem ser omitidas; a barra de ferramentas do separador **YAML** define cada parte numa caixa de diálogo.

Antes de 7.10.0 a chave era `runner_rte:`, e continua a ser lida: o Designer muda-lhe o nome quando guarda uma entrada do ficheiro.

| Chave | O que é |
|---|---|
| `name` | O nome do ambiente de execução, o da sua pasta e o da sua imagem: letras minúsculas, dígitos, pontos, hífenes e sublinhados |
| `arch` | `all`, uma imagem para amd64 e arm64 como as publicadas, ou só `amd64` ou `arm64`; `all` se omitida. Uma arquitetura diferente da do host do builder precisa de [QEMU nesse host](builder.html#amd64-and-arm64) |
| `python` | O python da imagem, de 3.11 a 3.15; 3.15 se omitida |
| `ansible_core` | Uma release do ansible-core (`2.22`) ou versão (`2.22.0`) que corra nesse python; a mais recente que o faça se omitida |
| `ansible_collections` | As coleções, cada uma com o seu `name` (namespace.name) e uma `version` opcional; a mais recente se omitida. O que cada coleção precisa, o seu `requirements.txt` e `bindep.txt` (ou o seu `meta/execution-environment.yml`), é instalado com ela, como faz o ansible-builder |
| `python_packages` | Pacotes python, como linhas de um `requirements.txt` |
| `os_packages` | Pacotes do Debian 13 (trixie) |
| `registry` | `name`: um registo de [Ligações > Registos](../registries.html), com o seu endereço, a sua verificação TLS e o seu login; `path`: o caminho da imagem nele, o seu nome se omitido; `tag`: `app`, a versão da app (`7.9.0`), para que uma recompilação acompanhe cada atualização, ou uma etiqueta sua |
| `sbom` | `true` anexa à imagem uma lista de materiais de software (SBOM) |
| `sign` | `credential`: uma credencial de **Chave de assinatura**, com a qual o builder assina a imagem com o cosign 3; verifique-a com `cosign verify --key <chave pública>` do cosign 3 (o cosign 2 não lê as suas assinaturas) |

O Dockerfile, `ansible.cfg` e os ficheiros de requisitos são escritos de novo em cada compilação, a partir da definição e da versão da app, por isso nunca ficam desatualizados no repositório. O separador **Ficheiros** mostra-os tal como o builder os recebe.

---

## A secção Ambientes de execução

A secção tem o explorador de ficheiros e o editor do Designer, como as outras. O explorador lista cada definição, com **Novo ambiente de execução** no seu cabeçalho. O separador **Visual** mostra a **Imagem base** sobre a qual o ambiente de execução é construído, o separador **YAML** tem os botões do editor de texto, e **Validar** verifica o YAML aberto. O histórico de um ambiente de execução é o histórico git do seu ficheiro, cada versão mostrando a sua entrada (consulte [O Designer](../designer/)).
